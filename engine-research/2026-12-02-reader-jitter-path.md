# Reader: from the XR head pose to the camera the jitter recorder reads, and the 4 JITTER seconds

From the reader of `/lm` 2026-12-02. Nothing was launched. Sources:
- I26-VR e3ac301, read only. The live tree's uncommitted ExitWatchdog line was not touched.
- The Godot 4.7.2-stable sources, read from the public repository at that tag: `modules/openxr/openxr_api.cpp`,
  `openxr_interface.cpp`, `scene/3d/xr/xr_nodes.cpp`, `servers/xr/xr_positional_tracker.cpp`, `main/main.cpp`,
  `scene/main/scene_tree.cpp`, `servers/rendering/renderer_scene_cull.cpp`.
- The second simulator run's report, through `begone.py report` and `begone.py ask`. The raw `.jl` stays locked.

## Short answer

**Nothing in I26 sits between the pose and the camera.** The camera node is written with the very value the recorder
logs as P, once a frame. There is no smoothing, no rounding and no tick.

The 4 JITTER seconds are steps in the pose itself: the camera repeats exactly when the pose repeats. The cause line
("held still although ... the pose was fresh") comes from the checker. It takes medians over all 34 turning seconds,
not over the 4 jittery ones.

## The path, frame by frame `[inferred-static]`

1. **`main.cpp:4966`** `XRServer::_process()` runs first in the frame, before the physics steps and before the scene's
   process. It reaches `OpenXRInterface::process` (`openxr_interface.cpp:1218`):
   - `OpenXRAPI::process` calls xrWaitFrame (`openxr_api.cpp:2343-2390`).
   - `get_head_center` calls xrLocateSpace at the predicted display time (`:1225`, `openxr_api.cpp:~1940`).
   - `head->set_pose("default", head_transform, ...)` (`:1255`). If tracking confidence is NONE, the last
     `head_transform` is kept and set again.
2. **`xr_positional_tracker.cpp:112-129`** `set_pose` emits `pose_changed` every time it is called, changed or not.
3. **`xr_nodes.cpp:87-90`** `XRCamera3D::_pose_changed` runs `set_transform(pose->get_adjusted_transform())`. This
   writes the camera node's local transform inside the origin, during step 1, synchronously.
4. **`scene_tree.cpp:713`** emits `process_frame`. The recorder's **P** is taken here (`VrRecorders.cs:51,77-91`):
   `head.GetPose("default").GetAdjustedTransform()`, the same object and value as step 3.
5. **`scene_tree.cpp:719`** runs the nodes' `_process`:
   - `SimDriver._Process` (`SimDriver.cs:462-502`) runs the 20 Hz ticks and computes `alpha = _acc / Tick`.
   - `CarNode.Place(alpha)` (`CarNode.cs:1037`) lerps the rows and sets the **car's** `Transform` (`:1156`).
   - The XR origin is a child of the car (`VrRig.cs:116-125`), so it rides along. This is `_Process`, not
     `_PhysicsProcess`. Physics interpolation is not set in `project.godot`.
   - `Cockpit.VrHead` (`Cockpit.cs:321,424-438`) only reads `cam.Basis`.
   - Nothing in the game writes the XR camera: a grep for writes to the CockpitCamera transform found only the flat
     path, `Cockpit.cs:234`, which is gated `!Vr.On`.
   - The recorder's **C** (`VrRecorders.cs:93-101`, ProcessPriority `int.MaxValue`, last) reads `cam.Transform`, the
     origin-local value from step 3.
6. **`XROrigin3D` transform notifications** (`xr_nodes.cpp:~820`) call `set_world_origin(global)`. They are flushed
   after process (`scene_tree.cpp:717/723`).
7. **The drawing ignores the camera node.** `renderer_scene_cull.cpp:2749-2755` ("We ignore our camera position ...
   our XR interface add fresh tracking data"): each eye is `world_origin * reference_frame * view`.
   - The view comes from xrLocateViews, located again late in `OpenXRAPI::pre_render` (`openxr_api.cpp:2427`, comment
     at `:2449-2453`).

**What follows:**
- C equals P in every frame by construction. The 20 Hz tick and its `alpha` move only the origin, through the car, so
  they appear in neither P nor C. They do appear in the picture, through `world_origin`.
- C is a stand-in for the picture, not what reaches the eyes. The eyes get a later, fresher view locate. A recorder
  that logged the view poses would need `OpenXRAPI` access, which is not exposed to C# in 4.7.2. `[inferred-static]`

## What the log says `[measured 2026-12-02]`

From `begone.py ask camera-jitter latest seconds ... --game I26-VR`. The run is 120.31 s at 49.4 pictures / pose reads /
camera writes a second, with lag_share 0.0 in every second.

| second | head deg/s | held_share | stale_pose_share | pose age ms | around it |
| --- | --- | --- | --- | --- | --- |
| 24 | 54.0 | 0.98 | 0.98 | 5.0 | still before and after; mark `recentre (a new cockpit)` at 24.26 s |
| 64 | 54.4 | 0.98 | 0.98 | 3.0 | still before and after |
| 80 | 94.0 | 0.69 | 0.68 | 0.2 | still before; smooth after (12.5, 40.7 deg/s, held 0.07, 0.10) |
| 111 | 122.1 | 0.34 | 0.36 | 0.2 | smooth before (held 0.07); still after |

**What the log shows:**
- In every JITTER second the camera's held share equals the pose's repeat share (within 0.02).
- The camera is never held while the pose moved, beyond 1-2 pictures in a second.
- Seconds 24 and 64 are a single jump inside a still stretch: 98% of the pose reads are identical, and the "54 deg/s"
  is first-pose-to-last-pose. Second 24 is our own recentre, which `VrSession.cs:62` already marks as "not jitter".
- The smooth turning seconds carry a 7-10% pose repeat share, which is the source of the checker's "fresh" median.

## Inferred from that

- `[inferred]` The JITTER seconds are steps in the pose that the OpenXR Simulator hands over, mostly the run's
  scripted head moves (set to an angle, as for the arm checks at 53/65 deg). One is the cockpit recentre. None is
  game-side jitter.
- `[inferred-static]` The checker's cause text (`jitter_log_check.py` 0.125.2, about lines 212-240) takes
  `med("stale_pose_share")` over all turning windows (smooth + JITTER). The stale-pose cause therefore misses when the
  jittery seconds are a minority, and it falls through to "held although fresh".
- `[hypothesis]` The 7-10% repeated poses while turning smoothly are the simulator's own pose updates. Its mouse or
  sweep input renews the head pose less often than once per frame at 49 fps. A real headset would not show this. The
  game cannot fix it, and it is below the checker's 15% bar.

## Fix

**No game-side fix.** Nothing between pose and camera holds a value, and staging a change would not move these numbers.

Proposals for the Lanes plugin, not this repo (fork + PR on the public plugin):
- Judge the causes over the JITTER windows themselves.
- When a window's held_share is about equal to its stale_pose_share, name it "the pose itself stepped (input or runtime),
  the camera follows it".
- Leave out a second that holds a recentre mark.

**For the next run:** turn the head with a smooth sweep (the simulator MCP's `enable_pose_sweep`) rather than set
angles, if the aim is a jitter verdict.

# Interstate '76 VR: the design against I26's code

Written 2026-12-01 by a `/pd` session; nothing was run. Read against upstream vahokif/I26 at `98f3162`
(2026-12-01), merged into a local copy of `Workshop-PC/I26-VR`, where it built with 0 errors. That merge could not be
pushed: this PC's privacy guard refuses a push carrying another person's e-mail address, and one upstream commit
(`25cd278`) has its author's. The fork on GitHub is still at upstream `3938a59` (2026-11-29); bringing it up to date
is VR Workshop's call (GitHub's own Sync fork button does it on GitHub's side). Line numbers
are from that commit and will drift as upstream moves.

Confidence tags: `[measured 2026-12-01]` = read in the code this session; `[inferred-static]` = follows from the code
but not seen running; `[hypothesis]` = to be proved in the headset or the OpenXR Simulator.

The goal (ROADMAP, decided 2026-11-29): I26 as it is, played seated in the cockpit in the headset, hands on the wheel
and the controls, at the headset's frame rate. No on-foot mode.

## 0. The five facts that shape everything

1. **The simulation ticks at 20 Hz; the picture is drawn from interpolated poses.** `SimDriver._Process`
   (`game/Scripts/Sim/SimDriver.cs:469`) runs `RunTick()` as many times as the clock owes, then
   `c.Place(alpha, origin)` for every car. Player input is read **once a tick**, in `Sample()` (`:367`), at the start
   of `RunTick()` (`:516`). So the head and the drawn wheel must follow the hands **every frame**, while the car only
   hears about the wheel 20 times a second. That is how a real car feels (the wheel moves at once, the car answers
   a moment later), and it is fine. `[measured 2026-12-01]`
2. **The cockpit camera is a plain `Camera3D` child of the car** (`CarNode.AddCockpit`, `CarNode.cs:237-239`:
   `Position = Eye`, the original's VLOC[0]). `Cockpit.Head()` (`Cockpit.cs:319-410`) writes its rotation every frame
   from the eight-state glance machine, the look stick, the mouse and head sway. `Cockpit.Active` is
   `CockpitCamera.Current` (`:41`): panels, wheel, arms, needles and the mirror only update while it is current.
   `[measured 2026-12-01]`
3. **The steering wheel is not a 3D object.** It is a 36-frame picture strip (`zswls{v}{nn}`) swapped into the
   interior's texture (`Cockpit.Wheel`, `:649-660`); so are the arms (`zhr45`, `zhl45`). `[measured 2026-12-01]`
4. **All 2D is `CanvasLayer`s** (24 of them in 18 files: Hud, MainMenu, LoadingScreen, Shell, MoviePlayer, NetHud,
   ...). In VR none of them may be drawn flat on the eyes. `[measured 2026-12-01]`
5. **Commands already have a code entry point.** `SimDriver.Cheat(CarCommands c)` (`:234`) pushes any command into
   the next tick; held buttons go through `CarButtons` in `Sample()`. A VR button never needs to fake a key press.
   `[measured 2026-12-01]`

## 1. How VR is switched on

- **Godot's own switch:** start the game with `--xr-mode on`. That starts OpenXR whatever `project.godot` says, so
  flat play stays exactly as upstream has it. `[inferred-static]` (Godot 4 command-line flag)
- `project.godot` gets one line: `xr/shaders/enabled=true` (multiview shader variants; needed for both eyes in one
  pass). Small cost in shader compile time, none in flat play. `[hypothesis]` on the cost.
- A new `game/Scripts/Vr/Vr.cs`: `public static bool On` = OpenXR found and initialised. Every hook below is
  `if (Vr.On)`, so the fork stays mergeable with upstream and each change could be offered upstream behind an option
  (charter rule 4).
- On: `GetViewport().UseXr = true`; VSync off and `Engine.MaxFps = 0` (OpenXR paces the frames), so
  `Input/FrameLimiter.cs` must not apply while `Vr.On`; resolution through the OpenXR render-target multiplier rather
  than `Boot/RenderScale.cs`'s `Scaling3DScale` (which may still work in XR: `[hypothesis]`).

**Launch line for the first test** (Godot 4.7.2 .NET is on PATH as `godot`):

```
godot --path game --xr-mode on -- --install "<GOG Interstate '76 folder>" --mission a01
```

## 2. The head: an XR camera in place of the cockpit camera

**Which step runs last** (PROTOCOL §11): the frame is SimDriver places the car (step 1), Cockpit writes the camera's
rotation (step 2), Godot renders (step 3). In XR the eye views are decided at step 3, from the XR origin's place
times the head pose OpenXR predicts for that frame. So: the **origin** must be final by step 3 (it is: it rides on
the car, placed at step 1), and Cockpit must **not** write the camera at step 2 (anything it writes is overwritten or
fights the tracking, and a fight shows as jitter).

The build:

- In `CarNode.AddCockpit`, when `Vr.On`: put an `XROrigin3D` at `Eye` under the car, and make `CockpitCamera` an
  `XRCamera3D` under it (an `XRCamera3D` *is* a `Camera3D`, so `CockpitCamera`'s type and every `Current` test keep
  working, `Cockpit.Active` included). Two `XRController3D` nodes (left, right) under the same origin.
- In `Cockpit.Head()` / `BinoHead()`, when `Vr.On`: **skip** the glance machine, the look stick, the mouse head,
  `I76_HEAD*`, the target glance and **head sway**, and never write `cam.Basis` or `cam.Fov`. Instead read the
  head's yaw and pitch from the `XRCamera3D` relative to the origin into `_yaw` / `_pitch`. That one step keeps the
  rest of Cockpit right without other edits: `_wantArm` (the arm rises to the side window past ±58° / 53°, `:408`),
  `LookingAway` (`:270`) and the reticle rule (`:307`) all read `_yaw`. `[inferred-static]`
- **Seated recentre:** `XRServer.CenterOnHmd(XRServer.RotationMode.ResetFullRotation, true)` on a long press, and once
  when the cockpit view starts, so the player's head lands on VLOC[0] facing forward.
- **Scale:** I26 draws in game units; I'76 units look like metres (car sizes, the eye height), so `XROrigin3D`'s
  `WorldScale` starts at 1. `[hypothesis]`: first look in the headset says whether the dash is at arm's length.
- **The 1997 look** draws through its own software grade layer (`World/SoftwareLook.cs`, a `CanvasLayer`): leave
  the 1997 look out of VR at first.

## 3. Every other view goes on a screen

Chase (F2), TV, preset, hood (F6), the script cameras (cut-scenes, death, mission end; `Boot/Main.cs:1777-1787`) and
the binoculars move the eye without the player moving. In a headset that is the surest way to make someone sick.

- **The theatre:** a `SubViewport` sharing the main world (no `OwnWorld3D`), its own `Camera3D` copying the current
  flat camera's global transform and field of view each frame, shown on a large quad in front of the seated player.
  This is exactly how I26 already draws the rear mirror (`Cockpit.cs:956-1040`: `_mirrorCam.GlobalTransform = ...`),
  so it is a known-good pattern in this codebase. `[measured 2026-12-01]` for the pattern.
- `Main.cs` switches cameras with `MakeCurrent()` in about 20 places (`:1718-3580`). Rather than edit each, one VR
  node watches `GetViewport().GetCamera3D()`: if it is not the cockpit's `XRCamera3D`, the theatre shows that camera
  and the `XRCamera3D` is made current again. One file, no edits in Main. `[inferred-static]`
- The binoculars (8x zoom) go on the theatre too, as a scope picture, not as a head-tracked zoom.
- 35 places read `GetViewport().GetCamera3D()` for distance, culling or sound (`ListenerTracker`, terrain, smoke,
  vegetation). With the `XRCamera3D` current they get the head's place, which is what they want. The six that
  **project to the screen** (`Hud`, `TargetIndicator`, `NetNames`, the reticle in `Cockpit.Reticle`, and the editor)
  are wrong in stereo: they go off in VR at first, and the target marker comes back later as a 3D marker. `[measured
  2026-12-01]` for the list.

## 4. Menus and the HUD on a panel

- **One hook, no edits in the 18 files:** a VR node subscribes to `SceneTree.NodeAdded` (the same trick `CarNode`
  already uses for its render layers, `CarNode.cs:160-163`) and sets each new `CanvasLayer`'s `CustomViewport` to the
  panel's `SubViewport`. The panel is a quad in front of the player (front-end and pause menus) or low under the
  windscreen (the in-car HUD: radio handset, messages, objectives). `[inferred-static]`
- **Pointing:** a ray from either controller; where it hits the quad becomes an `InputEventMouseMotion` /
  `InputEventMouseButton` pushed into the `SubViewport` (`PushInput`) at that point; the trigger clicks. Keyboard and
  pad events are passed on to the panel too while a menu is up.
- `[hypothesis]`, and **the first thing stage 1 must test**: that Controls under a `CanvasLayer` with a custom
  viewport take their GUI input from that viewport, while node callbacks like `SimDriver._UnhandledInput` keep
  coming from the main one. If that split does not hold, the fallback is to move the menu layers into the panel's
  `SubViewport` outright.
- Off in VR at first: the 2D reticle and chase crosshair (the hood's 3D gunsight ring `Rtc1` already sits on the
  bonnet, in stereo), the binocular mask (`Hud.cs:87-91`), `ExtInstruments` (the 3D dash has its own instruments).

## 5. The wheel, the pedals and the gear stick

**Which step runs last:** the wheel's angle is decided by the VR node in its `_Process`, and read by `Sample()` at
the next tick inside `SimDriver._Process`. Give the VR node a lower `ProcessPriority` than `SimDriver`, so a tick
reads this frame's angle, not last frame's.

- **A real 3D wheel:** find the interior surface whose material is the wheel strip (`_wheelFrames.Member`, the
  `zswls` member), take its face's centre, normal and radius, and put a 3D wheel there (a torus rim and spokes to
  start, a model later). Make the strip's face invisible. `[inferred-static]`; the face is a textured polygon on the
  dash model.
- **Grabbing:** grip with a hand within about 8 cm of the rim; the hand holds the rim at that point. Each frame the
  wheel's angle moves with the held hand(s) round the wheel's axis (the mean of both hands when both hold). Let go
  and it springs back to centre.
- **Into the simulation:** angle / lock = steer in −1..+1 (+ is left, the engine's sign), sent as the analog steer
  `input.Steer = (short)(steer * 32767)` with `CarButtons.Analog`, in `Sample()` next to the pad's branch
  (`SimDriver.cs:391-396`). Lock to lock starts at 360°, a setting.
- **Pedals:** right trigger throttle, left trigger brake: `input.Throttle = (short)((rt - lt) * 32767)`. The port's
  Auto Reverse (`:398-401`) then works as with a pad.
- **The drawn wheel follows the hands, not `Car.Steer`**, every frame; `Cockpit.Wheel()` stays off in VR.
- **Buttons while steering** (a suggestion; the mapping is VR Workshop's call): A fire, B weapon cycle, X target
  nearest, Y special; the thumbstick click shifts. The rest on the dash (section 6).
- **The arms** (side handguns): kept on the head rule as now (look out of the side window and the arm rises), using
  the head yaw from section 2. The picture-strip arms stay hidden in VR; the player's own hands are drawn.

## 6. A pressable cockpit (stage 4)

Each touch area is a box in the car's frame placed over a panel or switch of the interior model; a fingertip
entering it (with a buzz in that hand) calls `SimDriver.Cheat(CarCommands.X)` for one-shot commands (lights, radar
range, radar camera, targets, gears, specials, horn as held) or sets a held `CarButtons` bit read in `Sample()`
(hard-points, horn). Panel places come from the panel anchors `CockpitPanels` already stamps (`Panels.StampAt(...,
"prnd")`, etc.), so they follow each car's own dash. `[inferred-static]`

## 7. Where the jitter recorder and Ghost Hand go

**Built 2026-12-01 (`/pd`), with changes to the table below: see section 13.**

Both BeG0nE recorders exist as C/C++ headers and Lua only; I26 is C#. Each needs a **C# port writing the same file
format** (`%LOCALAPPDATA%\BeG0nE\jitter\<game>_<stamp>.jl`, same line kinds), `game/Scripts/Vr/JitterLog.cs` and
`GhostHand.cs`. The ports belong in the plugin's `begone/` too, for the next C# game.

| Call | Where in I26 |
| --- | --- |
| `jl_init("I26-VR", "OpenXR")` | `Vr.cs`, when OpenXR initialises |
| `jl_vr_on` / `jl_vr_off` | the OpenXR session's `session_focussed` / `session_stopping` signals |
| `jl_pose_q` (head as read) | the VR node's `_Process`, from `XRServer.GetHmdTransform()` |
| `jl_camera_q` (camera as placed) | a node with a **high** `ProcessPriority` (after SimDriver's `Place`): the `XRCamera3D`'s global transform |
| `jl_present` | `RenderingServer.FramePostDraw` |
| `jl_mark` | each `Place` with alpha jumping back (a tick boundary), the theatre switching on/off |
| `gh.real` | each `XRController3D` pose and its tracked flag, per frame |
| `gh.game` | the drawn hand: on the rim while held, else the controller |
| `gh.part` | the wheel's angle |
| `gh.value` | the steer sent to the sim this tick, and `Car.Steer` |
| `gh.event("grab_wheel"/"release_wheel"/"press_<button>", start/done/fail)` | the grab and the touch areas |

## 8. Screen effects to switch off in VR (I26, PROTOCOL §19)

The 1998 exe's list is in the dossier; this is I26's. A helper read the code; the two key lines were re-checked
(`Shell.cs:1448`, `MainSoftware.cs:38-43`).

| Effect | Made at | Switch | Default | How sure |
| --- | --- | --- | --- | --- |
| Crash Blur (double image on a big cockpit hit) | `Ui/Wiggle.cs:19,58-67`; `src/I76.Sim/Views/ScreenWobble.cs` | Graphic Detail > Effects > Crash Blur; shell.cfg `[port] crash_blur=off`; env `I76_CRASH_BLUR=0` | **on** | `[measured 2026-12-01]` |
| Head sway on acceleration | `Sim/Cockpit.cs:414-424`, used at `:404`, `:447` | none: code, skipped in VR (section 2) | always on | `[measured 2026-12-01]` |
| Motion blur | `Sim/MotionBlur.cs` (returns when there are two views, `:175`) | Effects > Motion Blur; `[port] motion_blur=false`; `I76_MOTION_BLUR=0` | off | `[measured 2026-12-01]` |
| Palette grade (1997 look's screen pass) | `World/SoftwareLook.cs:157-164` | Effects > Palette Grade; `[port] palette_grade=false`; `I76_PALETTE_GRADE=0` | off | `[reported]` by the helper |
| Binocular mask | `Ui/Hud.cs:87-91` | none: off in VR (section 4) | in the B view only | `[reported]` |
| `wiggleburger` cheat wobble | `Ui/Wiggle.cs:51` | typing it again | off | `[reported]` |
| Network death card (dim + vignette) | `Net/NetHudModern.cs:478-489` | none: code | on at death, network only | `[reported]` |
| Lamp glare (camera-facing quad, no depth test) | `Shaders/headlight_glare.gdshader`, `Sim/LampHalo.cs` | `[port] lamp_halo=0` | 65 | `[reported]`; may look wrong in stereo, judge in the headset |
| Smoke layer (a CompositorEffect, not written for two views) | `Sim/SmokeLayer.cs:89-99` | env `I76_SMOKE_LAYER=0` | on | `[measured 2026-12-01]`; off in the first VR build, then made two-view |
| SSAO | `Boot/RenderTweaks.cs:17` | `I76_SSAO=0` | on | `[reported]`; a cost, not a comfort issue |
| Glow, depth of field, grain, chromatic aberration, lens dirt, camera shake, hit flashes, low-health tint | none in missions (glow only in the 3D garage) | n/a | n/a | `[reported]` |

## 9. Unlock everything (PROTOCOL §28)

From the code and `docs/dev-hooks.md` / `docs/hidden-content.md`; `[reported]` by the helper unless marked.

- **Every mission:** turn the Developer panel on (`--dev`, env `I76_DEV=1`, or `[port] developer=true`); on the
  main menu press Ctrl+F2 or Ctrl+`, then **All Scenes** (a bookmark per mission in its stock car; not flagged as
  cheating). `[measured 2026-12-01]` for the docs line (`dev-hooks.md:280`).
- **Any mission in any car:** `-- --mission M15 --drive <car>.vcf`.
- **Any weapon on the car:** Developer panel > Loadout > Apply.
- **Hidden weapons and cars** in melee: Play Options > Hidden Weapons & Cars, or `[port] hidden_content=true`.
- **Unlimited ammo/armour:** Play Options cheats or Developer panel > Car. These set the cheater marker: a win gives
  no salvage and no next scene.
- Natty Dread (the fourth character) has no shortcut found.

## 10. Order of work, and what each step needs

| Step | Needs the game running? | Output |
| --- | --- | --- |
| 0b frame-rate check (board row, starred) | yes: `/lm` | which runs out first, the CPU or the GPU |
| a. `Vr.cs`, `--xr-mode on`, `xr/shaders/enabled`, frame limiter off | no, but after 0b (ROADMAP: no VR code before the frame-rate check) | a build that starts OpenXR. **Written 2026-12-01** (section 11) |
| b. XR origin + camera in `CarNode`, `Head()` skip, recentre | no to write; yes to see | seated in the cockpit in the Simulator. **Written 2026-12-01**; seeing it is the next `/lm` |
| c. JitterLog.cs + GhostHand.cs (C# ports) | no, and not held by 0b (tools, not VR code): write, and test the file against `jitter_log_check.py` with a unit test | recorders from the first headset build. **Written and tested 2026-12-01**; the jitter recorder wired (section 13) |
| d. Panel + `CanvasLayer` hook + pointer | write now; **test first** in the Simulator (section 4's hypothesis) | menus usable in VR. **Written 2026-12-07** (section 16; not section 4's custom viewport: the picture is mirrored, the input stays in the root) |
| e. Theatre for the other views | write now | no forced camera moves in the headset |
| f. Wheel, triggers, buttons | write now | stage 3 |
| g. Touch areas | write now | stage 4 |

Files touched in upstream code, all behind `Vr.On`: `CarNode.AddCockpit`, `Cockpit.Head` / `BinoHead` / `Wheel`,
`SimDriver.Sample`, `FrameLimiter`, `SmokeLayer._Ready`, `Hud` (reticle, mask). Everything else is new files in
`game/Scripts/Vr/`.

## 11. Steps a and b as built (2026-12-01, `/pd`, nothing run)

`Workshop-PC/I26-VR` commit `b3a2b0c`, on the fork's master (upstream `3938a59`). `dotnet build`: 0 errors, no warnings
from the new or changed files. `[measured 2026-12-01]` for the build; everything about how it runs is `[hypothesis]`
until the first OpenXR Simulator run. User-facing notes in the fork: `docs/vr.md`, `docs/dev-hooks.md` "VR".

| Piece | Where | What it does |
| --- | --- | --- |
| switch | `Vr/Vr.cs`, called first in `Main._Ready` | `Vr.On` when OpenXR is initialised (Godot starts it on `--xr-mode on`); main viewport `UseXR`, VSync off, `Engine.MaxFps = 0` |
| VR defaults | `Vr.cs` | `I76_DRAW_DISTANCE=0`, `I76_VEG_PLANTS=0`, `I76_CRASH_BLUR=0`, `I76_SMOKE_LAYER=0` unless the player set them (both .NET's and Godot's environment); rear mirror held to `I76_VR_MIRROR` (default 0, off) |
| render scale | `Vr/VrScale.cs`, `RenderScale.Set` | `I76_VR_SCALE` (0.8) through `OpenXRInterface.RenderTargetSizeMultiplier`; the size is read before and after, and when it did not move the viewport's `Scaling3DScale` carries the scale instead; the log says which |
| eye | `Vr/VrRig.cs`, `CarNode.AddCockpit` | `XROrigin3D` at `Eye` under the player's car, `XRCamera3D` as `CockpitCamera`, two `XRController3D` (grip pose) with a small block each |
| recentre | `Vr/VrSession.cs` (under the root) | `CenterOnHmd(ResetButKeepTilt, keepHeight: false)` 1.5 s after focus (5 s if focus never comes), on the runtime's `pose_recentered`, and on a 1 s hold of `menu_button`; logs the head's offset from the eye before and after |
| head | `Cockpit.Head` -> `VrHead` | glance machine, stick, mouse, capture hooks, target glance and sway skipped; camera never written; `_yaw/_pitch/_roll` read back from the camera |

**Where it differs from sections 1-2**, each found in the code this session:
- **Recentre keeps the tilt** (`ResetButKeepTilt`, not `ResetFullRotation`): a full reset makes wherever the player looks at
  that moment the new level, so a recentre while glancing down would tilt the world.
- **The arms and "looking away" are set from the head directly.** Section 2 said `_wantArm` reads `_yaw`; it also needs
  glance state 4 (or a mouse offset), which a tracked head never sets. `VrHead` sets `_wantArm` from the yaw alone
  (past 58 deg right, 53 deg left, the original's numbers) and `LookingAway` past 45 deg yaw (the original's nearest
  glance pose) or 30 deg pitch: `[hypothesis]`, to tune in the headset, since looking away turns the gun off.
- **The read-back is exact.** `VrHead` inverts `Head()`'s `Basis.FromEuler(-pitch, -yaw, roll)`; checked against Godot's
  own `Basis` on 20005 poses: worst error 3.6e-7 rad, and a right turn reads as a right turn. `[measured 2026-12-01]`
- **Binoculars** in VR swap the gunsight ring but no longer write the camera (`SetBinoculars`, `BinoHead` not reached);
  the zoomed picture waits for the theatre (step e).
- **The render-scale lever** is set where it is decided and proves itself (PROTOCOL section 11): it runs in `Main._Ready`
  (step 1); the eye buffers are made when the session gets ready (step 2, later), so it is upstream of the choice, and
  the before/after size is logged.

**Which step runs last, for the head:** the XR server reads the head pose at the start of the frame (step 0), SimDriver
places the car and with it the origin (step 1), `Cockpit` reads the head (step 2), the render thread draws with a newer
prediction (step 3). Cockpit only reads at step 2, after step 0: nothing of ours writes the camera.

**Not in yet** (the next `[PD]` rows): the menus and HUD on a panel (step d: the 2D layers still draw flat, expected in the
first run), the theatre for chase, cut-scenes and binoculars (step e: run the first test with `I76_NO_SCRIPT_CAM=1` and
stay in the cockpit), the wheel (f), and the jitter and hand recorders (c).

## 12. The first OpenXR Simulator run (2026-12-01, `/lm`)

`[measured 2026-12-01]` on I26-VR b3a2b0c and cdd71d8, simulator 1.0.34 at its default 1280x1400 per eye:
- OpenXR starts; `vr: scale 0.8 by the OpenXR multiplier: eye buffer 1280x1400 -> 1024x1120` (the multiplier lever took);
  the seated recentre puts the head on the eye (after (0,0,0) m, yaw 0). The runtime reports `refresh 0 Hz of []`.
- Both eyes show the cockpit from the driver's seat; head 65 deg right: the right arm is up with the gun. 60 deg left: not
  clear from the picture (the next run checks it).
- Frame time 16.7 ms flat (60 fps) while the simulator asks for 90: the cap is outside the game (simulator pacing, inferred).
- **No 2D layer is drawn in VR**: the pause menu shows in neither eye and the desktop window stops updating. Section 4
  (step d) is required for any menu. The Esc menu hit-tests in its own `_Input` from the root viewport, so the controller ray
  must reach the root viewport at the window's size (the reader's reading of EscapeMenu.cs; section 4's hypothesis does not
  fit this menu).
- **A mission reload freed the XR origin under VrSession** (21 ObjectDisposedException after a Replay); fixed in cdd71d8 by
  `VrRig.Origin` returning null for a freed origin; proven: a Replay, the new cockpit recentred, 0 throws.
- **A close request followed by `vr: session stopping` and no exit** (twice; frames then unpaced, ~450 fps). Most likely the
  request reached the OpenXR Simulator's preview window (a top-level window of the same process, which pushes STOPPING on
  WM_CLOSE) rather than Godot's: the close sent to the window titled "I26 (DEBUG)" exited in 1 s. `[inferred-static]`
  (strong; settled in section 14: a close by the game window's title alone quit cleanly);
  Godot 4.7.2 never calls xrRequestExitSession on quit, and the simulator MCP's "FOCUSED" is stale once frames stop. Also:
  ExitWatchdog cannot end a stuck quit on Windows (starts only after the main loop ends; ends through libc.so.6).
- Launch the real Godot exe; WinGet's `godot_console` link makes Godot look for GodotSharp beside the link and crash.

## 13. The BeG0nE recorders as built (2026-12-01, `/pd`, nothing run)

I26-VR fe28fa0. `game/Scripts/Vr/JitterLog.cs` and `GhostHand.cs` are line-for-line ports of the plugin's `jitterlog.h` and
`ghosthand.h` (version 1): same folder (`%LOCALAPPDATA%\BeG0nE\jitter`, `...\ghost-hand`), same file names, same lines, so
Lanes' rider files them and the checkers read them. Pure .NET: no Godot type, so the tests run them without the engine.

- `[compile-verified]` 0 errors; Game.Tests 471 passed, 0 failed (51 skipped, all the existing install-only tests).
- `[verified-numerically]` `tests/I76.Game.Tests/BeG0nERecorderTests.cs`: the exact lines against the C headers' formats, and the
  checkers' own made-up sessions (their `_synth`) written through the C# ports and judged by `jitter_log_check.py` and
  `ghost_hand_check.py` themselves: smooth, stepped, lowrate, stale, lag, still; clean, lag, lost, each judged as the
  checker's selftest expects. Those two facts skip where the checkers are not found (BEGONE_DIR, else the newest Lanes in
  the home folder's plugin cache).
- Small differences from the C headers, none of which changes a line they would write: names with spaces get `_`; a mark too
  long for the header's 200-byte line is cut, not dropped; `'l'` is the left hand in the jitter log too; and the clock does not
  overflow. **The C headers' clock does** (`QuadPart * 1000000 / freq`): on this PC's 10 MHz counter it passes the 64-bit
  limit after 10.68 days of uptime (`[verified-numerically 2026-12-01]`, Stopwatch.Frequency = 10 000 000), and every time in
  the log is garbage from then on. Fast Startup keeps the counter running across a shutdown, so that uptime is reachable. For
  the plugin (board row).

**Wired (`VrRecorders.cs`, `[compile-verified]`, `[hypothesis]` until a simulator run writes a file):**

| Line | Where |
| --- | --- |
| `jl_init("I26-VR", runtime)` | `Vr.Start`, once OpenXR is up. The runtime name comes from the runtime's manifest (`XR_RUNTIME_JSON`, else Windows' active runtime): Godot does not expose the runtime's name. The simulator logs as `OpenXRSimulator` (filed as a simulator run) |
| `jl_vr_on` | the session's `session_begun` **and** `session_focussed` (a second call does nothing; VrSession already allows for a runtime that never reports focus) |
| `jl_vr_off` | `session_stopping`, and the process ending (a forced end loses at most the last second) |
| `P` | the `head` tracker's adjusted pose (reference frame and world scale applied: the transform Godot places XR nodes with) at `SceneTree.ProcessFrame`, before any node's `_Process` |
| `C` | the XR camera's transform **inside the origin**, from a node with the highest ProcessPriority (after CarNode.Place) |
| `L` / `R` | each XRController3D's transform inside the origin and `GetHasTrackingData()` |
| `F` | `RenderingServer.FramePostDraw` |
| marks | session begun / focused / visible / stopping, the runtime's recentre, our recentre (VrSession), and a space check |

Changed from section 7: **C is the camera in the origin, not its global transform.** The checker compares the camera's yaw
with the pose's (its lag and held tests), so both must be in one space; in world space the car's own turning would read as
camera movement the head never made. Car-placement stepping (the sim's 20 Hz ticks) is therefore not in this log; a mark
per tick, as section 7 had it, would fill the checker's 40-mark list in two seconds, so it is left out until that question
is asked with its own tool. The **space check** proves the premise during the run: with the head still, a camera more
than 1 deg off the pose writes a mark (`space check: ... different spaces, or the camera is not the tracker's`).

Ghost Hand is ported and tested but **not wired**: the game draws no hand of its own until the wheel grab (step f), so there
is nothing to compare the controllers with; it gets wired there (`gh.part` the rim, `gh.value` the steer, `grab_wheel` events).

**Next simulator run, what to look for:** a line `vr: jitter log <path>` in the game's log; a `.jl` file whose first line
says `runtime=OpenXRSimulator`; after the run `begone.py new` lists it. No file = the session signals never fired (look for
`vr: session begun` in the log). A `space check` mark = P and C are not in one space: the jitter verdict is not to be trusted
until fixed.

## 14. The second OpenXR Simulator run (2026-12-02, `/lm`, no headset)
Simulator, Quest 3 profile, eye buffer still 1280x1400 (it is fixed at session start, so 1680x1760 is not tested yet).
- **Quit settled.** WM_CLOSE sent only to the window titled "I26 (DEBUG)" logged `quit: window close request` (new line
  at Boot/ExitWatchdog.cs:104) and the process exited with code 0, with no `vr: session stopping` and no hang.
  `[measured 2026-12-02]` n=1. The first run's hang came from closing the simulator's own preview window.
- **Robustness patch (reader, not applied):** `staging/interstate-76/quitfix/quitfix-on-live-tree.patch`. It arms the
  watchdog at the quit request, ends through EngineThreads.End (TerminateProcess on Windows; the old `_exit` came from
  libc.so.6 and cannot run there), quits when the runtime says EXITING or LOSS_PENDING, and holds frames at 30 a second
  after a STOPPING with no quit, so it no longer runs unpaced at ~450 fps. `[compile-verified 2026-12-02]`. Detail and
  the log lines to look for are in `engine-research/2026-12-02-reader-quit-path.md`.
- **Left arm:** with the head turned 53 degrees left, the left arm on the door is visible, hand up, in both eyes.
  `[measured 2026-12-02]` from the simulator's eye pictures. The seated recentre makes the current head yaw "forward",
  so a turn is set relative to it (yaw 106 gave 53 degrees left).
- **Frame rate:** about 57 to 60 a second (16.7 ms; simulator title 59.9 fps). `[measured 2026-12-02]` simulator only;
  this says nothing about a headset.
- **BeG0nE Camera Jitter:** JITTER on 4 of 34 turning seconds, recording quality good, about 49 pictures, pose reads and
  camera writes a second, lag 0 [measured 2026-12-02] (the report's figures). **Not a game fault:** nothing in I26 sits
  between the head pose and the camera the recorder reads (Godot sets XRCamera3D from the tracker every frame before any
  script; the 20 Hz tick and its alpha move only the XR origin, through the car) `[inferred-static]`, and in each JITTER
  second the camera held exactly as often as the pose repeated (0.98/0.98, 0.98/0.98, 0.69/0.68, 0.34/0.36)
  [measured 2026-12-02]. So the pose itself stepped: second 24 is our recentre mark, the others most likely the set-angle
  head moves of this run `[hypothesis]`. The report's cause line "held although the pose was fresh" comes from the
  checker taking the pose-repeat median over all turning seconds (a Lanes checker issue). For a real verdict, turn with
  the simulator's smooth pose sweep, not set angles. Side finding: the eyes are drawn from the origin and a view located
  later in pre_render, not from the camera node, so the recorder's camera is a stand-in `[inferred-static]`. Detail:
  `engine-research/2026-12-02-reader-jitter-path.md`. The report's "broke at 56 s" note does not match the ~120 s run.
- **Object picking is off in stereo:** Godot switches viewport object picking off while rendering for XR (Gold Digger
  found the warning in the log). Pressable cockpit buttons (section 6) cannot rely on mouse-style picking; use a ray
  from the hand or head instead. `[measured 2026-12-02]` from the log line.
- **Boot splash error** (`No loader found for resource: res://Assets/boot_splash.png`) is a fresh-clone step, not a
  bug: run `godot --headless --path game --import` once after cloning (upstream DEVELOPMENT.md); the error is gone
  after it. `[measured 2026-12-02]`. The `.import` file stays git-ignored, as upstream has it.

## 15. Tilt steering and the trigger pedals as built (2026-12-07, `/pd`; run on the simulator by `/lm` the same day)

VR Workshop, 2026-12-07, pointing at ALXGtech's FrameGyroSteer (FGS, a Steam Frame tool that turns controller tilt into
stick input for any game): "FGS can be fine tuned to really make driving feel great in games. if you can make it work
without breaking any licences, please do it". Board row I26-010.

- **Licences.** FGS's own licence forbids charging for it; I26 is GPL-3.0, which forbids added restrictions, so FGS code
  cannot go into I26. Built fresh instead: the idea and the kinds of tuning follow FGS's README; its source was not read
  (only a list of its function names was seen while checking what it is). A separate port of FGS itself for Windows would
  be allowed by its licence (free ports to other devices), as its own program; not done.
- **Where:** `game/Scripts/Vr/TiltSteer.cs` (hands, grip, triggers, the tuning file, logging) and `TiltSteerMath.cs`
  (Godot-free arithmetic, 18 tests in `tests/I76.Game.Tests/TiltSteerMathTests.cs`). Two added lines in `SimDriver.cs`,
  one after each analog branch (`DrivingKeys`, `Sample`), before Auto Reverse. It sits beside section 5's 3D wheel, which
  is not built: both feed the same analog steer.
- **Which step runs last:** `TiltSteer.Apply` is called while SimDriver builds the tick's input inside its `_Process`, so it
  reads this frame's hand poses; one read per frame serves Sample and Modern Physics' LiveDriving alike. After it only
  Auto Reverse (throttle sign) and Keyboard Steering Assist (keys only) touch the input. `[inferred-static]`
- **The roll:** about the grip pose's forward axis (−Z), from the up vector at the grab (`center = grab`) or from the car's
  up square to the controller (`center = level`, plus `center_offset`). Pitching or turning the hand does not steer
  (tested). + is left, the engine's sign. Both hands steering: the mean.
- **The curve:** deadzone (degrees), then range for full lock, then `x^curve` (linear 1, relaxed 1.75, aggressive 0.6:
  this port's own numbers), then anti-deadzone. Optional smoothing (time constant in ms).
- **Pedals:** right trigger throttle, left trigger brake, each with a deadzone and curve; `[pedals] on = false` keeps the
  keys' or pad's throttle.
- **Engage:** grip held (0.6 takes the wheel, 0.4 lets go), or toggle, or always. A steer key held wins.
- **Tuning while driving:** `%APPDATA%\I26\tilt.cfg`, written with defaults and comments on first use, re-read within a
  second of a change; each load is logged in full, a bad line named and its default kept. `I76_TILT_LOG=1` logs each
  hand's roll and the steer every 2 s.
- **Run on the simulator with VR Bench's robot hands (2026-12-07, `/lm`, I26-VR c64906a, runs 3 and 4):** the open
  question above is answered: the controllers are tracked and the grip and triggers arrive, as long as VR Bench is
  switched on for the run (`vrbench start` before the launch). The robot held the right grip and rolled the controller
  30 degrees each way: the steer sent was +0.318 and -0.318, exactly the curve's value for 30 of 90 degrees, and the car's
  own steer equalled what was sent at every step; level gave 0. Right trigger +1 throttle, left trigger -1 brake. On open
  road: straight on throttle 11 -> 22 m/s; roll -30 under throttle turned right; roll +30 turned left (yaw +0.4..+0.7)
  while speeding up 12 -> 24 m/s; the left trigger braked 29 -> 0 m/s in 2.4 s. `[measured]` from the per-tick input log
  (`I76_INPUT_LOG`). The script that drives the robot: `staging/interstate-76/tilt_drive.py` (`--move` for the driving part).
- **Two ticks of steer that were not tilt:** at 12.9 s in both runs, +0.138 then +0.049, with no key and no roll. They are
  Keyboard Steering Assist's countersteer as the mission's opening roll ends `[inferred-static]` (the reader, from the code
  and the log); they do not fight the tilt.
- **Still open:** the feel on the Quest 3 (board row I26-010 [VR USER]): which curve and range feel right, and whether the
  roll's sign is right on real Touch controllers `[hypothesis]` that the grip pose's -Z is the fist's axis, as the OpenXR
  spec describes and the simulator agreed.

## 16. Ghost Hand on tilt steering, and the menus on a panel, as built (2026-12-07, `/pd`, nothing run)

I26-VR 8bc968f (I26-011), 9ce9bc1 (I26-004), 5c16499 (the pause log), master e94fa11. Game tests 507 passed, 51 skipped,
0 failed `[compile-verified 2026-12-07]`. Built in a git worktree while the Tester's `/lm` ran the main tree; merged after its
board entry (board 2cae0ce).

### Ghost Hand (board row I26-011)

Lanes PROTOCOL section 20: a mod with a hand gesture has Ghost Hand. Tilt steering's gesture is the grip that takes the wheel.
`game/Scripts/Vr/WheelGhost.cs` (pure .NET) is fed each frame from `VrRecorders._Process`, the last node to process, and
Ghost Hand opens and closes with the jitter log's session (`vr: Ghost Hand log <path>` in the game's log).

| Line | What it holds |
| --- | --- |
| `R L/R` | each controller's **knuckle point**, 10 cm up its grip axis (+Y), in the XR origin's frame, with its tracked flag. A roll about the fist does not move the controller's own place, so a point off its axis is what shows the roll |
| `G L/R` | the same point on the hand the game drives: while the hand holds a live wheel, rolled to the angle the wheel was turned to (the steer last sent, read back through the curve, `TiltSteerMath.WheelRoll`); else the controller's own point |
| `V` | `steer`, `wheel_deg`, `pedal`, `roll_L`/`roll_R` while held, `grab_wheel_L`/`_R` = the grip's travel (the checker's "mod max") |
| `B` | `grip_L`, `grip_R` as tilt steering counts them (0.6 on, 0.4 off) |
| `E grab_wheel_L/_R` | `start` at a 0.3 squeeze (a resting finger is not a reach; after letting go, only once the grip eased below it), `done` when tilt steering takes the wheel, `cancel` when the squeeze ends first or there is no car to drive, `fail` when the controller is lost while reaching |

**Which step runs last:** tilt steering reads the hands at each sim tick (`SimDriver.Sample`, 20 Hz; per frame in
LiveDriving), Ghost Hand every frame after it. So the hand's hold and the wheel's angle are as the last tick left them
(a pause makes no false grab), and each hand's roll is taken NOW, against tilt steering's own centre (`TiltSteer.HandNow`).
`TiltSteer` only exposes its state; how it steers did not change. The wheel is "live" while SimDriver asked for the input
in the last 250 ms.

**What the gap means:** smoothing (`smooth_ms`) reads as lag; the wait for the next tick as a small wander (a held, then
stepped wheel lines up with the hand at every shift, so the checker cannot call it lag); the deadzone; a hand rolled past
full lock (the wheel stops, the hand goes on); two hands that disagree (each against their mean).

`[verified-numerically 2026-12-07]` `tests/I76.Game.Tests/WheelGhostTests.cs`, five made-up driving sessions written
through WheelGhost and GhostHand and judged by `ghost_hand_check.py` itself (six grabs of the right hand, 30 degree rolls
at 0.8 Hz, tilt steering's own rules through TiltSteerMath):

| Session | The checker's verdict |
| --- | --- |
| clean | 6 of 6 finished, lag 0, no jumps, no tracking lost, quality good |
| `smooth_ms = 80` | the right hand trails by 6 frames (66.5 ms) |
| read at a 20 Hz tick | 6 of 6, no lag; the gap wanders 0.65 cm (95%), under the checker's 3 cm |
| range 30, hand rolled 75 | the right hand wanders up to 5.1 cm |
| controller lost while reaching | 6 of 9 finished, 3 fails, tracking lost 3 times, not stacked |

**A Lanes checker quirk found on the way** (Lanes 0.131.0, `ghost_hand_check.py` `attempts()`): a tracking loss's time is
rounded to 3 decimals before it is tested against the attempt, so a `fail` written on the very frame the controller is
lost can fall 0.1 ms past the attempt's end and read "not judged" instead of "a controller lost tracking"
`[verified-numerically]` (the lost session above). Fix in the plugin: compare unrounded times. Tool idea, not done here.

**Next:** the [FLAT] row: an OpenXR Simulator run with VR Bench's hands (`tilt_drive.py`), then
`begone.py report ghost-hand latest`. Expect a `.ghl` with `runtime=OpenXRSimulator`, `grab_wheel_R` attempts done, and
no "same point" or "different spaces" suspicion.

### The menus and the HUD on a panel (board row I26-004)

Section 4's plan (each `CanvasLayer`'s `CustomViewport` set to the panel) is NOT what was built: the Esc menu hit-tests in
its own `_Input` from the root viewport (section 12), and moving it would move its input. Instead the menus stay where they
are and only their **picture** is moved (`game/Scripts/Vr/VrPanel.cs`, added under the root by `Vr.Start`):

- **The picture.** A `SubViewport` the size of the root's visible rect (the window: the project has no stretch mode, so a
  menu's coordinates are window pixels) shares the root's `World2D` (the plain canvas items) and has every root
  `CanvasLayer`'s canvas attached as well (`RenderingServer.ViewportAttachCanvas`), at the layer's stacking and final
  transform, kept each frame; layers added later are caught by `SceneTree.NodeAdded` and let go at `NodeRemoved`. Layers
  of another viewport (the mirror) are left alone. Transparent, no 3D, no input of its own.
- **The quad**, under the XR origin (it goes with a reloaded car and is rebuilt): when the game pauses (the Esc menu, the
  mission-end menu, the map), 1.1 m ahead of the head at its yaw, 10 cm below the eye, 1.4 m wide, facing it, and it stays
  put while the menu is up. While driving it is the HUD, 0.8 m wide, low under the windscreen tilted 30 degrees toward the
  eye; `I76_VR_HUD=0` hides it. Unshaded, drawn over the cockpit (no depth test).
- **The pointer**, only while paused (the triggers are the pedals when driving): each controller's **aim** pose (OpenXR's
  pointing pose, from the tracker: the hands' nodes are grip poses) is a ray; where it meets the quad becomes window pixels
  (`PanelRay.cs`, pure), sent as the OS would send the mouse, `Input.ParseInputEvent` with `Position` and `GlobalPosition`
  (as Main already does for keys). The trigger clicks (0.6 on, 0.4 off); the hand that pulls at the panel holds the pointer,
  and it passes to the other when its ray leaves; a trigger already held as the menu opens (the throttle) must be let go
  first; a button is never left down (a release off the panel or a closing menu lets go where the pointer was). A thin ray
  and a yellow dot show where it points. Each click is logged: `vr: panel click down at (x, y) of WxH`.
- **Opening the menu without a keyboard:** a short press of either controller's menu button is Esc (as the keyboard sends
  it; a long press still recentres, VrSession).

`[verified-numerically 2026-12-07]` `tests/I76.Game.Tests/PanelRayTests.cs` (11): a ray to the centre is the window's
middle, the top left is pixel (0, 0) and up is up, a slanted ray lands where it crosses, rays away, from behind or beside
miss, the clicks and their gap, the pointer changing hands, no button left down, a held trigger not clicking.

`[inferred-static]`, for the first run to settle: (1) that a canvas attached to a second viewport is drawn by both (the
RenderingServer keeps a set of viewports per canvas, from memory of the engine source, not read this session); (2) that
the root's visible rect in VR is still the window's size (it is what the menus lay out against either way, so the mirror
and the clicks agree with them by construction); (3) that `Input.ParseInputEvent` mouse events reach the root's `_Input`
like the OS's (the window may need no focus: to check); (4) whether the HUD under the windscreen covers the dash's own
instruments too much (VR Workshop's eyes).

**Next:** the [FLAT] row: on the simulator, `vr: menu panel ready` in the log; Esc (or the menu button) during t01: the
Esc menu on a panel in both eyes; point VR Bench's right hand at a row and pull the trigger: `vr: panel click down at ...`
and the row acts (for example Audio Control opens). Failure reading: no picture = (1); a picture but clicks miss by a
fixed offset or scale = (2); no reaction at all with the click logged = (3).

### The pause log (I26-009)

The 2026-12-07 run printed "none of the known holders is open" as the game ran again at frame 0 to 1: the watch sees a
lifted pause a frame late, when its holder has closed. The running-again line now names what held the pause when it began
(`when it paused: ...; now: ...`), and the loading card's fade-out is a holder of its own name.


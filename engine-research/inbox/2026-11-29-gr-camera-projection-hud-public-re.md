# Camera, projection, cockpit and HUD: what public reverse engineering says

From: /gr FULL first pass, 2026-11-29. All `[reported]`: read from public repos and docs, not checked against our
binary yet. Most addresses come from therealjkvalentine/i76-everywhere (MIT for its own docs and code), which
states they are a static reading of **md5 9a232dcc**, our installed `i76.exe`. Nitro addresses come from
Roanish/i76 (MIT) and are different (nitro.exe md5 28b8ae27).

Sources:
- https://github.com/therealjkvalentine/i76-everywhere/blob/main/re/subsystems/camera.md
- https://github.com/therealjkvalentine/i76-everywhere/blob/main/re/subsystems/renderer.md
- https://github.com/therealjkvalentine/i76-everywhere/blob/main/docs/guides/HEAD-TRACKING.md
- https://github.com/therealjkvalentine/i76-everywhere/blob/main/docs/engine/ENHANCEMENTS.md
- https://github.com/Roanish/i76/blob/main/docs/REVERSING.md ("Camera - FOV, projection", "Camera views")

## Frame and projection (i76.exe 9a232dcc)
- WinMain raises the process to REALTIME priority, calls `renderer_DrawFrame` **0x401c90** with the camera struct
  **0x4c2730** (call at **0x403e69**), drops back to NORMAL, then draws the cockpit mask (0x4621e0) and text and flips
  (0x403ed3). `[reported]`
- `renderer_DrawFrame` picks the hardware scene 0x401fa0 (driver kind word 0x5dd2a8 == 1) or the software scene
  0x401cc0. Built-in D3D wraps the flush in BeginScene/EndScene (0x42e850 / 0x42e970); the plugin path ends in
  `RenderRefresh` through 0x608bb4. `[reported]`
- `camera_Init` (0x472404): fov clamped to [pi/4, 3pi/4], far to [100, 100000], zoom (cam+0x34) to [0.5, 8].
  Focal cam+0x08 = (viewport width / 2) x zoom / tan(fov/2); cam+0x0c = -aspect x that. The main view uses fov pi/2
  (**horizontal**), near 1.0, far = mission far (600) or 150. Roanish confirms on Nitro (camera_setup 0x469dd0,
  camera_apply 0x469fb0). `[reported]`
- Every primitive is projected on the CPU and sorted into 1 m depth buckets from -300 m. Anything past bucket 4096
  (about 3796 m) is dropped. Buckets are flushed far to near over a sky that is drawn straight to the screen
  (painter's algorithm, hardware too). Frustum culling is a sphere test against the camera's 4 side planes
  (cam+0xa0..). `[reported]`
- Far clip above 2500 m crashes in the terrain tessellator (int16 vertex index). The hood view at 120 deg and the
  binoculars (zoom 8) tessellate more. A wider VR FOV raises the terrain vertex count. `[reported]`;
  VR consequence `[hypothesis]`
- Vehicle-detail / far-physics radius = 600 x zoom x sqrt(1 + tan^2(fov/2)) (cam+0x18), so **changing FOV changes a
  physics switch distance**. `[reported]`

## Camera controller and views
- Controller block 0x4c2720 (0x268 B: callback, in-cockpit flag **0x4c2724**, mode, camera 0x4c2730, target ctx
  0x4c2908, angles/quats up to 0x4c2980), stack index 0x4c2988, 8-deep stack 0x5dbb20. View id 0xd..0x1b goes through
  transition table 0x4c2994 (0x4096c0); keys come through 0x44e030. `[reported]`
- Cockpit (view 0xe, F1; per-frame **0x406ab0**): eye = the vehicle's eye node (entity+0x398, via 0x458cb0) x an
  acceleration head-sway (0x437f90) x a head-look Euler from the pilot_glance inputs **0x536770 / 0x536778 /
  0x536780** (yaw / pitch / roll). Head-look eases x += 4·dt·(target - x). `[reported]`
- Hood view (0x11, F6): FOV 2pi/3, offset (0, 0.7, 3.5) in the car frame. Binoculars: zoom = zoom_factor
  0x5367a4 / 65536. `[reported]`
- Conflict to settle statically: camera.md calls the glance inputs absolute target angles in degrees. The
  head-tracking guide (written for the AiO exe md5 60abf7bc, a different build) calls them rates the engine springs
  back from, and finds that pitch injection has no effect. `[reported]`, unresolved
- The head-tracking guide also says the five floats at 0x4c2964..0x4c2974 are **outputs** of the camera handlers
  (15 writes per frame), not inputs. Freezing some of them broke terrain. Writing the view directly is the wrong
  seam; feed the eye transform instead. `[reported]`; seam choice `[hypothesis]`

## Cockpit and HUD
- In cockpit mode, pressing F1 again flips **0x654b88**: 1 = 3D cockpit, `renderer_DrawCockpit` 0x45adf0 ('Ckpt3'),
  where the dash is geometry. 0 = the 2D instrument overlay 0x45be20 ('Ckpt2'). `[reported]`
- In 3D mode the HUD is painted into the cockpit model's **face textures** (layout `vpit_1.elt`; faces found by
  texture name through 0x4588b0): weapon panel "Weap", damage diagram "Status", compass, gear, radar `zrad`.
  Needles are drawn only on the 2D dash. Installed `ADDON\fullres.lst` lists these bitmaps (zbk_, zsy_, zcm_, zbks_,
  ztarg*, zspeedo3/6, ztach3/6, zrad, zradmask, zgear101). `[reported]`; file list `[measured 2026-11-29]`
- So in 3D-cockpit mode most of the HUD is already in the world and would be right in both eyes once the scene is
  rendered per eye. The screen-space parts that would still need a quad layer are the cockpit mask (0x4621e0), the
  target brackets (0x45af10), name tags, text, the binocular mask and the screen shake (0x498730). `[hypothesis]`
- Rear mirror: a software render into a 256x64 8-bit texture (`ZMIRI101.MAP`), refreshed every 2 frames from the
  eye node. `[reported]`

## Frame rate
- Physics, AI and several effects are frame-bound (smoke puffs live 20 frames, orbit keys 1 deg per frame, ammo
  digits one step per frame). The GOG exe simulates about 24 steps a second. i76-everywhere reaches 120 fps with
  render interpolation between physics poses (`I76_RENDER_INTERP=1`) inside its Strlkup.dll proxy. A VR build needs
  the same decoupling before 72-90 Hz per-eye rendering. `[reported]`; VR need `[hypothesis]`

## A design these facts suggest (untested)
A load-time proxy (Strlkup.dll, as i76-everywhere does; or win32.dll) hooks WinMain's call at 0x403e69. Each frame
it builds a left and a right camera: the head pose goes into the cockpit eye, the eye offset goes along the eye
node's right axis, the FOV is widened for the headset. It calls `renderer_DrawFrame` once per eye and collects
each eye's frame in a `glide2x.dll` we own, between swaps, for an OpenXR swapchain. Run the Glide path in 3D
cockpit mode. Verify every address above against 9a232dcc in Ghidra before relying on it. `[hypothesis]`

# interstate-76: engine dossier

Every claim carries a tag saying how well it is known: [verified-live YYYY-MM-DD, n=K], [measured YYYY-MM-DD],
[verified-numerically YYYY-MM-DD, n=K], [compile-verified YYYY-MM-DD], [inferred-static], [reported],
[hypothesis], [disproved YYYY-MM-DD]. Untagged means [hypothesis].

First page written 2026-11-29 (`/pd`, nothing launched), from the `/gr` drops of the same day (folded in, sources in
`external-research/INDEX.md`) and from reading the installed folders. `[measured 2026-11-29]` here means read from the
installed files (PE imports and exports, version resources, md5, text files, registry), never from a running game.
Which way the VR mod is built (patching this program, or a VR fork of the I26 reimplementation) is open: see
`notes/ROADMAP.md`.

## 1. What it is

- Interstate '76 (Activision, 1997) and the standalone Nitro Pack (1998), GOG editions, offline installers 2.1.0.17.
  Activision's modified MechWarrior 2 engine (a DOS software renderer that gained Glide and Direct3D on Win95;
  Battlezone 1998 was its last game). The engine source is not public. `[reported]`
- `i76.exe`: md5 `9a232dcc2c164648cff20c414c1f9698`, 1,050,624 B, PE x86, link stamp 1998-02-19, version resource
  "I76" 1.0.0.1. `nitro.exe`: md5 `28b8ae276e88f4ffb13f17df159f09dc`, 1,070,080 B, x86, link stamp 1998-03-27.
  `[measured 2026-11-29]` These are the builds public projects target (immi101/i76fix lists both md5s;
  i76-everywhere's reverse engineering is written against 9a232dcc and calls it the Gold 1.2 exe). `[reported]`
- Launch: GOG's shortcuts start each exe with no arguments, working folder = the game folder. `[measured 2026-11-29]`
  Not launched yet: what actually starts and with which renderer is the first live session's job.
- Registry (read only): `HKLM\SOFTWARE\WOW6432Node\Activision\Interstate '76` (EXE=i76.exe, empty subkey `1.2`);
  `...\Interstate '76 Nitro Pack` (FTP=I76NITW95, EXE=Tvf_exe, Minimum=0). No renderer or resolution value yet.
  `[measured 2026-11-29]`
- Data: `I76.ZFS` + `I76.ZIX` (the archive; LZO-compressed entries), `DATABASE.MW2`, mission folders `miss8`/`miss16`,
  `smk` films, `music`. Formats (BWD2 chunks for .MSN/.TER/.GEO/.SDF/.VCF/.VDF/.VTF/.WDF/.GDF) are read by public
  tools (Lexx2k/I76_Viewer, a Blender .geo importer) and by I26. `[reported]`; file names `[measured 2026-11-29]`
- Also shipped: Activision's mission builder `BUILDER\I76EDIT.EXE` with `BUILDER.DOC`. `[measured 2026-11-29]`

## 2. How it is built

### Modules and load seams
- Static imports of i76.exe: `WIN32.dll` (9 winmm calls: timeGetTime, mciSendCommandA, joyGetPosEx ...; GOG's
  replacement for WINMM, it exports the full winmm API and plays music through audiere.dll 1.9.4), `DDRAW.dll`,
  `DSOUND.dll`, `smackw32.DLL`, `anetdll.dll`, `Strlkup.dll` (5 calls), IMM32, ole32, ADVAPI32, GDI32, USER32, MSVCRT.
  Nitro imports `anet2.dll` instead, and the same `Strlkup.dll`. `[measured 2026-11-29]`
- Two DLLs we could replace to load our code: the game-private `Strlkup.dll` (i76-everywhere's whole patch layer
  sits in a proxy of it) and GOG's `win32.dll` (which also carries the joystick read). `[reported]` / `[hypothesis]`

### Renderers
- The exe loads one of four renderer "socket" DLLs at run time: `ZDX5DRAW.DLL` (d3d), `ZGLIDE.DLL` (glide),
  `ZREDLINE.DLL` (Rendition), `ZPOWERVR.DLL` (PowerVR, needs the unshipped `sgl.dll`). All export one interface:
  CheckFunc, FirstDevice, GetFuncDesc, GetNumDevice, GetSocketCaps, LastDevice, LockDisplay, LostDeviceDisplay,
  PreloadTexture, RefreshDisplay, Render, RenderNoClip, RenderRefresh, RestoreDevice, SetLumaTable, SetState,
  SetTexturePalette, UnlockDisplay, UpdateTexture (ZDX5DRAW lacks the three Lock/Refresh/Unlock ones).
  `[measured 2026-11-29]`
- The exe also holds a built-in D3D (DX5) and a software path; the default renderer is "RASTER". Driver kinds:
  0 = DirectDraw software, 1 = hardware, 2 = GDI window `[reported]`.
- Command line (parser 0x49d1d0: `strtok` on " ,", a switch starts with `-` or `/`): `gdi`, `glide`, `redline`, `d3d`,
  `powervr` (each picks its Z*.DLL into [0x5dd340] and sets [0x504be8] = 1), `hal`, `recordLoads`, `interval<N>`.
  There is **no** `-software`, `-window` or resolution switch, though players report `-software` and `-rendition`.
  `[inferred-static]` (disassembly, 2026-11-29); the nine names in one string table `[measured 2026-11-29]`
- **An external renderer DLL bypasses the built-in D3D path:** with [0x504be8] = 1 the built-in BeginScene/EndScene
  (0x42e850/0x42e970, slots 0x4c/0x50 of the old D3D device) are skipped, and even when they run they wrap only the
  sort, cockpit and target part, not the world. The real draw and flip seam is the function table at 0x5dcec0
  ([0x5dd2bc], [0x5dd2c0], flip [0x5dd2e0]) plus whichever Z*.DLL is loaded. `[inferred-static]`
- `ZGLIDE.DLL` calls 39 functions of `glide2x.dll` (grSstWinOpen, grDrawTriangle, grBufferSwap, grLfbLock,
  grTexDownloadMipMap, grDepthBufferMode, grFogMode ...; no grDrawPolygon, no gu* helpers). The two games' ZGLIDE.DLL
  differ (I'76 md5 05c1dde4, Nitro f28fe42b). `[measured 2026-11-29]`
- **GOG's `glide2x.dll` renders through Direct3D 9**, not OpenGL: md5 `c319a4f3...`, 2011, ProductName "I'76, nitro
  pack glide"; imports `d3d9.dll` Direct3DCreate9 and `d3dx9_43.dll` (D3DXLoadSurfaceFromSurface/FromMemory), embeds
  ps_1_4 shaders, no opengl32 import. Public notes call it OpenGLide 0.09rc9; its imports say otherwise. An
  `OpenGLid.INI` sits beside it; whether it is read is unknown. `d3dx9_43.dll` is not in the game folders (this PC
  has it in SysWOW64), so a PC without the 2010 DirectX redist would fail to load it. `[measured 2026-11-29]`
- `glide.dll` (dgVoodoo 1.50 Beta2, for Glide 2.11) is imported by no shipped DLL: most likely unused.
  `[measured 2026-11-29]` imports; "unused" `[hypothesis]`
- Players report GOG's Glide path runs only at 640x480, and the menus use D3D/DirectDraw even under `-glide`.
  `[reported]`

### Frame, projection, camera (public reverse engineering of 9a232dcc, checked statically 2026-11-29)
- Every primitive is projected on the CPU and sorted into 1 m depth buckets from -300 m (beyond bucket 4096, about
  3796 m, dropped), then flushed far to near over a sky drawn straight to the screen: painter's algorithm, on the
  hardware paths too. Culling is a sphere test against the camera's 4 side planes. So Glide and D3D only ever get
  screen-space triangles: any stereo must come from drawing the scene twice with two cameras inside the exe.
  `[reported]`; consequence `[inferred-static]`
- Main view: horizontal FOV pi/2, near 1.0, far = the mission's (600) or 150. FOV is clamped to [pi/4, 3pi/4],
  far to [100, 100000], zoom to [0.5, 8]. A far clip above 2500 m crashes the terrain tessellator (int16 vertex
  index); a wider FOV raises the terrain's vertex count. The far-physics radius is 600 x zoom x sqrt(1 + tan^2(fov/2)),
  so **a wider FOV also moves a physics switch distance**. `[reported]`
- Cockpit view (0x406ab0): eye = the vehicle's eye node ([vehicle 0x467440 + 0x398] via 0x458cb0), times an
  acceleration head-sway (0x437f90), times a head-look from the three pilot_glance inputs. **Settled statically:** the
  inputs 0x536770 / 0x536778 / 0x536780 (yaw / pitch / roll) are **int32 absolute target angles in whole degrees**,
  read with `fild`, times 0.0174533, eased x += 4·dt·(target - x) (snap when 4·dt > 0.95 for pitch and roll, a 0.005
  dead band). Their writers: 0x44ed50 (padlock look, atan2, clamped yaw -130..160 and pitch ±16 degrees, rounded to
  whole degrees) and 0x44f830 (eight look presets, jump table 0x44ff60: yaw -88/-45/0/0/93/45/160/160). So a head pose
  fed through them would move in 1-degree steps unless the `fild` reads are patched. `[inferred-static]`
- The floats 0x4c2964..0x4c2978 are target/current pairs in radians (pitch 64/68, yaw 6c/70, roll 74/78), written
  each frame by three handlers (0x406ab0, 0x4071a0, 0x407680) and reset in 0x405970 and 0x44ed50 (pitch -13 degrees).
  They are outputs: writing the view there broke terrain in public work, so the eye transform is the seam.
  `[inferred-static]`; the terrain break `[reported]`
- Frame rate: **one variable-dt tick per drawn frame**, no fixed step found. The frame clock is 0x49c920
  (GetTickCount): dt in [0x4fe428], clamped 0.001..0.2 s, default 0.06, getter 0x49c8b0. timeGetTime is used only by
  the profiler (0x498b59, 0x498b8b, 0x498d74). Whether physics substeps inside the tick is not known.
  `[inferred-static]` Public notes say several effects count frames (smoke lives 20 frames, ammo digits step once a
  frame) and that the GOG exe runs about 24 frames a second; i76-everywhere reached 120 fps with interpolation between
  physics poses. `[reported]` VR at 72-90 Hz per eye needs drawing split from that tick first. `[inferred-static]`

### Cockpit and HUD
- F1 in the cockpit flips between the **3D cockpit** (the dash is geometry; the HUD is painted into the cockpit
  model's face textures: weapons panel, damage diagram, compass, gear, radar) and the **2D dash overlay** (needles
  are drawn only there). `ADDON\fullres.lst` lists the panel bitmaps that have full-size sets (zbk_, zsy_, zcm_,
  zbks_, ztarg*, zspeedo3/6, ztach3/6, zrad, zradmask, zgear101). `[reported]`; file list `[measured 2026-11-29]`
- The flag 0x654b88 is toggled with `xor` at 0x406931 / 0x407022: set draws 0x45adf0 (3D cockpit), clear draws
  0x45be20 (2D); 0x654b8e shows the 2D overlay outside the cockpit too; the cockpit views set 0x4c2724 = 1. 'Ckpt3' and
  'Ckpt2' are profiler labels (marker 0x498b80), not strings inside the draws. `[inferred-static]`
- In 3D-cockpit mode most of the HUD is already in the world. Still drawn on the screen: the cockpit mask (0x4621e0,
  only when [0x4fe534] == 1), the target brackets (0x45af10: the target projected, then 2D sprites 23..150 px, corner
  marks and text), name tags, text and the binocular mask. `[inferred-static]` for the two functions; the list
  `[hypothesis]`
- The rear mirror is a software render into a 256x64 8-bit texture, every 2 frames. `[reported]`

### Input
- `input.map` binds commands to keyboard and joystick (throttle_up/down, steer_left/right, shift_down/up,
  frontal_target, NEXT_TARGET ...). `gamekey.def` holds the fixed keys: F1-F11 view presets, F12 TOGGLE_VIDEOMODE,
  `` ` `` rear view, `]` TOGGLE_GOSTPIT_DETAIL, `[` TOGGLE_2DGPIT_EXT, Ctrl+A arcade mode, Ctrl+U TOGGLE_USER_DAMAGE,
  Ctrl+W wireframe, Ctrl+P screenshot, Alt+P / Pause pause, Ctrl+Q leave the mission as failed, Alt+Q leave it as
  succeeded, Ctrl+Alt+X / Ctrl+Del self-destruct. `[measured 2026-11-29]` (the file's text; what each does in play
  is not seen yet)
- Analog steering already exists through the joystick (joyGetPosEx via `win32.dll`). `[measured 2026-11-29]` import;
  use as a wheel `[hypothesis]`

## 3. Where things are

i76.exe md5 9a232dcc, image base 0x400000, WinMain 0x402b30. Checked statically on 2026-11-29 (pefile + capstone; the
call at 0x403e69 and the camera constants were checked twice) against the public addresses of i76-everywhere and
Roanish/i76. All `[inferred-static]`; nothing was run. Nitro's addresses differ. The scan finds only absolute
addresses, not reads through a struct pointer.

| What | Address | Public notes |
| --- | --- | --- |
| WinMain's call of renderer_DrawFrame | 0x403e64 `push 0x4c2730`, 0x403e69 `call 0x401c90`; REALTIME priority before, NORMAL after | confirmed |
| scene drawn only when | game state [0x4c2164] == 5 | new |
| hardware / software scene | 0x495060 tests [0x5dd2a8] == 1: 0x401fa0 / 0x401cc0 (who writes 0x5dd2a8: not found) | confirmed |
| built-in D3D BeginScene / EndScene | 0x42e850 / 0x42e970, skipped when [0x504be8] == 1 | confirmed, narrower |
| flip | 0x403ed3 `call [0x5dd2e0]`, table 0x5dcec0 | confirmed |
| camera_Init | **0x472220**: fov clamp [0x4be5a8] 0.7854 .. [0x4be5ac] 2.3562, far [0x4be5b0] 100 .. [0x4be5b4] 100000, cam+0x2c = tan(fov/2) | public 0x472404 **differs** |
| focal and zoom | **0x472400**: zoom clamp [0x4be5b8] 0.5 .. [0x4be5d0] 8; cam+8 = (W/2)·zoom/tan(fov/2), cam+0xc = -aspect·cam+8; 600.0 at [0x4be5d8]. The cockpit handler calls it **every frame with zoom 1.0**, so a custom FOV or zoom is overwritten unless patched here | differs (address) |
| camera controller block, in-cockpit flag | 0x4c2720, 0x4c2724 | confirmed |
| cockpit per-frame camera | 0x406ab0 (eye node 0x458cb0, head-sway 0x437f90) | confirmed |
| pilot_glance yaw / pitch / roll | 0x536770 / 0x536778 / 0x536780 (int32 degrees, absolute) | confirmed; "angles, not rates" settled |
| look writers | 0x44ed50 (padlock), 0x44f830 (presets, table 0x44ff60) | new |
| 3D / 2D cockpit flag; their draws | 0x654b88; 0x45adf0 / 0x45be20 | confirmed |
| cockpit mask, target brackets | 0x4621e0, 0x45af10 | confirmed |
| screen shake | 0x498730: returns at once on hardware; in software it shifts the framebuffer (0x47aa50, `rand()&15` or a 20/19 bump from 0x498910) | confirmed, software only |
| frame clock | 0x49c920 (GetTickCount), dt [0x4fe428], getter 0x49c8b0 | public "24 Hz step" **differs** |
| command line | 0x49d1d0 | new |
| Strlkup.dll imports | Create (thunk 0x40972c, one call 0x402b49), Destroy (0x409720, call 0x40480b), Find (0x409726, 197 calls), Format (0x4ba350; 0x46407b, 0x464ced, 0x46d085), data `StrLookup_Global_Object` (IAT 0x4bc2a8, 214 reads). The DLL exports the same 5, ordinals 1-5 | confirmed |
| binocular zoom factor | 0x5367a4 (/ 65536) | not checked |

## 4. Settings and switches

- The in-game Graphic Detail menu (strings in `i76shell.dll`): Screen Resolution (640x480, 800x600, 1024x768,
  1280x1024), Monitor Brightness, Object Detail, Shadow Detail, Terrain Detail, Terrain Resolution, Terrain Textures,
  Horizon Textures, Rear Mirror, Ext. Instrum. Disp. Where the choices are saved is not known yet (`I76PLYR.DEF` is
  binary; the registry holds none). `[measured 2026-11-29]` strings; save place unknown
- Music: CD audio through mciSendCommand in GOG's `win32.dll` (audiere plays the files in `music`). A volume
  setting is not found yet.

### Screen effects to switch off in VR (PROTOCOL §19)
| Effect | Switch | How sure |
| --- | --- | --- |
| motion blur, depth of field, film grain, chromatic fringing, lens flare/dirt | none: a 1997 software-projected renderer has none of these | `[inferred-static]` |
| screen shake (hits, landings) | none needed on a hardware renderer: 0x498730 returns at once there and shakes only the software picture | `[inferred-static]` |
| damage / pickup flashes, palette fades | the shell's DDRAW_PaletteFade / WritePaletteGamma calls; no flash or fade code found in the exe | `[measured 2026-11-29]` strings; effect in play unseen |
| cockpit mask, binocular mask | drawn over the screen (0x4621e0); in VR they belong to the 3D cockpit or go | `[reported]` |
| head-sway on acceleration | part of the cockpit eye (0x437f90); in VR the head is the player's own, so it goes | `[reported]` |

## 5. Dead ends

- Writing the view floats after the camera block directly (public head-tracking work): the engine rewrites them 15
  times a frame, and freezing some broke terrain. Feed the eye transform instead. `[reported]`
- vorpX: its floor is D3D9; a dgVoodoo-to-D3D11 wrap gives only a flat cinema screen. No VR, vorpX profile or
  stereo work exists for I'76 or for MechWarrior 2 / Mercenaries on this engine. `[reported]`
- Old dgVoodoo plus NVIDIA driver stereo gave Glide games stereo because Glide vertices carry 1/w: a depth hint for
  us, not a VR route. `[reported]`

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
- The exe also holds a built-in D3D (DX5) and a software path. Driver kinds: 0 = DirectDraw software, 1 = hardware,
  2 = GDI window. Command-line flags reported by players: `-software`, `-d3d`, `-glide`, `-powervr`, `-rendition`.
  `[measured 2026-11-29]` strings; kinds and flags `[reported]`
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

### Frame, projection, camera (public reverse engineering of 9a232dcc; being checked against our exe)
- Every primitive is projected on the CPU and sorted into 1 m depth buckets from -300 m (beyond bucket 4096, about
  3796 m, dropped), then flushed far to near over a sky drawn straight to the screen: painter's algorithm, on the
  hardware paths too. Culling is a sphere test against the camera's 4 side planes. So Glide and D3D only ever get
  screen-space triangles: any stereo must come from drawing the scene twice with two cameras inside the exe.
  `[reported]`; consequence `[inferred-static]`
- Main view: horizontal FOV pi/2, near 1.0, far = the mission's (600) or 150. FOV is clamped to [pi/4, 3pi/4],
  far to [100, 100000], zoom to [0.5, 8]. A far clip above 2500 m crashes the terrain tessellator (int16 vertex
  index); a wider FOV raises the terrain's vertex count. The far-physics radius is 600 x zoom x sqrt(1 + tan^2(fov/2)),
  so **a wider FOV also moves a physics switch distance**. `[reported]`
- Cockpit view: eye = the vehicle's eye node, times an acceleration head-sway, times a head-look from the three
  pilot_glance inputs (yaw, pitch, roll), eased at 4·dt. Whether those inputs are angles or rates is disputed between
  two public sources. Five floats after the camera block are the camera handlers' outputs (15 writes a frame):
  writing the view there broke terrain, so the eye transform is the seam, not the view. `[reported]`
- Frame rate: physics, AI and several effects step once per frame (smoke lives 20 frames, ammo digits step once a
  frame); the GOG exe simulates about 24 steps a second. i76-everywhere reached 120 fps with interpolation between
  physics poses. VR needs the same split first. `[reported]`; VR need `[inferred-static]`

### Cockpit and HUD
- F1 in the cockpit flips between the **3D cockpit** (the dash is geometry; the HUD is painted into the cockpit
  model's face textures: weapons panel, damage diagram, compass, gear, radar) and the **2D dash overlay** (needles
  are drawn only there). `ADDON\fullres.lst` lists the panel bitmaps that have full-size sets (zbk_, zsy_, zcm_,
  zbks_, ztarg*, zspeedo3/6, ztach3/6, zrad, zradmask, zgear101). `[reported]`; file list `[measured 2026-11-29]`
- In 3D-cockpit mode most of the HUD is already in the world. Still drawn on the screen: the cockpit mask, target
  brackets, name tags, text, the binocular mask and the screen shake. `[hypothesis]`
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

Public addresses for i76.exe 9a232dcc (i76-everywhere, Roanish/i76; Nitro addresses differ). All `[reported]` until
checked against our exe in a disassembler (a static check is running, 2026-11-29):

| What | Address |
| --- | --- |
| WinMain's call of renderer_DrawFrame | call at 0x403e69 → 0x401c90, camera struct 0x4c2730 |
| hardware / software scene | 0x401fa0 / 0x401cc0, chosen by the word at 0x5dd2a8 == 1 |
| built-in D3D BeginScene / EndScene | 0x42e850 / 0x42e970 |
| camera_Init | 0x472404 |
| camera controller block, in-cockpit flag | 0x4c2720, 0x4c2724 |
| cockpit per-frame camera | 0x406ab0 (eye node via 0x458cb0, head-sway 0x437f90) |
| pilot_glance yaw / pitch / roll | 0x536770 / 0x536778 / 0x536780 |
| 3D / 2D cockpit flag; their draws | 0x654b88; 0x45adf0 ('Ckpt3') / 0x45be20 ('Ckpt2') |
| cockpit mask, target brackets, screen shake | 0x4621e0, 0x45af10, 0x498730 |
| binocular zoom factor | 0x5367a4 (/ 65536) |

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
| screen shake (hits, landings) | no option known; the shake function (0x498730) would have to be skipped | `[reported]` function; no switch |
| damage / pickup flashes, palette fades | the shell's DDRAW_PaletteFade / WritePaletteGamma calls; no option known | `[measured 2026-11-29]` strings; effect in play unseen |
| cockpit mask, binocular mask | drawn over the screen (0x4621e0); in VR they belong to the 3D cockpit or go | `[reported]` |
| head-sway on acceleration | part of the cockpit eye (0x437f90); in VR the head is the player's own, so it goes | `[reported]` |

## 5. Dead ends

- Writing the view floats after the camera block directly (public head-tracking work): the engine rewrites them 15
  times a frame, and freezing some broke terrain. Feed the eye transform instead. `[reported]`
- vorpX: its floor is D3D9; a dgVoodoo-to-D3D11 wrap gives only a flat cinema screen. No VR, vorpX profile or
  stereo work exists for I'76 or for MechWarrior 2 / Mercenaries on this engine. `[reported]`
- Old dgVoodoo plus NVIDIA driver stereo gave Glide games stereo because Glide vertices carry 1/w: a depth hint for
  us, not a VR route. `[reported]`

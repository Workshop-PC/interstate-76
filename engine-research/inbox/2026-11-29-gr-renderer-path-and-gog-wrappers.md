# Renderer path of the GOG editions, and which wrapper is really live

From: /gr FULL first pass, 2026-11-29. Read-only. Nothing was launched or changed. `[measured 2026-11-29]` =
read from the installed folders (`C:\Workshop games\Interstate 76`, `...\Interstate 76 Nitro Pack`): PE
imports/exports via pefile, version resources, md5, text files, and the Activision registry keys, read without
changing them. Web claims are `[reported]`.

## Exes
- `i76.exe` md5 `9a232dcc2c164648cff20c414c1f9698`, 1,050,624 B, PE x86, link stamp 1998-02-19 (887926892),
  version resource "I76" 1.0.0.1. `nitro.exe` md5 `28b8ae276e88f4ffb13f17df159f09dc`, 1,070,080 B, x86, link stamp
  1998-03-27 (891036878). `[measured 2026-11-29]`
- These are the GOG builds that public projects target: immi101/i76fix lists exactly these two md5s, and
  i76-everywhere's RE tree is written against 9a232dcc and calls it the Gold 1.2 exe. `[reported]`
- Both import `WIN32.dll` (9 winmm calls: timeGetTime, mciSendCommandA, joyGetPosEx...) where the original imported
  `WINMM.dll`. `win32.dll` (2009) exports the full winmm API (210 names) and imports audiere.dll 1.9.4 (music).
  `[measured 2026-11-29]`
- Other static imports of i76.exe: `DDRAW.dll` (DirectDrawCreate, DirectDrawEnumerateA), `DSOUND.dll`,
  `smackw32.DLL`, `anetdll.dll`, **`Strlkup.dll`** (5 calls), `IMM32`, `ole32`, `ADVAPI32`, GDI32, USER32, MSVCRT.
  Nitro imports `anet2.dll` instead and the same `Strlkup.dll`. `[measured 2026-11-29]`
  The game-private `Strlkup.dll` is the load seam i76-everywhere uses for its whole patch layer (a proxy at
  `music-fix/Strlkup.dll`). `[reported]`
- Shortcuts start each exe with no arguments; working directory is the game folder. `[measured 2026-11-29]`

## Renderer plugins ("socket" DLLs)
- The exe names `ZDX5DRAW.DLL`, `ZGLIDE.DLL`, `ZREDLINE.DLL`, `ZPOWERVR.DLL` next to the strings `d3d`, `glide`,
  `redline`, `powervr`, and loads them at run time (they are not static imports). `[measured 2026-11-29]`
- All four export one interface: `CheckFunc, FirstDevice, GetFuncDesc, GetNumDevice, GetSocketCaps, LastDevice,
  LockDisplay, LostDeviceDisplay, PreloadTexture, RefreshDisplay, Render, RenderNoClip, RenderRefresh, RestoreDevice,
  SetLumaTable, SetState, SetTexturePalette, UnlockDisplay, UpdateTexture` (ZDX5DRAW lacks LockDisplay,
  RefreshDisplay, UnlockDisplay). `[measured 2026-11-29]`
- `ZGLIDE.DLL` imports 39 calls from **`glide2x.dll`**: grSstWinOpen, grDrawTriangle, grDrawLine, grDrawPoint,
  grBufferSwap, grBufferClear, grLfbLock/Unlock, grTexDownloadMipMap, grTexSource, grColorCombine, grAlphaBlendFunction,
  grDepthBufferMode, grFogMode... No grDrawPolygon / grAADraw*, no gu* helpers. `zpowervr.dll` imports `sgl.dll`
  (not shipped). `ZDX5DRAW.DLL` imports DDRAW only (D3D is reached through the DirectDraw object). `[measured 2026-11-29]`
- The exe itself also holds a built-in D3D (DX5 caps dump strings, "Create D3D device failed.") and a software path
  ("Running software emulation mode"); public RE describes display driver kinds 0 = DirectDraw software, 1 =
  hardware, 2 = GDI window. `[measured 2026-11-29]` strings; driver kinds `[reported]`
- Flags reported by the community: `-software`, `-d3d`, `-glide`, `-powervr`, `-rendition`; the in-game picker
  NORMAL / WINDOW / DIRECT 3D / 3Dfx / RENDITION / POWERVR. `[reported]`

## What GOG actually ships for Glide (corrects public notes)
- `glide2x.dll`, both folders identical: md5 `c319a4f334aca16783514dd7fa6e36c0`, 177,664 B, link stamp 2011-03-18
  (1300454729), version resource FileVersion 1.0.0.0, ProductName **"I'76, nitro pack glide"**. Imports:
  **`d3d9.dll` Direct3DCreate9**, **`d3dx9_43.dll` D3DXLoadSurfaceFromSurface / D3DXLoadSurfaceFromMemory**,
  GDI32 SetDeviceGammaRamp, USER32 CreateWindowExA/GetDC. It embeds `ps_1_4` pixel shaders ("Microsoft (R) D3DX9
  Shader Compiler 9.15.779.0000"). **No `opengl32` import.** So GOG's Glide path is Glide 2.x to **Direct3D 9**.
  `[measured 2026-11-29]`
- `OpenGLid.INI` (OpenGLide "Version=0.09rc5", TextureMemorySize=16, FrameBufferMemorySize=8) and `glide2x.ovl`
  (DOS/4G Glide overlay, md5 83a3797b) sit beside it. i76-everywhere's RENDERER-ALTERNATIVES / I76-VERSIONS and a
  2017 GOG forum post call this `glide2x.dll` "OpenGLide 0.09rc9" (same md5 c319a4f3). The imports above contradict
  that: whatever its code base, it renders through D3D9, not OpenGL. Whether it reads the INI is not known.
  `[measured 2026-11-29]` imports; "reads the INI" `[hypothesis]`
- `glide.dll` md5 3059133e: "dgVoodoo Glide wrapper (for Glide v2.11)", dgVoodoo v1.50 Beta2, SuckSoftware, 2007.
  No shipped renderer DLL imports `glide.dll`, so it is most likely unused. `[measured 2026-11-29]` imports;
  "unused" `[hypothesis]`
- `d3dx9_43.dll` is not in either game folder; this PC has it in SysWOW64 (June 2010 DirectX redist). A PC without
  it would fail to load GOG's glide2x. `[measured 2026-11-29]`
- `ZGLIDE.DLL` differs between the two games (I'76 md5 05c1dde4, 132,608 B, 1998-02-17; Nitro md5 f28fe42b,
  132,096 B, 1998-03-16). `[measured 2026-11-29]`
- Community reports: GOG's Glide runs only at 640x480. Menus use D3D/DDraw even under `-glide`, so a dgVoodoo 2 setup
  replaces glide2x.dll and also adds DDraw/D3DImm. nGlide 2.10 supports I'76 Gold. `[reported]`

## Registry (read only, game never run)
- `HKLM\SOFTWARE\WOW6432Node\Activision\Interstate '76`: EXE=i76.exe, empty subkey `1.2`.
  `...\Interstate '76 Nitro Pack`: FTP=I76NITW95, EXE=Tvf_exe, Minimum=0. `...\Activenet\Applications\604.2.1`: Cwd =
  the Nitro folder. No renderer or resolution value yet. `[measured 2026-11-29]`

## Why it matters for VR
Glide (and the DX5 TLVERTEX path) only ever receive **screen-space, CPU-projected triangles** (see the camera drop
of the same date). Any stereo has to come from rendering the scene twice with two cameras inside the exe. The
Glide DLL is then just where each eye's finished frame is collected: a `glide2x.dll` we own, or a D3D9 capture
behind GOG's. `[hypothesis]`

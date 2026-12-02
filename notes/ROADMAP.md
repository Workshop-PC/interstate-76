# Interstate '76 VR: the plan

Written 2026-11-29 by a `/pd` session (no game was run).

**Decided 2026-11-29 (VR Workshop): Route B**, a VR fork of I26: `Workshop-PC/I26-VR` (public, GPL-3.0; `upstream` =
vahokif/I26). **Scope, the same day:** *"we won't reinvent the game itself, so no on-foot stuff, that will just be too
much to do. i think getting the cockpit and steering wheel and all that to work will be a challenge enough."* So
wish 4 (getting out of the car) is out, and wish 5 shrinks to whatever fits the car. The goal: I26 as it is, played
seated in the cockpit, in the headset, hands on the wheel and the controls, at the headset's frame rate.

## What VR Workshop asked for (2026-11-29)

> "this truly is an oldie but goldie and needs love and care - i'm talking motion controlled steering, pressable
> buttons in the cockpit/interior of the car, updated graphics and the ability to get out of the car, we have to add
> new mechanics, buildings, guns and enemies - this will be a loooong ass project"

1. Motion-controlled steering: hands on a wheel.
2. Pressable buttons in the cockpit and the car's interior.
3. Updated graphics.
4. Getting out of the car.
5. New mechanics, buildings, guns and enemies.

## Two ways to build it

### Route A: patch the 1998 program (GOG `i76.exe`)

What the research found (dossier, `[reported]` unless it says otherwise): the engine is Activision's modified
MechWarrior 2 engine; its source is not public. It projects every triangle on the CPU and hands the graphics card
finished screen-space triangles, sorted far to near (no depth buffer, no matrix at the API). The simulation steps once
per drawn frame (about 24 a second on the GOG build).

| Wish | On Route A |
| --- | --- |
| seeing it in the headset | possible: draw the scene twice per frame (once per eye) by calling the game's own scene draw with two cameras, from a DLL the game loads (`Strlkup.dll`). First the drawing has to be split from the simulation (another project did this: 120 fps with interpolation), or VR runs at 24 fps |
| 1. hands on the wheel | possible: the game already reads an analog joystick (`joyGetPosEx`, through GOG's `win32.dll`, which we can replace), so the wheel angle becomes a joystick axis |
| 2. cockpit buttons | partly: touching a panel can press the matching game key; the 3D cockpit's panels are textures on the dash model |
| 3. graphics | small steps only: texture packs and resolution; the 1998 renderer stays (GOG's Glide path is 640x480) |
| 4. getting out | **not realistic**: the engine has no person on foot, and without its source we would be writing a second game inside a patched 1998 exe |
| 5. new content | **only what the data files and Activision's mission builder allow**: placing existing buildings and cars, scripting missions; no new kinds of guns, enemies or mechanics |

### Route B: a VR fork of I26 (recommended)

[I26](https://github.com/vahokif/I26) by vahokif is a reimplementation of Interstate '76 in Godot 4.7 (.NET / C#),
GPL-3.0, v0.13.0 of 2026-11-21, worked on every week. It reads VR Workshop's own GOG install at run time (no game
files in it). Read from its source on 2026-11-29 (commit 3938a59), `[measured 2026-11-29]` for what the files say:

- It already has the single-player campaign, scenarios, melee, multiplayer and co-op, modern graphics with a "1997
  mode" (F12), a 3D map editor, car interiors and support for upscaled textures.
- The simulation (`src/I76.Sim`) is kept apart from the drawing (`game/`), runs on a fixed tick and is drawn with
  interpolated poses (`docs/frame-rate.md`): exactly what a headset at 72-90 Hz needs.
- The cockpit (`game/Scripts/Sim/Cockpit.cs`) has the eye point (the car's VLOC[0]), the glance machine, the dash
  panels drawn into their textures, and the steering wheel and arms as the original's swapped picture strips.
- Steering already takes an analog axis (`input.Steer = Controls.AxisSteer` in `game/Scripts/Sim/SimDriver.cs`).
- Godot has OpenXR built in (XR camera, tracked hands and controllers), and the project renders with Forward+.
- No VR work in it yet; its issue #129 shows players asking for VR.

| Wish | On Route B |
| --- | --- |
| seeing it in the headset | an XR camera at the cockpit eye in place of the flat cockpit camera; menus and the HUD on a panel |
| 1. hands on the wheel | a real 3D wheel (the original's is a 36-frame picture strip) that either hand grabs; its angle goes into the steer axis the simulation already reads |
| 2. cockpit buttons | touch areas on the dash panels and switches, each doing what its key does |
| 3. graphics | largely done by I26 already; we add what VR needs (resolution, frame rate, lighting) |
| 4. getting out | a new on-foot mode: a body that walks on the terrain and into buildings, and gets back into the car |
| 5. new content | buildings with I26's map editor; guns, enemies and mechanics in its simulation code |

**The costs of Route B:**
- GPL-3.0: our fork must stay GPL-3.0 with its source public (this fits the public-repo rule).
- It is not the original program: I26 follows the original as its author measured it ("faithful by default").
  Its charter is a clean room: nothing taken from other ports or leaked source.
- Our fork has to keep up with I26's own work (it moves fast): merge its changes in regularly.
- If we want to give our VR work back to I26, each change has to sit behind an option (its charter, rule 4). We can
  also simply keep it in our fork.
- This PC needs the .NET 8 SDK and Godot 4.7.x .NET (mono) edition: neither is installed (only .NET 10).

**Why Route B:** wishes 4 and 5 are most of the list, and on Route A they are not realistic. On Route B every wish is
ordinary game development in a modern engine, on a base that already plays the whole game.
Route A stays worth it only if the point is the original 1998 program itself in the headset.

## The stages (Route B)

The design for stages 1-4 against I26's code, with file and line references, is in [VR-DESIGN.md](VR-DESIGN.md)
(2026-12-01).

Each stage ends with something to try in the headset. Stage 1's first headset release carries the caution that it is
not meant for a playthrough and can cause nausea and discomfort. That caution is removed with the full release.

0. **Set up.** Fork I26 (public), install the toolchain, build it, play mission a01 flat from the GOG install.
   Done 2026-11-29 except the flat play: fork made, .NET 8 SDK 8.0.428 and Godot 4.7.2 .NET installed, `I76.sln`
   and the game's assemblies build with 0 errors, I26's format tests read this PC's GOG copy (1017 of 1036 pass),
   its simulation tests 1386 of 1404. All 19 failures are one Windows refusal ("A required privilege is not held by
   the client"): those tests build a temporary install out of symbolic links, which Windows allows only with
   Developer Mode on or as administrator, and Developer Mode is off here. Not a fault in the code; turning Developer
   Mode on (Settings > For developers) would let them run. I26's own CI passes on the same code. `[measured 2026-11-29]`
0b. **Frame-rate check before any VR code** (see "Can this PC do it" below): I26 flat at the headset's pixel count,
   then a first stereo frame through the OpenXR Simulator, with `I76_FPS_LOG=1` and I26's frame profiler.
   **Flat half done 2026-12-01 (`/lm`): the GPU runs out first, the CPU has room to spare.** Three cuts (rear mirror
   off, Draw Distance Original, plants off) take the GPU from 18.5 to 10.8 ms at 4.67 Mpx. Numbers in "Measured" below.
   The stereo half (OpenXR Simulator) needs the first VR build, so it moves into stage 1.
1. **Seated in the cockpit, in the headset.** The XR camera at the cockpit eye; the head replaces the glance keys;
   both eyes; menus and the HUD on a floating panel; the jitter recorder wired in from the first build. Try it in
   the OpenXR Simulator first. **Steps a and b written 2026-12-01 (`/pd`, built, not run)**: OpenXR on `--xr-mode on`,
   the tracked head at the cockpit eye, the frame-rate cuts as VR defaults (VR-DESIGN section 11).
2. **Comfort.** Screen effects off (screen shake, flashes); the world at the right scale; a seated recentre.
3. **Hands and the wheel.** A 3D wheel either hand can grab; throttle and brake on the triggers; the gear stick;
   the Ghost Hand recorder wired in.
4. **A pressable cockpit.** Buttons and switches for weapons, specials, radar, views and the horn; a buzz in the hand.
5. **Graphics for VR.** Sharper panels and textures, and both eyes held at the headset's frame rate.
6. ~~Getting out of the car~~: out of scope (VR Workshop, 2026-11-29).
7. **Later, only what fits the car:** cockpit details, perhaps new cars or weapons on them. No on-foot content.

## Measured 2026-12-01: I26 flat on this PC, at headset-like pixel counts (`/lm`)

I26-VR at `0fb782d` (upstream `3938a59`), rebuilt from source before the runs. Mission t01, the cockpit view, the car
driving forward on its own (`--hold-throttle`), 2400 frames, the first 300 skipped, clean quit. Vulkan; VSync off in
shell.cfg, no frame cap. "VR settings" = vegetation Low, flat clouds, SSAO off, 2x MSAA, crash blur off. Medians in ms
from I26's FrameProfiler (`frame-profile-result`). "CPU" = cpu.nodes + cpu.render + cpu.setup. `[measured 2026-12-01]`

| Run | Pixels | GPU (p95) | CPU | Draws | Verdict |
| --- | --- | --- | --- | --- | --- |
| VR settings, 100 % (two runs) | 2.07 M | 11.7 (13.6) | 5.0 | 1227 | GPU-heavy; the frame sat at 16.7 ms (60 Hz, see below) |
| VR settings, 150 % (two runs) | 4.67 M | 18.5-18.6 (26.5-27.9) | 5.0-5.9 | 1190-1222 | **GPU-bound** |
| full look (volumetric clouds, 4x MSAA), 150 % | 4.67 M | 20.5 (33.3) | 5.5 | 1214 | GPU-bound |
| VR settings + Draw Distance Original, 150 % | 4.67 M | 13.9 (15.3) | 4.2 | 661 | |
| VR settings + plants off (`I76_VEG_PLANTS=0`), 150 % | 4.67 M | 17.2 (25.0) | 4.6 | 859 | |
| VR settings + rear mirror off, 150 % | 4.67 M | 14.8 (17.6) | 5.1 | 805 | |
| **VR settings + all three cuts**, 100 / 150 / 200 % | 2.07 / 4.67 / 8.29 M | 6.1 / 10.8 / 17.5 | 3.7-4.0 | 214 | GPU-bound at 200 % |
| 1280x720 window, VR settings, 100 % | 0.92 M | 9.3 | 6.2 | 1784 | |

What it says:
- **The GPU runs out first, by a wide margin.** The CPU side is 4-6 ms a frame in every run, against 13.9 ms at
  72 Hz; the i7-3770S is not the limit for I26 as it stands. `[measured 2026-12-01]`
- **The three cheapest cuts are big**: the rear mirror is a whole second world view (3.1 ms of GPU at 150 %), Draw
  Distance Original drops everything past 600 m (and the 3D horizon ring), plants off keeps the ground's grass.
  Together: GPU 18.5 -> 10.8 ms, draws 1190 -> 214, 2.9 M -> 1.1 M primitives. `[measured 2026-12-01]`
- **With all three cuts the GPU cost is a straight line**: about 2.25 ms + 1.84 ms per million pixels (three points,
  within 0.05 ms). The base VR settings: about 6.3 ms + 2.6 ms per million pixels (two points). `[measured 2026-12-01]`
- **Projected for a Quest 3** (default eye buffer 1680x1760 per eye = 5.9 Mpx for both eyes; this PC has no headset, see
  below, so Quest 3 stands for the headsets players will use), render scale per axis: with the three cuts about 7.6 ms at 0.7,
  9.2 ms at 0.8 and 13.1 ms at 1.0, before the extra geometry work Godot's multiview does for the second eye (guessed
  at 1-2 ms) and Link's own cost. So **72 Hz looks reachable at render scale 0.8 with the three cuts, 90 Hz at about
  0.7**; with the base VR settings alone 0.8 lands near 16 ms, too slow. `[inferred-static]` until the first stereo frame.
  A helper's fuller projection, with the multiview share as a range
  (`engine-research/2026-12-01-reader-vr-gpu-projection.md`): three cuts at 0.7 = 7.1-9.8 ms, at 0.8 = 8.6-11.6
  ms, at 1.0 = 12.3-15.9 ms; base settings fail 72 Hz at every scale. Against 11.9-12.9 ms left at 72 Hz once Link
  takes its 1-2 ms. `[inferred-static]`
- **By eye**, the three cuts left the cockpit and the road ahead looking the same in the canyon of t01 (screenshot);
  how the 600 m view reads in open country is for the headset. `[measured 2026-12-01]` for that one view.
- **Not settled:** with VSync off the frame still sat on exactly 16.67 ms whenever both sides were well under it.
  The game turns VSync off and sets no cap (read in FrameLimiter.cs), so it comes from outside: the NVIDIA driver,
  Godot falling back to VSync, or the Windows compositor with the borderless window. `[inferred-static]` It does not change
  the verdict (the profiler times both sides before the wait), but the first VR build must check it reaches 72/90 Hz.

How the runs were made: `staging/interstate-76/fp_run.sh` (one profiled run on Windows; I26's own
`tools/frame-profile.sh` is Linux-only) and `fp_verdict.py` (verdict and comparison table from the logs).

## Can this PC do it at 72 fps, with everything I26 has? (2026-11-29, an estimate; measured above on 2026-12-01)

This PC: Intel Core i7-3770S (2012, 4 cores / 8 threads, 3.1 GHz), NVIDIA GTX 1660 SUPER 6 GB, 16 GB RAM.
`[measured 2026-11-29]` **No headset** (VR Workshop, 2026-12-01: *"there is no headset, only openxr simulator"*,
`[reported]`): every VR step here runs in the OpenXR Simulator (webhead2oo9's fork v1.5.1, with VR Bench), picked per run
with `XR_RUNTIME_JSON` because SteamVR, with only its null driver, is the PC's registered OpenXR runtime. The simulator's
saved settings: Quest 3 profile, **1280x1400 per eye** (its Performance default, 3.6 Mpx for both eyes), not the Quest 3's
own 1680x1760; `render_width` / `render_height` in `%LOCALAPPDATA%\OpenXR-Simulator\settings.json` set it, with the game
closed. `[measured 2026-12-01]` (read from the file). **The target stays 72 Hz at a Quest 3's eye buffer**: the mod is for
players' headsets, and the simulator set to 1680x1760 reproduces that pixel count; its timings stand in for a headset's
until one is used, Link's own 1-2 ms not included. `[VR USER]` steps (a person in a headset) cannot be done on this PC;
`[VR CLAUDE]` steps run in the simulator.

- **Developing on it: yes.** I26 builds here in about a minute; Godot's editor and the tests run on far less.
- **The game's content and features: yes, all of it.** VR changes the camera, the input and the panels, not the
  campaign, the missions, the cars or the multiplayer.
- **72 fps with I26's full modern look: probably not, as it stands.** At 72 Hz each frame has about 13.9 ms for both
  eyes, and the headset wants roughly 2.5-3.5 times the pixels of a 1920x1080 screen. I26's own figures: 10-20 ms of
  GPU time per frame at 1920x1080 with 4x MSAA, on an integrated GPU it does not name (`docs/modern-vegetation.md`),
  so they cannot be turned into a number for the 1660 SUPER. Its newest commit turns volumetric clouds on by default,
  among the costliest effects. `[inferred-static]`
- **72 fps with VR settings: likely, still to be measured.** Godot draws both eyes in one pass (multiview), so the
  draw calls are not doubled, only the pixels. The usual levers: render scale 0.7-0.8, 2x MSAA or FSR instead of 4x
  MSAA, vegetation Low or Off, volumetric clouds and SSAO off, cheaper shadows. The "1997 mode" is far below all of
  that. `[hypothesis]`
- **The likelier limit is the processor.** The i7-3770S is around the bottom of what Meta asks for Link (an
  i5-4590 class CPU), and I26's own profile shows 230-2400 draw calls a frame, from a C# game. Whether the CPU or the GPU runs out first
  is exactly what stage 0b measures. `[hypothesis]`
- **If it falls short:** 72 Hz is the floor for a Quest; fewer pixels, Low vegetation and the cheaper sky go first,
  and a stronger graphics card helps the GPU side only.

## If Route A is chosen instead

0. First launch of each program; its menus, keys and how it quits into the game's driving notes.
1. Every address from the public notes checked against our `i76.exe` (md5 9a232dcc) in a disassembler.
2. Split the drawing from the simulation (interpolated poses), as i76-everywhere did.
3. A load-time DLL (`Strlkup.dll`) that draws the scene once per eye and hands each eye to OpenXR.
4. Head pose into the cockpit eye; the wheel as a joystick axis; panel touches as game keys.

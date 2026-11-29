# Interstate '76 VR: the plan

Written 2026-11-29 by a `/pd` session (no game was run). The route below is **not decided yet**: it is VR Workshop's
choice (the board's `[USER]` row).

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

Each stage ends with something to try in the headset. Stage 1's first headset release carries the caution that it is
not meant for a playthrough and can cause nausea and discomfort. That caution is removed with the full release.

0. **Set up.** Fork I26 (public), install the toolchain, build it, play mission a01 flat from the GOG install.
1. **Seated in the cockpit, in the headset.** The XR camera at the cockpit eye; the head replaces the glance keys;
   both eyes; menus and the HUD on a floating panel; the jitter recorder wired in from the first build. Try it in
   the OpenXR Simulator first.
2. **Comfort.** Screen effects off (screen shake, flashes); the world at the right scale; a seated recentre.
3. **Hands and the wheel.** A 3D wheel either hand can grab; throttle and brake on the triggers; the gear stick;
   the Ghost Hand recorder wired in.
4. **A pressable cockpit.** Buttons and switches for weapons, specials, radar, views and the horn; a buzz in the hand.
5. **Graphics for VR.** Sharper panels and textures, and both eyes held at the headset's frame rate.
6. **Getting out of the car.** Walking on the terrain, opening doors, getting back in; a gun in the hand.
7. **New content.** Buildings (map editor), guns, enemies (in the car and on foot), new mechanics.

## If Route A is chosen instead

0. First launch of each program; its menus, keys and how it quits into the game's driving notes.
1. Every address from the public notes checked against our `i76.exe` (md5 9a232dcc) in a disassembler.
2. Split the drawing from the simulation (interpolated poses), as i76-everywhere did.
3. A load-time DLL (`Strlkup.dll`) that draws the scene once per eye and hands each eye to OpenXR.
4. Head pose into the cockpit eye; the wheel as a joystick axis; panel touches as game keys.

# Gold Digger: the boot splash never loads (its .import file is git-ignored)

From `/gd` inside the full scan, 2026-12-02. Shelf: interstate-76 / logs.

## What the logs say

Every start on this PC since the first collected run prints, before any script runs:

```
ERROR: No loader found for resource: res://Assets/boot_splash.png (expected type: unknown)
ERROR: Error loading resource: 'res://Assets/boot_splash.png'.
```

`[measured 2026-12-01]` in `godot.log` (shelf item Workshop-2026-12-01_12-42-54-3beb29), `L5-all3-100.log`,
`L5-all3-200.log` and `godot#T14#.log` (Workshop-2026-12-01_14-31-06-73b54d): every copy has it.

## Why (read from the repo, not run)

- `game/project.godot:15` sets `boot_splash/image="res://Assets/boot_splash.png"`.
- The file is committed (`game/Assets/boot_splash.png`), but `I26-VR/.gitignore:50` ignores `game/Assets/*.import`,
  so its `boot_splash.png.import` exists only where the editor has imported it once. A clone that runs the game
  without an editor import pass has no loader for the PNG, and the splash falls back to the plain `bg_color`.
  `[inferred, strong]`: Godot 4 needs the `.import` file (or the `.godot/imported` cache) to load a texture by `res://`.
- docs/deviations.md (Boot screen row) says the black "PLEASE STAND BY..." splash is shown before any script runs.
  On these runs it was not.

## Proposed board row

- Boot splash: commit `game/Assets/boot_splash.png.import` (drop `game/Assets/*.import` from `.gitignore`, or add a
  `!game/Assets/boot_splash.png.import` exception), or run `godot --headless --import` in the build step. Check: the two
  ERROR lines are gone from `godot.log` on a fresh clone. No game needed to make the change; one start to prove it.

## Already known (not repeated here)

ObjectDisposedException in `VrSession.LongPress` (14:21 run: before cdd71d8 at 14:31), `vr: session stopping` with no
exit, the 0xC0000005 crashes with `logs: []`, `Ground102_Color missing` (tools/fetch-ground.sh not run on this PC).

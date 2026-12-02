# /gs 2026-12-02: `[inferred]` is not one of the eight tags; five I26-VR files past 1,500 lines

For the owning lane (this lane edits nothing). From `/gs` inside the full scan.

## 1. Off-vocabulary tags (gs-scan check 3b, UNDATED bucket)

`[inferred]` reads as a confidence claim but is not one of the eight names, so every tool counts these claims as
untagged. Read each line; when the claim was read from code or files without running, it is `[inferred-static]`; keep
"strong" and any caveat in the prose beside the tag.

- `engine-research/2026-12-01-reader-vr-gpu-projection.md` lines 5, 11, 14, 29, 73, 95, 110, 121: `[inferred]`
- `notes/VR-DESIGN.md:274`: `[inferred, strong]`
- `notes/README.md:5`, `notes/ROADMAP.md:141`, `:145`, `:150`: `[inferred]` (read these: some may be prose about the tag)
- `board/status/interstate-76.md:4` (the board repo, OPEN row "settle the VR quit hang"): `[inferred]`

## 2. Code shape (code-shape-scan, OVER-HARD = past 1,500 lines)

In I26-VR: `game/Scripts/Boot/Main.cs` 3536, `game/Scripts/Shell/NetForms.cs` 2024,
`game/Scripts/Shell/Garage3D/Garage3DScreen.cs` 1976, `src/I76.Sim/Weapons/Combat.cs` 1679,
`game/Scripts/Shell/Shell.cs` 1581; 15 more past 800 lines.

Most of these are upstream I26 files, not the fork's own work. `[hypothesis]`: splitting them would make every merge
from upstream harder, so the likely verdict is `keep: upstream file`. Only a file the fork has grown itself (compare
against the upstream tag the fork is based on) is worth a `fix later` row. No Lua files, so no LUA-LOCALS risk.

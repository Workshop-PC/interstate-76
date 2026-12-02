# I26-VR on this PC: projected VR GPU frame time (reader, 2026-12-01)

Inputs: the flat runs in `~/i26-runs/` (read only), summarised with
`staging/interstate-76/fp_verdict.py` and a least-squares fit of the FrameProfiler's per-pass medians
(`frame-profile-result:` lines, FrameProfiler.cs:176). Tags: `[measured]` = read from those logs; `[inferred-static]` = derived
or assumed. Hardware: i7-3770S, GTX 1660 SUPER, Windows 10, Vulkan, mission t01 in the cockpit, `--hold-throttle`.

## Headline

- **Base VR settings** (vegetation Low, flat clouds, SSAO off, MSAA 2x, mirror High, Draw Distance Far): projected
  **13-19 ms** at Quest 3 default eye buffer x0.7, rising to 20-27 ms at x1.0. **It does not hold 72 Hz.** `[inferred-static]`
- **All three levers** (Draw Distance Original, plants off, mirror off): projected **7-10 ms** at x0.7, **9-12 ms** at
  x0.8 and 12-16 ms at x1.0. That holds 72 Hz at x0.7-x0.8 with the compositor allowance. 90 Hz is reachable only at
  about x0.7. `[inferred-static]`
- The CPU is not the limit at these settings. The CPU parts (nodes + render + setup) were 3.7-4.0 ms with all three
  levers and 5-6 ms on base. `[measured]`

## 1. What the 3D pixel counts really were

The window came up as borderless fullscreen (1920x1082) whatever `--resolution` asked, so the runs' names do not match
their sizes. The smoke layer's log line gives the real 3D render size `[measured]`:

| run | asked | 3D size (smoke layer line) | Mpx used |
|---|---|---|---|
| r2, r4 | 1920x1080 / 1280x720 at 100% | 1920x1080 (both) | 2.08 |
| r1, r3, r5, L1-L4 | 1920x1080 / 1600x900 / desktop at 150% | 2880x1620 | 4.67 |
| L5-all3-100 | desktop 100% | 1920x1080 | 2.08 |
| L5-all3-200 | desktop 200% | 3840x2160 (RenderScale.MaxPixels cap) | 8.29 |
| w1 | 1280x720 window (shell.cfg `resolution`) | no smoke line; assumed 1280x720 | 0.92 `[inferred-static]` |

r2 vs r4, and r1 vs r3, agree within 0.05 ms on gpu.total, which confirms each pair ran at one size `[measured]`.
Some runs started with the GPU already busy (`fp_run: gpu before` 38-85 % on r4, L2, L4, L5-200). Paired runs still
agree, so this is noted, not corrected.

## 2. Measured per-pass medians (ms) `[measured]`

| run | Mpx | gpu.total | vp0 mirror | vp1 main | shadows | depth | opaque | sky (Setup_Sky) | msaa | transp. | prims_k | draws | gpu.total p95 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| w1 base | 0.92 | 9.32 | 3.42 | 5.81 | 1.37 | 0.90 | 4.87 | 1.39 (1.03) | 0.15 | 0.37 | 3124 | 1784 | 10.36 |
| r2 base | 2.08 | 11.70 | 3.15 | 8.52 | 1.28 | 1.03 | 6.52 | 1.47 (1.03) | 0.32 | 0.64 | 2954 | 1227 | 13.66 |
| r1 base | 4.67 | 18.54 | 3.11 | 15.21 | 1.20 | 1.28 | 11.31 | 1.58 (0.96) | 0.72 | 1.28 | 2893 | 1190 | 27.92 |
| r5 full look | 4.67 | 20.51 | 3.32 | 16.99 | 1.31 | 1.63 | 11.75 | 3.09 (0.96) | 0.80 | 1.31 | 2876 | 1215 | 33.28 |
| L1 dd Original | 4.67 | 13.92 | 2.56 | 11.29 | 1.18 | 0.91 | 6.79 | 1.84 | 0.71 | 1.52 | 2406 | 661 | 15.32 |
| L2 plants off | 4.67 | 17.19 | 2.81 | 14.28 | 1.22 | 0.95 | 10.58 | 1.66 | 0.71 | 1.28 | 2485 | 859 | 24.97 |
| L3 mirror off | 4.67 | 14.84 | - | 14.81 | 0.67 | 1.00 | 9.41 | 1.14 (0.55) | 0.71 | 1.25 | 1628 | 805 | 17.59 |
| L5 all3 | 2.08 | 6.06 | - | 6.03 | 0.61 | 0.26 | 2.75 | 0.90 (0.55) | 0.33 | 0.69 | 1073 | 214 | 7.06 |
| L4 all3 | 4.67 | 10.81 | - | 10.77 | 0.61 | 0.37 | 5.52 | 1.19 (0.55) | 0.72 | 1.40 | 1073 | 214 | 11.93 |
| L5 all3 | 8.29 | 17.49 | - | 17.43 | 0.60 | 0.53 | 9.45 | 1.55 (0.57) | 1.24 | 2.37 | 1073 | 214 | 28.31 |

Lever savings at 4.67 Mpx against r1 (18.54): Draw Distance Original -4.6 ms, mirror off -3.7 ms, plants off -1.3 ms,
all three -7.7 ms `[measured]`. The mirror also drew half of the shadow-map and sky-radiance work: with it off, shadows
fall 1.20 -> 0.67 and Setup_Sky 0.96 -> 0.55 `[measured]`. With all three, the p95 spike shrinks from 1.5x the median to
1.1x `[measured]`.

## 3. (a) Fixed part + per-Mpx slope of gpu.total

| config | points | gpu.total fit | R^2, worst residual | main view (vp1) fit |
|---|---|---|---|---|
| base | w1, r2, r4, r1, r3 (0.92-4.67 Mpx) | **6.66 + 2.53 ms/Mpx** | 0.997, 0.33 ms | 3.28 + 2.55/Mpx |
| base without w1 | r2, r4, r1, r3 (2 sizes) | 6.17 + 2.65 ms/Mpx | 1.000 (two sizes only) | 3.00 + 2.62/Mpx |
| all three | L5-100, L4, L5-200 (2.08-8.29 Mpx) | **2.23 + 1.84 ms/Mpx** | 1.000, 0.02 ms | 2.21 + 1.83/Mpx |

All `[measured]` fits. The all-three fit is linear across 2.1-8.3 Mpx, so extrapolating to 9.1 Mpx is short.

Base has two caveats. Its widest point (w1) caught a busier moment (1784 draws, 3.1 M prims vs 1190-1227 draws). Its
two 2-size fits differ by 0.5 ms fixed and 0.1 ms/Mpx slope; both are carried into the ranges.

Per-pass slopes: opaque 1.83 (base) / 1.08 (all three) ms/Mpx, transparent about 0.26, MSAA resolve 0.15, depth 0.11 /
0.04. The opaque pass is most of the per-pixel cost in both `[measured]`.

## 4. (b) Projected VR GPU frame time, Quest 3, Godot multiview

### Model `[inferred-static]`

T = mirror + once-only + G x k + slope x P

- **mirror** (drawn once per frame, not per eye): base 3.1-3.7 ms (vp0 3.1-3.4, and r1 minus L3 = 3.7); all three 0.
- **once-only** (main view shadow maps and sky radiance; Godot renders these once for a multiview frame): about
  1.1-1.3 ms. From L3 and L4: shadows 0.6-0.67 plus Setup_Sky 0.55.
- **G** = the main view's non-pixel work per view: main-view fixed part minus once-only. Base 1.7-2.2 ms, all three
  0.95-1.15 ms.
- **k** = multiview factor on G: 1.0 if the per-view geometry is shared well, up to 2.0 if the vertex work runs per view.
  Then x1.2 for the headset's wider combined view, which brings more objects into view than the flat 73.7 deg vertical
  view. So k = 1.0-2.4.
- **slope** = per-Mpx from section 3, widened -5 % / +10 % for the different content of eye buffers (more cockpit and
  sky in the periphery). Base 2.42-2.88 ms/Mpx, all three 1.74-2.02 ms/Mpx.
- **P** = both eyes' pixels, render scale per axis: Mpx = 2 x (w x s) x (h x s).

Assumed, not tested:
- Same MSAA 2x, same scene and the same lighting.
- No foveated rendering or variable-rate shading.
- The flat run's bilinear supersample downscale (a few tenths of a ms) is ignored.
- The VR HUD/menu panel and Godot's XR blit are not in the model.

### Projected GPU frame time (ms) `[inferred-static]`

| eye buffer | scale | Mpx (both eyes) | base | all three |
|---|---|---|---|---|
| default 1680x1760 | 0.7 | 2.90 | 12.9-18.6 | **7.1-9.8** |
| default 1680x1760 | 0.8 | 3.78 | 15.1-21.1 | **8.6-11.6** |
| default 1680x1760 | 1.0 | 5.91 | 20.2-27.3 | 12.3-15.9 |
| panel 2064x2208 | 0.7 | 4.47 | 16.7-23.1 | 9.8-13.0 |
| panel 2064x2208 | 0.8 | 5.83 | 20.0-27.0 | 12.2-15.8 |
| panel 2064x2208 | 1.0 | 9.11 | 28.0-36.5 | 17.9-22.4 |

These are medians. The p95 adds about 10 % with all three levers and about 50 % on base `[measured ratio, flat]`.

## 5. (c) Against 72 Hz and 90 Hz

With an allowance of 1-2 ms for the compositor and Link (encode, the runtime's own GPU work) `[inferred-static]`, the game's
GPU time must fit in **11.9-12.9 ms at 72 Hz** and **9.1-10.1 ms at 90 Hz**.

| config, eye buffer x scale | 72 Hz | 90 Hz |
|---|---|---|
| base, any scale | no: even the low end at 0.7 (12.9) is at or over the 72 Hz budget | no |
| all three, default x0.7 (7.1-9.8) | yes, with room | mostly: the high end touches the budget |
| all three, default x0.8 (8.6-11.6) | yes | no to borderline |
| all three, default x1.0 (12.3-15.9) | borderline to no | no |
| all three, panel x0.7 (9.8-13.0) | borderline | no |

Meaning `[inferred-static]`:
- On this GPU, 72 Hz needs the cheaper look: Draw Distance Original, plants off, and the mirror off or cheaper. It also
  needs an eye buffer near the Quest 3 default at 0.7-0.8.
- Base settings would run below 72 Hz and lean on reprojection.
- 90 Hz is a stretch goal at about x0.7 at best.
- The CPU (3.7-6 ms flat) is not the side that runs out first.

Next measurements that would narrow the ranges:
- Mirror Low (objects only) at 4.67 Mpx, as a middle ground between High and Off.
- Godot's real multiview cost, measured with the first OpenXR build in the OpenXR Simulator: the G x k term is the
  widest single uncertainty, about +-1-1.5 ms.
- One run without the 60 Hz present cap (see the cap note), so cpu.wall is free to drop below 16.7 ms.

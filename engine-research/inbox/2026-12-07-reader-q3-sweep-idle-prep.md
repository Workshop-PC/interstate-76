# Reader: prep for the q3-sweep-idle run (I26-002, I26-003, I26-009), 2026-12-07

Static reader beside the live /lm session. I26-VR at c64906a. Nothing launched, nothing deployed. Tags say how each
point is known. "Measured" here means read from a file on disk (code, earlier logs, the simulator's logs), not a new run.

## Grep strings

| What | Where | String |
| --- | --- | --- |
| frame rate | console-*-q3-sweep-idle.txt | `^fps-log:` |
| eye buffer + scale | same | `^vr: scale` and `^vr: on` |
| pause holders | same | `^pause:` |
| jitter file | same | `vr: jitter log` / `vr: BeG0nE jitter recorder ready` |
| hitches | same | `^hitch:` / `^stall:` |
| runtime side | %LOCALAPPDATA%/OpenXR-Simulator/openxr_simulator.688.log | `recommended`, `xrCreateSwapchain called`, `xrEndFrame timing avg300` |

## I26-002: frame time

- `[measured: code]` The fps-log comes from SimDriver.cs:450-462 (`LogFrames`, called first thing in `SimDriver._Process`). It prints
  once every 2 s of accumulated frame delta:
  `fps-log: {frames/T:0.0} fps, {ticks/T:0.0} ticks/s (tick {ms:0.0} ms, {Hz:0.0} Hz), frame ms mean {m:0.0} sd {sd:0.0} max {max:0.0}, alpha {a:0.00}`.
  The frame ms figures are Godot's `_Process` delta, the wall time between frames. "ticks" is the 20 Hz sim, not frames.
  The line holds no GPU or work time, so under a cap it shows the cap and nothing else.
- `[measured: code]` SimDriver is pausable. Once the mission-end menu pauses the tree, fps-log lines stop for good. An
  earlier run's "the fps-log stopped for ~30 s" was that pause. In this run expect fps-log only for about the first 50 s.
- `[measured: code]` Eye buffer line: VrScale.cs. The 0.8 is applied by the game, to the size the runtime recommends,
  through OpenXR's RenderTargetSizeMultiplier (Vr.DefaultScale = 0.8; I76_VR_SCALE overrides it).
  Expected: `vr: scale 0.8 by the OpenXR multiplier: eye buffer 1680x1760 -> 1344x1408`. If the multiplier fails, the
  line reads `...: the multiplier did not take (...); the 3D view is scaled instead (Scaling3DScale)`.
- `[measured: simulator log]` The current simulator log (pid 688, 17:18) already shows `1680x1760 recommended` and
  `xrCreateSwapchain called: format=43, size=1344x1408, arraySize=2`. The 0.8 took. The 2026-12-07 runs at 1280x1400 printed
  `eye buffer 1280x1400 -> 1024x1120`.
- `[inferred-static]` The cost model (three cuts, 2.25 ms + 1.84 ms/Mpx, counting both eyes) gives:
  - 1344x1408 x2 = 3.785 Mpx: **9.21 ms**
  - 1680x1760 x2 at 1.0 = 5.914 Mpx: 13.13 ms
  - the earlier 1024x1120 x2 = 2.294 Mpx: 6.47 ms

  The board's "9.2 ms projected" is 1680x1760 after the 0.8 scale (ROADMAP: 7.6 / 9.2 / 13.1 at 0.7 / 0.8 / 1.0 all
  reproduce). The model is flat, mono GPU time. It leaves out multiview's second-eye geometry (guessed at 1-2 ms) and the
  simulator's own cost (below).

## The 60 fps cap

- `[measured]` Earlier 2026-12-07 fps-log lines at 1024x1120 sit on `frame ms mean 16.7 sd 0.0 max 16.7`, a pacing clock
  rather than a load. The GTX 1660 SUPER drives a 1920x1080 display at 60 Hz (WMI). The game prints `refresh 0 Hz of []`:
  the simulator reports no display refresh rate.
- `[measured: code]` In VR the game asks for no cap. Vr.Start sets `WindowSetVsyncMode(Disabled)` and `Engine.MaxFps = 0`.
  `FrameLimiter.Apply` and `ForBuild` return early in VR. shell.cfg [port] has `vsync=false` and `max_fps=0`. project.godot
  sets no vsync, so the window starts with the default Enabled until Vr.Start runs. No log has a Godot "V-Sync ... falling
  back" line.
- `[inferred]` The simulator's xrWaitFrame at its 90 target (settings preview_fps 90; runtime_status.json says
  target_fps 90, frame_time_ms 11.1, which reads like the setting and not a measurement) would give 90 or 45 fps, not a
  flat 60.
- `[measured]` The simulator spends 6.2-9.6 ms per xrEndFrame, almost all of it `detectPaint`, the preview mirror: 12-07
  logs at 1024x1120, and 6.6-8.9 ms in the current run.
- `[hypothesis]` Most likely, a present waiting on the 60 Hz monitor paces the frames: Godot's own desktop-window present
  (driver-forced VSync or the DWM) or the simulator's preview present inside xrEndFrame. Two things point there. The flat
  12-01 run, with no OpenXR at all, sat on 16.67 ms too. And a uniform wait for vblank averages half a refresh, 8.3 ms,
  which matches detectPaint.
- To tell the two apart: set the simulator's Tools -> Mirror Rate to Off (the README says the runtime then costs about
  nothing).
  - If fps goes above 60, the preview was the pacer.
  - If it stays at 60, the pacer is Godot's window or the driver. Check NVIDIA Control Panel -> Vertical sync next.
- Reading a log line:
  - Paced by a clock: mean exactly 16.7 (or 11.1 for 90 Hz), sd 0.0-0.3, max near the mean.
  - GPU-bound: mean above the period with sd > 0, or, under FIFO vsync, frames quantised to 33.3 ms (max 33.3, fps
    between 30 and 60).
- Frame time that does not depend on the cap: only FrameProfiler (`I76_FRAME_PROFILE=1`, exported before
  `bash vr_sim_run.sh`, because the script inherits the environment). It prints `frame-profile:` every 60 frames and
  `frame-profile-result:` at quit, with gpu.viewport, cpu.render and cpu.nodes measured before the wait.
  - Per-pass gpu.total needs Godot's `--gpu-profile`, which vr_sim_run.sh cannot pass (extra arguments go after `--`).
  - Whether gpu.viewport covers the XR multiview render: `[hypothesis]` yes.
  - This run started without it (the jitter file is from 17:17).

## I26-009: pause log

- `[measured: code]` MainPauseWatch.cs, wired at Main.cs:1066 (`AddChild(new PauseWatch ...)`, ProcessMode Always). It has
  three lines:
  - `pause: the game is paused as the mission starts (...)`
  - `pause: the game is paused at frame N (...)`
  - `pause: the game runs again at frame N, after X ms and F frames paused (...)`

  The bracket holds `open: ` followed by the holders, joined with ", ":
  - `the mission-end menu: <message or "no message">[, cheated]`
  - else `the Esc menu`
  - `the map or notepad`
  - `the Developer panel`
  - `the Pause key`
  - `a movie`
  - `the loading card`
  - `the mission has ended`

  With none open it prints `none of the known holders is open: the briefing, the effects warm-up, a mission-start step, or
  a pause not listed in MainPauseWatch.cs`.
- `[measured: earlier logs]` The mission-end menu is a holder (`_menu.End`). Runs 3, follow and follow2 today printed
  exactly `pause: the game is paused at frame 3092 (open: the mission-end menu: See, you have to keep up with Taurus,
  otherwise you lose him.)`, at frames 3092, 3150 and 4301.
  - Expected this run: the same line. At 60 fps it comes near frame 3100 (about 51 s); at another frame rate the frame number scales.
  - No "runs again" line follows while the menu stays up.
- `[inferred-static]` Every run also prints a frame 0 to frame 1 pair: `paused ... (open: the loading card)`, then
  `runs again ... after ~900 ms ... (none of the known holders ...)`. That is the loading card's fade-out. Main.cs:461-470
  unpauses before `_loading = false` is set, and the watch looks one frame later. It is harmless, not an unknown pause site.

## I26-003: jitter

- `[measured: code]` JitterLog.cs, a port of BeG0nE's jitterlog.h, is wired by VrRecorders.Start from Vr.Start.
  - It is always on in a VR session: no env var or switch. It turns on at OpenXR session begun or focused and off at session stopping.
  - It writes `%LOCALAPPDATA%\BeG0nE\jitter\I26-VR_<yyyymmdd-hhmmss>.jl`.
  - This run's file is `I26-VR_20261207-171726.jl` `[measured: 1.65 MB at 17:19, growing]`.
  - When the session ends, the rider moves it to `done\` and files a report.
- `[measured: code]` What the checker (begone/camera-jitter/jitter_log_check.py) reads:
  - Streams: P (pose read, on SceneTree.ProcessFrame), C (camera written, VrRecorders._Process at max priority),
    F (picture out, RenderingServer.FramePostDraw), L/R hands, M marks.
  - Verdicts are per 1-s window while head yaw moves at least 4 deg/s. JITTER is 20% or more of pictures with a held
    camera; turns over 300 deg/s are taken as the headset off the head.
  - If camera-held is within 0.10 of pose-repeated, the pose itself stepped. Pose-repeated of 15% or more is a stale pose.
  - It needs at least 2 turning seconds and 20 pictures a second.
  - A game fault shows as camera-held well above pose-repeated.
- `[measured: doc]` Background (2026-12-02-reader-jitter-path.md): nothing between pose and camera holds a value. The 12-02
  JITTER seconds were set-angle steps and a recentre in the simulator's pose. The 7-10% pose repeats are probably the
  simulator's.

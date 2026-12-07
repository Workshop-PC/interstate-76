# Reader: quit-fix run (I26-001), I26-VR 4bcf42e, 2026-12-07

Reader for the live /lm session. Tags: [measured] means seen in a file (the line is quoted). [inferred] means reasoning.
Logs are in %APPDATA%\I26\logs. Run 1's godot.log is kept only as Godot's own rotated copy, `godot2026-12-07T12.54.23.log`
(byte-identical to the copy taken at the time). The name `godot-lm-20261207-run1-title-close.log` does not exist in that folder.

## Part A: what godot-mcp-runtime `run_project {attach:true}` writes (source: ~/Tools/godot-mcp-runtime/src/src)

- Entry: `GodotRunner.startAttached` (utils/godot-runner.ts:1574-1640). Port = the `bridgePort` argument, or `findFreePort()`
  (utils/bridge-protocol.ts:179, an OS-chosen free port on 127.0.0.1). Token = `randomBytes(16).toString('hex')`
  (godot-runner.ts:320 and 1625). Then it calls `BridgeManager.inject(projectPath, port, token)`.
- `commitInject` (utils/bridge-manager.ts:325-369) writes, in this order:
  1. `<project>/.mcp/.gdignore`, empty (bridge-manager.ts:845-854)
  2. `<project>/.mcp/godot-runtime/bridge/owners/<pid>-<instanceId>.json`, holding pid, hostname, mode "attached", port and token (bridge-manager.ts:336-347)
  3. `<project>/.mcp/godot-runtime/bridge/mcp_bridge.gd`: the template src/scripts/mcp_bridge.gd with two lines rewritten:
     `const PORT := <port>  # MCP_BRIDGE_PORT_BAKED` (template line 54) and `const SESSION_TOKEN_BAKED := "<32 hex>"`
     (line 56). Regexes at bridge-manager.ts:85-96; rendering at 527-560.
  4. `.gitignore` in the project folder (game/, not the repo root): appends `.mcp/`, or creates the file with that one line
     (bridge-manager.ts:856-871). [measured] game/.gitignore was created, 6 bytes, `.mcp/`.
  5. project.godot: `McpBridge="*res://.mcp/godot-runtime/bridge/mcp_bridge.gd"` (format at utils/autoload-ini.ts:126-128,
     path at utils/artifact-paths.ts:37-38). It goes under the last `[autoload]` section. If there is none, it appends a blank
     line, `[autoload]` and the entry, using the file's own EOL (autoload-ini.ts:193-229). [measured] git diff showed exactly
     `+` (blank), `+[autoload]`, `+McpBridge="*res://.mcp/godot-runtime/bridge/mcp_bridge.gd"` at the end of game/project.godot, with LF endings.
- `stop_project` on an attached session (godot-runner.ts:1828-1842) sends `shutdown` to the bridge. If the bridge does not
  answer, it goes on anyway: `BridgeManager.cleanup` (bridge-manager.ts:417-462) then `removeBridgeArtifacts` (710-776).
  This removes the McpBridge line, the `[autoload]` header it created and the blank line before it (autoload-ini.ts:249-294),
  then mcp_bridge.gd, its .uid, owners/ and bridge/.
  It NEVER removes .gitignore, `.mcp/.gdignore` or `.mcp/godot-runtime/screenshots/` (doc comment at bridge-manager.ts:709).
  [measured] project.godot came back byte-identical at 12:55:49 (4183 bytes, empty `git diff`). The leftovers were
  game/.gitignore, game/.mcp/.gdignore and 2 screenshot PNGs from 12:52:53. The Tester has since deleted them, and `git status` is clean.
- Why the autoload stayed after the game quit [inferred, from source]: an attached session has no watcher. The disconnect is
  noticed only when a non-`ping` runtime command fails (`sendCommandWithReconnect`, godot-runner.ts:2378+, then
  `clearAttachedSession` at 1512). Until then the session is listed as live and the bridge entry stays.
  The README (line 69, "cleans itself up ... when the bridge connection drops") overstates this.
- C# / Godot 4.7.2 .NET: nothing failed. [measured] `McpBridge: Listening on TCP port 64656` (run 1) and `64722` (run 2).
  The bridge is a GDScript `extends Node` autoload: process_mode ALWAYS, a 127.0.0.1 TCPServer polled in `_process`. It does
  not touch AutoAcceptQuit or any notification. The game's C# never walks root's children (grep) and only uses
  ReloadCurrentScene, which keeps autoloads. Side effect at every quit: [measured]
  `WARNING: McpBridge: removed from tree without shutdown - bridge connection will be lost` (mcp_bridge.gd:1989), then `McpBridge: Stopped`.
  [measured] Run 1's screenshot was 3428 bytes. [inferred] It is probably a near-empty desktop mirror ("mirror at most 0").

## xrCreateInstance errors at start

- [measured] All 5 consoles of 2026-12-01 in ~/i26-runs (lm-fix, lm-short, lm-short2, lm-vr1, lm-vr2) and both runs today start
  with `Error [GENERAL | xrCreateInstance | OpenXR-Loader] : LoaderInstance::CreateInstance chained CreateInstance call failed`
  and `... xrCreateInstance failed`, followed by `OpenXR: Created instance for OpenXR 1.0.54`.
  No console from 2026-12-02 exists. The godot*.log files never hold these lines: the loader writes to stderr itself, and
  the game's log starts at `I26 dev`.
- [measured] The Godot 4.7.2 mono exe contains the strings `OpenXR: Falling back to OpenXR 1.0`,
  `XR_ERROR_API_VERSION_UNSUPPORTED` and `xr/openxr/target_api_version`. [inferred] Godot asks for the newer API version
  (1.1) first. The simulator runtime (1.0.34) refuses it, and the loader prints the two errors. Godot then retries with
  1.0, which succeeds. This is a version fallback, not an extension-list fallback. The "Falling back" line is not printed in
  a normal run (probably verbose only). The errors are harmless. Setting the project's target API version to 1.0 would silence them.

## Run 1: close by the title bar (console-20261207-125145-run1-title-close.txt)

The game prints no per-line time. Times come from 10 s polls, file mtimes and the runner's own lines.
- [measured] In order: `quit: window close request`, then `exit watchdog: armed at the quit request (the process is ended if it is not out in 35 s)`,
  then the McpBridge warning, `McpBridge: Stopped`, `ERROR: 1 RID allocations of type 'N9OpenXRAPI18InteractionProfileE' were leaked at exit.`,
  `ERROR: Attempt to disconnect a nonexistent connection from '<OpenXRSpatialEntityExtension#...>' ... spatial_discovery_recommended`,
  and `# vr_sim_run: exit code 0 (0x00000000) after 111 s`.
- [measured] Absent: the watchdog's `still not out ... ending the process`, every `vr: session ...` line, and any C# exception.
- [measured] Timing: launched 12:51:45 + 111 s puts the exit at 12:53:36. godot.log's last write was 12:53:35.85 and the
  console's 12:53:36.79. The quit lines were first seen at the 12:53:38 poll. The watchdog never fired, so the exit took well under 35 s.
- [measured] FPS: 26 fps-log lines, settling at 59.5-60.0 fps (vsync 60 on the desktop; the simulator paces nothing). The last one was
  `fps-log: 60.0 fps, ... frame ms mean 16.7 sd 0.1 max 17.5`. No fps-log line was written from about 12:53:01 (godot.log
  mtime then) until the quit at about 12:53:35. [inferred] Either SimDriver did not process for about 30 s before the close,
  or the frame loop was held. The cause is not found: the game has no pause on focus loss. Worth checking against what the Tester did then.
- [measured] Engine errors, run 1 and run 2: no `SCRIPT ERROR`, no C# exception. Only the 2 OpenXR teardown ERRORs above
  and the loader errors at start.

## Run 2: close the simulator's preview (console-20261207-125421-run2-preview-close.txt)

- [measured] In order, all in one block: `vr: session stopping`,
  `vr: session stopped with no quit asked: frames held to 30 a second until it begins again or the runtime says exiting`,
  `vr: instance exiting with no quit asked: the runtime has ended VR, quitting`,
  `exit watchdog: armed at the quit request (the process is ended if it is not out in 35 s)`, the McpBridge warning and Stopped,
  the same 2 OpenXR ERRORs, and `# vr_sim_run: exit code 0 (0x00000000) after 45 s`.
- [measured] Absent: `vr: session idle ...`, `session loss pending`, `(a quit is under way)`, the watchdog's ending line, and `quit: window close request`.
- [measured] Timing: the session-stopping block was not yet there at the 12:55:03 poll. It was there at 12:55:13.
  godot.log's last write was 12:55:05.60. Exit was at 12:54:21 + 45 s = 12:55:06, and the console's last write 12:55:06.35. With the Tester's
  preview close at 12:55:05, the time from `vr: session stopping` to process exit is about 1 s (bounded: under 3.3 s).
- [measured] FPS before the stop: `fps-log: 59.8 fps, 19.9 ticks/s ... frame ms mean 16.7 sd 0.3 max 18.1, alpha 0.62`
  (the last of 10; 57-60 fps from the third line on). After the stop: none. The quit followed within the same burst, before
  the 2 s fps-log window closed. [inferred] So check 7 can neither confirm nor disprove the 30-a-second hold. The ~450 fps
  failure did not happen because the process left at once. To measure the hold, a runtime that stops the session without
  sending EXITING is needed (or a simulator option to delay EXITING).
- Why `vr: session idle` did not print [inferred, from VrSession.cs:88-94]: that line is logged only from `_Process`,
  on a frame where `_stopped && !_idleSaid && Vr.Xr.GetSessionState() == Idle`. Godot has no IDLE signal. The simulator
  pushes STOPPING, IDLE and EXITING together (Tester: simulator log). Godot drains its event queue in one poll, so the
  state is already EXITING (not IDLE) by the next `_Process`. RuntimeEnds has also already called QuitWhenDone. IDLE never
  existed at a frame boundary.
  This is expected with this simulator, not a fault. The line can only appear when a runtime lingers in IDLE for at least a frame.

## Verdict for I26-001 [inferred]
(1) Title close: passes. The quit line comes first, the watchdog is armed at 35 s, and the clean exit 0 is well inside it.
(2) Preview close: passes as a clean quit. STOPPING is handled, then EXITING quits in about 1 s with exit 0.
The 30-a-second hold line printed, but its FPS effect was not measurable in this run.
(3) Yes: the simulator sends EXITING (`vr: instance exiting with no quit asked`).

## Addendum: the run-1 fps-log gap (about 12:53:05 to the quit at about 12:53:35)

Answer: (b). Frames ran, but SimDriver._Process stopped being called, almost certainly because the SceneTree was paused.
(a) and (c) do not fit.
- [measured] godot.log was 5503 bytes at its 12:53:01.09 mtime, which is exactly its first 64 lines. fps-log lines 65 and 66
  came later, before the 12:53:17 poll. So the last fps-log line was written at about 12:53:03-05, at least 10 s after the 12:52:53 screenshot.
- (c) ruled out [measured + code]: frames and fps-log went on after the screenshot. The bridge's screenshot is a one-off wait
  for one drawn frame (mcp_bridge.gd:493-560, force_draw), and nothing in it holds the loop.
- (a) ruled out:
  - [measured, Tester] WM_NULL answered in 10 ms or less, and the game held GPU 55-59 %.
  - [code] The bridge serves get_ui_elements only from its own `_process` (mcp_bridge.gd:295-322, 474), so its answer at about 12:53:2x needs a running main loop.
  - [code] The "60 fps" label is FpsOverlay (Ui/FrameStats.cs:51-99), which is ProcessMode Always and measures real time every 0.5 s, so it reads true frames even with the tree paused.
  - [measured] The Collector's IsHungAppWindow "stopped answering" from 12:52:38 covers 30 s in which fps-log was still printing, so that flag is a false alarm.
- (b), but not buffering and not a condition inside LogFrames:
  - [code] godot.log is written by LogFile.ForcedLogger with `AutoFlush = true` (Boot/LogFile.cs:47).
  - [measured] No backlog of fps lines came out at the exit.
  - [code] `LogFrames` is the first call in `SimDriver._Process` (Sim/SimDriver.cs:462-464). It depends only on 2 s of summed delta: no alpha, focus or window condition.
  - [inferred] So `_Process` was not called. SimDriver has the default (inherited, pausable) process mode under Main.
  - [measured, Collector] CPU fell from about 60 % to about 40 % around t=85 (about 12:53:10) while the GPU held. That fits the sim stopping while drawing went on.
- What pauses the tree with no log line [code, Boot/Main.cs and Boot/MainDev.cs]:
  - OpenMenu (line 581): Esc, or the end menu for a failed mission at line 3500. A t01 failure while nobody drives is plausible.
  - TogglePause (2965): the Pause key.
  - OpenPicture (645): the map or notepad.
  - OpenDevPanel (MainDev.cs:35): F2 or `.
  - Which one it was is not settled by the code. The get_ui_elements answer would tell: CanvasLayer "EscapeMenu" (layer 50), "MissionPicture" (40) or "DevPanel" (45) under Main.
- What a run would need to log: one line at every `GetTree().Paused` change, saying who changed it and why (end menu with the script
  result, Esc menu, Pause key, picture, dev panel). Optionally an Always-mode fps line that also prints `GetTree().Paused`.

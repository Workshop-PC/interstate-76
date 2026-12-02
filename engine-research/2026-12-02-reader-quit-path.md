# Reader: the VR quit "hang", what the code does, and a staged fix

From the reader of `/lm` 2026-12-02 (nothing launched). Code: I26-VR e3ac301. Godot: the 4.7.2-stable sources of
`modules/openxr/openxr_api.cpp`, `openxr_interface.cpp`, `platform/windows/display_server_windows.cpp`,
`scene/main/window.cpp`, `scene/main/scene_tree.cpp`, `main/main.cpp` (read from the public repository at that tag), and
the installed GodotSharp.xml for the signals C# can reach.

## (a) WM_CLOSE to the game's own window

`[inferred-static]`
1. `display_server_windows.cpp:5849-5855`: WM_CLOSE sends WINDOW_EVENT_CLOSE_REQUEST.
2. `window.cpp:906-911`: NOTIFICATION_WM_CLOSE_REQUEST goes to every node, then `close_requested` fires.
3. `scene_tree.cpp:893-897`: the tree quits on its own only if auto-accept-quit is on. `ExitWatchdog.cs:69` turns it off.
4. `ExitWatchdog.cs:101-104`: `EngineThreads.QuitWhenDone(tree)`.
5. `EngineThreads.cs:51-66`: waits up to 20 s for our resource threads, with frames still running, then `tree.Quit(code)`.
6. When the SceneTree is finalized, `ExitWatchdog._ExitTree` (`:108-112`) runs `DrainAtExit` and then `StartWatch`.
7. The watch thread (`:122-139`) sleeps, then after 15 s calls `Exit`, which is `[DllImport("libc.so.6")] _exit` (`:158`).
   On Windows that call throws DllNotFoundException on a background thread. `[hypothesis]`: .NET then tears the process
   down as an unhandled exception, a crash code instead of a clean end.
8. Gap: nothing watches between the request and the main loop's end. If the quit stalls before the loop ends, nothing
   ends it.

This path is what the 1 s exit in the first run took (section 12).

## (b) The session goes STOPPING with no quit asked

`[inferred-static]`
1. `openxr_api.cpp:2106` leads to `on_state_stopping` (`:1515-1537`). It emits `session_stopping`, calls **xrEndSession
   itself** and sets `running = false`.
2. LOSS_PENDING (`:1540`) and EXITING (`:1554`) only emit `session_loss_pending` and `instance_exiting`. IDLE (`:1432`)
   emits nothing.
3. An instance-loss event only returns false from `poll_events` (`:2072-2079`, whose TODO says "We should queue exiting
   Godot"). Godot never quits on its own.
4. C# can reach `SessionStopping`, `SessionLossPending`, `InstanceExiting` and `GetSessionState()` (GodotSharp.xml).
   **There is no `session_end` signal in 4.7.2.**
5. The game handles only `SessionStopping`, by logging (`VrSession.cs:42`, `VrRecorders.cs:47`). Nothing else listens.
   So no quit is called, and the process lives on. That matches both runs.

**Why ~450 fps:** `OpenXRAPI::process` (`:2343-2352`) returns before `xrWaitFrame` once `running` is false. xrWaitFrame is
the only thing pacing a VR run: `Vr.cs:64-65` turns off VSync and sets `Engine.MaxFps = 0`, and `FrameLimiter.cs:39,49`
return in VR. `main.cpp:5178` `add_frame_delay` then has no cap to apply. The frames run as fast as the CPU and GPU go.
`[inferred-static]`

This fits section 12's reading: the close went to the simulator's preview window, a window in the same process. The
simulator pushed STOPPING, and the game's window never got a close. `[inferred, strong]`, unchanged.

## The staged fix

Staging, `interstate-76/quitfix/`:
- `quitfix.patch` is against HEAD e3ac301.
- `quitfix-on-live-tree.patch` is the same change on top of the live clone's uncommitted line at `ExitWatchdog.cs:103`.
  `git apply --check` passes on the live tree.

**Build:** `[compile-verified 2026-12-02]` 0 errors, no warnings in the changed files. Built with `dotnet build
game/I76.Game.csproj` in a throwaway worktree, for each patch. The worktree has been removed.

1. **The watchdog ends a stuck quit on Windows.**
   - It is armed from `EngineThreads.QuitWhenDone`, which now sets `ExitWatchdog.ExitCode` first.
   - The deadline is the 20 s thread wait plus 15 s. The main loop's end brings it nearer, to 15 s from then, as before.
   - It ends through `EngineThreads.End` (now internal), which already does `TerminateProcess` on Windows. That is a
     kernel32 P/Invoke, but **not ExitProcess and not Environment.Exit**. Both of those run teardown: .NET's ProcessExit
     handlers, then every DLL's DLL_PROCESS_DETACH, including the OpenXR runtime's and the GPU driver's, under the loader
     lock. A hang in that teardown is exactly what a watchdog must get past. TerminateProcess is Windows' `_exit`.
   - The Wayland nudge is still gated to after the main loop's end or SIGTERM, so Linux behaves as before.
   - The libc `_exit` import is gone. macOS is still skipped, as before.
2. **Leaving VR is a clean quit, not a flat fallback.**
   - Why not flat: `Vr.On` is fixed for the run (`Vr.cs:7`). The cockpit camera is the XR camera, and no 2D layer is set
     up for a flat window. Notes: sections 1 and 12.
   - On `InstanceExiting` or `SessionLossPending` with no quit under way, the game calls `EngineThreads.QuitWhenDone`.
     This is the close button's path (no `Trip.Save`, like the close button).
   - On `SessionStopping` with no quit under way, it does not quit. Frames are held to 30 a second until `SessionBegun`
     again (then `MaxFps = 0`). The OpenXR spec's next word after STOPPING is READY or EXITING, and on a headset STOPPING
     can be a pause. `[hypothesis]` that this holds for every runtime the fork will meet.
   - The first time `GetSessionState()` reads Idle after a stop, it logs that once.

**New log lines (exact):**
- `quit: window close request`
- `exit watchdog: armed at the quit request (the process is ended if it is not out in 35 s)`
- `exit watchdog: still not out N ms after the watch began; ending the process (exit code C)`. This one goes to stderr
  only, not to godot.log.
- `vr: session stopped with no quit asked: frames held to 30 a second until it begins again or the runtime says exiting`
- `vr: session idle (ended at the stop; waiting for the runtime to begin it again or say exiting)`
- `vr: session begun again after a stop: frames paced by OpenXR again`
- `vr: instance exiting with no quit asked: the runtime has ended VR, quitting`, and the same for `session loss pending`
- `vr: <why> (a quit is under way)`

## Open

`[hypothesis]` Does the simulator send EXITING after its preview window closes? If it does, the patched game quits by
itself. If not, it idles at 30 fps until its own window is closed. The next run's log settles it.

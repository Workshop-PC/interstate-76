# Live checker: proving the live tools are ENGAGED during an /lm run (design, 2026-12-01)

Written by the static reader helper during the interstate-76 /lm run. This is a design only. Nothing in
Lanes was changed, and the State-o-matiC diff below has **not** been applied.

How each claim is tagged:
- **[read]**: seen in code or in data on this PC.
- **[inferred]**: my own reading, not yet checked.

Lanes paths are relative to `~/.claude/plugins/cache/lanes-plugin/lanes/0.125.2/`.

## 0. Why: what today's run shows [read]

The first launch was at 14:12:34, using `godot_console.exe --path game --xr-mode on -- --install ... --log`.

- **The Collector did its job.** It recorded both processes:
  - the console wrapper, pid 23364, 100 s;
  - the main exe, pid 22708, 99 s;
  - both ended `crashed` with `exit_code 0xC0000005`, `vr=false` (flat), and **`logs: []`**.
- **The I26 log was never written.** `~/AppData/Roaming/I26/logs/godot.log` was last modified at 12:09.
- **Nobody heard any of it.** The evidence only reached a ledger, plus a shelf that Gold Digger reads later.

A checker running alongside the game would have said, within seconds:
- `DIALOG` (the ".NET assemblies not found" box);
- `LOG not started`;
- at the end, `ENDED crashed 0xC0000005`.

The data exists. What is missing is something that says it out loud while the run is up.

Two of my earlier predictions are now confirmed by this run [read]:
- one launch through `godot_console` gives **two** Collector runs;
- the wrapper passes on the child's exit code.

## 1. Which tools should be live during an /lm run, and the evidence that each is working now

| # | Tool / check | What proves it is engaged right now | Failure line it prints | Cost |
|---|---|---|---|---|
| 1 | **Game process** | The game's pid(s) are alive. They are found the way the Collector finds them: exe under `game_dir.<p>` / `collect_dir.<p>` (`collector.games()`, `collector.under()`) and created after arming minus 60 s. Follow children too: the console wrapper starts the real exe [read: the wrapper imports CreateProcessW/CreateJobObjectW]. | `GAME FAIL no process of interstate-76 started within 60 s of arming` / `GAME INFO ended pid 22708` | psutil scan once at arming, then `pid_exists` every 2 s: ~0 |
| 2 | **Dialog watch** (the gap today) | A visible top-level window of a game pid with class `#32770`, or a `WerFault.exe` whose command line holds `-p <pid>` [WerFault argument inferred]. Its title is read, plus the text of its `Static` children. | `DIALOG FAIL pid 22708 "<title>": <text>` | one EnumWindows every 2 s: about 1 ms |
| 3 | **Hung window** | `IsHungAppWindow` + `SendMessageTimeout(WM_NULL, 1000 ms)` on the main window: the same test as `mom_window.hung` [read]. Called a hang only after 10 s, the Collector's `HUNG_MIN_S` [read]. | `HUNG FAIL main window not answering for 12 s` | 1 message every 2 s: ~0 |
| 4 | **BeG0nE rider** | `%LOCALAPPDATA%\BeG0nE\ride.pid` names a live process whose command line has `rider.py run`, and `ride-state.json` `at` is under 30 s old. The rider writes it every 5 s pass [read: `one_pass` -> `write_state`, `POLL_S=5`]. | `RIDER FAIL ride-state.json is 95 s old: the rider is down; nothing is being collected` | 2 file reads every 10 s |
| 5 | **Collector** | All three must hold within 30 s of the pid's start: (a) `ride.log` has `collector: COLLECTING <game>: <exe> (pid N)` for **this** pid; (b) a staged `%LOCALAPPDATA%\BeG0nE\collector\<game>\*\run.json` with that `pid` and an empty `end`; (c) its `samples.tsv` mtime keeps moving, a row every ~5 s. The grace is 30 s because discovery runs only every 15 s on a 5 s pass [read]. At the end it waits up to 25 s for `ENDED`/`SHELVED` for that pid and echoes the verdict. | `COLLECTOR FAIL pid 22708 not collected 30 s after start (collector off? game not under game_dir/collect_dir?)` / `COLLECTOR WARN samples.tsv for pid 22708 not written for 20 s` / `COLLECTOR INFO ENDED crashed 0xC0000005 after 99 s, shelved` | stat + tail of ride.log every 10 s |
| 6 | **Game's own log growing** | A file matching the project's Gold Digger sources (`<GD>/<project>/SOURCES-<pc>.txt`, e.g. `~/AppData/Roaming/I26/logs/*.log`) has mtime ≥ launch within 30 s, and later keeps changing. The size check is a WARN, because a quiet game is allowed. | `LOG FAIL no file of SOURCES changed since launch (newest godot.log 12:09)` / `LOG WARN godot.log silent for 120 s` | glob + stat every 10 s |
| 7 | **Gold Digger sources configured** | Checked once at arming: the SOURCES file exists and each glob matches ≥1 file. | `GD WARN interstate-76 has no SOURCES-Workshop.txt: this run's logs will not be shelved` | once |
| 8 | **State-o-matiC, run on a timer** | `state_o_matic.py watch <exe> --exe <exe>` every 60 s, plus at once when a check fails. Prints only verdict *changes* and the bad verdicts: `frozen`, `minimised`, `dialog` (after the patch in section 3). Skipped while a DIALOG is already open. | `STATE FAIL frozen: <why>` / `STATE INFO menu or loading screen -> moving` | ~2–3 s of 6 small captures per minute: the only check with a real cost |
| 9 | **BeG0nE recorders** (jitter `.jl`, ghost-hand) | Only where wired (`tool.json` `log_dir` + `log_ext` [read]). A file in `%LOCALAPPDATA%\BeG0nE\<log_dir>\*<ext>` newer than launch within 30 s of the VR session starting. Not wired in I26 yet (VR-DESIGN.md section 7 plans `JitterLog.cs`/`GhostHand.cs` [read]), so by default it prints one INFO line at arming. | `JITTER FAIL wired but no .jl written 30 s after VR on` / `JITTER INFO not wired for interstate-76` | glob every 10 s |
| 10 | **OBS + recording guard** | Only when `begone_record = on` [read: on] **and** `%LOCALAPPDATA%\obs-rec-state.json` says recording. Checks that the guard is not tripped (`%LOCALAPPDATA%\obs-recording-guard.stop`) and, after the game ends, that recording stops within 30 s. That is the 2026-11-24 runaway recording (50 GB, C: full). | `OBS FAIL still recording 30 s after the game ended` / `OBS WARN guard stop marker present: recording refused` | 2 stats every 10 s, only while recording |
| 11 | **VR label** (I26-specific note) | When the game's environment has `XR_RUNTIME_JSON`, the Collector will still say `flat`. Godot links the OpenXR loader in, so no `openxr_loader.dll` [read in run.json: `vr_dll=false`; reason inferred]. Printed once as INFO so nobody reads `flat` as "XR did not start". | `COLLECTOR INFO Godot run will be labelled flat even in XR (loader linked in)` | once |

**Out of scope:** a frozen/idle *picture* is State-o-matiC's job (row 8). Frame times and poses still need the
mod's own recorders.

## 2. How it runs

- **File:** `tools/livecheck.py`, about 250 lines. It is pure stdlib, plus `psutil` and `ctypes`, which the rider already uses. It reuses `begone/collector.py` (`games`, `under`, `pending`, `LOCAL`), `gd.py` (`root`, `sources`, `expand`, `pc_name`), and `menu-o-matic/mom_window.py` (`hung`, plus the new `windows_of_pid` / `dialog_text` below).
- **Command:** `python tools/livecheck.py watch <project> [--pid N] [--exe NAME] [--state-every 60] [--expect jitter,obs]`.
  - Without `--pid` it waits up to 60 s for the first new process the Collector would count as `<project>`, and follows its children.
- **Output:** one line per event on stdout, line-buffered (`sys.stdout.reconfigure(line_buffering=True)` and `flush=True`). Lines look like `LIVE 14:12:52 DIALOG FAIL pid 22708 "...": ...`.
  - A line is printed only on a **change** of state, so the stream stays quiet when all is well.
  - One `LIVE ... ARMED ok: game pid 22708 (+wrapper 23364), rider up, collector on, log source 2 globs` at the start.
  - One `ENGAGED` line once checks 4–6 have all passed.
  - An optional `--heartbeat 300` prints "all N checks ok" now and then.
  - This shape works with Claude Code's Monitor tool, which turns each stdout line into one event.
- **End:** when every game pid has gone, it waits up to 25 s for the Collector's `ENDED`/`SHELVED` lines for those pids, then prints one `LIVE ... DONE` line. Example: `DONE crashed 0xC0000005 99 s, 0 logs, shelved; 2 FAIL during run`. It exits 1 if any FAIL happened, else 0.
- **Never** sends keys, focuses the game, attaches to it, or writes anything except stdout. State-o-matiC is called without `--poke`.
- **Where it hooks into `/lm`** (`commands/lm.md` section 5, right after "Launch it yourself"): a new bullet along these lines:
  > **Arm the live checker the moment the app is launched** (`features.py is-on livecheck`): start
  > `python "${CLAUDE_PLUGIN_ROOT}/tools/livecheck.py" watch <project>` under the Monitor tool. Every `FAIL` line is
  > handled before anything else: a `DIALOG` is read and answered or the run closed; a `COLLECTOR`/`RIDER` fail is fixed
  > before the next launch, because that run's data is not being kept.
- **Also:** a `livecheck` entry in `tools/features.py` (on by default), and `tools/tests/livecheck_test.py`. The tests feed fake `ride-state.json` / `ride.log` / staging folders through `LANES_COLLECTOR_DIR` (which `collector.py` already honours [read]) and assert the FAIL lines.
- **Config:** optional `livecheck_expect.<project> = jitter, obs` in lanes.conf for recorders a project has wired. Everything else is on by default.

## 3. Proposed State-o-matiC patch: a game-owned dialog becomes its own verdict (NOT applied)

**The fault [read]:**
- `observe()` checks only minimised, then hung, then pictures.
- A MessageBox pumps its own messages, so the window answers and `hung()` is False.
- The picture is still, so `judge()` returns `still`.

**The fix:**
- Before anything else, look for a `#32770` window of the same pid and return `dialog` with its title and text.
- The choice is kept as a pure function in `mom_state.py`, so it can be tested offline.

[inferred] Godot's early `OS::alert` calls `MessageBoxW` with no owner window. So the patch matches by **pid + class**, not by owner.

A Task Dialog also uses class `#32770`, but its text sits in a `DirectUIHWND`. In that case only the title is read, and `text` is empty.

```diff
--- a/tools/menu-o-matic/mom_state.py
+++ b/tools/menu-o-matic/mom_state.py
@@ (after the settings block)
+DIALOG_CLASS = "#32770"          # a Windows dialog box (MessageBox, error box); 2026-12-01 interstate-76: Godot's
+                                 # ".NET assemblies not found" box over the game read as "still"
+
+
+def pick_dialog(windows, main=None):
+    """The game's own dialog among its visible top-level windows, or None. `windows`: dicts with hwnd, cls, title
+    (mom_window.windows_of_pid). Matched by class, not owner: an early engine alert has no owner window."""
+    for win in windows:
+        if win.get("cls") == DIALOG_CLASS:
+            return win
+    return None
+
@@ def judge(signs):
     """Best guess from the signs. Returns (state, why). States: taught name, 'loading', 'cutscene',
-    'gameplay', 'moving', 'menu or loading screen', 'still', 'frozen', 'paused'."""
+    'gameplay', 'moving', 'menu or loading screen', 'still', 'frozen', 'paused', 'dialog'."""
+    if signs.get("dialog"):
+        d = signs["dialog"]
+        return "dialog", (f"the game shows a Windows dialog box {d.get('title', '')!r}"
+                          + (f": {d['text']}" if d.get("text") else "") + "; it waits for an answer, nothing behind it moves")
     if signs.get("taught"):
```

```diff
--- a/tools/menu-o-matic/mom_window.py
+++ b/tools/menu-o-matic/mom_window.py
@@ (after program_path)
+def _cls(hwnd):
+    buf = ctypes.create_unicode_buffer(256)
+    u.GetClassNameW(hwnd, buf, 256)
+    return buf.value
+
+
+def _title(hwnd):
+    n = u.GetWindowTextLengthW(hwnd)
+    buf = ctypes.create_unicode_buffer(n + 1)
+    u.GetWindowTextW(hwnd, buf, n + 1)
+    return buf.value
+
+
+def pid_of(hwnd):
+    pid = w.DWORD()
+    u.GetWindowThreadProcessId(hwnd, ctypes.byref(pid))
+    return pid.value
+
+
+def windows_of_pid(pid):
+    """Every visible top-level window of one program: [{hwnd, cls, title}]"""
+    out = []
+
+    @ctypes.WINFUNCTYPE(w.BOOL, w.HWND, w.LPARAM)
+    def cb(h, _):
+        if u.IsWindowVisible(h) and pid_of(h) == pid:
+            out.append({"hwnd": h, "cls": _cls(h), "title": _title(h)})
+        return True
+    u.EnumWindows(cb, 0)
+    return out
+
+
+def dialog_text(hwnd, cap=600):
+    """The words of a dialog box: its Static children joined, at most `cap` characters ('' for a Task Dialog)"""
+    parts = []
+
+    @ctypes.WINFUNCTYPE(w.BOOL, w.HWND, w.LPARAM)
+    def cb(c, _):
+        if _cls(c).lower() == "static":
+            t = _title(c).strip()
+            if t:
+                parts.append(t)
+        return True
+    u.EnumChildWindows(hwnd, cb, 0)
+    return " | ".join(parts)[:cap]
```

```diff
--- a/tools/menu-o-matic/state_o_matic.py
+++ b/tools/menu-o-matic/state_o_matic.py
@@ def observe(hwnd, seconds, states=None, poke=None, _second=False):
     import ctypes
     import mom_window as W
+    # 2026-12-01 (interstate-76 /lm): a modal error box of the game read as "still". A dialog of the game's own program
+    # is looked for first: it explains a still picture, and a minimised or hung main window may sit behind it.
+    box = S.pick_dialog(W.windows_of_pid(W.pid_of(hwnd)), hwnd) if os.name == "nt" else None
+    if box:
+        info = {"title": box["title"], "text": W.dialog_text(box["hwnd"]), "class": box["cls"]}
+        return "dialog", S.judge({"dialog": info})[1], {"dialog": info}
     if os.name == "nt" and ctypes.windll.user32.IsIconic(hwnd):
```

Also update the module docstring's state list. Menu-o-matiC and Move-o-matiC, which "add this verdict when they get lost", then report `dialog` with the box's words.

**Tests** to add to `tools/menu-o-matic/test_menu_o_matic.py`, after the judge block. They are offline and use mom_state only:

```python
# 2026-12-01 (interstate-76 /lm): a modal ".NET assemblies not found" box over Godot read as "still"
_main = {"hwnd": 100, "cls": "Engine", "title": "Interstate 76"}
_box = {"hwnd": 200, "cls": "#32770", "title": "Error"}
_tip = {"hwnd": 300, "cls": "tooltips_class32", "title": ""}
check("dialog: none among the game's ordinary windows", S.pick_dialog([_main, _tip], 100) is None)
check("dialog: a #32770 box of the game is found, owner or not", S.pick_dialog([_main, _box], 100) == _box)
check("dialog: the box itself as the watched window counts", S.pick_dialog([_box], 200) == _box)
_dlg = {"title": "Error", "text": ".NET assemblies not found"}
check("judge: a dialog beats a still picture", S.judge(dict(still, cpu_cores=0.1, in_front=True, hung=False,
                                                            dialog=_dlg))[0] == "dialog")
check("judge: a dialog beats a taught screen", S.judge(dict(base, taught="main_menu", dialog=_dlg))[0] == "dialog")
check("judge: the box's words are in the reason", ".NET assemblies not found" in S.judge({"dialog": _dlg})[1])
check("judge: no dialog = the old verdict", S.judge(dict(still, cpu_cores=0.4, in_front=True, hung=False))[0] == "still")
```

There is an optional live test for `test_window_program.py`, Windows only. It shows a real box for about 1 s, so keep it out of the offline file:
1. Start `python -c "import ctypes; ctypes.windll.user32.MessageBoxW(0, 'probe text', 'livecheck probe', 0)"`.
2. Wait for `W.windows_of_pid(p.pid)` to hold a `#32770`.
3. Assert `S.pick_dialog(...)` is that window and `'probe text' in W.dialog_text(...)`.
4. Kill the child.

## 4. Open points

- [inferred] A Godot game built with `embed_subwindows = false` would show its own `AcceptDialog` as a native window, but not with class `#32770`. Today's dialog check would not see it; owner == main window would catch it. I left that out to avoid false hits from tooltips/popups. Add it only if a Godot game needs it.
- [inferred] Godot's file logger may hold lines in a buffer, so check 6 uses a WARN after 120 s silent, not a FAIL. The FAIL is only for "not started at all", which is what happened today.
- Whether the `livecheck` feature should be on by default is the maintainer's choice. It should be, since it is quiet when all is well.
- The dialog check could also live in the rider, as a Collector `dialog` event in `events.tsv`, so runs nobody armed for still record it. That is worth a second row. The checker itself stays the session's loud voice.

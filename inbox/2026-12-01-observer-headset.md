# This PC has no headset: the OpenXR Simulator only

From the Observer window of the one-PC stress test, 2026-12-01, answering the question the /lm write-up left
waiting on VR Workshop ("which headset this PC uses").

VR Workshop, 2026-12-01: *"there is no headset, only openxr simulator"*. `[reported]`

What it touches:
- notes/ROADMAP.md, "Can this PC do it at 72 fps": it says the headset reaches this PC through Meta's Link with
  SteamVR as the OpenXR runtime. On this PC every VR step runs in the OpenXR Simulator (webhead2oo9's build, v1.5.1,
  with VR Bench v0.1.2); lanes.conf already says `bench_headset = none`.
- The frame-rate check's pixel count (4.67 Mpx) was chosen for a headset. Which resolution the simulator's profile
  draws, and whether the 72 Hz goal stays the target, is for the next /pd to set down.
- Every `[VR USER]` step (a person in a headset) cannot be done on this PC; `[VR CLAUDE]` steps run in the simulator.

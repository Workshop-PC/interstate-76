# Reader: tilt steering, first run on the OpenXR Simulator (2026-12-07, /lm run3-tilt)

Game I26-VR at 65cc6d7 (tilt steering from 98c9004). OpenXR Simulator (Quest 3 profile). VR Bench layer v0.1.2 played
the hands from a script (`~/github-backups/staging/interstate-76/tilt_drive.py`). I76_TILT_LOG=1. Mission t01, car
vppirna1.vcf, 20 Hz, Keyboard Steering Assist on. Model line: Claude Opus 5.5, reader only (nothing launched or edited).

## Profile and bindings
- The simulator offers `/interaction_profiles/oculus/touch_controller`. It is the only profile Godot suggested, and
  it is the active one in xrSyncActions. [measured, simulator log]
- `game/openxr_action_map.tres` binds the following for touch, on both hands [measured]:
  - grip → `/user/hand/*/input/squeeze/value` (lines 349, 353)
  - trigger → `/input/trigger/value` (325, 329)
  - grip_pose → `/input/grip/pose` (269, 273)
- The map has no khr/simple_controller profile. On that profile grip would read 0, because it has no squeeze input.

## Result: every step landed with the expected values [measured]
The godot.log `tilt:` lines and the input log (`sent_steer` and `sent_thr` are what TiltSteer handed the sim) agree:

| tick time (s) | step | sent_steer | sent_thr | car steer / thr | speed m/s | yaw (AngVel.Y) |
|---|---|---|---|---|---|---|
| 17.13-18.08 | grip on, level | 0.0000 | 0.0000 | 0 / 0 | 11.6 → 11.3 | 0 |
| 18.13-21.12 | roll +30 | +0.3182 | 0 | +0.3182 / 0 | 11.3 → 5.2 | +0.36..+0.87 (32 of 61 ticks sliding) |
| 21.17-22.11 | level | 0 | 0 | 0 | 5.5 → 0.4 | ~0 |
| 22.16-25.10 | roll -30 | -0.3182 | 0 | -0.3182 / 0 | 0.5 → 0.2 (car almost stopped: no turn to see) | ±0.07 |
| 25.15-26.15 | level | 0 | 0 | 0 | 0.1 → 1.2 | 0 |
| 26.20-29.14 | right trigger | 0 | +1.0000 | 0 / +0.9999 | 0.55 → 0.59 (60 of 60 ticks sliding) | ~0 |
| 29.19-31.13 | left trigger | 0 | -1.0000 | 0 / -0.9999 | 0 | ~0 |
| 31.18-35.16 | throttle + roll +30 | +0.3182 | +1.0000 | +0.3182 / +0.9999 | 0.1 → 9.0 | up to +0.91 |
| 35.21-37.15 | left trigger | 0 | -1.0000 | 0 / -0.9999 | 8.5 → 0 | → 0 |
| 37.20 on | grip off | NaN (no analog) | NaN | 0 | 0 | 0 |

- The expected values are ±0.318 at ±30° (range 90, deadzone 2: 28/88) and ±1 on the triggers. The run gave exactly
  these.
- A positive steer gave a positive yaw rate: the sign holds end to end. That positive yaw means a left turn is
  [inferred], from the engine's "+ is left".
- The `tilt:` lines show the same: the right hand takes the wheel (centre where it was held), then rolls of +0.0,
  +30.0, +0.0, -30.0, +0.0, with steer ±0.318 and pedal +1.00 / -1.00 / +1.00 at their steps, then "the right hand
  lets go: off the wheel".
- The settings file was written with its defaults and read once:
  `on, range 90°, deadzone 2°, ..., activate hold, centre grab, pedals on (deadzone 0.05, curve 1)`.

## Oddities
1. **Throttle alone hardly moved the car.** Trigger at 1.0 for 3 s, car throttle 0.9999, yet speed went only from
   0.55 to 0.59 m/s, with every tick flagged sliding. With +30 steer added later, the car went from 0.1 to 9.0 m/s.
   Most likely the car was nose against something after the right turn, with the wheels spinning [hypothesis].
   Positions are in the input log (x, z columns) if anyone wants to check.
2. **Two ticks of analog steer before the script began** (12.90 s: +0.1378, then 12.95 s: +0.0490; thr 0, keys
   none). This was not TiltSteer: the hand took the wheel at 17.13. TiltSteer gives no analog at all while no hand
   holds and no trigger is pressed. Probably the pad/stick axis path (`Controls.AxesActive`, SimDriver.cs:361)
   [inferred]. Source unknown: maybe the simulator's stick, or VR Bench switching on.
3. **The log prints "-+0.0°"** when the roll is a tiny negative number. This comes from .NET's two-section format
   `+0.0;-0.0` (TiltSteer.cs:124) on a value that rounds to zero. It is only how the line looks. Adding a zero section
   (`+0.0;-0.0;+0.0`) should fix it [inferred, not tried].
4. **pause: lines.** The loading card was open at frame 0 and the game ran again at frame 1 "after 903 ms". The line
   also says none of the known holders was open; the same frame-4 hitch log shows a 16 s mission build. The mission-end
   menu paused the game at frame 3092. The mission failed with "you have to keep up with Taurus", which is expected
   when the car is stopped for a test.
5. **Errors, all harmless for this test** [measured]:
   - The OpenXR loader's first xrCreateInstance failed and the second worked. The simulator log of the earlier run
     shows `Unsupported extension XR_META_performance_metrics` for the first try.
   - At exit: `1 RID allocations of type ...InteractionProfile were leaked` and
     `Attempt to disconnect a nonexistent connection ... spatial_discovery_recommended`.
   - The quit was clean: `quit: window close request`.

## Still open
- How it feels on a real Quest 3. Whether the Touch grip pose's −Z is the fist's axis is [hypothesis] from the spec.
- The −30 step was not seen to turn the car, because the car had nearly stopped by then.

## Run 4 (run4-move): driving on the triggers, turning right then left [measured]
After the log-format fix, a level roll prints `roll ... 0.0° -> steer 0.000, pedal 0.00` (no more "-+0.0").
Non-zero values keep their sign. The heading is atan2(fx, fz) from the input log.

| tick time (s) | step | sent_steer | sent_thr | speed m/s | yaw mean (range) | heading change | sliding ticks |
|---|---|---|---|---|---|---|---|
| 18.23-19.18 | grip on, level | 0 | 0 | 11.2 → 10.9 | 0 | 0 | 0 |
| 19.23-23.16 | throttle straight | 0 | +1 | 11.2 → 18.7 | -0.13 (-1.33..0) | +36.9° | 8 |
| 23.21-26.20 | throttle + roll -30 | -0.3182 | +1 | 18.9 → 8.5 | -0.77 (-1.00..-0.46) | +137.8° | 54 |
| 26.25-29.19 | throttle + roll +30 | +0.3182 | +1 | 8.9 → 24.8 | +0.43 | -74.4° | 6 |
| 29.24-31.18 | throttle, level | 0 | +1 | 25.0 → 28.6 | 0 | -0.9° | 0 |
| 31.23-34.17 | brake | 0 | -1 | 28.0 → 0.0 | ~0 | +17.7° | 1 |
| 34.22 on | grip off | NaN | NaN | 0 | 0 | - | 0 |

- **The triggers drive the car.** Throttle took it from 11 to 28.6 m/s. The brake stopped it from 28 m/s in 3 s.
- **Rolling turns it, and the two rolls turn opposite ways.** Roll -30 gave a negative yaw rate. Roll +30 gave a
  positive one. The heading moved the other way each time. Negative yaw is a right turn if "+ steer is left" holds
  [inferred, from the engine's sign convention]. On that reading, -30 turned right and +30 turned left, which is what
  the script asked for.
- **Things to note:**
  - The "throttle straight" step changed the heading by 37° with the steer at 0 and the yaw rate briefly at -1.33.
    The car was probably bumped, or followed the ground, as it sped up [hypothesis].
  - At -30 under full throttle the car slid for 54 of 61 ticks and lost speed, from 19 to 8.5 m/s.

## The two ticks of analog steer at 12.90 and 12.95 s: Keyboard Steering Assist's countersteer [measured + static]
- **Same in both runs.** Run 4 has the same two ticks with the same values (+0.1378, +0.0490), so it comes from the
  mission's deterministic start, not from a device.
- **The input log names the source.** Its `counter` column (KeyStick.LastCountersteer) reads 0.1378 and 0.0490 on
  those two ticks, and `ramp` reads 0.
- **What happens in the code.** With no key held, `KeyStick.Apply` still gives a countersteer while the car slides
  (src/I76.Sim/Session/KeyStick.cs:149-150 and 167-176): slip × CsGain, sent as Analog with throttle 0. SimDriver
  applies it after TiltSteer when Keyboard Steering Assist is on (game/Scripts/Sim/SimDriver.cs:414).
- **What triggered it.** At 12.80 s the car yawed hard (1.42 rad/s, slip 7°) as the mission's opening roll ended,
  and it was flagged sliding.
- **Not the pad path.** Controls.AxesActive needs a connected joypad (JoystickBank.HasAnalog requires a device). No
  pad was needed to explain it.
- **No clash with tilt.** While a hand steers, the input already carries Analog, and KeyStick then passes it through
  untouched (KeyStick.cs:138). So the countersteer never fights tilt steering.

Errors in run 4 are the same harmless set as run 3: the first xrCreateInstance retry, and the two exit lines. The
quit was clean.

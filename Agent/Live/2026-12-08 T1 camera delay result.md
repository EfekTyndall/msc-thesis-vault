---
date: 2026-12-08
tags: [live, sync, rl5]
---
# T1 camera delay result (2026-12-08)

**Plain version.** Question: how much later is a camera picture stamped than the PICO controller pose of the same moment? Answer: not settled; five valid takes average +16.8 ms, but they spread too much (SD 7.5 ms, bar 5 ms), so **T1 (camera vs controller delay) fails check D (repeatability)** and no delay file was written.

**On one take.** In take 3 (`take-04`) Martyn turned the wrist in front of the marker board for about a minute. The script computes how fast the camera turned (from the board) and how fast the controller turned (from PICO), then slides one curve over the other: they fit best at +14.3 ms. Four takes land between +11 and +16 ms; take 4 (`take-06`) lands at +29.9 ms.

**For the comparison.** Nothing is measured for handheld vs VR teleop yet; the handheld sync residual stays unmeasured.

**How the delay is found, in five steps** (Martyn's wording, confirmed 2026-12-08; formulas and sources: [[2026-12-08 T1 formulas and sources]]; picture from the real takes: `/mnt/project-files/t1-explainer/t1-how-it-works.png`):
1. Record the camera pictures and the controller orientations, then turn each into a turning speed (degrees per second; for the camera from the board's tilt).
2. Smooth both curves; the biggest values are capped first.
3. Slide the camera curve over the controller curve in 1 ms steps, from -100 to +100 ms.
4. Calculate a match score at every slide.
5. The slide with the best score is the delay (positive: camera pictures later than the controller). A flat or noisy score hill makes the best slide unreliable, as in take 4.

## Takes

| Take | File | Motion | Board found (6+ corners) | Delay, camera minus pose | SD between 10 s segments | Curve peak |
|---|---|---|---|---|---|---|
| 1 | take-02 | continuous | 96 % | +11.2 ms | 96.5 ms | 0.52 |
| 2 | take-03 | continuous | 96 % | +15.6 ms | 5.3 ms | 0.59 |
| 3 | take-04 | continuous | 100 % | +14.3 ms | 5.6 ms | 0.54 |
| rejected | take-05 | bursts | **85 %** (bar 90 %) | (+15.5 ms, not counted) | 156.0 ms | 0.47 |
| 4 | take-06 | bursts | 96 % | +29.9 ms | 10.0 ms | 0.55 |
| 5 | take-07 | bursts | 98 % | +12.9 ms | 8.3 ms | 0.56 |

All six takes: camera 30.0 Hz with no hole over 50 ms, controller 88.8 to 89.2 Hz, receive minus source of the camera 32.4 ms (median).

## Checks (section 7 of [[2026-11-30 Sync test plan]])

| Check | Result | Verdict |
|---|---|---|
| A. Board found in 90 % or more | 96 to 100 % on the five valid takes | pass |
| D. SD over 5 takes at most 5 ms | mean +16.8 ms, SD 7.5 ms | **fail** |
| E. Burst vs continuous within 10 ms | means +21.4 vs +13.7 ms (7.7 ms apart); take 4 alone 16.2 ms from the continuous mean | pass on means only |
| F. Second estimator | not evaluated | open |
| T1b. Camera rotation vs CAD | not run | open |

## Set-up
Station Jetson, code c2e3fc9, D435i on USB 3 at 848 x 480, 30 fps; intrinsics of 2026-12-01; A4 board, 35 mm squares; headset on `Orin-Hotspot`, PC Service address 10.42.0.124 (Jetson Wi-Fi). A delay number holds only for the network path it was measured on (reasoned only). On USB 2 the camera offers no 848 x 480 and silently opens 640 x 480.

## Observations
- Take 1: all camera rotation-speed jumps over 100 deg/s came from picture pairs with fewer than 12 corners. Dropping pictures under 12 corners cut its segment SD from 96.5 to 7.7 ms, but raised take 2's from 5.3 to 53.1 ms. Diagnostic only; no code changed.
- Without take 4 the SD would be about 1.9 ms. This is **not** a pass: take 4 met every recording bar set beforehand.

## Open (Martyn's call)
1. Look at take 4 for a fault that can be shown without using its delay value.
2. If none: new take set with rules fixed beforehand, both sets reported; or apply the Revisit-if of D06 (recording and synchronisation).
3. Checks F and T1b.

## Take 4 inspection (2026-12-08, later)
Question: is there a fault in take 4 (`take-06`, +29.9 ms) that shows without using its delay value? Run on the Mac data with the unchanged `camera_pose_offset.py` (checked), compared with the other takes.

| Check | take-06 | Others | Verdict |
|---|---|---|---|
| Pose samples, longest gap | 5471 samples, 33 ms | 6016 samples, 23 ms (take-04) | no fault |
| Camera frame gaps | longest 34 ms | 34 to 35 ms | no fault |
| Board corner fit error (rms) | 0.161 px | 0.151 to 0.160 px (take-02: 0.275) | no fault |
| Board-lost gaps over 100 ms | 15, longest 334 ms | take-02: 11, take-03: 10, take-07: 5, take-04: 0 | within the range of takes 2 and 3 |
| Headset-to-recorder clock line (drift, residual SD) | -55 ppm, 2.6 ms | -36 to +116 ppm, 2.6 ms | no fault; forcing zero drift changes no delay by more than 0.2 ms |
| Delay per 10 s segment | +29.1, +49.4, +28.9, +23.7, +21.1 ms | take-04: +24.8, +13.6, +15.0, +10.6, +8.7, +20.4 ms (continuous) | whole take sits high, not one bad stretch |

**Result: no recording fault found.** Take 4 is as healthy as the others on every check that does not use its delay. Only a pattern shows: both burst takes have a larger SD between segments (10.0 and 8.3 ms) than the continuous takes (5.3 and 5.6 ms), so bursts (1 s turn, 2 s pause) give a noisier estimate; the camera rotation-speed curve is mostly noise in the pauses (camera median 14 deg/s vs controller 2 to 3 deg/s). Reasoned only: burst takes carry fewer turn events per segment. Not shown: why take 4 sits about 15 ms above the other burst take.

So option 1 (find a fault) is closed with no fault; options 2 and 3 remain.

## Lost-stretches-removed check (2026-12-08, diagnostic only)
Same five takes and same curves as the script (50 ms smoothing, 2 s trimmed at each end), but the stretches where the board was lost (fewer than 6 corners) plus a margin were left out of the matching instead of being bridged by a straight line. My own matching routine (lags within 100 ms), not a change to `camera_pose_offset.py`; with nothing removed it reproduces the script's numbers within 0.3 ms.

| Take | Script | Nothing removed (own routine) | Lost stretches removed, margin 0.1 s | Share of curve kept |
|---|---|---|---|---|
| take-02 | +11.2 | +11.3 | +8.4 | 78 % |
| take-03 | +15.6 | +15.6 | +13.6 | 82 % |
| take-04 | +14.3 | +14.3 | +14.3 | 99 % |
| take-06 (burst, outlier) | +29.9 | +30.0 | +21.1 | 86 % |
| take-07 (burst) | +12.9 | +13.0 | +12.5 | 95 % |
| Mean, SD (ms) | +16.8, 7.5 | | +14.0, 4.6 | |

With margin 0.2 s: mean +13.8 ms, SD 4.4 ms. Margin 0 s: mean +15.1 ms, SD 5.2 ms.

**Reading.** The lost stretches explain part of the spread: take 4 (`take-06`) falls from +30 to +21 ms and the SD drops below the 5 ms bar. Take 4 still sits about 7 ms above the rest, and take 1 (`take-02`) moved down by 3 ms. **This is not a pass:** the removal rule and margin were chosen after seeing the data, and the check on a rule has to be run on new takes with the rule fixed beforehand. Sensitivity to the margin (SD 4.4 to 5.2 ms) shows the result is near the bar. Reasoned only: the lost frames are where the camera is turning fastest.

## Formulas and smoothing sensitivity
Sources of each formula and a smoothing-width test (20 ms: SD 4.4 ms; 100 ms: 12.9 ms; 830 ms: 40.7 ms): [[2026-12-08 T1 formulas and sources]]. The result depends strongly on the smoothing width.

## Data
Mac `msc-thesis/data/rl5/2026-12-08-t1-sync-delay/` (19 files, md5 checked); Jetson copy kept in `~/handheld/t1/` (`~/t1` is a link to it).

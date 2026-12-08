---
date: 2026-12-08
tags: [live, sync, rl5]
---
# T1 camera delay result (2026-12-08)

**Plain version.** Question: how much later is a camera picture stamped than the PICO controller pose of the same moment? Answer: not settled; five valid takes average +16.8 ms, but they spread too much (SD 7.5 ms, bar 5 ms), so **T1 (camera vs controller delay) fails check D (repeatability)** and no delay file was written.

**On one take.** In take 3 (`take-04`) Martyn turned the wrist in front of the marker board for about a minute. The script computes how fast the camera turned (from the board) and how fast the controller turned (from PICO), then slides one curve over the other: they fit best at +14.3 ms. Four takes land between +11 and +16 ms; take 4 (`take-06`) lands at +29.9 ms.

**For the comparison.** Nothing is measured for handheld vs VR teleop yet; the handheld sync residual stays unmeasured.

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

## Data
Mac `msc-thesis/data/rl5/2026-12-08-t1-sync-delay/` (19 files, md5 checked); Jetson copy kept in `~/handheld/t1/` (`~/t1` is a link to it).

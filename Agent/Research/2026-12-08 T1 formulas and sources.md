---
date: 2026-12-08
tags: [research, sync, rl5]
---
# T1 formulas and their sources (2026-12-08)

**Plain version.** The T1 delay (camera vs PICO) comes from four steps: turning speed from two orientations, clipping the biggest values, smoothing, and sliding one curve over the other to find the best match. Each step is taken from published code; our script differs from it in the places listed below. Both reference files were opened and read on 2026-12-08 (raw files, not run).

## Steps, formula, source

| Step | Formula | Source (file and lines) | Ours (`software/sync/camera_pose_offset.py`) |
|---|---|---|---|
| 1. Turning speed | angle of the rotation between two consecutive orientations, divided by the time between them: omega_i = angle(q_i, q_i+1) / (t_i+1 - t_i) | ethz-asl `hand_eye_calibration` `time_alignment.py` l.103-121 (`compute_angular_velocity_norms`, calls `angular_velocity_between_quaternions`); Furrer et al. 2018 (`furrer2018`) | same quantity as a number: `rotation_speed()`; camera orientation from the board (`board_pose.py`) |
| 2. Clipping | values above the p-th percentile are set to that value | same file l.23-30 (`filter_and_smooth_angular_velocity`): 99.5 for stream A, **99.0** for stream B (l.14-20) | one value, 99.5, for both streams; applied to the speed number, ethz applies it to the 3 components before the norm |
| 3. Smoothing | moving average over N samples | same file l.32-36: **25 samples** (l.17, 19), applied to the 3 components before the norm; samples are at the slower stream's step (l.137-149) | boxcar of **50 ms** (a width in seconds) on the speed number, after resampling to 1 ms; the 50 ms is our choice, no source |
| 4. Slide and score | resample both curves to a 1 ms grid; zero mean, unit spread; cross-correlation (sum of products at each lag); the lag of the highest value is the delay | UMI `umi/common/latency_util.py` l.23-26 (1 ms grid), l.28-32 (normalise with ONE mean and spread over both curves together), l.35-37 (correlate, lags), l.43 (argmax); ethz `time_alignment.py` l.47-60 (`correlate`, argmax, whole-sample lags) | `latency.py`: each curve normalised on its own, correlation divided by the number of samples (about the Pearson coefficient at the best lag), parabola through the peak and its two neighbours for the last fraction of a millisecond (parabola from ExtremControl, not re-read today) |

**Correction to my chat answer of 2026-12-08:** the score is "the correlation" only in a loose sense. UMI and ethz use the plain cross-correlation (sum of products, no division by the number of samples); our `latency.py` divides by the number of samples, so its peak value (about 0.54) is comparable to a correlation coefficient; the position of the peak is the same either way.

## Smoothing width test (2026-12-08, same five takes)
Smoothing width changes the answer a lot (script otherwise unchanged, 2 s trimmed at each end):

| Smoothing | take-02 | take-03 | take-04 | take-06 | take-07 | Mean | SD |
|---|---|---|---|---|---|---|---|
| 20 ms | +13.2 | +17.9 | +15.3 | +24.4 | +14.8 | +17.1 | 4.4 |
| 50 ms (used) | +11.2 | +15.6 | +14.3 | +29.9 | +12.9 | +16.8 | 7.5 |
| 100 ms | +14.0 | +16.1 | +17.3 | +45.2 | +18.5 | +22.2 | 12.9 |
| 200 ms | +16.4 | +17.1 | +22.1 | +64.1 | +31.4 | +30.2 | 19.8 |
| 400 ms | +10.2 | +18.2 | +22.2 | +85.6 | +66.9 | +40.6 | 33.5 |
| 830 ms (25 samples at 30 Hz, the ethz setting for our camera rate) | -0.3 | +0.4 | +11.3 | +75.6 | +79.5 | +33.3 | 40.7 |

**Reading.** A delay of 15 ms is far shorter than the wide smoothing windows, which blur the bumps and let the burst takes drift; the ethz default (25 samples) is meant for streams sampled much faster than our 30 Hz camera. The narrower the smoothing, the smaller the spread (20 ms: SD 4.4 ms, under the 5 ms bar). **Not a pass:** the width was looked at after seeing the data. Candidate for the fixed rule of the new take set, together with the lost-stretch rule; a justification for the width (noise of the board angle against the 33 ms frame step) is still to be written.

Sources: not in bib: ethz-asl/hand_eye_calibration, real-stanford/universal_manipulation_interface (code, MIT). In bib: `furrer2018`, `chi2024`.

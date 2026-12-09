---
date: 2026-12-09
tags: [explainer, sync, d06, t1]
---
# Sync Method explained (2026-12-09)

**Plain version.** Question: how do a camera picture, a controller pose and a gripper opening that were recorded by different devices end up in one training row that belongs to one real moment? Answer: every device has a small unknown delay. We measure each delay once, relative to the camera, store it as one number per device, and at export shift every signal by its number before reading it at the camera picture times. Nothing is shifted while recording; the raw MCAP file keeps the original stamps.

**One take, start to finish.** Martyn swings the handheld at real time 12:00:00.000. The camera picture of the swing is stamped .050, the PICO pose of the swing is stamped .065. Neither real delay is known, but the difference, 15 ms, is what T1 (camera vs controller delay) measures, because camera and controller sit on one rigid body and must have moved at the same instant. At export, for the picture stamped .050 the exporter reads the pose at .050 minus 15 ms = .035 on the pose clock, so picture and pose come from the same real moment. Gripper opening is read the same way with its own number (T2, gripper sine test).

Status of the numbers (checked in the vault notes, not re-measured here): T1 set 1 (2026-12-08, five takes) gave mean +16.8 ms, SD 7.5 ms; the bar is 5 ms, so it failed ([[2026-12-08 T1 camera delay result]]). Set 2 with fixed rules is planned for Thursday ([[2026-12-08 T1 second take set rule]]). T2 and the teleop number are not measured. D06 (recording and synchronisation) locked the method 2026-11-27.

## 1. Why sync at all
- Each camera picture is one training sample. Training needs the pose and gripper value of that same real moment (D07 (software and data format): 30 Hz, LeRobot layout).
- The camera is the reference clock. Every other signal is moved onto the camera picture times. That is the pattern in UMI (`umi.yaml` l.3-5, `sampler.py` l.131-151), DexUMI (`data_buffer.py` l.151-161) and ViTaMIn-B (`task_config.yaml` l.55-57) ([[2026-11-27 Latency sync method comparison]]; code read there, not run).
- What it does for the comparison: handheld and VR-teleop data both go through this step, so a residual sync error hits both. The target is about 10 ms residual (D06); none is established yet.

## 2. What gets measured
| Number | Between | How | State |
|---|---|---|---|
| Controller (T1) | camera and PICO pose | rotation-speed curves from a marker board and from PICO, slid until they match | set 1 failed repeatability; set 2 planned |
| Gripper (T2) | camera and gripper opening | UMI sine test (Robotiq now, Dex1-1 later) | not run |
| Robot state (teleop) | camera and recorded joint state | not decided; likely small because robot state is stamped close to the event (unverified). UMI measured robot stamps by robot-vs-receive timestamps or half a ping (paper A2) | not measured, open |

**Why the camera's own delay is not needed for the dataset.** Say the camera shows a swing 50 ms late. If the pose is also shifted to the camera's time axis, only the 15 ms difference matters; the 50 ms cancels because the camera is the reference. The camera delay does matter when a trained policy runs on a robot: the picture it sees is old by that amount. UMI sets a camera latency number at deployment: `camera_obs_latency: 0.125` in `diffusion_policy/config/task/umi.yaml` and `0.17` in `eval_real.py` l.186 and the other `scripts_real/eval_*` (checked 2026-12-09 in the public repo, commit d095ba9). **How UMI measured it (checked):** UMI paper appendix A1 (chi2024): film a rolling QR code of the current system time on a monitor with the GoPro (via Media Mod and Elgato capture card), decode it, and take l_camera = t_recv - t_display - l_display (the monitor's known refresh delay). Code: `scripts/calibrate_uvc_camera_latency.py` (QR decode l.55-59, subtraction of the QR display latency l.82 and l.106-110). **What it is used for (checked):** only at deployment and in training-sample building, not for dataset alignment. In `umi.yaml` l.27, 49, 57 each low-dim stream gets `latency_steps = (camera_obs_latency - stream_latency) * dataset_frequency`, and `sampler.py` l.131-148 shifts the sample index by it, so the policy trains on the same lag it will see on the robot; `umi_env.py` l.209 passes `camera_obs_latency` as the camera's `receive_latency`. Paper PD1.1: all streams are aligned to the slowest one, usually the camera. **Open detail:** why `eval_real.py` uses 0.17 while `umi.yaml` and `umi_env.py` default to 0.125 is not documented in the repo or paper (unverified; likely a per-setup re-measurement). Our case: the camera delay matters only when a trained policy is deployed on the robot, not for T1.

**Controller-to-robot lag in teleop** (hand moves, robot follows 100+ ms later) only changes how the operator feels. The dataset stores what the robot actually did, so it does not need that lag for sync.

## 3. Why slide curves instead of subtracting times
Same clock does not mean same moment. Example: at 10.00 s the program logs the hand target at x = 20 cm and the robot at x = 12 cm, because the robot is still catching up. Both rows have the same stamp, so subtracting times gives 0. The robot reaches 20 cm at 10.12 s, but nothing in the data says "this is the 20 cm asked for at 10.00". Only the shape tells: slide the robot curve back until its rise lines up with the hand's rise. The slide, 120 ms here, is the delay.

How the slide works in our code (`dex1-1-handheld/software/sync/latency.py`, read 2026-12-09):
1. Both curves are redrawn on a regular 1 ms grid by linear interpolation (`regular_sample`, adapted from UMI `umi/common/latency_util.py`, which also uses a 1 ms grid; its `get_latency` takes the lag of the correlation maximum).
2. Each curve is normalised to zero mean and unit spread.
3. Cross-correlation: at each shift, multiply the curves point by point and add up; the shift with the biggest sum is the delay.
4. A parabola through the peak and its two neighbours gives a result between grid steps. (Added by us; UMI and the team take the grid lag.)

**Why it beats a single crossing point.** Every movement in the take votes for the same delay, so noise in one crossing averages out (reasoned, not tested against a single-point method).

**Different sample rates.** Camera 30 Hz (33 ms), PICO about 90 Hz (11 ms, set 1 takes). Points do not line up, so both are interpolated onto the 1 ms grid first. The slower stream limits detail: wiggles shorter than about one camera picture do not help, which is why T1 uses deliberate slow turns.

**Why turning speed in T1.** The board gives camera rotation relative to the board; PICO gives rotation relative to its own start. The two reference frames differ, so raw rotation curves do not match, but the turning speed (degrees per second) does not depend on the frame. This follows ethz-asl `hand_eye_calibration` `time_alignment.py` (rotation-speed norms, clip, smooth, cross-correlate) and Kalibr, as named in `camera_pose_offset.py` l.9-11 (script read; those two upstream codes are not in bib).

## 4. The team's lag check compared with T1
The team's teleop stack has a similar slide: `teleop/diag/analyze_diag.py`, `_lag_samples` (lines 43-56, re-read 2026-12-09 in the local team clone at pinned commit 7e6c754: the loop `for d in range(0, max_lag + 1)` takes the dot-product peak). It slides the PICO wrist target against the robot's measured pose (and commanded vs measured joints), whole samples only, up to 0.5 s (`taskspace_report` l.104-155, `max_lag = int(0.5 / dt)` l.134, wrist target vs FK of measured joints) or 0.2 s (`analyze_ctrl` l.217-233, commanded vs measured joints, l.231-233), and prints the lag with raw and lag-compensated error. It is a report only: nothing is shifted and nothing enters a dataset.

| | Team `_lag_samples` | Our T1 |
|---|---|---|
| Question | how late does the robot follow the hand | how much later is the camera picture than the controller pose |
| Curves | pose against pose, same program | rotation speed from two devices |
| Clock | one process, one clock | two devices, headset clock mapped to the recorder clock |
| Resolution | whole samples | 1 ms grid plus parabola |
| Output | printed number | number in the calibration file, applied at export |

Same slide idea, different job. It is a second code precedent for slide-and-peak; it is no reference for the camera step.

## 5. Headset stamp vs Jetson arrival time
Each PICO message has two times: `publish_time` (headset clock) and `log_time` (when the Jetson received it). `load_pose` in `camera_pose_offset.py` uses the headset time, mapped onto the recorder clock by a straight line fitted through receive minus headset time (offset plus drift; the average Wi-Fi delay stays in the offset and the match absorbs it).

Worked case (take-04, 6016 poses): headset stamps 11.12 ms apart (SD 1.2 ms); arrival stamps SD 3.3 ms because Wi-Fi delivers some messages early and some late. Result on the five set 1 takes with 20 ms smoothing: headset stamp +15.4 ms, arrival time +15.2 ms. The choice moves the delay by under 1 ms, so it is a robustness choice, not one that changes the result (checked 2026-12-09, re-analysis of set 1). Not covered by either stamp: the gap between sampling and packing on the headset and the pose prediction time (the stamp is the pack time, not the sensor time); T1 includes those in the measured difference. Full table and sources: [[2026-12-09 Which PICO timestamp for T1]] (Olson 2010 is cited there as not read and not in bib).

## What is open
- T1 set 2 (Thursday); then Martyn decides under D06 Revisit-if if it fails.
- T2 gripper sine test and the teleop robot-state number: not measured.
- Teleop robot-state delay: open, needs a measurement with the teleop recording work (UMI measures its robot stamps via ping/robot timestamps, paper A2; not transferable as is).
- Why UMI's `eval_real.py` uses 0.17 s instead of 0.125 s: not documented.

Local UMI copy for reading in VS Code: `~/thesis/reference/universal_manipulation_interface` (read-only, commit d095ba9, outside the three repos).

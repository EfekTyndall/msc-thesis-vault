---
date: 2026-12-09
tags: [research, sync, rl5, d06]
---
# Which PICO timestamp for T1: headset stamp or Jetson arrival time (2026-12-09)

**Plain version.** Every PICO pose message carries two times: the headset's own stamp (`publish_time`, headset clock) and the time the Jetson received it (`log_time`). The T1 script (camera vs controller delay) uses the headset stamp, moved onto the Jetson clock with a straight line fitted to receive minus stamp (`camera_pose_offset.py` `load_pose`). Question: was that a sound choice, and does it need a lab test? Answer: it is defensible from the source code, from measured stamp regularity and from a re-run of set 1 with each stamp. The choice moves the delay by less than 1 ms, so no new recording is needed; set 2 repeats the comparison for free.

**On one case (take-04, 6016 pose messages).** The headset stamps come 11.12 ms apart (SD 1.2 ms). The Jetson arrival times come 11.97 ms apart on median with SD 3.3 ms, because Wi-Fi delivers some messages early and some late. The turning-speed curve is computed from time gaps, so uneven gaps add noise to it; the headset stamp avoids that. But after 20 to 50 ms smoothing and 1 ms resampling the noise is small, which is why the final delay barely changes.

## What the stamp is (checked in source)
- XRoboToolkit Unity client `Assets/Scripts/TrackingData.cs` l.154-156 sets `timeStampNs = Utils.GetCurrentTimestamp()`; `Utils.cs` l.15 is `DateTime.UtcNow`. So the stamp is the headset wall clock when the JSON is packed, not the sensor sample time (the line `jsonData["timeStampNs"] = sensorState.poseTimeStampNs` at l.392 is commented out). Raw files read from `XR-Robotics/XRoboToolkit-Unity-Client` main on 2026-12-09, commit not recorded (repo not attached to this session).
- Controller poses come from `PXR_Input.GetControllerPredictPosition/Rotation(..., predictTime)` (l.317-330), predicted to display time; `predictTime` is from `PXR_Enterprise.GetPredictedDisplayTime()` (l.62). So even the pose is not the pose at the stamp moment.
- Consequence: any fixed gap between sampling and packing, and the prediction time, are part of the unknown PICO delay. T1 measures the camera-minus-PICO difference including them. Neither stamp can remove them. Same finding as in [[2026-11-27 Latency sync method comparison]] and [[2026-11-10 PICO trigger test review]] F-09.

## Measured on our takes (set 1, 2026-12-08, recorded by `record.py`)
Pose topic `/xr/right_controller/pose`, no repeated stamps in either take:

| Take | Stamp gap, SD | Arrival gap, SD | Receive-minus-stamp line: slope, residual SD, 95th percentile |
|---|---|---|---|
| take-04 | 1.17 ms | 3.31 ms | +90 ppm, 2.57 ms, 5.0 ms |
| take-06 | 1.31 ms | 3.46 ms | -55 ppm, 2.61 ms, 5.3 ms |

98.5 to 98.8 % of stamp gaps are within 1.5 ms of 11.1 ms (the headset's 90 Hz rate, [[2026-11-10 PICO trigger test review]]). The slope is the clock drift; its sign changes between takes, so it is small and not a constant.

## Re-run of the five set 1 takes with each stamp (checked 2026-12-09)
Same recordings, board files, `--drop-lost`, slide range +-100 ms, trim 2 s; only the PICO time axis differs (script `load_pose` replaced in a throwaway copy, repo untouched). The first row reproduces the vault numbers of [[2026-12-08 T1 second take set rule]].

| Smoothing | PICO time axis | take-02 | take-03 | take-04 | take-06 | take-07 | Mean | SD |
|---|---|---|---|---|---|---|---|---|
| 20 ms | headset stamp + line (script) | +11.6 | +17.0 | +15.3 | +19.0 | +14.3 | +15.4 | 2.8 |
| 20 ms | headset stamp + one constant | +12.0 | +17.2 | +15.6 | +19.3 | +14.2 | +15.6 | 2.8 |
| 20 ms | Jetson arrival time | +11.5 | +16.6 | +15.2 | +18.6 | +14.0 | +15.2 | 2.7 |
| 50 ms | headset stamp + line (script) | +9.5 | +14.0 | +14.3 | +23.0 | +11.5 | +14.5 | 5.2 |
| 50 ms | headset stamp + one constant | +9.9 | +14.2 | +14.7 | +23.3 | +11.6 | +14.7 | 5.2 |
| 50 ms | Jetson arrival time | +9.3 | +13.5 | +14.1 | +22.3 | +10.5 | +13.9 | 5.1 |

Reading: the three time axes agree within 1 ms per take and 0.8 ms in the mean. The between-take spread (SD) comes from the takes, not from the stamp choice. Delays in ms, camera stamps minus PICO stamps for the same moment.

## Prior work
- Code that matches curves from two sensors uses each sensor's own stamp, not the receive time: UMI `latency_util.py` (GoPro and device times), ethz-asl `hand_eye_calibration` `time_alignment.py` (pose stamps from the bag, read in [[2026-12-08 T1 formulas and sources]]). Both are not in bib.
- Mapping a device clock onto the host clock by a line through receive minus device time is the standard way to handle offset and drift. Olson 2010, "A passive solution to the sensor synchronization problem" (IROS), is the usual reference; only its title and existence were checked in a search, **not read**, and it is **not in bib**. It fits the line to the lower edge of the points (the least-delayed messages), where our script fits through the middle. The re-run above shows the difference between a line and a constant is under 0.5 ms here.
- No source found that tests headset stamp against arrival time for PICO or XRoboToolkit.

## Conclusion and what stays open
- Keep the headset stamp with the straight line. Reasons: (1) it is the stamp that carries the pose in its own time order, (2) it follows the code precedent of using source stamps, (3) the arrival time adds 3 ms of Wi-Fi jitter to the time axis for no gain. The measured effect on the delay is under 1 ms, so this is a robustness choice, not one that moves the result.
- Not shown by these tests: the unknown gap between sampling and packing on the headset, and the prediction time. Neither stamp contains it. The only handle is repeatability: take-to-take SD is 2.8 ms at 20 ms smoothing, which bounds any variable part of that gap.
- **Lab test: not needed for this question.** Set 2 only adds the same comparison in the analysis: run the primary command a second time with the arrival-time axis and report both (no recording change). If both disagree by more than 2 ms, revisit. A direct test of the headset-side gap would need a pose-to-photon reference on the headset; none exists for PICO ([[2026-11-27 Latency sync method comparison]]), so it is not planned.

## Add to Zotero (not in bib)
- Olson, "A passive solution to the sensor synchronization problem", IROS 2010, https://april.eecs.umich.edu/pdfs/olson2010.pdf, for the line-fit of device clock to host clock.

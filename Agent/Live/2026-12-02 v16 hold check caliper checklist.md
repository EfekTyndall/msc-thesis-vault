---
date: 2026-12-02
tags: [live, hardware, v16, hold-check, hand-tip, d09, d10]
---
# v16 hold check: caliper checklist

Written 2026-12-02 for the printed v16 rod (real-adapter v16, the rod that carries the PICO controller and the D435i head). Related: [[D10 Handheld mechanism]], [[D09 Calibration]], [[2026-12-02 Hardware folder cleanup and v16 hand tip]], [[2026-11-30 Sync test plan]].

## 1. Plain version

**Why.** D09 (calibration) fixes the controller-to-pad offset from the CAD (0.0378, −0.0115, −0.2006 m, in `software/config/rl4_robotiq.json`). That is only true if the printed rod and clamp put the controller where the CAD says. Example: if the rod printed 3 mm too short along the gripper axis, every handheld tip pose would be 3 mm off along that axis, in every take. Four caliper readings catch this before the offset is relied on.

**What it means for the comparison.** The offset is one fixed number for the handheld side. A caliper check is the only measurement of it (the replay shows a wrong offset only when the wrist rotates, see §3).

## 2. Checklist (CAD values read in Fusion, `ASM real-path` v26, read-only, 2026-12-02)

Axes are the CAD frame: y along the gripper axis (pad midpoint at y = 104.03 mm), x along the jaw axis, z up. Tolerances are a proposal: print overshoot of up to about 0.4 mm and holes about 0.1 mm under CAD were measured on earlier PETG prints ([[D10 Handheld mechanism]]); long dimensions get ±1.0 mm because 1 mm here is 1 mm of tip offset.

| # | Measure (printed v16) | CAD value | Pass if |
|---|---|---|---|
| 1 | Clamp base length: rear face of the plate to the front edge of the ring (loose clamp base, along y) | 30.94 mm | 30.4 to 31.5 mm |
| 2 | Closed clamp ring bore (base + cap, 2 screws closed) | Ø49.2 mm on the Ø49.0 housing | Ø48.9 to 49.3 mm, and it slides onto the housing |
| 3 | Rod loose: length (y) and height (z) of the bounding box | 133.26 × 115.88 mm (width x 24.00) | each within ±1.0 mm |
| 4 | Assembled, gripper axis: rear face of the gripper's rear cap to the front end of the sleeve front half | 85.23 mm (CAD: cap rear face y −11.94, sleeve front end y −97.17) | 84.2 to 86.2 mm |

Why these: 1 and 2 confirm where the ring sits on the housing (the clamp keeps the gripper position relative to the rod); 3 confirms the raised rod shape (controller 50.95 mm higher than v14); 4 confirms the controller and sleeve position along the gripper axis (controller 12.9 mm closer than v14), the number that sets the 204 mm tracked-point-to-pad distance. CAD consistency: tracked point (−13.21, −99.97, 0.00) to pad midpoint (0, 104.03, 0) is 204.4 mm, and the length of the config vector (0.0378, −0.0115, −0.2006) is 204.4 mm (computed).

Not caliper-checkable: the tracked point itself (inside the controller) and the controller rotation in the sleeve; those stay with the sync calibration (T1 and T2 of the sync test plan).

Record results here (date, readings) and in `dex1-1-handheld/hardware/PRINT-TEST-QUEUE.md` §3 (the line says the hold check is not recorded yet). If 1 to 4 fail: note the deviation, and either correct the offset along that axis or reprint; do not edit the config silently.

## 3. Replay check once the hold check passes (existing procedure, nothing new built)

Reference: the Replay Ladder RL1 (replay in MuJoCo on the Mac) procedure, [[2026-11-23 RL1 replay in MuJoCo first run]], and `software/sim/README.md` (RL4 section): record with `pose_log.py` on the Jetson, then `conda run -n humanoid python software/sim/ur10e_replay.py --csv raw.csv --setup software/config/rl4_robotiq.json` (or `mjpython … --view` to watch). The script (`ur10e_replay.py`, `gripper_targets`) computes the robot tip motion as H(0)⁻¹·controller(t)·hand_tip, i.e. motion relative to the first sample, so the offset only matters when the wrist **rotates**: a pure translation take looks right even with a wrong offset.

Check: record a short take with the Dex1-1 pad tip resting on a fixed mark on the table while the wrist is rotated about 30° left and right (pad stays on the mark). Replay it. Pass: the simulated pad stays on one spot (visual; this is how RL1 was passed). A numeric spread of the simulated pad position is not printed by the script today; adding that would be new code and is not done. Not run yet.

## 4. Open

- Calipers results (Martyn).
- Replay take with rotation, after the caliper check.
- Config switch: already done by Martyn on 2026-12-02 (`dex1-1-handheld` commit `defacf0`, pushed); value verified here against `real-adapter/README.md`, this note and Fusion (204.4 mm length), no change needed.

## 5. Readings (Martyn, 2026-12-02) and correction

Reported: 30.94 mm; Ø49.2; 133.26 × 115.88 mm; 85.23 mm. Check 3 was done by setting the expected length and comparing with the part. All readings equal the CAD value to 0.01 mm, so they show "no visible difference", not a measured error. **Check 4 is withdrawn:** the rear cap face is covered by the clamp plate and the sleeve "front end" is a bounding-box edge of a tilted part. The position of controller and sleeve is therefore not confirmed. A replacement check is open.

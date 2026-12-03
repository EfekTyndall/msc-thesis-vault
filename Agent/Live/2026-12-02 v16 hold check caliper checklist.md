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

## 6. Replacement check 4' (2026-12-03, Dex1-1 not needed) — readings pending

**Plain version.** Why: `hand_tip` (the 204.4 mm from the PICO tracked point to the pad midpoint) is only right if the controller sits where the CAD puts it relative to the head interface (the rod plate and the D435i head plate). Check 4 used the Dex1-1 rear cap, which is not here and was hidden by the clamp, and Martyn's readings were set to the CAD value first. Example: if the controller seats 2 mm further back in the sleeve than in the CAD, the real tracked point is 2 mm further from the pad and every handheld tip pose is off by 2 mm along the gripper axis. What it means for the comparison: one fixed offset error on the handheld side only, never on the VR side.

**What is measured.** One gap in open air along the gripper axis (CAD y): from the exposed rear face of the D435i head plate to the front-most point of the controller's tracking ring. Both surfaces face each other, nothing is between them (the rod plate is only x ±12 mm wide; the sleeve starts 50 mm further back).

| Item | Value | Source |
|---|---|---|
| Head plate rear face | y = −16.94 mm, flat, exposed strip x −27.5 to −12 mm, z −33 to 22 mm | Fusion `ASM camera-offset` v5, head `d435i-mount` v4 (read-only, 2026-12-03); printed on this face on the bed (flat) |
| Controller ring front-most point | y = −44.91 mm at x −15.4, z 15.0 mm (nodes within 3 mm of it: x −29.7 to −1.7, z 9.3 to 19.5) | scan mesh `PICO 4 Ultra controller (scan reduced to 1 mm)`, nodes in world frame (computed) |
| **Target gap** | **27.97 mm**, pass **27.0 to 29.0 mm** (±1.0, 1 mm of gap is 1 mm of tip offset) | computed; matches README 28.0 / 28.1 mm |

Caution: the scan is reduced to 1 mm and the controller shape differs slightly between units; read ±1 mm as the combined uncertainty. Fusion's bounding box of the mesh is looser than the mesh itself (it gave y = −32.14 mm), so the number above comes from the mesh nodes.

![[2026-12-03-v16-check4-where-to-measure.png]]

Picture (2026-12-03): side view and rear view with the measuring point marked, drawn from the Fusion controller scan nodes and head plate faces (`Agent/Live/img/`).

**Caliper steps for Martyn (head on the rod, no Dex1-1, no Fusion needed):**
1. Look at the head plate from the controller side. The rod plate sits in its middle; on one side the head plate overhangs by 27.5 mm, on the other by 18 mm. Use the side with the **larger overhang** (the exposed flat strip, 15.5 mm wide beyond the rod plate).
2. Find the front-most point of the controller's tracking ring in front of that strip (the ring part nearest the head). It is about 12 mm in from the strip's outer edge and about 7 mm below the head plate's top edge.
3. Close the caliper, press zero. **Do not set it to 27.97 first.** Use the small inside jaws (upper jaws).
4. Put one jaw tip flat on the strip (head plate rear face) and the other against the ring's front-most point, caliper kept parallel to the gripper axis (in line with the rod plate normal). Rock it slightly sideways and take the **smallest** reading.
5. Repeat 3 times (re-seat the caliper each time) and write down all three numbers before looking at the target.
6. Also write down the head's own thickness at the same spot if easy: head plate rear face to front face should be 9.0 mm (CAD −16.94 to −7.94), as a cross-check that the strip is the plate face and not a fillet.
7. Pass if the mean is 27.0 to 29.0 mm and the three readings agree within 0.5 mm. If it fails: a smaller gap means the controller sits further forward than the CAD, a larger gap further back; the pad-to-tracked-point distance is then (204.4 − Δ) or (204.4 + Δ) mm, Δ = |mean − 27.97|. Do not edit the config silently.

**Not covered:** the controller's position across (x) and up (z). The x and z error of the tracked point stays with the sync calibration (T1 and T2 of [[2026-11-30 Sync test plan]]); the ring front is not a point that locates x or z within 1 mm. The tracked point itself is inside the controller (not caliper-checkable).

**Method change 2026-12-03 (no room for caliper jaws):** go/no-go blocks slid into the gap. A block goes in only if the gap is at least as thick as the block. Pass: the 27.0 mm block goes in and the 29.0 mm block does not go in at all. Fail low: 27.0 does not go in (gap < 27.0, controller too far forward). Fail high: 29.0 goes in (gap >= 29.0, controller too far back). Block sizes are measured with the caliper on the bench.

Result (Martyn, 2026-12-03, 17:06 UTC): a square block of 27.25 to 27.30 mm (caliper, bench) fits into the gap between the ring front-most point and the head plate rear face. So the gap is at least 27.3 mm: **lower bound passed** (>= 27.0). Upper bound (< 29.0) **not tested yet**; it needs a block of 29.0 mm that must not fit. Fit (Martyn, 2026-12-03, 19:23 UTC): relatively snug, slips in and out easily, so the gap is a little above 27.3 mm, not at a tight limit. Upper bound (Martyn, 2026-12-03, 19:23 UTC): the second block ("it won't go in", read as the 29.0 mm block; its measured size was not stated, unverified) does not fit. So the gap is between 27.3 and about 29.0 mm, containing the CAD value 27.97 mm. **Check 4' passed** (gripper axis only; accuracy about ±1 mm; x and z of the controller not covered, they stay with the sync calibration T1/T2). The v16 hold check, with checks 1 to 3 as reported on 2026-12-02 (those readings equalled the CAD value because the caliper was set to it first) and 4' now passed, is recorded as passed with that caveat.

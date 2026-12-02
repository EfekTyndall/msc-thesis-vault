---
date: 2026-12-02
tags: [live, hardware, stand-in-handheld, robotiq, plan]
---
# Stand-in Handheld (Robotiq 2F-85 on the v16 handheld until the Dex1-1 arrives)

Related: [[2026-12-02 v16 hold check caliper checklist]], [[2026-11-24 RL4 Robotiq pick-and-place procedure]], [[2026-11-30 Sync test plan]], [[D10 Handheld mechanism]].

## 1. Plain version

**Idea (Martyn, 2026-12-02).** The Dex1-1 arrives early to mid-January. Until then, build a complete handheld from what exists: the printed v16 rod, sleeve, controller and D435i head, plus the lab's Robotiq 2F-85 (with its UR coupling plate) in place of the Dex1-1. Only one new part is printed: a clamp between the v16 rod and the Robotiq. Everything is then tested as a real handheld (delay measurement, calibration, trigger to gripper, cables), so the later Dex1-1 swap only changes the clamp and the offset file.

**Example.** The v16 rod is held; the trigger closes the Robotiq; the D435i head films the fingers; a sync take gives the camera-to-pose and gripper delays. Each of these runs today only with the dummy or on the robot.

**Constraints.** The lab has one 2F-85; it is on the UR10e, so RL4 (replay with gripper) waits whenever the handheld uses it (Martyn confirmed, 2026-12-02). Its RS-485 cable goes to a USB adapter and 24 V supply (photo, Martyn).

## 2. Facts read 2026-12-02 (coupling plate STEP `GRP-ES-CPL-062`, `hardware/robotiq-2f85-reference/files`)

- UR side: 4 holes Ø6.4 at 25.0 mm radius, 45° positions, i.e. bolt circle Ø50; this looks like the standard ISO 9409-1-50-4-M6 flange pattern (my reading, not checked against the Robotiq manual).
- Gripper side: other holes (for example Ø4.2 at x ±27, y ±16, Ø5 pattern) not yet identified; manual needed.
- Coupling thickness 16.9 mm (RL4 note, manual p. 64–65).
- Team driver: `RobotiqModbusGripper` (xr_teleoperate `teleop/robot_control/robotiq_2f85_node.py`), Modbus RTU over TCP to the station Pi's `ser2net` (gripper ID 10); our plug `software/gripper/robotiq_2f85.py` wraps it. One client at a time.

## 3. Proposed steps (not started)

1. Read the manual pattern (gripper side, connector position, mass) and confirm the UR-side pattern.
2. Concept for the clamp: a plate that takes the Ø50 / 4 hole pattern on one side and the v16 head interface (4 × Ø3.4, tongue) on the other. Design only after Martyn agrees.
3. Hand tip offset for this combination from Fusion, in its own versioned file; caliper checklist as for v16.
4. Cable and driver: first reuse the Pi bridge with long cables (no new code); Jetson-direct serial later if wanted.
5. Tests: hold feel and balance, camera view of the real fingers, rotation replay take, trigger-to-finger delay (sync test T2 needs a Robotiq version).

## 4. Open

- Martyn's OK for the plan; where the gripper cable ends (Pi bridge vs Jetson).
- Whether to print the clamp before or after reading the manual pattern.

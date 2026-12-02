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

## 2. Facts (coupling plate STEP `GRP-ES-CPL-062` read 2026-12-02; manual read the same day)

Source: Robotiq [2F-85 / 2F-140 General manual, 2021-06-23](https://blog.robotiq.com/hubfs/support-files/2F-85_2F-140_General_PDF_20210623.pdf) (page numbers not recorded; section names given).

- **Mount pattern (manual §5, "Coupling for ISO 9409-1-50-4-M6"):** the coupling GRP-ES-CPL-062 has 50 mm pitch circle, 4 × M6 clearance (low-head socket cap screws) and 1 × M6 dowel pin, standard ISO 9409-1-50-4-M6. The STEP shows the same: 4 × Ø6.4 at 25 mm radius (45° positions) and one Ø6 hole at 25 mm radius (90°, the dowel). The earlier "looks like ISO" reading is now confirmed.
- **Screws (manual §3, Multiple Grippers Installation):** coupling to mounting plate with the provided M6 × 12 mm screws and toothed lock washers; gripper to coupling with M5 × 25 mm. The coupling stays on the gripper, so the handheld clamp only has to take the M6 pattern.
- **Electrical (manual §3.5.2 to 3.5.3):** the gripper meets its coupling through a 10-spring-pin connector on its outer surface; the coupling carries the pigtail cable (GRP-CPL-062), which joins the device cable, power supply and fuse. So the cable leaves at the coupling, not at the gripper body.
- **Mass and centre (manual §5.2.3):** 2F-85 with coupling: 921 g, centre of mass 60 mm from the coupling along the gripper axis; TCP 174.0 mm (agrees with the pendant TCP in the RL4 note). Spec table also lists 925 g and 162.8 mm maximum height. For comparison the Dex1-1 handheld is about 846 g including controller (project memory, unverified), so the Robotiq handheld is heavier by roughly the controller + rod + sleeve mass on top of 921 g.
- **Coupling thickness 16.9 mm** (RL4 note).
- **Team driver:** `RobotiqModbusGripper` (xr_teleoperate `teleop/robot_control/robotiq_2f85_node.py`), Modbus RTU over TCP to the station Pi's `ser2net` (gripper ID 10); our plug `software/gripper/robotiq_2f85.py` wraps it. One client at a time.
- **Related work (in the bib):** RUMI ([avdiu2026]) is a handheld matched to the 2F-85 using a replica mechanism with its own servo, not the real gripper in the hand; our stand-in differs because the real gripper is carried.

## 3. Proposed steps (not started)

1. Done 2026-12-02: manual pattern, connector, mass (section 2).
2. Concept for the clamp: a plate that takes the Ø50 / 4 hole pattern on one side and the v16 head interface (4 × Ø3.4, tongue) on the other. Design only after Martyn agrees.
3. Hand tip offset for this combination from Fusion, in its own versioned file; caliper checklist as for v16.
4. Cable and driver: first reuse the Pi bridge with long cables (no new code); Jetson-direct serial later if wanted.
5. Tests: hold feel and balance, camera view of the real fingers, rotation replay take, trigger-to-finger delay (sync test T2 needs a Robotiq version).

## 4. Open

- Martyn's OK for the plan; where the gripper cable ends (Pi bridge vs Jetson).
- Whether to print the clamp before or after reading the manual pattern.

## 5. Clamp concept (proposed 2026-12-02, nothing drawn)

- **Finding:** per `hardware/realsense-d435i/README.md` the D435i head bolts onto the rod plate in place of the gripper clamp (4 × M3 × 16, 4 × Ø3.4 at x ±5, z ±15, tongue groove). Rod plate, head and gripper clamp therefore share one slot; the head cannot sit beside a clamp on the rod plate as built.
- **Option A (reuse head, print only the clamp):** a sandwich plate fixed to the head's front face with the same four M3 holes (longer screws, nut pockets in the new plate), carrying the Ø50 / 4 × M6 + dowel pattern of the Robotiq coupling and a cable exit. Needs the head's front face to be free and the camera (row 1, z 40 to 64) to clear the coupling disc (radius 37.5): to be checked in Fusion.
- **Option B:** one new part that replaces the head and carries both the camera plate and the Robotiq pattern; reprints the head, so it goes against "print only the clamp".
- **Lever arm (estimate):** manual 147.1 mm from the coupling face to the pad midpoint (open, RL4 note) plus the plate stack puts the pad about 245 to 250 mm from the tracked point, against 204.4 mm for the Dex1-1 v16. Computed in CAD later; the offset goes in its own versioned file.

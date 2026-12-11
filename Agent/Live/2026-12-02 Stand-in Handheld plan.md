---
date: 2026-12-02
tags: [live, hardware, stand-in-handheld, robotiq, plan]
---
# Stand-in Handheld (Robotiq 2F-85 on the v16 handheld until the Dex1-1 arrives)

Related: [[2026-12-02 v16 hold check caliper checklist]], [[2026-11-24 RL4 Robotiq pick-and-place procedure]], [[2026-11-30 Sync test plan]], [[D10 Handheld mechanism]].

> Sections 2, 5 and 6 contain errors. Section 7 corrects them and wins where they differ.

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

> Status 2026-12-02 evening (end-day): Martyn's OK given; one part `robotiq-head` saved (§14–16). Still open: print orientation and supports (decide 2026-12-03, then print); v16 hold check (caliper check 4 invalid, needs a replacement); `robot_tip_m` (flange to pad middle, measure at the robot); the printed d435i-head notes say row 1 but the robot uses row 3 (§16); optional cleanup in Fusion (Untitled drafts, two draft STEP backups, `robotiq-clamp`, `GRP-ES-CPL-062`). Older list below is superseded.

- Martyn's OK for the plan; where the gripper cable ends (Pi bridge vs Jetson).
- Whether to print the clamp before or after reading the manual pattern.

## 5. Clamp concept (proposed 2026-12-02, nothing drawn)

- **Finding:** per `hardware/realsense-d435i/README.md` the D435i head bolts onto the rod plate in place of the gripper clamp (4 × M3 × 16, 4 × Ø3.4 at x ±5, z ±15, tongue groove). Rod plate, head and gripper clamp therefore share one slot; the head cannot sit beside a clamp on the rod plate as built.
- **Option A (reuse head, print only the clamp):** a sandwich plate fixed to the head's front face with the same four M3 holes (longer screws, nut pockets in the new plate), carrying the Ø50 / 4 × M6 + dowel pattern of the Robotiq coupling and a cable exit. Needs the head's front face to be free and the camera (row 1, z 40 to 64) to clear the coupling disc (radius 37.5): to be checked in Fusion.
- **Option B:** one new part that replaces the head and carries both the camera plate and the Robotiq pattern; reprints the head, so it goes against "print only the clamp".
- **Lever arm (estimate):** manual 147.1 mm from the coupling face to the pad midpoint (open, RL4 note) plus the plate stack puts the pad about 245 to 250 mm from the tracked point, against 204.4 mm for the Dex1-1 v16. Computed in CAD later; the offset goes in its own versioned file.

## 6. Option A check (2026-12-02, from `d435i-head-v4-cadframe.stl`, computed; Fusion not opened)

- Head plate: y −16.94 to −7.94 (9 mm), x −27.5 to 18.0, z −33 to 22; its front face (y = −7.94) is a free flat 45.5 × 55 mm apart from the four nut pockets. The camera plate stands above it: y −16.9 to 4.2, z from 46 (rear part) and 52.6 (front part) up to 99.
- Robotiq coupling disc radius 37.5 mm about the gripper axis (x 0, z 0) reaches z 37.5, so it clears the camera plate by at least 8.5 mm (computed). The robot photo also shows camera and Robotiq side by side on the UR adapter, and the head copies that pose.
- Concept: sandwich plate (thickness t about 6 to 10 mm) on the head front face: shallow pocket 45.5 × 55 to locate on the head plate (the head front has no locating feature), 4 × Ø3.4 at x ±5, z ±15 with nut pockets and longer M3 screws (16 mm + t), Ø50 / 4 × M6 + dowel pattern on the front for the coupling, cable exit for the pigtail.
- Lever arm: pad midpoint y = −7.94 + t + 147.1; tracked point (−13.21, −99.97, 0); distance 245.5 mm for t = 6, 249.2 mm for t = 10 (computed; 147.1 mm from the manual, open pads). Dex1-1 v16: 204.4 mm.
- Unverified: jaw direction (the dowel position fixes the coupling's rotation; must be matched to the jaw axis x so `hand_tip_rot_cols` stays valid), real thread/hole fit of the printed plate.

## 7. First CAD concept and corrections (2026-12-02, Fusion)

**Plain version.** A first clamp is drawn and sits in its own assembly, but it is not ready to print: the cable plug on the official coupling model hits the rod. Everything else that was checked is clear. Example: with this clamp the pad middle is 245.4 mm from the tracked point instead of 204.4 mm.

- New Fusion files: `1 Parts/robotiq-clamp` (one body, not parametric, 43.6 cm³) and `2 Assemblies/ASM robotiq-path`. ASM real-path was not changed.
- Clamp: 12 mm plate, Ø62.8 boss 3.2 mm high (the coupling's back is a cup, Ø63 and 3 mm deep), 4 M6 with nuts, dowel hole, 4 M3 with nuts in the front, 3 locating lips, cable notch. Screws planned: 4 × M3 × 25, 4 × M6 × 12 (reasoned only).
- Checked (solid overlap / nearest gap): camera to coupling 4.9 mm, camera to gripper base 6.0 mm, camera to clamp 6.2 mm, clamp to rod 6.0 mm, coupling plug to head 0.4 mm. Clamp to coupling: 5.3 mm³ overlap, cause not found. Camera to head: overlap test failed, distance 0.
- **Open collision:** M8 plug of GRP-ES-CPL-062 overlaps the rod (78 + 233 + 191 mm³) at y about -27 to -17, z about -42 to -29. Whether the fitted coupling is this one is not checked: the photo shows a cable leaving sideways.
- Offset from CAD, open pads: (0.0428, -0.0140, -0.2412) m, provisional, not in any config. Method check: the same calculation gives back the v16 Dex1-1 value.
- Closing moves the pads 13.6 mm forward (thread "Check a printed clamp ring for the Robotiq", 2026-11-24), so one fixed offset fits one opening only.

**Corrections to this note:**
- Section 6 camera clearance of 8.5 mm counted the camera plate only, not the camera. A 6 mm plate is too thin.
- Section 6 lever arm used 147.1 mm. In the CAD the gripper sinks 2.9 mm into the coupling and the flange sinks 3.0 mm into its back, so flange to open pad middle is 141.0 mm. `robot_tip_m` (0.154) may therefore be about 6 mm too long; the ruler gave 150 mm. Not changed; to be measured.
- Section 2 "921 g with coupling": manual table, not weighed. Section 2 says the pendant TCP agrees; with the 7.25 mm adapter that is not settled.
- v16 caliper check 4 is not valid: the rear cap face is covered by the clamp plate, and the sleeve "front end" is a bounding-box edge of a tilted part. All four readings repeat the CAD number because the caliper was set to it first; check 3 was reported that way by Martyn, the others are not known.

## 8. Right coupling model (2026-12-02, later)

- Martyn's coupling is GRP-CPL-062 (pigtail cable to the device cable CBL-COM-2065-10-HF). Photos (Martyn): the cable leaves sideways through a grommet in the coupling ring, in a metal strain-relief spring, then bends down. The model used in section 7 (GRP-ES-CPL-062) is the wrong one, so the plug collision reported there is void.
- Official STEP: Robotiq support page entry "50 mm PCD with 4 x M6 (ISO 9409-1-50-4-M6)" for the 2F-85/140 grippers, file `GRP-CPL-062_20190819` ([source](https://blog.robotiq.com/hubfs/support-files/GRP-CPL-062_20190819-Sep-06-2024-02-27-08-1091-PM.step), 13.3 MB, sha256 62c7a97e...135b, downloaded 2026-12-02 on Martyn's yes). The entry "cable-to-wrist" is the ES coupling.
- Local copy `hardware/robotiq-2f85-reference/files/GRP-CPL-062_20190819.step` (git-ignored); Fusion `0 Reference/GRP-CPL-062_20190819` (imported, not placed in any assembly).
- Read from it: thickness 16.9 mm, Ø75, same 4 × Ø6.4 at 25 mm radius, dowel hole at 90 deg, locating spigot r31.5 on the robot side; the cable leaves radially, 90 deg around the ring from the dowel. Cable height along the axis and exact side not yet confirmed.
- Next (fresh thread): replace the ES coupling in `ASM robotiq-path`, check the cable path against clamp and rod, fix the clamp's cable notch, then re-run the checks.

## 9. Handoff (10 lines, 2026-12-02)

1. Goal: Robotiq 2F-85 on the printed v16 handheld until the Dex1-1 arrives; rod, sleeve and D435i head stay, only the clamp is printed. Martyn wants everything tested: hold, camera view, offset and rotation replay, trigger, delay.
2. Fusion: `1 Parts/robotiq-clamp` v1, `2 Assemblies/ASM robotiq-path` (still holds the wrong ES coupling). Right one: `0 Reference/GRP-CPL-062_20190819`. Never mix with ASM real-path. `real-adapter v16` shows as modified (cause probably the hidden clamp bodies): do not save it; `2F85_Opened` had unsaved changes before this work.
3. In the STEP frame of GRP-CPL-062: axis (x -65.8, y 1.9), rear rim z 202.56, contact face z 205.56 (3.0 mm deep cup, r 31.5), front rim z 219.46, dowel at +y; the cable spring leaves along +x, centre z 210.6, i.e. 8.0 mm in front of the rear rim (spring bounding box).
4. With the dowel down (CAD -z) as in the clamp, +x stays +x: the cable leaves along the jaw axis, 5.0 mm in front of the contact face (computed, not yet placed). The notch at the bottom of the clamp is then probably not needed.
5. Next: swap the coupling, re-run the overlap checks, remove the notch if free, find the 5.3 mm3 clamp/coupling overlap, recompute the offset (provisional (0.0428, -0.0140, -0.2412) m).
6. Screws planned: 4 x M3 x 25, 4 x M6 x 12, nuts; stock not checked; dowel pin.
7. Not valid: caliper check 4; controller position still unconfirmed. Readings were not independent of the CAD value.
8. To measure at the robot: flange face to pad middle (`robot_tip_m` 0.154 may be about 6 mm long, section 7). Do not change it without Martyn.
9. Driver: first the Pi bridge (`software/gripper/robotiq_2f85.py`), Jetson-direct not checked. RL4 (replay with gripper) has no gripper while it is on the handheld.
10. Ask Martyn before any download; nothing is printed before Martyn reviews the CAD.

## 10. Right coupling placed and clamp notch closed (2026-12-02, Fusion, not yet saved)

**Plain version.** The real coupling (GRP-CPL-062) now sits in `ASM robotiq-path` in place of the ES one. Its cable leaves sideways along the jaw line, 5.0 mm in front of the contact face, so the clamp needs no cable notch. Example: the cable's spring stays 3.5 mm from the clamp and 29.7 mm from the rod. For the comparison: the gripper did not move, so the pad is still 245.4 mm from the tracked point.

- **Clamp:** notch at the bottom closed (volume 43.57 to 44.54 cm³, one solid body). Checked against every visible solid in the assembly: no overlap.
- **5.3 mm³ overlap:** gone. Old clamp and new coupling give 0.00 mm³ (control: shifting the clamp 0.01 mm forward gives 13.7 mm³, so the check does see overlaps). It was found with the ES coupling; its cause there was not searched.
- **Nearest gaps (mm):** spring to clamp 3.5, to gripper base 2.4, to head 18.9, to rod 29.7; cable to clamp 3.7; overmold to clamp 0.25 (ring clearance is 0.1 on radius, so the ring touches first); coupling M3 screws to clamp 0.2; coupling to head 9.0, to rod 16.6, to camera 4.9; camera to gripper base 6.0.
- **Offset:** not recomputed from scratch. Gripper, rod and head positions are the same, the new coupling has the same thickness (16.9 mm) and seats, and the pad distance repeats (245.4 mm). Still provisional (0.0428, -0.0140, -0.2412) m, in no config.
- **Not resolved:** coupling to gripper model overlaps 0.2 mm on one ring (94.7 mm³, gripper ring at y 14.86, coupling floor at 15.06) plus 51.3 mm³ at the contacts. The rims meet at y 17.96, so the rim is taken as the stop (reasoned, not measured).
- **Model limits:** only the straight cable in the STEP was checked. The real cable bends down after the spring; that path, the camera USB cable and the jaw direction against the dowel are not checked.
- **Screws (reasoned):** M6 × 12 reaches 8.5 mm past the contact face, 4.5 mm into a pocket with a nut about 5 mm thick; a lock washer makes it less. M6 × 16 would stick out past the clamp back unless a washer of about 1 mm or more is used (12.5 - 12.0 = 0.5 mm).
- **Swap (reasoned):** the M6 heads sit inside the coupling, so the gripper must come off the coupling (4 × M5) to reach them. Each change between robot and handheld is 4 × M5 plus 4 × M6.
- **Open:** save `robotiq-clamp` and `ASM robotiq-path` (Martyn's OK), then update the clamp reference in the assembly (it still shows v1) and repeat the check there.

## 11. Camera view: handheld vs robot (2026-12-02, computed, nothing drawn)

**Plain version.** On the robot a flat disc (7 mm in the team CAD, 7.25 mm measured) sits between flange and coupling. On the handheld the 9 mm head plate and 12 mm clamp sit there. Example: the coupling's rear rim is 18.0 mm in front of the reference face instead of 7.25 mm, so the gripper is 10.75 mm further from the camera. For the comparison: the pads look about 7 % smaller and about 19 px higher (640 × 480). Camera position and 15° tilt match by design.

- Robot disc (`D435_Angled_Offset.step`): Ø75, flat (bore and holes only, no 63 mm raised ring among its cylinders), so the coupling is assumed to rest on its rim (not checked on the robot).
- View numbers: pad middle from the camera in CAD, row 1, fy 604; 10.75 mm shift. Row and side used on the robot not checked.
- The disc's dowel hole is on the camera-plate side. The CAD clamp has the dowel on the opposite side (-z): the gripper is turned 180°, so the cable leaves on the other side of the camera than on the robot. Jaw line is the same.
- With rim contact the CAD gives flange to open pad middle 7.25 + 144.0 = 151.25 mm (ruler 150, `robot_tip_m` 154). The "about 6 mm" in section 9 becomes about 3 mm. Not changed, to be measured.
- Option B (one new part replacing head and clamp, rim 7.25 mm in front of the rod plate, 10.25 mm thick at the ring) would remove the mismatch and is still one print. Strength and nut pockets not checked. Section 5 had rejected it only because it reprints the head.
- **Disc thickness 7 mm (Martyn, 2026-12-02; the 7.25 mm caliper value may be a wrong measurement).** With 7.0: gripper 11.0 mm further from the camera than on the robot, pads about 7.6 % smaller and about 20 px higher, flange to open pad middle 151.0 mm. The design target for option B is 7.0 mm. `rl4_robotiq.json` and the sim still use 7.25 mm (not changed).

## 12. One-part head, first draft (2026-12-02, Martyn's yes to design; not printed, not saved in Fusion)

**Plain version.** One part replaces camera head and clamp: the camera plate stays the same, the Robotiq coupling bolts straight on, with its rim 7.0 mm in front of the rod plate as on the robot. Example: pad middle 234.4 mm from the tracked point instead of 245.4 mm. For the comparison: same nominal camera-to-gripper distance as on the robot (row 1 and rim contact assumed, not checked on the robot).

- Unsaved Fusion document "Untitled" (body `robotiq-head`, one solid, 63.9 cm³); backup `dex1-1-handheld/hardware/robotiq-2f85-reference/files/robotiq-head-draft.step` (git-ignored). Existing Fusion files not changed by this step.
- Made from the d435i-head solid: camera plate kept; rod plate 6.8 mm plus Ø62.8 ring 10.0 mm thick; tongue groove, 4 M3 with nuts in the front; 4 M6 with nut pockets open at the back beside the rod; dowel hole on the camera side (as on the robot), so the cable leaves at -x.
- Screws (reasoned): M3 × 16 as before; M6 × 16 fits here (end 2.5 mm behind the back, beside the rod; nut fully engaged).
- Checked with coupling and gripper moved 11 mm back and turned 180°: no overlap with rod, coupling, cable or gripper. Control: 0.1 mm shift gives 190.7 mm³. Gaps (mm): camera to coupling 4.9, camera to gripper base 5.0, spring to head 3.5, to rod 20.9; overmold to head 0.25. Head to camera: overlap test failed (as before), gap 0 (the camera mounts on the plate; that plate is unchanged).
- Offset from CAD, open pads: (0.0415, -0.0133, -0.2303) m, provisional, in no config (old offset minus 11 mm along the gripper axis; the axis came from the camera rotation in the d435i README).
- Not checked: strength (6.8 mm plate outside the ring, web to the camera now 6.8 mm under the coupling), cable bend, print orientation and supports, M6 tool access in print, real parts.

## 13. Draft 2: team adapter with rod fittings only (2026-12-02; replaces section 12)

**Plain version.** Martyn: keep the team CAD's angle and thickness, change only what the handheld needs. Draft 2 is the team's `D435_Angled_Offset.step` itself (7.000 mm disc, 15° plate, Ø75, camera holes, dowel and M6 holes unchanged) turned so the camera is on top. Example: the pads are again 234.4 mm from the tracked point. For the comparison: camera and gripper mount follow the robot's own part; the robot's fitted row and rim contact are still not checked.

- Added: centre hole (Ø33.5) filled, because the 4 M3 holes fall inside it (5669 mm³). Removed: tongue groove, 4 × Ø3.4 holes, 4 M3 nut pockets in the front (280 mm³). Nothing else; volume 57.4 cm³, team part 52.1 cm³.
- Camera plate above z 50: 22 117.0 mm³ against 22 116.6 mm³ in the printed head.
- No ring into the coupling: the coupling rests on its rim and is placed by dowel and screws, like the robot part.
- Screws (reasoned): M3 × 16 (tip 0.96 mm from the coupling) or M3 × 14; M6 × 20 with plain nuts behind the disc, 0.68 mm beside the rod, no room for washers.
- Checked, coupling and gripper moved as in section 12: no overlap with coupling, cable or gripper (control 94.2 mm³ at 0.1 mm shift); overlap with the rod 0.23 mm³ (likely rounding at the shared face, not traced); camera overlap test failed, gap 0. Gaps (mm): spring to part 4.1, overmold to part 1.8. Camera to coupling 4.9 and to gripper base 5.0 (section 12, same positions). Offset as in section 12: provisional, in no config.
- Not checked: strength. The robot's disc is backed by the flange, this one only by the 24 mm wide rod plate. Cable bend, print orientation, real parts.
- Fusion: body `robotiq-head-team` in the unsaved "Untitled" document (draft 1 hidden there). STEP of that document: `robotiq-head-drafts-1-2.step`, git-ignored; it may contain all bodies.

## 14. Saved and strength estimate (2026-12-02)

- Martyn: save as `1 Parts/robotiq-head` (done, only the draft 2 body); thickening the back beside the rod is allowed; camera and gripper must keep the same position relative to each other. Not thickened for now, see estimate.
- **Estimate (hand calculation, not FEA, not tested):** 0.921 kg (manual), centre of mass 60 mm from the coupling plus 7 mm disc: 0.61 Nm at rest, 1.8 Nm with an assumed factor of 3 for movement. 26 N per M6 screw, 12.7 mm between M6 and the M3 hole line, 25 x 7 mm section (assumed): 1.6 MPa and 0.012 mm bend (E 2000 MPa assumed). A drop or a knock, layer adhesion and the camera plate are not covered.

## 15. New part in the assembly (2026-12-02)

- Martyn: camera on the robot is in the second row from the top, right holes; coupling and adapter have the same diameter; cable bend is fine; printing is decided 2026-12-03.
- `ASM robotiq-path`: `robotiq-head` replaces `robotiq-clamp` and `d435i-mount`; coupling and gripper 11 mm back and turned 180°. Camera in row 2, holes x -10 and 35 (12.5 mm to the +x side). Reading used: "top" = row nearest the disc, "right" = the +x pair seen from in front of the camera. To be confirmed by Martyn.
- Checked in the assembly: camera screw holes line up with the part's holes (35.0 and -10.0, measured). Gaps (mm): camera to coupling 14.7, to gripper base 14.7; spring to part 4.1, to rod 20.9; overmold to part 1.8. No overlap except 0.23 mm³ with the rod (not traced); camera to part: overlap test failed, gap 0. Coupling to gripper model overlap as in section 10 (147.9 mm³, not resolved).
- Section 11 view numbers and the camera pose used row 1 centred; not redone for row 2.
- Offset unchanged, provisional, in no config.

## 16. Camera row corrected (2026-12-02; replaces the camera row and camera gaps in section 15)

- Martyn counted from the row farthest from the coupling, so the row is the **2nd row from the far end = 3rd row from the coupling** (team z -80), right holes. Right pair as seen facing the camera: confirmed. Rim contact: Martyn answered yes.
- `ASM robotiq-path` v4: camera holes (35.0, -0.99, 78.0) and (-10.0, -0.99, 78.0) mm match the part's row 3 holes (measured). Gaps (mm): camera to gripper base 24.3, to coupling 24.7, no overlap; camera to part: overlap test failed, gap 0 (they touch). Other gaps unchanged.
- `real-adapter` (v16) and `2F85_Opened` (v1) not saved.
- The printed d435i-head notes recommend row 1; the robot uses row 3.

## 17. Old clamp not saved (2026-12-03)

`1 Parts/robotiq-clamp` (v1) is superseded by `1 Parts/robotiq-head`. Its notch-closed edit could not be saved: the save reports success but no version 2 appears, and Martyn sees the file stuck on "loading" in the Fusion data panel. v1 on the server is the version with the wrong-coupling notch. Not needed, not printed. Saved and current: `robotiq-head` v1, `ASM robotiq-path` v4.

## 18. Ring variant of the head (2026-12-03, draft, not saved in Fusion, not printed)

**Plain version.** Like the Dex1-1 clamp: an arm runs under the coupling from the plate and carries a ring around the gripper body; the top half is a screwed cap. Example: if the gripper is knocked downwards, the ring carries part of the load instead of only the 7 mm disc. For the comparison: camera and gripper positions are unchanged, so view and offset are unchanged.

- Martyn's sketch, measured from the screenshot: ring at about y 22 to 34 around the gripper body, arm below at z -38 to -44. The first reading in chat (collar on the coupling) was wrong, as was "gripper rear 84.9 mm wide": the rear body is a Ø75 cylinder from y 7.0 to 33.8; 84.9 mm is further forward.
- Reference: real-adapter v16 clamp base and cap (ring Ø49.2 on Ø49.0, 4 mm wall, 12 mm long, 0.5 mm split, 2 x M3 ears). Ours: Ø75.2 on Ø75.0, 4 mm wall, y 21.5 to 33.5, 0.5 mm split, 2 x M3 ears at x +-46 (M3 x 12 and nut, reasoned); arm 20 wide, 6 thick (Dex1-1: 10 wide).
- Two bodies in an unsaved "Untitled" document: `robotiq-head-ring` (69.8 cm3, head alone 57.4) and `robotiq-ring-cap` (6.8 cm3). STEP: `robotiq-head-ring-draft.step` (git-ignored).
- Checked against the bodies of `ASM robotiq-path` v4: no overlap with coupling, cable or gripper (open). Gaps (mm): ring to gripper 0.1 all round, cap to camera 20.7, ring to cable spring 19.5. The 0.23 mm3 rod overlap is a sliver at the shared face y -16.94 (rounding). Camera overlap test failed as before.
- Not checked: strength, gripper closing (only the open model), real body diameter, printing (the arm stands 50 mm off the plate).
- One more step per gripper swap: 2 x M3.

## 19. Ring variant, stronger corner (2026-12-03, replaces the arm in section 18; not saved, not printed)

- Martyn: the corner between plate and arm must be thick enough, curved like the Dex1-1.
- The flat arm (20 x 6 mm) is now a curved cradle 44 mm wide around the underside of the coupling: inner radius 38.5, outer radius 47 at the plate going down to 43 at the ring (8.5 to about 5 mm thick). Groove below the rod's tongue (z -33 down) closed.
- Solid cross-sections (measured): plate just under the coupling 308 mm2 (was 140, calculated), arm at y 0 351 mm2 and at y 15 288 mm2 (was 120, calculated). The plate stays 7 mm thick there; the gain is width. No inside rounding at the corner: the coupling fills it.
- Checked: no overlap with coupling, cable, gripper (open); only the 0.23 mm3 rod sliver; cradle to rod 1.9 mm; nothing removed from `robotiq-head`. A first try filled part of the tongue groove (52.7 mm3 overlap with the rod) and was corrected.
- Volume 78.7 cm3 plus cap 6.8. STEP: `robotiq-head-ring-draft-2.step`. Strength still not calculated.

## 20. Saved, and how strength is checked (2026-12-03)

- Martyn: "looks good". Saved as `1 Parts/robotiq-head-ring` v1 (both bodies). Not in the assembly, not printed.
- Strength has not been measured. Three ways: hand calculation, simulation in Fusion, load test on the printed part.
- Hand calculation at the corner (44 x 7 mm section, bending resistance 359 mm3, the plate alone, the bolts ignored): gripper at rest 0.61 Nm gives 1.7 MPa; an assumed 100 N knock at the ring (37.4 mm from the plate front) gives 10.4 MPa. Print material limit not looked up.

## 21. Print direction and plastic (2026-12-03, datasheets read; nothing printed)

**Plain version.** Martyn's test: the Dex1-1 clamp base (`adapter-clamp`) printed standing up (plate vertical, arm horizontal, slicer screenshot) snapped when the base was bent by hand. Example: bending the arm pulls the vertical plate along its height, which is the build direction, so the layers are pulled apart. For the comparison: the same applies to the stand-in head, so it is printed with the plate-and-arm plane lying flat on the bed (on its side).

- Datasheets (Martyn's links, read 2026-12-03; both PDFs had to be read from a local copy):
  - **PLA, "Innofil3D PLA"** (the shop listing says BASF Ultrafuse PLA; same product assumed, unverified), ISO 527, printed on an Ultimaker 2 at 210 °C, 2 shells, 45° infill. Tensile strength, XY / Z: 38.08 / 28.84 MPa at 100 % infill (Z = 76 %); 24.12 / 14.68 MPa at 50 % infill (Z = 61 %). Elongation at break XY / Z at 100 %: 2.84 / 1.10 %. E modulus XY / Z at 100 %: 2852 / 3150 MPa. Tg about 60 °C. Source: sheet p. 2.
  - **PETG, "PET-G Premium High Speed" (Spectrum)**: tensile strength 35 MPa, elongation at break 10 %, tensile modulus 2990 MPa (D 638), flexural strength 64 MPa and modulus 2000 MPa (D 790), Tg 80 °C, HDT 70 °C. Print orientation of the specimens and any Z value: not stated. Source: sheet p. 1.
  - Both sheets say the values are indicative only, not for design (the PETG sheet in its disclaimer). The PLA and PETG tests use different standards and specimens, so the numbers are not directly comparable.
- Corner check (hand calculation from section 20, assumed 100 N knock, no stress concentration): 10.4 MPa. Against PLA across layers: 2.8 at 100 % infill, 1.4 at 50 %; along layers: 3.7 and 2.3. PETG: no Z value, so no factor.
- Orientation reasoning: lie the plate-and-arm plane flat so the corner bends within the layers; the camera plate (tilted about x) lies in the same plane. Weak spots: ring bottom (hoop stress across layers, mostly compression), ear screws. Supports, overhangs and bed contact area not checked.

## 22. Correction: PLA datasheet (2026-12-03, replaces the PLA numbers in section 21)

Martyn: the PLA is Ultrafuse PLA Tough, not Innofil3D PLA. Source: BASF Ultrafuse PLA Tough technical data sheet, version 2.2 (20.10.2023), mechanical properties table; test specimens milled from printed blocks (solid), printed on an Ultimaker S5 at 220 °C, 0.4 mm nozzle, 40 mm/s.

| Property (ISO) | XY, flat | ZX, upright (layers across the load) |
| --- | --- | --- |
| Tensile strength | 40 MPa | 28 MPa (70 %) |
| Elongation at break | 7.4 % | 2.5 % |
| Flexural strength | 73 MPa | 51 MPa (70 %) |
| Charpy unnotched | 33 kJ/m2 | 10 kJ/m2 (30 %) |
| Charpy notched | 18 kJ/m2 | 2.5 kJ/m2 (14 %) |

- On its edge (XZ, annealed per the column header): flexural 75 MPa, Charpy unnotched 34 (54.1 annealed), notched 8.6 (19.8 annealed) kJ/m2. HDT A 55 °C, 65 °C annealed. Glass transition 62 °C.
- Annealing: 120 °C for 30 min; the sheet reports up to +2 % thickness and -1 % width on tensile bars. Not done to the ring unless the fit is measured afterwards.
- Corner (hand calculation, assumed 100 N knock, no stress concentration, solid material): 10.4 MPa against 28 MPa across layers (factor 2.7), 40 MPa along (3.8); against flexural 51 (4.9) and 73 (7.0). Infill and shells lower these.
- The earlier statement that PETG stretches "about ten times" further than PLA came from the wrong sheet. PLA Tough is 7.4 % flat against PETG 10 % (different standards and specimens, PETG print direction not stated), so the choice is open.
- Ring bore: 0.1 mm clearance on 75 mm is too tight for printing (the v16 clamp uses 0.2 mm; the D435i head note records prints up to 0.4 mm thicker on small features). Set from the measured gripper body.

## 23. Correction 2: PLA datasheet (2026-12-03, replaces sections 21 and 22 for the PLA numbers)

Martyn: the PLA in the lab is plain Ultrafuse PLA (version 4.3, 28.02.2020), not Innofil3D PLA (section 21) and not PLA Tough (section 22); the RS-Online copy was read from a local copy (the page refused a direct download). Source: BASF Ultrafuse PLA technical data sheet v4.3, mechanical properties table. The sheet does not state specimen print settings.

| Property (ISO) | XY, flat | ZX, upright | Upright as a share of flat |
| --- | --- | --- | --- |
| Tensile strength | 34.7 MPa | 21.2 MPa | 61 % |
| Elongation at break | 4.2 % | 1.2 % | 29 % |
| Flexural strength | 98.0 MPa | 54.9 MPa | 56 % |
| Charpy unnotched | 13.2 kJ/m2 | 4.3 kJ/m2 | 33 % |
| Charpy notched | 2.5 kJ/m2 | 1.7 kJ/m2 | 68 % |

- On its edge (XZ): flexural strength 105 MPa, Charpy unnotched 14.3, notched 1.9 kJ/m2. HDT 55 °C (1.8 MPa), 65 °C (0.45 MPa), glass transition 61 °C; drying 60 °C for 4 to 16 h.
- Corner (hand calculation, assumed 100 N knock, no stress concentration, solid material): 10.4 MPa against 21.2 MPa across layers (factor 2.0), 34.7 MPa along (3.3); against flexural 54.9 (5.3) and 98 (9.4). Infill and shells lower these.
- PETG (Spectrum, no direction stated): tensile strength 35 MPa, elongation at break 10 %. The earlier "ten times" stretch claim was wrong: PETG 10 % against PLA 4.2 % flat (2.4 times) and 1.2 % upright (8 times); different standards, PETG direction not stated, so indicative only.
- Unchanged: lay the plate-and-arm plane flat; ring clearance from the measured gripper body (0.1 mm is too tight).

## 24. Print settings proposal (2026-12-03, to be decided with Martyn; nothing printed)

- Martyn: all prints so far used 15 % sparse infill, including the Dex1-1 clamp that snapped; settings should follow the part. The datasheet strengths in sections 21 to 23 are for solid test pieces, so they do not apply to 15 % infill.
- Proposal (engineering reasoning, not from a datasheet): plate-and-arm plane flat on the bed (on its side); many walls instead of high infill, because bending stress is highest at the surface where the walls are: 0.4 mm nozzle, 8 to 9 walls make the 7 mm plate solid and 5 walls the 4 mm ring wall; infill about 40 % for the remaining core; the ring clearance set from the measured gripper body.
- Mass: at most about 100 g if fully solid (78.7 cm3 times 1.29 g/cm3, PETG specific gravity from the Spectrum sheet); 15 % infill is lighter.
- To test: hang about 2.8 kg (3 times 0.921 kg) on a dummy where the gripper's centre sits and measure the bend.

## 25. Assembly updated, print files (2026-12-03)

- Martyn confirmed the gripper body is 75 mm (calipers) and asked for the print files; printing planned for today.
- `ASM robotiq-path` v5 (saved): `robotiq-head-ring` replaces `robotiq-head`. Checks as in sections 18 and 19: no overlap with coupling, cable or gripper (open); rod sliver 0.23 mm3; gap head to cap 0.5 mm (the split); ring to gripper body 0.1 mm radial; camera holes at (35.0, -0.99, 78.0) and (-10.0, -0.99, 78.0) as before.
- **Correction to section 23:** the ring is bore 75.2 on 75.0, a clearance of 0.2 mm on the diameter, the same as the Dex1-1 clamp (49.2 on 49.0). I called it "too tight" by mixing 0.1 mm on the radius with 0.2 mm on the diameter. It stays; a fit-test set of three 4 mm gauge rings (bore 75.2, 75.4, 75.6) checks the printer. Closing the 0.5 mm split shrinks the bore by about 0.16 mm (reasoned), so with 75.2 the cap clamps lightly.
- Files (local, git-ignored, `dex1-1-handheld/hardware/robotiq-2f85-reference/files/`, STL in mm, high refinement): `robotiq-head-ring-v1-print-A-on-its-side.stl` (100 mm high, resting on the ring ear), `robotiq-head-ring-v1-print-B-plate-flat.stl` (plate back face on the bed, the orientation that snapped the Dex1-1 clamp), `robotiq-ring-cap-v1-print.stl` (flat, ring axis vertical), `robotiq-gauge-ring-75.2/75.4/75.6.stl`, `robotiq-ring-print-orientation.step`.
- Orientation A needs support under the plate and cradle side (the ring ear is the lowest point; plate side about 22 mm and cradle about 28 mm above the bed, estimated, not sliced). Not checked in a slicer.

## 26. Handoff to a printing thread (10 lines, 2026-12-03)

1. Goal: print the Stand-in Handheld head (`1 Parts/robotiq-head-ring`: one part with the 7 mm camera disc, curved cradle and gripper ring, plus a screwed cap), test it, mount the Robotiq 2F-85. Martyn prints today; nothing is printed yet.
2. Fusion: `robotiq-head-ring` v1 and `ASM robotiq-path` v5 saved; `robotiq-clamp` and `robotiq-head` are obsolete (clamp stuck on save). `real-adapter v16` and `2F85_Opened` show unsaved changes that are not from this work: do not save.
3. Files (local, git-ignored, `dex1-1-handheld/hardware/robotiq-2f85-reference/files/`): head STL A (on its side) and B (plate flat), cap STL, gauge rings 75.2/75.4/75.6, `robotiq-ring-print-orientation.step`. Not sliced; A needs support (section 25).
4. First print: the three 4 mm gauge rings on the real gripper body (75.0 mm confirmed); ring bore 75.2 equals the Dex1-1 clamp clearance (0.2 mm on the diameter).
5. Layers: Martyn's Dex1-1 clamp snapped when printed standing up (layers across the corner load); datasheets in sections 21 to 23; the lab PLA is Ultrafuse PLA v4.3 (upright tensile 21.2 vs flat 34.7 MPa), PETG Spectrum High Speed has no direction data.
6. Settings proposal (section 24, not from a datasheet): 8 to 9 walls, about 40 % infill (all earlier prints used 15 %), plastic open (PETG leaning), do not anneal the ring.
7. Test: hang about 2.8 kg on a dummy at the gripper centre (mass 0.921 kg from the manual, factor 3), measure the bend; Fusion has a Static Stress study (not tried).
8. Camera: row 3 from the coupling (second from the far end), right holes, as on the robot (Martyn); rim contact assumed (Martyn: same diameter).
9. Open: provisional offset (0.0415, -0.0133, -0.2303) m not in any config; gripper and coupling model overlap 147.9 mm3 (assumed rim stop); `robot_tip_m` (0.154) and the 7.25 vs 7.0 mm disc in configs; v16 hold check still open.
10. Ask Martyn before saving Fusion files, downloading anything, or changing configs; nothing goes to `dex1-1-handheld` Git.

## 27. Gauge-ring fit test and bore 75.4 mm (2026-12-03)

- Fit test (Martyn, PETG, 2 walls, 15 % infill, on the gripper body measured at 75.0 mm): 75.2 too small, 75.4 fits best, 75.6 a bit looser than 75.4.
- Split checked in Fusion before the edit: head and cap are two half rings with the same centre; each split face is 0.25 mm off the centre plane (gap 0.5 mm). So the bore stays round when open, and closing the gap would make it 0.5 mm shorter in the screw direction. The "about 0.16 mm" in section 25 was the rule for a ring with one slit and does not apply to this cap clamp.
- Result (reasoned, from the gauge test): at 75.4 the head and cap slide on snugly; the screws then squeeze the body before the 0.5 mm gap closes, so the gap stays partly open when tight. At 75.2 the halves would already be too tight before clamping.
- Edit: `robotiq-head-ring` in Fusion (save by script and by the connector did not create v2, Fusion still lists only v1; Martyn saves by hand): one Offset Faces feature, "bore 75.4 (gauge fit 2026-12-03)", on both bore faces (head and cap), 0.1 mm on the radius. Checked after the edit: both bores 75.400 mm, outer 83.2 mm and the split faces unchanged, feature healthy. `ASM robotiq-path` not updated (still v1 of the part).
- Files (local, git-ignored, same folder as section 25): `robotiq-head-ring-v2-print-A-on-its-side.stl`, `robotiq-head-ring-v2-print-B-plate-flat.stl`, `robotiq-ring-cap-v2-print.stl`. Placed in the same print pose as the v1 files (bounding boxes match to 0.01 mm). The cap changed too. v1 files kept; the folder `tmp-v2-designframe/` holds design-frame exports and can be deleted.

## 28. Grip shell, variant 2 (2026-12-04, draft)

Martyn gave the go for the full-wrap shell (option B1 (screwed full-wrap grip) in [[2026-12-03 Stand-in Handheld sleeve hold and grip leverage]]), variant 2 (pommel LEDs left open, palm rest beside them). Draft in an unsaved Fusion document: two halves with 4 × M3 lugs into inserts, 0.4 mm seam gap, same seat and rod boss as sleeve A, yoke behind the pommel (grip about 34 mm longer). No overlap with `ASM robotiq-path` v5; tracked point unchanged by construction. Details, checks and print directions: [[2026-12-04 Stand-in Handheld grip shell variant 2]].

Rejected by Martyn the same day (screw lugs affect comfort; the yoke has no clear purpose; the hand must hold the whole sleeve surface). Alternatives: [[2026-12-04 Stand-in Handheld grip alternatives]].

## 29. Sleeve R3 v40 (was v36): flat boss ends and longer front face (2026-12-10)

**Plain version.** After holding the first printed R3a, Martyn asked for two changes to the front half of both variants: (1) the two screw bosses on the grip-button side ended in a pointed cone; they now end flat, like the palm side; (2) the front face now reaches 8 mm further towards the controller head, so the middle finger wraps around sleeve instead of the sleeve's edge. Example: in the gun hold, the middle finger sits just below the trigger; on R3a it lay across the head-end edge of the sleeve (a 3.5 mm step), on v36 it lies on the new band. For the handheld vs VR comparison this changes nothing in the data path (tracked point, rod and camera are unchanged); it only affects comfort and how firmly the hand holds the sleeve.

- Fusion: `controller-grip` v36 (saved 2026-12-10). Boss sketches `R3 boss 0/1` edited: cone tip (42°) replaced by a flat end square to the screw axis, 1.5 mm below the insert-hole bottom, rim R0.5; boss 2.1 mm shorter, insert hole unchanged (Ø3.2 × 6). New features `R3x …`: sections at y −2 to −12 from the official controller model (3D distance 0.2 mm and 3.7 mm, notches closed with a 1.5 mm closing; script and data in `dex1-1-handheld/hardware/pico-4-ultra-official/r3_work/ext_sections.py`, local, untracked), lofted with the existing y 0 and y 2 sections, band kept below the window lip (z < −13.3 mm) and inside x < 9 mm (no thin wedge under the head flank), joined to both front halves, cavity re-cut, edges R0.6 (R1.0 and R0.8 failed). About +1.1 cm³ per front half.
- Checked (CAD, sampled official model, checked): band to controller ≥ 0.07 mm (the unchanged shell gives about 0 mm with the same sampling, so this is sampling error, not a tighter fit); band to trigger 8.1 mm; band to grip button 7.6 mm; below the band's top edge the controller only narrows, so the front half still comes off straight towards the front. Not checked: trigger over its full travel (static model), comfort.
- STLs (local, not in Git): `dex1-1-handheld/hardware/controller-grip/print-files/sleeve-R3-v36/sleeve-R3-v36-{R3a,R3b}-{front,back}.stl`, same frame as the first R3 STLs. Print queue item "Sleeve R3, v36" (dex1-1-handheld commit 22c4d0a).
- Open: the front half has no flat head end any more; print orientation (pommel end down, or head end down with tree support under the rim) to be chosen in the slicer with Martyn. Length 8 mm is Claude's pick from the size of Martyn's blue mark (reasoned only); 5 or 10 mm is a one-number change.
- **Update v40 (2026-12-10, replaces v36, which was not printed).** Martyn's review of v36: the boss ends were still not identical to the palm side, and the band looked patched on, with edges that did not flow and a part that stood off the controller. Rebuilt: (1) grip-side boss ends now the same cone with a flat end as the palm side (v38); (2) the extension is now part of the shell: the shell loft runs to y = −10 mm with sections morphed from the y 0 section along the official model's 0.2 mm and 3.7 mm distance surfaces (`r3_work/morph_sections.py`, local, untracked), so it lies on the controller with the same wall and clearance and has no crease at y 0; the edge is one smooth curve (trim sketch `R3 head-end edge`) from the palm seam to the original head end, which it joins just before the grip-button window; R1.2 round along the whole rim, R2 at the head-end/window corner (v39, v40). Checked (CAD): all features healthy; R3a front to official model no overlap, smallest gap 0.23 mm (v39; v40 only trims the edge). Front halves reach y = −7.8 mm.
- STLs v40 (local, not in Git): `dex1-1-handheld/hardware/controller-grip/print-files/sleeve-R3-v40/sleeve-R3-v40-{R3a,R3b}-{front,back}.stl`, bounding boxes checked against CAD, checksums in `controller-grip/SHA256SUMS`; print queue item "Sleeve R3, v40" (dex1-1-handheld commit 81b4764). The v36 STL lines above are superseded. Open: print orientation of the front half (slicer, with Martyn); comfort and trigger travel after printing.

## 30. Assembled with R3a: sleeve holds, rod joint does not (2026-12-11)

**Plain version.** R3a (screwed sleeve) with the Robotiq and D435i is assembled and the sleeve no longer opens under the gripper's weight. Rolling the handheld moves the sleeve on the rod. Example: a take with a wrist roll would shift the controller against the gripper, so the recorded pose would no longer give the gripper pose. This must be fixed before data collection.

- Martyn's observations: R3a is enough (R3b pin hinge not pursued further for now); rod starting to crack but still holding; joint between sleeve and rod loosens when rolled left or right; holding angle less comfortable than expected.
- Joint as built (`r3_work/build_r3.py`): rod block 14 × 16 mm face, two M3 inserts 8 mm apart on one line along the handle. Explanation (reasoned from CAD, not measured): with the line of screws roughly along the roll axis, only the half width of the face (about 7 mm) resists roll.
- Grip angle (Martyn, 2026-12-11): holding the controller with the sleeve alone, off the rod, feels fine, so Martyn attributes the discomfort to the gripper's weight (not measured).
- Open: crack location (photo), how to reduce or counter the weight load on the wrist, prior work on handle joints and grip angle (UMI and other handhelds) before any options.


## 31. Sleeve-to-rod joint: why it rolls and what to ask (2026-12-11, reasoned only, nothing in CAD)

**Plain version.** The rod pad is held to the sleeve by two M3 screws on one line along the handle. A twist about that line (what rolling the handheld does to the hanging gripper) is resisted by neither screw, only by friction on the 14 × 16 mm face and by the insert threads. Example: roll 90° and the 0.92 kg gripper pulls sideways on the pad; the pad pivots on its two screws like a door on its hinges. Sketch: `img/2026-12-11 sleeve-rod joint roll sketch.png`.

- Options to discuss (neither drawn): (1) screws side by side across the face, so they form a force pair; (2) rod cheeks or a key (tongue and groove) around the sleeve block so shape takes the twist and the screws only hold it down. Both are common in the handles in `Agent/Research/2026-12-03 Stand-in Handheld sleeve hold and grip leverage.md` §4 (GEAR UMI screws the handle to its body; TacUMI uses a flange-shaped handle); no source gives a sleeve-boss joint for a VR controller, so no direct precedent.
- Rod crack: photo and location still needed. Printed layers must not be loaded in peel by bending (print-strength rule); a crack in the bow near the pad would also point to the same twist load.
- Grip angle: Martyn attributes it to the gripper weight (not measured). Weight options are in the 2026-12-03 and 2026-12-04 notes (strap, balancer, forearm brace).
- Open questions to Martyn: do the screws or inserts turn, or does the pad shift on its face; where exactly the crack runs.
- Crack photos (Martyn, 2026-12-11): a hairline crack on the top face and another on the underside of the v16 rod, both where the rod meets the gripper plate (inside the bend, next to the lower pair of plate holes in one photo, rising from the plate in the other). Both follow the visible layer lines along the rod. Reading (reasoned from the photos, print orientation of this rod not checked): layer separation, i.e. the layers are being pulled apart, which is the loading the print-strength rule warns against; a roll twists the rod and loads exactly this corner. Photos kept by Martyn, not in the vault.
- Rod print (slicer file read 2026-12-11): `plate2a-real-adapter-v16-rod-PETG-nobrim.3mf`, printed flat (bed 115.9 × 133.3 mm, 24 mm tall), 0.2 mm layers, 4 walls, 15 % grid, PETG, normal supports. So layers lie in the bow plane: strong for in-plane bending, weak for twist (interlayer shear), which matches the crack along layer lines.
- Rod geometry (STL `real-adapter-v16-rod.stl`, section at x = 0, measured by horizontal cuts so slightly overstated): the neck below the plate is about 7 mm (z +20), 9 mm (z +10), 12 mm (z 0) thick in the bow plane, about 21 mm lower (z −20); 24 mm wide. The cracks sit in this neck. Sleeve pad: 24 mm wide, sleeve block 14 mm; both M3 screws on the centre line (x = 0). Picture: `img/2026-12-11 rod v16 neck and pad.png`.
- Options (reasoned, nothing drawn in Fusion): J1 screws side by side at ±4 mm; J2 cheeks (about 5 mm each side of the 14 mm block, the pad is already 24 mm); R1 thicker neck or gusset under the plate, R2 more walls and infill on reprint, R3 print on its edge is rejected (bending would open layers).
- Step 1 measured (2026-12-11, read-only; controller-grip v42 in Fusion, rod v16 STL): sleeve block on R3a front is 14 (x) × 16 (y 53 to 69) mm, flat square side faces 8.5 mm tall (z −31 to −22.5), shell above; M3 insert holes Ø4.1 × 7 at x −7, y 57 and 65 (block centre line). In the rod frame the screw line is at x ≈ −2.4 (counterbore −5.7 to +0.8), pad ±12 mm, so the block covers −9.4 to +4.6: free pad 2.6 mm on −x, 7.4 mm on +x. J2 (cheeks) needs the pad widened about 2.6 mm on −x for a 5 mm cheek; cheeks at most about 7 mm tall to stay clear of the shell; 0.2 mm gap per side (own choice, not sourced). Picture: `img/2026-12-11 sleeve-rod joint measured.png`.

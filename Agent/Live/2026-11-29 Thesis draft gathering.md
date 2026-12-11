---
date: 2026-11-29
tags: [live, thesis-draft, chapters]
status: living, gathering only; no polished thesis prose
---
# Thesis draft: everything so far, by chapter

## Plain version

**What this is.** One working note that collects what has been decided, built and measured so far, sorted by the ten thesis chapters in `Chapters/`. It is a shelf, not a text: each item says what it is, how sure it is, and where the proof lives. Nothing here is written as thesis prose yet.

**Why it is useful.** When a chapter is written (Writing step of the [[2026-11-24 Red Line roadmap]], final text April), the writer opens the chapter's section below, finds every fact with its source, and sees which parts were still moving. Example: for Chapter 4 the section lists the sync method (locked 2026-11-27) next to the fact that its test has not been run, so the text cannot claim a measured sync residual.

**What each mark means.** Designs and tests are still changing, so every item carries one mark:

| Mark | Meaning |
| --- | --- |
| 🔒 Locked | Decision recorded in `Decisions/` with status accepted; Martyn can still change it (his call alone) |
| ✅ Tested | Run on hardware or in simulation and passed; the result is in the linked report |
| 🟡 Open | Not decided, not run, or run only partly; must be checked before it is written as fact |
| ⚪ Dropped | Replaced or dropped; kept only so the thesis does not repeat a dead end |

Where a number has no measurement or source behind it in the linked note, it is marked "unverified". Codes always carry a plain name: D06 (recording and synchronisation), D07 (software and data format), D09 (calibration), RL1 (replay in MuJoCo on the Mac), RL2 (replay on URSim, the robot maker's simulator), RL3 (replay on the real UR10e in the air), RL4 (Robotiq open/close during replay), RL5 (D435i camera + recorder), RL6 (swap to the Dex1-1), G1 (trigger value vs travel), G8 (does pressing a button move the controller).

**What it changes for the comparison.** Nothing yet. It only records which parts of the method are already firm enough to describe (the replay pipeline RL1–RL4, the recorder format) and which are not (sync residual, trigger mapping, Dex1-1 data, all of C1–C4 (VR baseline, handheld equal data, handheld equal time, handheld + 10% teleop)).

**Depends on.** Marks were taken from the source notes on 2026-11-29 (read, not re-run). Newer lab results after 2026-11-27 are not included. Checked: every row links its source. Unverified: whether open PRs listed under "Software" have merged since 2026-11-27.

## How this note is kept up to date

Edit in place. When a decision changes or a test passes, change the mark and the link in the same edit and add the date in the row. Chapter hubs in `Chapters/` link here under "Open points". When a chapter's text is written, move its section's items into the hub and archive the section here.

## Source map

| Source | What it holds |
| --- | --- |
| `msc-thesis/docs/thesis-plan.md` | Research question, H1–H3, scope, conditions C1–C4, fairness rules, metrics, error budget, schedule, risks, decision log (§7) |
| `msc-thesis/docs/proposal.md`, `docs/research-notes.md`, `docs/hardware-specs.md` | Design baseline, evidence, part dimensions |
| `Decisions/D01`–`D10` | One note per design decision (all status accepted on 2026-11-29) |
| `Agent/Reports/`, `Agent/Research/` | What was done or measured; why options were chosen |
| [[2026-11-24 Red Line roadmap]], [[Waiting]] | Order of steps; open items |
| `msc-thesis/experiments/` | Only `_template/` exists; no experiment record has been written yet. Lab results so far are reports in the vault and logs under `msc-thesis/data/` (Mac only, not in Git; index [[2026-11-26 Test data layout]]; `data/DATA.md` has no rows yet) |
| `msc-thesis/analysis/` | Empty; no thesis figure script exists yet, so no figure below is final |
| `msc-thesis/thesis/chapters/*.tex` | Skeleton only (about 100–200 bytes each) |

---

## Chapter 1 Introduction ([[01 Introduction]])

| Item | Mark | Content and source |
| --- | --- | --- |
| Research question | 🔒 | Handheld vs VR teleoperation data for an industrial pick-and-place task with fine alignment: policy performance, collection efficiency, operator effort, and how much teleop data the handheld can replace (`thesis-plan.md` §1; approved with the proposal 2026-10-19) |
| Hypotheses H1–H3 | 🔒 | H1 equal operator time, handheld at least as good; H2 equal demonstrations, handheld somewhat weaker; H3 handheld + about 10% teleop closes most of the gap (`thesis-plan.md` §1). H3 should be framed as an open question: the mixing literature is mixed ([[2026-11-02 Research gaps]], summary 3) |
| Scope | 🔒 | Core: one arm, UR10e, one task, one policy family (π0.5 default). Stretch: H2 humanoid, bimanual (only on the H2), second task. Out: second policy family, RGB vs RGB-D experiment (`thesis-plan.md` §2; D08 (deployment)) |
| Contributions (draft numbering 1–5) | 🟡 | Draft list with status per contribution: [[2026-11-24 Contributions and own-work table]]. Contribution 1 (the C1–C4 comparison) and 2 (error budget) are planned, not yet measured. Martyn decides the final wording |
| Novelty framing | 🟡 | No paper in the bib compares handheld and VR teleop at equal demonstrations and equal operator time on one arm; closest is DM-UMI (surendran2026) ([[2026-11-02 Research gaps]], summary 1). The claim must be framed against DM-UMI |
| Company context | 🟡 | Daimler Truck; supervisor on leave until early 2027 (email only); a company AI-use guideline has not been checked ([[2026-11-24 AI use register]]) |

## Chapter 2 Background and Related Work ([[02 Background and Related Work]])

Outline gathered 2026-11-29 from the existing research notes and the 36 keys in `thesis/literature.bib`. Mark 🟡 = outline only, text not written. Keys marked "title only" were placed from the bib title; their content was not read in this pass and must be read in the original before citing (h_da rule: read every cited source). Thesis plan §8 "Draft the related-work outline" can be ticked once Martyn accepts this outline.

| Section (proposed) | Mark | Bib keys and facts already gathered | Source note |
| --- | --- | --- | --- |
| 2.1 Imitation learning and VLA policies (GR00T, π0.5) | 🟡 | Policy papers are **not** in the bib yet (Zotero additions pending: ACT, robomimic, Diffusion Policy, Open X-Embodiment, LeRobot; [[Waiting]], Writing). In the bib: ze2024 (3D Diffusion Policy, title only), xie2026 (LieSpline-DP; reviewed in [[2026-11-12 LieSpline-DP review for Dex1-1 on the UR10e]]). Action formats of GR00T N1.7 and openpi: relative actions, state handling | [[2026-11-18 GR00T and pi0.5 action format for handheld data]] |
| 2.2 Observation space: camera and depth | 🟡 | xue2026 (fisheye camera properties: a lens change collapses policies; wide field of view best evidenced); zhu2024 (Point Cloud Matters: depth helps inconsistently); yuan2025 (DepthVLA, title only); chen2024 (Mirage, title only) | D02 (policy camera), D03 (depth sensing) evidence |
| 2.3 UMI and its variants | 🟡 | chi2024 (UMI, GoPro SLAM, relative actions, about 6 mm); li2025 (ViTaMIn-B, Quest controllers, latency alignment 20 % to 70 % final-step success); zeng2025 (ActiveUMI, Quest controllers, robot gripper copy, 1–10 % teleop mix); ai2026 (HiFi-UMI, π0.5 on handheld data alone, relative actions, hardware trigger below 40 µs); cheng2026 (TacUMI, Vive Tracker, 540 g, encoder); liu2026 (RDT2, passive replica, Vive Trackers); zhaxizhuoma2025 (FastUMI, T265, nearest-timestamp pairing); wang2026 (UMI-3D, STM32 clock); choi2026 (UMI-FT, iPhone tracking); yin2026 (RAPID, MCAP, ZeroMQ, 25 ms window); xu2025 (DexUMI, delay config at export); nai2026 (humanoid manipulation interface); meza2026 (HandUMI), avdiu2026 (RUMI), kelemen2026 (soft fingers), georgadarellis2026 (gripper design vs demonstration quality), seo2025 (LEGATO), ohkawa2026 (YUBI), yang2026 (VISTA): title only | [[2026-11-18 UMI variants pose tracking and policy actions]]; `docs/research-notes.md` (twelve-system table) |
| 2.4 Handheld vs teleoperation: the closest prior work | 🟡 | surendran2026 (DM-UMI: handheld and teleop on a Franka, naive mix worse than handheld alone); zeng2025; ai2026; vanc2026 (comparison of kinesthetic, joystick, gesture; title only); zhou2026a (VR vs SpaceMouse; title only). Gap list: no equal-data and equal-time comparison, no workload measure, no sync residual | [[2026-11-02 Research gaps]] |
| 2.5 VR tracking accuracy | 🟡 | banaszczyk2024 (VR positioning with motion capture and a robot; method reused for the UR10e error budget); hu2024 (Apple vs Meta headset tracking, title only); kuhlmanndecanaviri2023 (SteamVR 2.0 accuracy and occlusion); kulozik2024 (Vive Ultimate Tracker precision); zhao2025 (XRoboToolkit, the input layer) | D04 (pose tracking) evidence; `docs/research-notes.md` "Tracking options" |
| 2.6 Recording, synchronisation and data formats | 🟡 | li2025, xu2025, chi2024, zhaxizhuoma2025, yin2026 (see 2.3); murooka2026 (RoboManipBaselines, one class per robot, basis of the SwapKit plug design). Outside the bib: UMI, DexUMI and ViTaMIn-B code lines, ethz-asl hand_eye_calibration, Kalibr, MCAP spec, LeRobot docs (marked "not in bib" in the source notes) | [[2026-11-27 Latency sync method comparison]], [[2026-11-23 Robot data formats]], [[2026-11-24 SwapKit modular framework options]] |
| 2.7 Positioning of this thesis | 🟡 | Contributions list ([[2026-11-24 Contributions and own-work table]]); DM-UMI (surendran2026) as closest work; HandUMI, RUMI and FastUMI as passive-handheld alternatives ([[2026-11-25 Handheld Rethink real gripper vs passive design]]) | as listed |

Not in the bib and needed for 2.x: [[2026-11-27 Sources to add to Zotero]]; DM-UMI (the closest work) is already in the bib as surendran2026.

**Added in the second pass (Daily and Meetings notes, 2026-11-29):**

| Item | Mark | Content and source |
| --- | --- | --- |
| Supervisor talk 2026-11-16 | ✅ happened | Supervisor accepted the real Dex1-1 as main path with the printed copy as unlikely fallback; one Jetson at the station approved (Path 2); UR10e first, bimanual only on the H2; station supply for the Dex1-1 (24–64 V, 3.5 A peak) still to be validated with a colleague ([[2026-11-16 Yanmei]], reported by Martyn) |
| VR-baseline trigger mapping | ✅ reported | The team's VR stack maps the trigger to open/close only (binary), reported by Martyn after the 2026-11-16 talk; the handheld mapping is therefore ours to choose (G2) ([[2026-11-16 Yanmei]]) |
| Force when a part resists (G9) | 🟡 | `dex1_1_service` has no force limit, so the control program must set it; Unitree's teleop clips the target at ±0.18 rad with kp = 5.0, about 0.9 N·m, about 54 N estimated, unverified ([[2026-11-16 Dex1-1 force limiting on contact]]) |
| Print findings behind the sleeve | ✅ measured | PETG sleeve v22 passed 20 snap cycles; PLA v21 snap loosened with use; seam tongue prints about 0.35–0.45 mm over CAD, holes about 0.1 mm under; insert hole CAD Ø4.1 prints 3.99 mm; PETG stringing came from wet filament; no brim ([[2026-11-16 PETG plate 1 stringing and snap fit]], [[2026-11-18 Plate 2c fit and sleeve slip diagnosis]], Daily 2026-11-17 and 2026-11-18) |
| Sleeve slip fix | ✅ measured, computed | Relief band leaves 0.9 mm gap at the adapter boss; one tape layer (0.29–0.30 mm, calipers) stops slip and twist; prototype comfort good, tracking works worn and neck-hung (Martyn's observation; [[D10 Handheld mechanism]]) |
| Rigid back-half offsets (v24) | ⚪ dropped | 0.2 and 0.3 mm offsets did not snap and broke the groove wall (D10, 2026-11-19) |

## Chapter 3 Handheld Interface Design ([[03 Handheld Interface Design]])

| Item | Mark | Content and source |
| --- | --- | --- |
| Gripper body: the real Dex1-1 is the handheld | 🔒 | D01 (handheld gripper body), 2026-11-16; printed passive copy frozen as documented fallback (frozen state 2026-11-05) |
| Policy camera: the Dex1-1's own RGB camera, moved between robot and handheld | 🔒 | D02 (policy camera). The Dex1-1 has not been delivered (expected around January 2027, at the latest mid-January, unconfirmed (Martyn 2026-12-02)), so this is not yet tested |
| Depth | 🔒 | D03 (depth sensing): RGB only; RGB vs RGB-D test optional, only if time remains |
| Pose tracking: PICO 4 Ultra Enterprise controller via XRoboToolkit | 🔒 | D04 (pose tracking); Vive Tracker 3.0 as fallback. Tracking accuracy on the UR10e is not yet measured (planned December) |
| Gripper width from the Dex1-1's own motor angle | 🔒 | D05 (gripper width sensing). Angle-to-width mapping untested (needs the gripper); ArUco or magnetic encoder only if the printed copy is resumed |
| Grip: controller as gun-hold grip inside a two-part PETG sleeve; real-adapter rod and two-piece clamp ring to the Dex1-1 | 🔒 design (rod v16, merged in PR #30 on 2026-11-30; printed, reported by Martyn 2026-12-02; hold check passed 2026-12-03 on the gripper axis (replacement check 4': gap head plate to controller ring 27.3 to about 29.0 mm by go/no-go blocks, CAD 27.97 mm; checks 1 to 3 on 2026-12-02 were set to the CAD value first, so weak; x and z not covered), caliper checklist in [[2026-12-02 v16 hold check caliper checklist]]); ✅ earlier prototype printed | D10 (handheld mechanism). Rod v16 (2026-11-30): controller raised so the PICO tracked point lies on the gripper axis, 204 mm behind the pad midpoint; gripper bolted to its rear cap without the flange block; Fusion overlap checks passed, hand feel untested. Earlier prototype: plate 4 v23 front + plate 1 v22 back + one tape layer; adapter v10 rod with clamp v14 (2026-11-19 to 2026-11-24), glued, so it cannot take the D435i head. Sleeve slip not fully solved ([[2026-11-18 Plate 2c fit and sleeve slip diagnosis]]); M3 inserts pending ([[Waiting]]) |
| Controller geometry reference | ✅ | Scan fitted to PICO's model within 0.22 mm median, 0.45 mm for 95 % of points; tracked point 5.5 mm below the nearest surface ([[2026-11-24 RL4 Robotiq pick-and-place procedure]], step 0.1) |
| Weight | 🟡 | Real Dex1-1 path about 846 g incl. controller vs printed copy about 438 g (project memory; source note not re-checked here, unverified). Delivered-gripper weighing pending |
| Handheld Rethink: real Dex1-1 vs passive swappable-tip handheld | 🟡 | Comparison note is ready; Martyn put it aside until the Replay Ladder is done (2026-11-29). Adapted HandUMI fallback plan: [[2026-11-25 HandUMI fallback adaptation plan]] (nothing ordered) |
| Trigger to gripper | 🟡 | G1 (trigger value vs travel) not yet run; G2 (trigger-to-gripper mapping): stage 1 binary with hysteresis close ≥ 0.9, open < 0.8 passed on the Robotiq in RL4 (dex1-1-handheld PR #23); stage 2 proportional vs binary waits for the Dex1-1. Test log: [[2026-11-10 PICO trigger test review]]. G9 (force cap on contact) needs gauge tests on the gripper |
| Camera field of view and occlusion | 🟡 | Unitree page 118×87° vs about 90×66° from a simulator calibration; unverified which applies ([[2026-11-25 Camera View Dex1-1 and D435i field of view]]) |
| Stand-in Handheld: Robotiq 2F-85 on the v16 handheld until the Dex1-1 arrives (printed head `robotiq-head-ring` with a screwed cap) | 🟡 | CAD saved in Fusion `1 Parts` and `ASM robotiq-path` v5 (2026-12-03); camera in row 3 of the head, camera to gripper base 24.3 mm, camera to coupling 24.7 mm (measured in Fusion); strength is a hand estimate (1.6 MPa per M6 screw, not FEA); fit test 2026-12-03 (PETG gauge rings on the 75.0 mm gripper body): bore 75.2 too small, 75.4 best, 75.6 looser, so the bore is now 75.4 mm; head not printed yet, v16 hold check passed 2026-12-03 on the gripper axis (replacement check 4', go/no-go blocks); `robot_tip_m` to measure at the robot; Dex1-1 delivery now expected around January, latest mid-January ([[2026-12-02 Stand-in Handheld plan]] §14–16). 2026-12-03: head printed and assembled; lifted by the controller, the sleeve snap seam opens and the grip is too short (about 1.8 N·m at the hand vs about 0.84 N·m for the Dex1-1, computed); fix options open ([[2026-12-03 Stand-in Handheld sleeve hold and grip leverage]]) |
| Stand-in Handheld: sleeve hold and grip leverage with the Robotiq | 🟡 open | Lift test 2026-12-03: the PETG snap-seam sleeve opens under the gripper's weight and the grip is too short; Velcro did not fix it. Estimated twist load about 1.8 N·m (Robotiq) vs about 0.84 N·m (Dex1-1), hand estimate, grip centre not measured; full-wrap shell with M3 seam screws was recommended, later dropped (Martyn, 2026-12-07) ([[2026-12-03 Stand-in Handheld sleeve hold and grip leverage]]). 2026-12-04: variant 2 draft (screwed shell with a yoke behind the pommel) drafted and rejected by Martyn the same day (screw lugs hurt comfort, yoke unclear); alternatives (hand holds the whole sleeve, or controller at the back with its trigger sent separately) under study ([[2026-12-04 Stand-in Handheld grip shell variant 2]], [[2026-12-04 Stand-in Handheld grip alternatives]]). 2026-12-07: deep research: no source quantifies a sleeve's effect on PICO tracking; strength is a load-path question, rod-fixed handle (TacUMI, GEAR UMI precedent) or sleeve the strong fingers hold; open ([[2026-12-07 Strong sleeve tracking and ergonomics deep research]]) 2026-12-07: route R2 (front half extended to y 0, two M3 screw lugs on the palm-free −x seam only, +x stays a snap) drafted in Fusion, unsaved, not printed ([[2026-12-07 Sleeve front shell and rod merge Fusion check]] §7); seam moved to the +x grip-button side with M2 inserts (Martyn); assembly simulation: the seam must slope from z +12 to +6 toward the pommel, redrawn as `sleeve-R2 v2` (unsaved, not printed; screws y 31 and 50, head end y 0; §8 and §9 of the same note; head opening redone and rounded after his review, §10; opening tightened to the grip button on the official model, §12; palm seam snap replaced by two M2 screws in pads at y 31 and 50, §13; alternative palm pin hinge (five knuckles, 2 mm pin) built as a switchable variant, §14). 2026-12-08: rebuilt clean as `sleeve-R3` (smooth shell from the official model, identical screw bosses, palm variants screws and hinge; unsaved, not printed; hinge swing and controller contact checked in CAD, §15) | 2026-12-08 R3 step 2 (CAD, unsaved): M2 holes Ø3.2 × 6, bosses Ø6.4, ≥ 1.38 mm to the controller; removal simulation: back half free, front half needs about 1 to 1.8 mm edge flex on the button side ([[2026-12-07 Sleeve front shell and rod merge Fusion check]] §16); 2026-12-08 evening: boss ends matched, saved as `controller-grip` v33, four STLs exported, print next; M2 screws and inserts ordered; [[2026-12-07 Sleeve R2 thread handoff]]); 2026-12-10: R3a printed, "OK" by Martyn, inserts set wrongly so reprint ([[2026-12-10 Sleeve R3a first print result]]); v40 (replaces v36): flat grip-side boss ends and front half extended toward the head as part of the shell, smooth edge, CAD checked, printed 2026-12-10: R3a OK so far, R3b hinge holes tight and support residue on knuckles ([[2026-12-11 Sleeve R3 v40 handoff]]) ([[2026-12-02 Stand-in Handheld plan]] §29).; 2026-12-11: R3a assembled with the Robotiq, sleeve stays closed; rod cracking, sleeve-to-rod joint moves in roll, grip angle uncomfortable ([[2026-12-02 Stand-in Handheld plan]] §30) |

## Chapter 4 Recording, Synchronisation and Calibration ([[04 Recording, Synchronisation and Calibration]])

| Item | Mark | Content and source |
| --- | --- | --- |
| One station computer, one clock | 🔒 | D06 (recording and synchronisation): one Jetson AGX Orin at the UR10e station runs the gripper program, camera, XRoboToolkit and recording (approved by the supervisor 2026-11-16). Target: residual sync error about 10 ms or less. The 500 Hz gripper loop with a real gripper is untested |
| Sync method | 🔒 locked 2026-11-27; ✅ tested: camera delay repeatability passed 2026-12-11 (+6.0 ms, SD 3.2 ms); delay measured once per session, short T1 take at session start (Martyn 2026-12-11) | One delay number per device in the versioned calibration file; at export every stream is shifted onto the camera frame times (as UMI, DexUMI, ViTaMIn-B do, code read not run). Camera matched to the PICO pose by rotation at a fixed marker board; gripper delay by UMI's sine test; robot / VR teleop delay a separate topic. Marker-board check still needed (rigid mount gives geometry, not timing; answered 2026-11-30). Thesis-plan §4 error-budget row and D09 (calibration) latency row aligned to this method 2026-12-02. Test plan written 2026-11-30; scripts built (dex1-1-handheld PR #31), desk-tested on synthetic data. First real session 2026-12-01: calibration take passed (intrinsics RMS 0.15 px), the one delay take failed the 90 % board-found bar (53 %) and was deleted; no delay number yet, five delay takes left for 2026-12-02: [[2026-11-30 Sync test plan]] (section 11). T1 result and procedure: [[2026-12-11 T1 sets 2 and 3 result]], explainer `Agent/Explainers/2026-12-11 T1 sets 2 and 3 explained.html`. Source: [[2026-11-27 Latency sync method comparison]]; plain Q&A with worked examples for the method chapter: [[2026-12-09 Sync Method explained]] |
| No measured PICO controller delay exists in prior work | 🟡 | Deep research 2026-11-27 found none, so the thesis would report the first |
| Clock facts | ✅ measured | Pi clock about 16.3 s behind the station Jetson; D435i read on the Jetson as a plain V4L2 webcam instead (no offset, no drift): receive − kernel stamp median 32.2–32.5 ms, SD 1.4 ms over three 60 s takes ([[2026-11-25 RL5 camera and recorder plan]], R4b and Retest) |
| Camera stall | ✅ tested | One 2.5 s stall in a 60 s take; none in three further 60 s takes after the writer-thread fix (dex1-1-handheld PR #24), and none in a 10 min take (2026-11-30: 17 981 frames, 30.0 Hz, largest gap 36.2 ms, no hole); cause of the first stall not proven (the file writer's longest single write was 4.08 s in the 10 min take, absorbed by the queue without a frame gap) ([[2026-11-25 RL5 camera and recorder plan]]) |
| Calibration subsystem | 🔒 | D09 (calibration): versioned files; three cadences (per build, after reprint, per session); every dataset records its calibration version |
| Controller-to-tip transform | 🔒 | D09: fixed offset read from the Fusion CAD assembly (no robot hand-eye); basis TacUMI, RDT2 and the UMI code; revisit if a replay misses grasps from tip offset error |
| Camera-to-controller offset (D435i optical frame vs the PICO tracked point) | ✅ read from CAD; 🟡 not checked on a real take | Read 2026-12-01 in Fusion `ASM camera-offset` (PICO controller + sleeve-A, rod v16, D435i head v4, official D435i body), camera on row 1. Depth origin (left IR imager) 6.1 mm right, 45.8 mm up, 117.1 mm forward of the tracked point, 126 mm away; camera looks 18.5° down and 8.1° to the right. Colour lens 14.93 mm beside the depth origin, same plane (factory extrinsics read on the station Pi, D435I firmware 5.16.0.1; matches the 15 mm assumed). Sources: D400 datasheet Table 4-17 (depth start 4.2 mm behind the glass) and Table 4-20 (17.5 mm to the left imager). Lens positions are not in the CAD body model. The T1b check (CAD rotation against the board-measured one) is still to do. Written up in dex1-1-handheld PR #34 (head README) |
| Recording buttons | ✅ | G8 (press test) 2026-11-27: a press moves the pose about 1 mm median (max 2.7 mm), the same size as normal hand motion; start by double-click A, stop B, cancel by side grip (team bindings, recorded in D06 History 2026-12-02); cut first and last 2 s of each take (2 s is a proposal, not measured). Trigger and menu button not measured. Recorder code changed 2026-11-30 (dex1-1-handheld PR #29, merged 2026-11-30); tested live with the real PICO right controller on the station Jetson 2026-11-30: double-click A then B saved takes (2 of 2), A then side-grip double-click discarded the take; camera 30.0 Hz no hole, controller samples 79–80 Hz (not 90; cause not checked) ([[2026-11-27 G8 press test result]]) |
| Demo rejection rules | 🟡 | Deliberately undecided until after the Replay Ladder; evidence log [[2026-11-24 Demo rejection rules evidence log]] |
| Dropped sync ideas | ⚪ | Screen clock, robot sine run, board wave with `delay_xcorr` (archived; [[2026-11-23 RL5 sync test findings]]) |

**Added in the second pass:**

| Item | Mark | Content and source |
| --- | --- | --- |
| Link headset to Jetson to SDK | ✅ measured | Station Jetson received 1558 trigger packets in about 52 s, 3 lost (0.19 %), one 0.66 s gap; the SDK returns zeros for about 6.5 s after `init()`; trigger arrives in 8-bit steps (multiples of 1/255) (Daily 2026-11-17, 2026-11-18, 2026-11-25; [[2026-11-17 Station Jetson setup and install plan]]) |
| Team VR stack facts | ✅ read from code | `servoJ` at 125 Hz, joint limit 0.3 rad/s, TCP 0.174 m along tool0, Robotiq binary open/close over Modbus, closed = 215/255 (read from a ZIP copy on 2026-11-20; the clone pinned at 7e6c754 was made 2026-11-23; whether the ZIP values match what runs at the station is not checked) ([[2026-11-20 Replay Ladder RL1-RL2 setup]]) |
| Jetson replay performance | ✅ measured | Precompute of take-01 on the Jetson 46.4 s (30 W mode), 11.8 ms per tick; commands identical to fractal-pc (8.9×10⁻¹⁶ rad) ([[2026-11-25 Jetson Move replay install plan]]) |
| Table layout | 🟡 | One shared start mark plus pick and place outlines on the robot's table (Daily 2026-11-20); start pose HOME_FACE, table 113 mm below the UR base face, pads 345 mm above the table (ruler, RL4 note §7) |

## Chapter 5 Data Pipeline and Policy Training ([[05 Data Pipeline and Policy Training]])

| Item | Mark | Content and source |
| --- | --- | --- |
| Raw recording | 🔒 | D07 (software and data format), 2026-11-23: every stream raw in MCAP with original ns timestamps; alignment offline; export to LeRobot; no HDF5 step. Reason: multi-rate timing, append-only crash safety, alignment can be redone ([[2026-11-23 Robot data formats]]) |
| Recorder file layout | 🔒 | D07, 2026-11-26: MCAP in the team's VR bag layout (ROS 2 topic names and types, CDR, one file per take), own Python writer, no ROS 2 runtime; robot control stays on `ur_rtde` ([[2026-11-26 Team bag recorder and RL5 format]]) |
| Recorder implementation | ✅ camera-only tests; 🟡 full take | dex1-1-handheld `software/recorder/` (PR #24): 60 s camera-only takes pass (about 1780 frames per take, 29.8 fps, 161 MB per minute). A recorded handheld take with controller + camera + replay (step R6) has not been done |
| Action representation | 🔒 | D07, 2026-11-18: end-effector actions relative to the current pose plus absolute gripper width; pose state relative or left out; no per-session room-to-robot-base calibration. Basis: UMI, HiFi-UMI. Whether GR00T N1.7 / openpi train with it is untried ([[2026-11-18 GR00T and pi0.5 action format for handheld data]]) |
| Export to LeRobot | 🟡 | Not written. Open: one v2.1 export for both models or two outputs; video compression loss ([[Waiting]], Export). Training layout 30 Hz, LeRobot v2 for GR00T (`msc-thesis/CLAUDE.md`) |
| Policy and training | 🔒 plan; 🟡 resources | π0.5 (openpi) first; 100–300 demonstrations per task and condition; fine-tuning needs a GPU of at least 24 GB (openpi README: more than 22.5 GB for LoRA). fractal-pc has 12 GB; a larger team PC is being asked for ([[2026-11-19 UMI-style recording and training pipelines]]) |
| Framework "SwapKit" | 🔒 | D07, 2026-11-24, option A: thin framework with three modes (teleoperation, recording, replay), robot / gripper / camera / input as swappable plugs, built inside RL4–RL6; team stack stays an outside dependency at a pinned commit; H2 stays a stretch goal ([[2026-11-24 SwapKit modular framework options]]). Portability test (same episode on two grippers) only in the March buffer |
| Simulator | 🔒 | MuJoCo for all tests; the end-product simulator is decided near the end |
| Where recordings live | ✅ | One place on the Mac, `msc-thesis/data/`; lab machines hold only clones ([[2026-11-26 Test data layout]]) |

## Chapter 6 Device Characterisation ([[06 Device Characterisation]])

Plan (`thesis-plan.md` §4): tracking error, sync residual, and replica vs real gripper (only if the printed copy is resumed). None of the three is measured yet. What exists is pipeline evidence that is not an error budget:

| Item | Mark | Content and source |
| --- | --- | --- |
| PICO controller pose error at the gripper (controller on the UR10e flange, robot pose as ground truth) | 🟡 planned, December | Method of Banaszczyk et al. (`thesis-plan.md` §4). Not run; RL3 compares robot commands with robot encoders, not the room, so it is **not** a tracking-accuracy measurement |
| Headset placement (worn vs neck-hung) | 🟡 | A 120 s neck-hung SDK test kept tracking (0.4 % stalled samples, longest 0.27 s); to be measured on the UR10e (D04) |
| Sync residual | 🟡 | Not established. Camera vs pose delay test 2026-12-08: five takes mean +16.8 ms, SD 7.5 ms (bar 5 ms, failed); gripper test not run ([[2026-12-08 T1 camera delay result]]). Camera delay repeatability passed 2026-12-11 with the rule fixed beforehand: +6.0 ms, SD 3.2 ms (an earlier set that day failed from a clock jump; mean differs from 2026-12-08 by about 10 ms; [[2026-12-11 T1 sets 2 and 3 result]]). PICO time axis: headset stamp (packing time, headset clock) with a fitted line; arrival-time axis gives the same delay within 1 ms on the five takes, checked 2026-12-09 ([[2026-12-09 Which PICO timestamp for T1]]) |
| Trigger and press data | ✅ measured, small sample | MuJoCo trigger run 2026-11-09: 425 UDP messages in about 14 s, 0 lost; 90 Hz source rate read from code ([[2026-11-10 PICO trigger test review]]). G8 table in Chapter 4. Data rate in the G8 run was 52–71 rows/s, not 90 (cause not checked) |
| Data gaps in recordings | ✅ observed | Gaps of 0.66 s (2026-11-18) and 0.78 s (take-01, 2026-11-23) in pose logs, cause unknown ([[2026-11-23 RL1 replay in MuJoCo first run]]) |
| Camera on the test rig | ✅ | The flange D435i sees only the 2F-85 fingertips in the bottom ~30 % of its frame, so RL5 images are sync-test data, not vision training data |

**Added in the second pass:**

| Item | Mark | Content and source |
| --- | --- | --- |
| Candidate task parts | 🟡 | Task not yet chosen (see below). Parts measured 2026-11-16: zinc-plated steel sleeve 59.70 mm high, outer Ø 27.16 mm, inner Ø 16.42 mm; orange elastomer bushing 60 mm high, outer Ø 52.77 mm, bore not measurable; the sleeve slides in by hand, a loose fit, not a press fit (calipers, Martyn; `msc-thesis/docs/hardware-specs.md`). Open questions asked at the 2026-11-16 talk (real parts or stand-ins, success criterion, tolerance, presentation) were not covered in Martyn's report ([[2026-11-16 Yanmei]]) |
| Robot availability | ✅ | UR10e free for Martyn without booking (2026-11-19) |
| GPU access | 🟡 | fractal-pc: one RTX 3080 Ti, 12 GB; the team has a couple of PCs with NVIDIA GPUs; larger PC being asked (openpi LoRA above 22.5 GB; GR00T N1.7 fine-tuning 40 GB+ recommended; Daily 2026-11-19) |

## Chapter 7 Experimental Design ([[07 Experimental Design]])

| Item | Mark | Content and source |
| --- | --- | --- |
| Conditions C1–C4 | 🔒 | C1 VR teleop N demos (baseline), C2 handheld N demos, C3 handheld at the operator time of C1, C4 C3 + about 10% teleop (`thesis-plan.md` §3) |
| Fairness rules | 🔒 | Same observation space, same start-position grid, same operators with alternated order, same policy and settings, operator time from first start to last end incl. resets (`thesis-plan.md` §3) |
| Evaluation | 🔒 plan; 🟡 power | 20 rollouts per condition (80 total), Wilson 95% intervals, Fisher's exact test. At 20 vs 20, Fisher detects 50 % vs 80 % with only about 41 % power; keep or change is open ([[2026-11-02 Research gaps]], summary 4) |
| Metrics | 🔒 | Success rate and per-stage success; demonstrations per hour, setup time, unusable share; NASA-TLX and usability questionnaire; hardware cost and cost per successful demonstration |
| Task | 🟡 | Not defined: objects, alignment tolerance, start-position grid. The 19 Nov definition was wrong and not restarted ([[2026-11-24 Red Line roadmap]], step 5) |
| Data collection plan | 🟡 | January, after the mid-January gate; confirm teleop data format, policy family and camera views with the team ([[Waiting]]) |
| Deployment | 🔒 | D08: validate on the UR10e; H2 only if time remains; demonstrations the robot cannot execute are filtered out |

## Chapter 8 Results ([[08 Results]])

No thesis results exist yet (training is planned for February; 80 evaluation rollouts, schedule `thesis-plan.md` §5). Planned tables and figures, all unproduced: success rate per condition with Wilson intervals and Fisher tests; per-stage success; demonstrations per hour, setup time and unusable share; NASA-TLX; cost per successful demonstration; the error-budget figures of Chapter 6. `msc-thesis/analysis/` is empty, so every figure script is still to be written. Results of the pipeline checks are listed below in "Replay Ladder evidence" and belong in Chapters 4–6 as method validation, not in the results chapter, unless Martyn decides otherwise.

## Chapter 9 Discussion ([[09 Discussion]])

Items already known that the discussion will need (second pass, from the sources above): the printed copy vs real gripper trade-off (weight, camera match); the Handheld Rethink outcome; limits of the Replay Ladder (Robotiq stand-in, wrong camera view, no accuracy measured against the room); sample-size power (Chapter 7); AI-use limits ([[2026-11-24 AI use register]]).

## Chapter 10 Conclusion and Outlook ([[10 Conclusion and Outlook]])

Gathered from the plan and roadmap: stretch goals (bimanual and H2, SwapKit portability test, depth comparison) are future work if not reached; they are dropped if replay with the Dex1-1 does not succeed by mid-January 2027 (`thesis-plan.md` §5).

---

## Replay Ladder evidence (method validation, gathered)

The Replay Ladder is the interim plan (decided 2026-11-20) while the Dex1-1 and its camera are delayed: the same pipeline rig is built and tested step by step on a replacement gripper and camera, so only the gripper driver and camera change when the Dex1-1 arrives. Placement in the thesis is my assumption: a short "pipeline validation" section in Chapter 5, with the timing results in Chapter 4. Martyn decides. Rationale and hardware: [[2026-11-20 Interim hardware while the Dex1-1 is delayed]]. Explainer of the four replay steps: `Agent/Explainers/2026-11-25 From Recording to Robot.html`.

| Step | Mark | What was done and measured | Source |
| --- | --- | --- | --- |
| RL1 (replay in MuJoCo on the Mac) | ✅ passed 2026-11-23 (Martyn's visual check) | Recorded controller path drives the MuJoCo UR10e through the team's inverse kinematics (imported at pinned commit 7e6c754, not copied). Take-01 (43.2 s, 3377 samples, 78 Hz mean): IK error RMS 0.8 mm; sim tracking RMS 6.8 mm, max 66.1 mm from servo lag on a fast move. Team URDF vs MuJoCo model: 0.7 mm mean after a 16.55 mm flange correction. The headset-axis assumptions hold qualitatively, not measured | [[2026-11-23 RL1 replay in MuJoCo first run]] |
| RL2 (replay on URSim on fractal-pc) | ✅ passed 2026-11-23 | No protective stop; URSim vs MuJoCo tool path per tick RMS 1.8 mm, max 9.5 mm; ends 0.0 mm from target. Fixes: Remote Control must be on in the pendant; joint targets computed before streaming (IK about 20 ms per solve vs 8 ms tick); RTDE frequency set to 125 Hz | [[2026-11-23 RL2 replay against URSim first run]] |
| RL3 (replay on the real UR10e in the air) | ✅ passed 2026-11-23 (Martyn's visual check) | Take-02 (28.2 s, 8–10 cm slow moves): robot tracking RMS 3.3 mm, max 8.7 mm; robot vs MuJoCo per tick RMS 1.0 mm, max 2.2 mm; highest joint speed 0.15 rad/s; no protective stop. Safety layers: small take, allowed box, 0.3 rad/s limit, dry runs, person at the emergency stop. "Actual TCP" comes from the robot's own encoders, so it shows the robot followed commands, not where the tool was in the room | [[2026-11-23 RL3 real UR10e replay procedure]] |
| RL4 (Robotiq open/close during replay) | ✅ passed 2026-11-25 | Take with the Dex1-1 dummy (30.4 s). Real UR10e with hysteresis: tracking RMS 6.5 mm, max 21.8 mm; 6 gripper commands each within 40 ms of the simulation; no flicker. Scope narrowed on 2026-11-25: no object picked (moved to RL6). Not covered: collisions other than the table plane, G1 | [[2026-11-24 RL4 Robotiq pick-and-place procedure]] |
| Jetson Move (replay on the station Jetson) | ✅ passed 2026-11-25 | Same take: tracking RMS 6.49 vs 6.48 mm on fractal-pc; gripper commands within 33 ms | [[2026-11-25 Jetson Move replay install plan]] |
| RL5 (D435i camera + recorder) | 🟡 in progress, not passed | Done: Jetson and Pi read-only checks, 60 s camera-only takes (Pi path and Jetson path), writer fix, G8 press test. 10 min camera-only take passed 2026-11-30. Done: PR #29 merged 2026-11-30 (G8 button bindings, live-tested). Open: sync test (camera delay T1 run 2026-12-08, repeatability failed, [[2026-12-08 T1 camera delay result]]; passed 2026-12-11, [[2026-12-11 T1 sets 2 and 3 result]]; gripper test not run), controller + camera + replay take (R6), then export | [[2026-11-25 RL5 camera and recorder plan]] |
| RL6 (swap to the Dex1-1) | 🟡 waits for delivery | RS-485 check, delivery check list, G9, G2 stage 2, first real plug swap, pick-and-place; gate mid-January 2027 | [[2026-11-24 Red Line roadmap]] |

Answered 2026-11-30: the marker-board camera check is still needed. The rigid mount gives the geometry, not the timing; the test plan is [[2026-11-30 Sync test plan]].

## Decision log pointer

Dated decisions with reason and "revisit if": `msc-thesis/docs/thesis-plan.md` §7 (rows up to 2026-11-27). Details: `Decisions/D01`–`D10`. Not copied here to keep one master.

## Not yet gathered

- Chapter 2 text (an outline is gathered); Chapters 8–10 hold only plans, since no results exist.
- Second pass 2026-11-29 read `Meetings/` and the Daily notes of 2026-11-16 to 2026-11-25. Daily notes of 2026-10-23 to 2026-11-13 and 2026-11-26 to 2026-11-30 were not read in full; the 2026-11-03 intern meeting was never held (dropped 2026-11-19) and holds only a question list.
- Papers in the bib marked "title only" in Chapter 2 were not read in this pass.
- Experiment records: none exist; the first one should be written when the next real-robot or recorder run is done (copy `msc-thesis/experiments/_template/`).
- Bill of materials and costs (`proposal.md`, "Bill of materials") for the cost metric.

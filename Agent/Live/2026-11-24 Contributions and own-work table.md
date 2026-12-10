---
date: 2026-11-24
topic: Thesis contributions list and built / adapted / reused table (draft for Martyn)
status: draft, living; Martyn decides the final wording
---
# Contributions and own-work table

Purpose: make Martyn's own work visible to both examiners (ABPO §22(1) "independently", §23(1) written grade justification) and feed the AI register ([[2026-11-24 AI use register]]). The introduction gets the numbered contributions; the methods chapter gets the table.

## Draft contributions (introduction)

Each contribution names the result that backs it. Status as of 2026-11-24.

| # | Contribution | Backed by | Status | Why it counts |
| --- | --- | --- | --- | --- |
| 1 | Controlled comparison of handheld and VR-teleoperation data for one policy (π0.5 default) on an industrial pick-and-place task: equal data, equal operator time, handheld plus about 10% teleop (conditions C1–C4 (VR baseline, handheld equal data, handheld equal time, handheld + 10% teleop)) | Success rates with Wilson intervals and Fisher's tests, 80 rollouts (thesis plan §3) | planned, Feb 2027 | DM-UMI (surendran2026) found naive mixing worse than handheld alone; a matched comparison is still open, so any outcome is a result |
| 2 | Error budget of a VR-controller-based handheld: controller pose error at the gripper tip and sync residual, measured on the UR10e | Error-budget measurements (thesis plan §4) | planned, Dec 2026 – Jan 2027 | Thesis plan §4: no UMI-style system reports these together |
| 3 | Operator workload and collection efficiency of handheld vs VR (NASA-TLX, demonstrations per hour, unusable share) | Metrics table (thesis plan §3) | planned, Jan 2027 | Research gaps note (2026-11-02), summary 2: no handheld paper measures workload |
| 4 | A handheld that carries the real Dex1-1 on a PICO 4 Ultra controller grip, so handheld and robot share the same gripper | CAD, print tests, mass and cost; replay with the Dex1-1 by mid-January (gate) | prototype printed; Dex1-1 not delivered | Design is Martyn's (sleeve, adapter, trigger mapping); no precedent found for this combination (unverified beyond the bib) |
| 5 | One recording, export and replay pipeline for both data sources with swappable robot, gripper and camera (working name SwapKit) | Same episode replayed on two grippers (Robotiq 2F-85 and Dex1-1); Replay Ladder RL1–RL3 (MuJoCo, URSim, real UR10e) passed | partly built | Supports the fairness rules; framed as the means, not the main claim (options note [[2026-11-24 SwapKit modular framework options]]) |

## Built / adapted / reused (methods chapter)

- **Built:** designed and made in this thesis.
- **Adapted:** existing work changed for this thesis (what was changed is named).
- **Reused:** used as is, cited.
- **AI-assisted:** Claude wrote or co-wrote it (details in the AI register). Martyn's part is in "Own work".

### Hardware

| Part | Category | Source | Own work | AI-assisted |
| --- | --- | --- | --- | --- |
| Grip sleeve around the PICO controller (PETG, two halves) | built | own CAD, Fusion | design, 20+ versions, print tests | CAD edits partly via the Fusion connector |
| Adapter rod + two-piece clamp ring to the Dex1-1 | built | own CAD | design, fit tests on the printed dummy; v16 layout set by Martyn (2026-11-30) | partly: v15/v16 rod and assembly edits via the Fusion connector |
| Robotiq head `robotiq-head` (Stand-in Handheld; replaces the clamp plate and the D435i mount) | built (CAD saved 2026-12-02; printed and assembled 2026-12-03) | own idea and constraints; team adapter and Robotiq coupling STEP as reference | separate assembly, one-new-part limit, camera row and rim contact set by Martyn (2026-12-02); print decision 2026-12-03 | yes: drawn by Claude via the Fusion connector |
| Grip shell `grip-shell` (Stand-in Handheld, variant 2; replaces the snap sleeve) | built (draft CAD 2026-12-04, rejected by Martyn the same day, not printed) | sleeve A seat and boss (own); Glock shell pommel frame as precedent | option and variant chosen by Martyn | yes: drawn by Claude via the Fusion connector |
| Sleeve R2 draft `sleeve-R2 draft` (Stand-in Handheld; longer front half + M3 screw lugs on the palm-free seam) | adapted (draft CAD 2026-12-07 from sleeve A, unsaved, not printed) | sleeve A (own) | route R2, screws only on the palm-free side (from Martyn's hold photos) | yes: drawn by Claude via the Fusion connector |
| Sleeve R2 version 2 `sleeve-R2 v2` (Stand-in Handheld; seam moved to the grip-button side, M2 screws, head end y 0) | adapted (CAD 2026-12-07 from sleeve A, unsaved, not printed) | sleeve A (own) | seam line, screw side, joint choice | yes: drawn by Claude via the Fusion connector |
| Sleeve R3 `sleeve-R3` (Stand-in Handheld; clean rebuild of R2 v2, palm screws or pin hinge) | built (CAD 2026-12-08 from the official PICO model; saved v33, R3a printed 2026-12-10; v36 2026-12-10 withdrawn; v40 2026-12-10 exported, smooth front extension) | opening outline and screw layout from sleeve R2 v2 (own decisions) | review findings, seam line, joint choices; v36 changes asked by Martyn after holding R3a | yes: drawn by Claude via the Fusion connector |
| T1 live check page and recording helper (`record_preview.py`, `t1_record.sh`, dex1-1-handheld `software/sync/`) | built (on main 2026-12-03, not yet run on the Jetson) | test design and runs by Martyn | tests designed by Martyn | yes: written by Claude Code |
| PICO 4 Ultra Enterprise controller and headset | reused | PICO | — | no |
| Controller shape reference | reused | Thingiverse 7350019 scan, CC BY | used as reference geometry | no |
| Gun-shell reference for grip and trigger | reused (reference only) | Printables 1481698, CC BY 4.0 | not printed | no |
| Dex1-1 gripper | reused | Unitree | — | no |
| Dex1-1 dummy and shell for fit tests | adapted | Unitree STEP, simplified | shell generation, printing | script: yes |
| Robotiq 2F-85, D435i, UR10e | reused | lab | — | no |

### Software

| Part | Category | Source | Own work | AI-assisted |
| --- | --- | --- | --- | --- |
| XR input (controller pose, trigger) | reused | XRoboToolkit (zhao2025) | — | no |
| UR10e IK, arm controller, HOME_Q, base yaw | reused (outside dependency, pinned) | team fork of Unitree `xr_teleoperate` | — | no |
| Dex1-1 driver | reused | Unitree `dex1_1_service`, `unitree_sdk2` | build on the station Jetson | no |
| UR10e and H2 simulation models | reused | MuJoCo Menagerie (BSD-3), unitree_mujoco (BSD-3) | model check against the team URDF | check script: yes |
| Dex1-1 camera view scene (MuJoCo) | adapted | Unitree `unitree_ros` Dex1-1 URDF and meshes (BSD-3) | idea and task parts | scene and render script: yes |
| Robot connection | reused | ur_rtde, URSim | — | no |
| Pose and trigger logging | built | dex1-1-handheld `software/xr/` | requirements, lab runs | yes |
| Replay in MuJoCo, URSim and on the real UR10e (Replay Ladder RL1–RL4, incl. Robotiq open/close; runs on the station Jetson since 2026-11-25) | built | dex1-1-handheld `software/sim/`, `software/gripper/` | requirements, safety limits, all lab runs | yes |
| Recorder (raw MCAP) and LeRobot export | built (recorder since 2026-11-26, dex1-1-handheld `software/recorder/`, PR #24; export planned) | format choice D07 (data format): team bag layout, CDR, own writer | decision, Jetson take runs | yes |
| Trigger-to-gripper mapping and force cap | built (planned) | gaps G2 (mapping) and G9 (force limit) | design decisions, tests | expected |
| Controller-to-tip offset | adapted | D09 (calibration): fixed offset from the CAD assembly | CAD measurement | partly |
| Policy (π0.5 or GR00T) and training code | reused | model authors | training runs, settings | no |

### Method

| Part | Category | Source | Own work |
| --- | --- | --- | --- |
| Hypotheses H1–H3 and conditions C1–C4 | built | motivated by UMI (chi2024), HiFi-UMI (ai2026), ActiveUMI (zeng2025) | design of the study |
| Pose error measurement on the robot | adapted | Banaszczyk et al. (banaszczyk2024) | applied to the controller on the UR10e flange |
| Sync test | adapted | UMI (chi2024), ViTaMIn-B (li2025); robot motion as time reference adapts UMI's cross-correlation (App. A.0-A3) | Replay Ladder RL5 (camera + recorder) test; plan [[2026-11-25 RL5 camera and recorder plan]] (AI-assisted); 2026-11-26: delay by cross-correlation (`delay_xcorr.py`), same idea as the team's `diag/analyze_diag.py`; desk board wave proposed, not chosen; explainer "Sync Explainer" 2026-11-27 (AI-assisted). 2026-11-27: earlier approach scrapped by Martyn (explainers archived, `delay_xcorr.py` removed, dex1-1-handheld PR #26); method now per device, shifted at export, camera matched to the PICO pose by rotation (adapts UMI, DexUMI, ViTaMIn-B and ethz-asl hand_eye_calibration), [[D06 Recording and synchronisation]]. 2026-11-30: test plan [[2026-11-30 Sync test plan]] (AI-assisted, P11; ChArUco board and gripper sine analysis reuse UMI code, T1 adapts hand_eye_calibration and Kalibr; nothing run yet). 2026-12-08: T1 takes recorded by Martyn, analysed with Claude (AI-assisted, P18); repeatability failed, [[2026-12-08 T1 camera delay result]] |
| Recorder buttons (G8 (press test)) | adapted | team `xr_teleoperate` bindings (`teleop/teleop_bindings.py`), double-click start/stop; press test measured by Martyn | [[2026-11-27 G8 press test result]]; dex1-1-handheld PR #29 (AI-assisted); 2026-12-02: sync scripts, ChArUco board generator and T1 calibration take (PRs #31–#34, AI-assisted; take recorded by Martyn) |
| Workload questionnaire | reused | NASA-TLX | — |
| Statistics (Wilson intervals, Fisher's test) | reused | standard methods | — |

## Open

- Contribution 4 "no precedent" is checked only against the bib; a wider search needs Martyn's OK.
- Contribution 5: option A chosen 2026-11-24 (SwapKit built inside the Replay Ladder; recorded in [[D07 Software and data format]]).
- Hardware AI-assisted entries ("partly") need Martyn's own estimate of what he did in Fusion himself.

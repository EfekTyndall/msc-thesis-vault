---
date: 2026-11-24
topic: AI use register (living note, source for the thesis "Register of AI tools used")
status: living, updated by every thread whose output may enter the thesis
---
# AI use register

The h_da EIT flyer "AI Use for Students" (Version 04/2026, Rev. 1, uploaded by Martyn 2026-11-24) requires, for a final thesis, that every disclosed AI use is (1) cited with the tool and its primary prompts, IEEE style, and (2) listed in a table "Register of AI tools used". This note collects both while the work happens, so the thesis table can be copied out in April instead of rebuilt from memory. ABPO §22(9) (signed declaration of independent work, all aids named) is the legal basis.

## What the flyer says for a final thesis

| Category | Uses |
| --- | --- |
| No disclosure needed | brainstorming a topic and gathering ideas; introduction to research and literature searches; arranging references |
| Allowed if disclosed | AI-generated text (with citation rules); suggesting a structure; images, graphics, diagrams; translation; **coding: only in agreement with the examiner**; data analysis; grammar, style, language; **presentations: only in agreement with the examiner** |
| Always | check every AI output for accuracy; read every cited source in the original (hallucinated sources); state functional uses of AI tools |
| Company | the supervising company's AI guideline must also be followed (footnote 1); Daimler guideline: not yet checked |

## Open actions

- [ ] Agreement with the examiner on AI-written source code (dex1-1-handheld, analysis scripts) and on AI-assisted presentations; ideally in writing.
- [ ] Check whether Daimler has an AI-use guideline that applies to the thesis.
- The two items above are tracked in [[Waiting]], Writing (2026-11-24 day close).
- [ ] Before any history rewrite of dex1-1-handheld at handover: refresh the commit list below (see Handover.md).

## Register (thesis table draft)

Columns as in the flyer's example 3. "Sections" is filled once the thesis chapters exist. "Own input" states what Martyn did: tested, measured, decided, revised.

| GenAI use | Sections | Own input | AI tool | Remark |
| --- | --- | --- | --- | --- |
| Source code: replay pipeline (MuJoCo, URSim, real UR10e; RL4 gripper program and Robotiq plug, PR #22), pose and trigger logging (dex1-1-handheld `software/`) | methods, system chapter (tbd) | Requirements and safety limits set by Martyn; every script run and checked on the lab hardware (Replay Ladder RL1 (replay in MuJoCo on the Mac), RL2 (URSim on fractal-pc) and RL3 (real UR10e in air) passed 2026-11-23) | Claude (Anthropic), Claude Code | Needs examiner agreement (coding). Commit evidence: `2026-11-24 AI-assisted commits.csv` |
| Planning and design documents (msc-thesis `docs/`: proposal, thesis plan, research notes, hardware specs) | tbd (only if text is reused) | Decisions taken by Martyn; text revised by Martyn | Claude (Anthropic) | Text taken into the thesis must be cited or rewritten |
| Literature searches and research summaries (vault `Agent/Research/`) | none directly | Sources read in the original via Zotero before citing | Claude (Anthropic) | Search support needs no disclosure; summaries reused as thesis text do |
| CAD edits in Fusion (handheld sleeve, adapter; rod layout v15/v16 and ASM real-path v26 on 2026-11-30, P10) via the Fusion connector | hardware chapter (tbd) | Design intent, dimensions and every print test by Martyn; for v16 Martyn set the layout (controller higher and behind the gripper, tracked point on the axis, v14 finger clearance, flange block dropped) | Claude (Anthropic) | "Other outputs" in the flyer's sense; disclose if CAD is shown |
| Explainer pages, diagrams, mind maps (e.g. D01 (handheld gripper body) mind map, data-format explainer) | tbd (only if a figure is reused) | Content checked by Martyn | Claude (Anthropic) | Scrapped 2026-11-27 (archived, not used in the thesis) |
| RL4 (Robotiq open/close during replay) procedure and pose analysis: start pose HOME_FACE by inverse kinematics on the team UR10e model, PICO controller model lined up with the scan in Fusion, fingertip offsets (vault `Agent/Reports/2026-11-24 RL4 Robotiq pick-and-place procedure.md`) | methods, experiments (tbd) | Start-pose direction, recording with the dummy, and the camera-adapter correction by Martyn; jaw direction and 170 mm measured by Martyn at the robot; HOME_FACE not yet checked on the robot | Claude (Anthropic), Claude Code, Fusion connector | Simulation and CAD values unverified until measured at the robot |
| RL4 (Robotiq open/close during replay) setup file `rl4_robotiq.json`: `hand_tip_pos_m` switched from the v14 to the v16 value (2026-12-02, P12); hardware folder cleanup (vault `Agent/Live/2026-12-02 Hardware folder cleanup and v16 hand tip.md`) | methods, experiments (tbd) | Value comes from Martyn's Fusion assembly and `real-adapter/README.md`; v16 printed by Martyn; not yet replayed on the robot | Claude Code | Value copied, not computed by the AI |
| Stand-in Handheld (Robotiq 2F-85 on the v16 handheld): one printed part `robotiq-head` (saved in Fusion `1 Parts`) and assembly `ASM robotiq-path` v4 in Fusion (2026-12-02, P13; plan [[2026-12-02 Stand-in Handheld plan]] §14–16) | methods (tbd) | Idea, one-new-part limit, separate assembly, camera row and rim contact answers by Martyn; not printed; strength is a hand estimate, not FEA | Claude Code via the Fusion connector | CAD not yet printed or tested on the robot; coupling/gripper model overlap 147.9 mm³ unresolved |
| Stand-in Handheld sleeve hold and grip leverage: diagnosis and fix options for the sleeve opening under the Robotiq (2026-12-03, P14; [[2026-12-03 Stand-in Handheld sleeve hold and grip leverage]]) | methods (tbd) | Lift test, photo and observations by Martyn; load figures are hand estimates | Claude (project thread) | nothing changed in Fusion or printed; grip-centre position not measured |
| Stand-in Handheld grip shell, variant 2: draft CAD `grip-shell` (two screwed halves, yoke behind the pommel) in an unsaved Fusion document, print STLs (2026-12-04, P15; [[2026-12-04 Stand-in Handheld grip shell variant 2]]) | methods (tbd) | Choice of full-wrap shell and variant 2 by Martyn; seat and boss reused from his sleeve A | Claude Code via the Fusion connector | rejected by Martyn 2026-12-04 (screw lugs hurt comfort, yoke unclear); full-wrap screwed shell dropped 2026-12-07; not printed |
| Stand-in Handheld grip alternatives: one-piece sleeve or controller at the back, hold photos read and slide-on check computed from the scan (2026-12-04; [[2026-12-04 Stand-in Handheld grip alternatives]]) | methods (tbd) | Hold photos and the decision to reject variant 2 by Martyn; slide-on distances computed, not measured | Claude (project thread) | P-number not available, Martyn to link; grip form not yet chosen |
| Strong sleeve, tracking and ergonomics deep research: web sources read, options compared (2026-12-07, P16; [[2026-12-07 Strong sleeve tracking and ergonomics deep research]]) | methods (tbd) | Martyn's AI-mode chat and the request for deep research | Claude Code, web search and fetch | sources not in bib listed in the note; reasoned only |
| Stand-in Handheld sleeve R2 draft: front half extended to y 0 and two M3 screw lugs on the palm-free seam, new component `sleeve-R2 draft` in `controller-grip` (2026-12-07, P17; [[2026-12-07 Sleeve front shell and rod merge Fusion check]] §7) | hardware chapter (tbd) | Route choice, screws only on the palm-free side (from his hold photos) and finger measurements by Martyn | Claude Code via the Fusion connector | unsaved draft; not printed |
| Stand-in Handheld sleeve R2 version 2: seam moved on the grip-button side, two M2 screws, both halves to y 0, assembly simulation; component `sleeve-R2 v2` (2026-12-07, P17; [[2026-12-07 Sleeve front shell and rod merge Fusion check]] §8–9) | hardware chapter (tbd) | Seam line, screw side and joint choice by Martyn; first draft rejected by him | Claude Code via the Fusion connector | unsaved; not printed |
| Stand-in Handheld sleeve R3: clean rebuild from the official PICO model (smooth shell, spline seam, identical screw bosses), palm variants screws and pin hinge, fit and swing checks; component `sleeve-R3` (2026-12-08, P17; [[2026-12-07 Sleeve front shell and rod merge Fusion check]] §15) | hardware chapter (tbd) | Review findings (patch lines, tongue, hanging wall, unequal bosses), seam side, joint choice and both palm options by Martyn | Claude Code via the Fusion connector | unsaved; not printed |
| T1 live check page and recording helper (dex1-1-handheld `software/sync/record_preview.py`, `t1_record.sh`, `selftest.py` changes; commit c2e3fc9, 2026-12-03) | methods, experiments (tbd) | Test design and every run on the lab Jetson by Martyn; not yet run on the Jetson (T1 not recorded) | Claude Code | P-number not available, Martyn to link; needs examiner agreement (coding) |
| LaTeX skeleton (chapter files, layout) in msc-thesis `thesis/` | whole document structure | h_da template chosen and set up by Martyn | Claude (Anthropic) | Structure suggestion, disclose |
| Camera View: Dex1-1 camera view rendered in MuJoCo from Unitree's URDF and meshes (scene and render script, picture in vault `Agent/Research/figures/2026-11-25 Dex1-1 camera view sim.png`) | hardware or methods chapter (tbd) | Idea to check the camera field of view in simulation by Martyn; values from Unitree sources; not yet checked against the real camera | Claude (Anthropic), Claude Code | Figure: disclose if reused; simulation only (pinhole, real lens wider at the corners) |
| RL5 (D435i camera + recorder) plan: camera first planned to be read from the team's Pi stream, delays measured against the robot's own motion (both replaced: camera read on the Jetson since 2026-11-26, sync method per D06 (recording and synchronisation) since 2026-11-27), recorder channels (vault `Agent/Reports/2026-11-25 RL5 camera and recorder plan.md`); Jetson Move install and comparison (vault `Agent/Reports/2026-11-25 Jetson Move replay install plan.md`) | methods, system chapter (tbd) | Jetson Move run and checked by Martyn at the robot; RL5 plan not yet reviewed or run | Claude (Anthropic), Claude Code | Delay-measurement part superseded 2026-11-27; the rest is a plan until run |
| Sync test plan (vault `Agent/Live/2026-11-30 Sync test plan.md`, P11): reference code read (UMI, hand_eye_calibration, Kalibr), lab steps, checks, delay file proposal; no script built | methods and system chapter, Chapter 4 (tbd) | Plan only; thresholds (5 ms SD, 2°) are proposals for Martyn to decide; nothing run yet | Claude Sonnet 5.5 | Martyn decides go, runs the tests |
| Explainer "Sync Explainer" (vault `Agent/Explainers/2026-11-27 Sync Explainer.html`, P8): team diag tool read from `xr_teleoperate`, UMI summary from vault notes, delay-by-cross-correlation demo on real UR10e replay and desk pose-log data (JavaScript port of `delay_xcorr.py`, checked against it) | tbd (only if a figure is reused) | Content to be checked by Martyn; camera curve in the demo is simulated, no board-wave recording yet | Claude (Anthropic), Claude Code | Scrapped by Martyn 2026-11-27 (archived, not used in the thesis); row kept for the record |
| RL5 (camera + recorder) code: recorder writing MCAP takes in the team's bag layout (CDR, no ROS 2 runtime), local V4L2 camera source, `inspect_take.py`, `delay_xcorr.py` (removed 2026-11-27, PR #26) (dex1-1-handheld `software/recorder/`, PR #24); explainer "Why Sync Matters" (vault `Agent/Explainers/2026-11-26 Why Sync Matters.html`, P6, P7) | methods, system chapter (tbd) | Format choice (D07 (software and data format) option B with CDR) and camera on the Jetson decided by Martyn; take runs on the station Jetson started by Martyn; further own share unverified | Claude (Anthropic), Claude Code | Code: needs the examiner's agreement; explainer charts drawn from the real take files, board-wave curves simulated and marked |
| Latency sync method comparison (vault `Agent/Research/2026-11-27 Latency sync method comparison.md`, feeds D06 (recording and synchronisation)): three ways prior work lines up delayed streams, UMI, DexUMI and ViTaMIn-B code read | methods and system chapter, Chapter 4 (tbd) | Method chosen and locked by Martyn 2026-11-27 | Claude (Anthropic), Claude Code | Prompt text not recorded in the audit pass; Martyn to link its P-number |
| G8 (press test) analysis and recorder buttons (vault `Agent/Reports/2026-11-27 G8 press test result.md`; dex1-1-handheld PR #29 button bindings) | methods chapter, Chapter 4 (tbd) | Hand run, button choice (team bindings, side grip for cancel) and live test on the PICO by Martyn | Claude (Anthropic), Claude Code | Press movement measured on one hand, one session; prompt text not recorded in the audit pass |
| Sync scripts, ChArUco board generator, D435i head docs and the T1 calibration take work (dex1-1-handheld PRs #31 to #34; msc-thesis `data/DATA.md` row) | methods and system chapter (tbd) | T1 calibration take recorded and checked by Martyn 2026-12-01; code reviewed by Martyn | Claude Sonnet 5.5, Claude Code | Code needs the examiner's agreement; prompt text not recorded in the audit pass |
| T1 (camera vs PICO delay) test session: step guidance, Jetson checks, analysis of the takes, corner-count diagnostic, result note (2026-12-08) | methods and results (tbd) | Martyn set up the rig and recorded all takes | Claude Sonnet 5.5, Claude Code | Analysis scripts run by Claude over SSH; no code changed |
| Thesis draft gathering note: chapter-by-chapter collection of decisions, tests and open items with status marks (vault `Agent/Live/2026-11-29 Thesis draft gathering.md`) | all chapters (tbd); gathering only, no thesis prose | Martyn asked for it, decides final wording and what enters the thesis; content not yet reviewed by Martyn | Claude (Anthropic), Claude Code | Collected from vault notes and `msc-thesis/docs`; every fact needs its source checked before reuse |

## Primary prompts

Numbered as in the flyer's example 2. Add a prompt when its output enters the thesis (text, figure, code, analysis). Quote Martyn's request, shortened, with the date.

| No. | Primary prompt | Date |
| --- | --- | --- |
| P1 | "At the end I want to have a full modular framework that can be easily adjusted and adapted into different robots … three main modes: Teleoperation, Recording, and Replay mode … Does this actually feasible?" (output: vault `Agent/Research/2026-11-24 SwapKit modular framework options.md`) | 2026-11-24 |
| P2 | "Plan RL4 Robotiq pick-and-place" (Replay Ladder thread; Martyn's corrections: robot works in front of itself, gripper facing the operator; record with the full handheld and the dummy; camera adapter between flange and Robotiq) (output: vault `Agent/Reports/2026-11-24 RL4 Robotiq pick-and-place procedure.md`) | 2026-11-24 |
| P3 | "For the Dex One camera, is it possible that we check the field of view in simulation using Unitree Mujoco library … check if they have the Dex one gripper camera specification in the repo" (output: vault `Agent/Research/2026-11-25 Camera View Dex1-1 and D435i field of view.md`) | 2026-11-25 |
| P4 | "Current works: some of them already designed the UMI handheld with modularity, right? … my DexOne gripper comes late and we only have another gripper, modularity is key … I'm getting doubts now" (output: vault `Agent/Research/2026-11-25 Handheld Rethink real gripper vs passive design.md`) | 2026-11-25 |
| P5 | "Yes let's do that" (adaptation plan for HandUMI with Dex1-1 tips as a parallel fallback, after Martyn's own reasoning on simplicity vs modularity) (output: vault `Agent/Reports/2026-11-25 HandUMI fallback adaptation plan.md`) | 2026-11-25 |
| P6 | "Plan for RL5 and close the day after" (output: vault `Agent/Reports/2026-11-25 RL5 camera and recorder plan.md`) | 2026-11-25 |
| P7 | "Explain RL5 sync visually with Anatomy" (thread request; Martyn: "Yes sounds good") (output: vault `Agent/Explainers/2026-11-26 Why Sync Matters.html`) | 2026-11-26 |
| P8 | "I am still having a hard time understanding the syncing … what the team already did … UMI … how do we integrate and implement this for the thesis. I need an easy to understand and grounded explainer with visualization" (output: vault `Agent/Explainers/2026-11-27 Sync Explainer.html`) | 2026-11-27 |
| P9 | "Start gathering everything we have done for the thesis into one place as a draft in the vault, using the existing places; designs and decisions may still change" (output: vault `Agent/Live/2026-11-29 Thesis draft gathering.md`) | 2026-11-29 |
| P10 | "I also think to redesign the rod, so that the controller is positioned up and behind the gripper … maybe we can use this time to redesign" (output: real-adapter v16 and ASM real-path v26 in Fusion; D10 (handheld mechanism) History 2026-11-30) | 2026-11-30 |
| P11 | "Draft the test plan for the locked sync method (D06): marker-board camera check and gripper sine test; read the reference code first" (coordinator brief 2026-11-30; Martyn: "Target is that we have new design, and can start testing the sync when the printing is ready") (output: vault `Agent/Live/2026-11-30 Sync test plan.md`) | 2026-11-30 |
| P12 | "v16 already printed actually. if the rl4_robotiq.json still has the v14 tip, it should be updated" (VS Code session 2026-12-02, during the hardware folder cleanup) (output: `hand_tip_pos_m` in `rl4_robotiq.json`; vault `Agent/Live/2026-12-02 Hardware folder cleanup and v16 hand tip.md`) | 2026-12-02 |
| P13 | "yes please. create a new assembly for this setup only. don't mixed it with the dex" (project thread, 2026-12-02) (output: `robotiq-clamp` (superseded), `robotiq-head`, `ASM robotiq-path` v4) | 2026-12-02 |
| P14 | Photo of the lift test with the Robotiq: the sleeve opens and the grip is too short; "diagnose and propose fixes" (project thread, 2026-12-03) (output: [[2026-12-03 Stand-in Handheld sleeve hold and grip leverage]]) | 2026-12-03 |
| P15 | Go for the full-wrap grip shell, variant 2 (grip clear of the pommel LEDs, palm rest beside them), relayed by the project chat (2026-12-04) (output: [[2026-12-04 Stand-in Handheld grip shell variant 2]]) | 2026-12-04 |
| P16 | "Can you further do a deep research based on the google ai answers and what we know so far? ... a proper strong gripper sleeve that minimize the negative effect on tracking accuracy and have good ergonomics" (project thread, 2026-12-07) (output: [[2026-12-07 Strong sleeve tracking and ergonomics deep research]]) | 2026-12-07 |
| P17 | "Go ahead" to the R2 Fusion draft: longer front half and screws only on the side no finger or palm touches, no save without OK (project thread, 2026-12-07) (output: [[2026-12-07 Sleeve front shell and rod merge Fusion check]] §7) | 2026-12-07 |
| P18 | "Guide me through the T1 test" (VS Code session, 2026-12-04 to 2026-12-08) (output: [[2026-12-08 T1 camera delay result]]) | 2026-12-04 |

## Commit evidence

`2026-11-24 AI-assisted commits.csv` (same folder) lists every non-merge commit on `main` of the three repositories, with date, author, subject and whether it was AI-assisted (author Claude, a `Co-Authored-By: Claude` line or a Claude session link). Count of 2026-12-07:

| Repository | Commits (no merges) | AI-assisted |
| --- | --- | --- |
| msc-thesis | 144 | 134 |
| msc-thesis-vault | 623 | 489 |
| dex1-1-handheld | 107 | 84 |

Note: "AI-assisted" means Claude wrote or co-wrote the commit; Martyn's review, tests and decisions are not visible in this count.

## How this note is kept up to date

- Every thread that produces something that may enter the thesis (text, figure, code, analysis, CAD) adds or updates a register row and, if useful, a prompt.
- The commit list is regenerated at the end of each month and before the handover history rewrite.

---
date: 2026-11-27
tags: [agent, report]
---
# Sources to add to Zotero

Collected 2026-11-27 from the "Add to Zotero" and "not in bib" lines of the vault notes. Checked against `msc-thesis/thesis/literature.bib` on `main` (fb1d2a9): HandUMI, RUMI, YUBI, Robot-Matched Soft Fingers, gripper-design study, LEGATO, Mirage, DexUMI, DM-UMI, LieSpline-DP and Banaszczyk are already in the bib and are not listed. Martyn adds these in Zotero; `literature.bib` is never edited by hand.

## Papers: sync method (D06, recording and synchronisation) — add first
| Title | Link | Why | Note |
|---|---|---|---|
| Warburton et al. 2023, VR controller latency | doi 10.3758/s13428-022-01983-5 | Delay differs at movement start (21-42 ms) and in steady motion (2-13 ms) | [[2026-11-27 Latency sync method comparison]] |
| ExtremControl | arXiv 2602.11321 | Cross-correlation with parabola step for time offset | same |
| HuMiT | arXiv 2610.29903 | Closest PICO 4 Ultra end-to-end latency number (65 ms median) | same |
| Furrer et al. 2017, hand_eye_calibration (code ethz-asl/hand_eye_calibration) | not looked up | Time alignment by rotation speed; basis of the camera-to-PICO match | same |
| Furgale, Rehder, Siegwart 2013, Kalibr: unified temporal and spatial calibration | https://doi.org/10.1109/IROS.2013.6696514 | Time offset by matching motion; fine continuous step | [[2026-11-25 RL5 camera and recorder plan]] |
| Friston and Steed 2014 | not looked up | VR latency measurement | [[2026-11-27 Latency sync method comparison]] |
| VRLate | arXiv 1809.06320 | VR latency measurement tool | same |
| Hu 2025 | arXiv 2508.08642 | Latency study | same |
| Magic Leap 2 study | arXiv 2509.05391 | Controller latency study | same |

## Papers: operator effort and teleop (PICO Motion Tracker note, only if used)
| Title | Link | Why | Note |
|---|---|---|---|
| Gholami et al. 2021 | arXiv 2105.09809 | Objective ergonomics of teleop interfaces plus NASA-TLX | [[2026-11-06 PICO Motion Tracker uses]] |
| Moyen et al. 2025 | arXiv 2509.03222 | RULA score of the upper arm in whole-body teleop | same |
| Teleopit | arXiv 2608.01834 | Headset plus ankle trackers | same |

## Papers: data formats and policies (only if the thesis text cites them)
ACT (Zhao et al. 2023), robomimic, Diffusion Policy (Chi 2023; the bib has 3D Diffusion Policy, not this), Open X-Embodiment, LeRobot. Source: [[2026-11-23 Robot data formats]]. Also Lee et al. 2009 (grip span) and McAtamney and Corlett 1993 (RULA): cited in notes, not checked.

## Code repositories and manuals (cite as software or online sources)
UMI (real-stanford/universal_manipulation_interface), DexUMI, ViTaMIn-B, FastUMI repositories (named in [[D06 Recording and synchronisation]]); ethz-asl/hand_eye_calibration and ethz-asl/kalibr; Robotiq 2F-85 manual; librealsense `rs_frame.h`; actuated-umi-gripper (https://github.com/actuated-umi/actuated-umi-gripper); HandUMI hardware and software repos (murobotics-ai). Check which of these the thesis text will actually cite.

## Added 2026-12-10 (from notes written since 2026-12-04)
Sync-method papers above were added to Zotero by Martyn (2026-11-30). Martyn added these four to Zotero on 2026-12-10 (his word); Checked 2026-12-10 (msc-thesis 8d26bea): Olson 2010, Radwin 2007 and CCOHS are in `literature.bib`; the MDPI entry is not found there.

| Done | Title                                                                         | Link                                            | Why                                                       | Note                                                                  |
| ---- | ----------------------------------------------------------------------------- | ----------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------------------- |
| ✅    | Olson 2010, "A passive solution to the sensor synchronization problem" (IROS) | https://april.eecs.umich.edu/pdfs/olson2010.pdf | Line fit of device clock to host clock (T1 headset stamp) | [[2026-12-09 Which PICO timestamp for T1]]                            |
| ✅    | Radwin et al. 2007, handle design chapter                                     | link in the note                                | Handle diameter and length guidance for the sleeve        | [[2026-12-07 Strong sleeve tracking and ergonomics deep research]] §8 |
| ✅    | CCOHS Tool Design and Powered Hand Tools (web page, optional)                 | link in the same note                           | Handle length at least 100 mm                             | same                                                                  |
| [ ]  | MDPI Appl. Sci. 14, 5172 (optional)                                           | link in the same note                           | Heat-set insert strength (PLA+ only)                      | same                                                                  |

Not added: LML Repair PICO 4 Ultra teardown (not opened, unverified).
Also open from earlier notes: the Handheld Rethink list (HandUMI, RUMI, YUBI, Robot-Matched Soft Fingers, gripper-design study, LEGATO, Mirage, DexUMI) in [[2026-11-25 Handheld Rethink real gripper vs passive design]]; and the three groups above that are only for use if cited (operator effort, data formats and policies, code and manuals).

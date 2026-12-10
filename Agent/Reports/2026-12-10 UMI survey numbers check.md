---
tags: [agent, report]
date: 2026-12-10
---
# UMI survey numbers check (first part of the [S] check)

**Plain version.** The pipeline review [[2026-11-19 UMI-style recording and training pipelines]] marked some UMI numbers [S] (from a model summary, not read verbatim). Today the UMI paper (chi2024, arXiv 2402.10329) was downloaded and each [S] claim about UMI was compared with its text. All of them are confirmed, with two corrections to the wording. The other three papers (FastUMI, DM-UMI, RAPID) are checked in part 2; all confirmed.

Method: arXiv PDF text (pdftotext), read 2026-12-10. Page numbers are not given because the arXiv layout has no stable page mapping in the text; section or table names are given instead. Page numbers are in the table below.

| Claim in the review | Result in the UMI paper | Status |
|---|---|---|
| MP4 per demo (raw format, start/stop) | Data from all grippers is uploaded as one MP4 per demo; "a single, standardized MP4 file" (Sec. III, data collection) | confirmed |
| Gripper width range from 5 open/close cycles | Min and max finger width taken from a video of opening and closing the gripper 5 times, once per gripper, often once per collection scene (appendix, data collection procedure) | confirmed |
| 250–305 demos per lab task | Cup arrangement 305 episodes, cloth folding 250, dish washing 258 (Sec. IV tasks) | confirmed |
| 4–8 A10G or 8 A100 | Hyperparameter table: 4×A10G (cup, tossing, cloth), 8×A10G (dish washing), 8×A100 (in-the-wild cup) | confirmed |
| UMI policy 10–20 Hz | Table: 10 Hz for cup, cloth, dish; 20 Hz for dynamic tossing; text says 10 Hz suffices except 20 Hz for the dynamic task | confirmed |
| Absolute baseline did worse (Sec. V-A) | Section is IV in this version. Absolute action 5/20 = 25 %, delta action 16/20 = 80 %, relative 20/20 on cup arrangement; the authors blame SLAM-to-robot calibration error | confirmed, section number is IV not V |
| Delays arm 100 ms, gripper 120 ms; tossing 0.875 vs 0.575 | Fig. 5 shows 100 ms and 120 ms; tossing 105/120 = 87.5 % with latency matching, 69/120 = 57.5 % without | confirmed (no [S], re-verified) |

Corrections to the review: the "Sec. V-A/V-B" references for UMI should read Sec. IV (task sections), because the arXiv version numbers evaluation as Sec. IV. Epoch counts (50–350) appear in the same table; they are epochs, not demos.

## Part 2 (same day): FastUMI, DM-UMI, RAPID

Sources: arXiv 2409.19499 (zhaxizhuoma2025), 2606.26603 (surendran2026), 2602.06653 (yin2026), ids from `literature.bib`. Section names instead of pages, as above.

| Claim in the review | Result in the paper | Status |
|---|---|---|
| FastUMI: HDF5 per demo, then converted to zarr | Each demo is a dedicated HDF5 file; scripts convert HDF5 to Zarr; schema in Sec. X-B | confirmed |
| FastUMI: absolute TCP, relative TCP or joints (III-C) | Three derived types: absolute TCP, relative TCP (from consecutive absolute frames), absolute joint trajectory via inverse kinematics | confirmed |
| FastUMI: 20 Hz; 10,000 sequences over 22 tasks | Streams sub-sampled at 20 Hz; dataset 10,000+ demos, 22 tasks, 19 object categories | confirmed |
| DM-UMI: 100–290 handheld demos per task | Table III base demos: pulley routing 201, pipe insertion 100, battery insertion 290 (support 50–81, teleop 60–100) | confirmed |
| DM-UMI: relative EE + absolute width, horizon 24 | "relative end-effector and absolute gripper width formulation, and an action horizon of 24 steps" | confirmed |
| DM-UMI: commands interpolated to 100 Hz | Interpolates commanded motion at 100 Hz, then streamed to a 1 kHz Cartesian impedance controller | confirmed |
| RAPID: MCAP with `timestamp_ns` | Streams recorded in MCAP (Data Recording section); device packet header has a 64-bit `timestamp ns` nanosecond field (physical-mask data format table) | confirmed; the "App. A, D" labels were not matched, cite the section names |

Not checked here: FastUMI "ACT variants, Diffusion Policy" and FastUMI Sec. V-A to V-C success numbers (not marked [S] in the table rows above; only relevant if cited).

## Page numbers (arXiv PDF pages, found by searching each page's text)

Page = PDF page of the arXiv file listed, which is also the printed page number in these arXiv versions. If the Zotero copy is another version, check the page there before citing.

| Paper (arXiv id, pages) | Claim | Page |
|---|---|---|
| chi2024 UMI (2402.10329, 18 p.) | 120 ms gripper / 100 ms arm latency (Fig. 5) | 5 |
| | 20 Hz / policy rate text ("10-20Hz") | 6 |
| | 305 episodes, cup arrangement | 7 |
| | absolute action 5/20, delta 16/20; tossing 105/120 | 8 |
| | cloth folding 14/20; 250 and 258 demos; tossing without latency matching 69/120 | 9 |
| | 5 open/close cycles for the width range (starts p. 15, text continues p. 16) | 15–16 |
| | MP4 per demo; GPU table (4×A10G, 8×A100) | 16 |
| | frequency per task (10 Hz, 20 Hz for tossing) | 17 |
| zhaxizhuoma2025 FastUMI (2409.19499, 17 p.) | 20 Hz sub-sampling | 5 |
| | absolute TCP, relative TCP, joint trajectories | 6 |
| | zarr conversion; 22 tasks, 10,000 demos | 9 |
| surendran2026 DM-UMI (2606.26603, 8 p.) | 100 Hz interpolation | 3 |
| | Table III base demos; relative EE + absolute width, horizon 24 | 5 |
| yin2026 RAPID (2602.06653, 12 p.) | `timestamp ns` field | 10 |
| | MCAP recording | 11 |

## Open
- Martyn: when a number is cited, check its page in the Zotero PDF (same version?) and write it into `Literature/@<citekey>.md` above the Annotations section; those notes (except two) are not in the cloud clone.

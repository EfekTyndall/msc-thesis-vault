---
tags: [agent, report]
date: 2026-12-10
---
# UMI survey numbers check (first part of the [S] check)

**Plain version.** The pipeline review [[2026-11-19 UMI-style recording and training pipelines]] marked some UMI numbers [S] (from a model summary, not read verbatim). Today the UMI paper (chi2024, arXiv 2402.10329) was downloaded and each [S] claim about UMI was compared with its text. All of them are confirmed, with two corrections to the wording. The other papers (DM-UMI, FastUMI, RAPID) are not checked yet.

Method: arXiv PDF text (pdftotext), read 2026-12-10. Page numbers are not given because the arXiv layout has no stable page mapping in the text; section or table names are given instead. Add page numbers from Martyn's Zotero copy before citing in thesis text.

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

## Open
- DM-UMI tables, FastUMI V-A to V-C and RAPID appendices (MCAP, `timestamp_ns`): arXiv ids not in the vault; Martyn's Zotero PDFs are the source (not reachable from the cloud session).
- Writing confirmed numbers into `Literature/@chi2024.md`: that note is not in the cloud clone; to be done where the Literature folder is present.

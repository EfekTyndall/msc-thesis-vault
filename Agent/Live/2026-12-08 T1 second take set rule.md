---
date: 2026-12-08
tags: [live, sync, rl5]
---
# T1 second take set: rule fixed before recording (approved 2026-12-08)

**Status: approved by Martyn 2026-12-08, about 15:15 CET, before any set 2 take.** Analysis code: `dex1-1-handheld` 914c25c. Nothing below changes before the takes are recorded and analysed; any change afterwards is reported as a change.

**Plain version.** Question: does T1 (camera vs controller delay) repeat within 5 ms when the takes are slow and the rules are fixed beforehand? The first set (2026-12-08, SD 7.5 ms, [[2026-12-08 T1 camera delay result]]) was analysed with rules that were looked at after the data. The second set is recorded with the rules below written down first, so the result can be judged without hindsight. Both sets are reported side by side.

**On one case.** Martyn stands about 0.7 m from the board (set 1: 0.67 to 0.76 m, median per take, measured from the board poses) and turns the wrist slowly, about 15 degrees each way, for at least 60 s, and keeps the stream edges green (no red). Five such takes. Each take goes through the same script with the same settings, and the five delays are compared.

## Fixed rules

| Item | Rule | Why (source or data) |
|---|---|---|
| Motion | slow continuous turns, about 15 degrees each way, no bursts; stream edges stay green | bursts had the larger spread inside a take (10.0 and 8.3 ms vs 5.3 and 5.6 ms) and Martyn saw red edges in them (data, [[2026-12-08 T1 camera delay result]]) |
| Takes | 5 valid takes, each at least 60 s; a take is valid if the board is found in 90 % or more of the pictures **and** pictures without the board are at most 2 % | 90 % bar from [[2026-11-30 Sync test plan]] section 7 A; the 2 % limit is new: take-04 had 0.1 %, take-02 and take-03 3.7 to 3.8 % (data) |
| Invalid take | recorded and kept, counted in the report, not used for the delay | avoids dropping takes quietly |
| Turning speed, clipping | as the script now: 99.5th percentile cap | ethz-asl uses 99.5 and 99.0 (`time_alignment.py` l.14-20); [[2026-12-08 T1 formulas and sources]] |
| Smoothing width | **primary 20 ms**, secondary 50 ms (reported as well) | reasoned: below the 33 ms picture step; 20 ms had the smallest spread on set 1 (SD 4.4 ms vs 7.5 ms at 50 ms), so the second set is the test of that choice; no published value for this camera rate (ethz-asl: 25 samples, l.17, 19) |
| Lost-board stretches | left out of the score: from the last good picture before to the first good picture after, plus 0.1 s each side; same for primary and secondary | set 1 diagnostic (SD 7.5 to 4.6 ms at 50 ms) |
| Slide range | -100 to +100 ms in 1 ms steps | set with `--max-lag 0.1`; the script default is 1 s. Corrected 2026-12-08, before any set 2 take. On set 1 the whole-take delays are the same with either range (checked) |
| Pass | SD of the five primary delays at most 5 ms | T1 check D, [[2026-11-30 Sync test plan]] section 7 |
| If it fails | apply the Revisit-if of D06 (recording and synchronisation); Martyn decides | D06 |

## Reported in any case
Delay per take for primary and secondary, mean and SD of both, the score hill (peak height and width) per take, share of lost pictures per take, and set 1 next to set 2. Checks F (second estimator) and T1b (camera rotation vs CAD) stay open.

## Script switch (built 2026-12-08, committed as 914c25c)
`dex1-1-handheld/software/sync/camera_pose_offset.py` has `--drop-lost` (and `--lost-margin`, default 0.1 s); `latency.py` `estimate_delay` takes an optional `lost` list. The other callers (`gripper_sine.py`, `selftest.py`) pass nothing and behave as before.

**Checked (on the cloud copy with the set 1 recordings):** switch off reproduces set 1 exactly: +11.2, +15.6, +14.3, +29.9, +12.9 ms, mean +16.8, SD 7.5 ms. Switch on, rule as written (margin 0.1 s):

| Setting | take-02 | take-03 | take-04 | take-06 | take-07 | Mean | SD |
|---|---|---|---|---|---|---|---|
| 50 ms, lost left out | +9.5 | +14.0 | +14.3 | +23.0 | +11.5 | +14.5 | 5.2 |
| 20 ms, lost left out (the proposed primary) | +11.6 | +17.0 | +15.3 | +19.0 | +14.3 | +15.4 | 2.8 |

These are set 1 re-analysed after the fact, so they are not a pass: take-02, take-03 and the two burst takes would not be valid under the new rules (more than 2 % lost, or bursts). They only show the switch works and the direction. The earlier throwaway diagnostic used an extra 25 ms around each stretch, hence small differences (50 ms: 4.6 vs 5.2 ms).

**Segment numbers (corrected 2026-12-08).** The earlier caveat said the 10 s segment spread with `--drop-lost` (156 to 195 ms in take-06 and take-07) came from windows with few kept points. The cause is the 1 s slide range: with `--max-lag 0.1` the same segment spreads are 5 to 10 ms (checked on set 1).

**Further changes 2026-12-08 (in 914c25c):** the result line prints the board-found share with one decimal (needed for the 2 % limit); the delay file stores smoothing width, slide range, drop switch and margin; `selftest.py` has a lost-stretch case (passes; fails when the mask or the lost detection is broken on purpose).

## Analysis commands (run in `dex1-1-handheld/software/sync`, once per setting)
Primary: `python camera_pose_offset.py <five takes> --board-dir <boards> --drop-lost --smooth 0.02 --max-lag 0.1`
Secondary: the same with `--smooth 0.05`.
Add `--delay-file` to the primary run only: a later run with the same file overwrites the camera entry.
A take is valid if the line says "board found in" 98.0 % or more (this covers both the 90 % and the 2 % rule).

## Lab day steps
Same set-up and network path as set 1 (D435i on the Jetson, headset on Orin-Hotspot, Jetson 10.42.0.124, board 35 mm squares, intrinsics of 2026-12-01). Record into a new folder: `./t1_record.sh --out ~/t1/set2`. The live page still turns green at 90 %; aim for 98 % or more; commands in [[2026-12-08 Running T1 commands on station-jetson]]. Copy takes to the Mac with checksum, delete on the Jetson, line in `data/DATA.md`.

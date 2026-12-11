---
date: 2026-12-11
tags: [live, sync, rl5]
---
# T1 sets 2 and 3: camera vs controller delay (2026-12-11)

**Plain version.** Question: does T1 (camera vs PICO controller delay) repeat within 5 ms under the rule fixed beforehand ([[2026-12-08 T1 second take set rule]])? Answer: yes in set 3 (primary SD 3.2 ms, mean +6.0 ms). Set 2, recorded first, failed because the camera clock was wrong from take 2 on.

**On one take.** Set 3 take 3: Martyn turned the wrist slowly in front of the board for about 71 s; the camera and controller turning-speed curves fit best at +9.0 ms.

**For the comparison.** This is the number the export would use to shift the controller pose onto the camera pictures of the handheld data. Nothing is measured yet for handheld vs VR teleop.

## Result

| Set | Setting | Take 1 | Take 2 | Take 3 | Take 4 | Take 5 | Mean | SD | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| 3 | primary, 20 ms | +7.5 | +4.4 | +9.0 | +1.2 | +8.1 | +6.0 | 3.2 | **pass** |
| 3 | secondary, 50 ms | +7.9 | +2.9 | +9.9 | +1.5 | +9.6 | +6.3 | 3.9 | reported |
| 2 | primary, 20 ms | +6.6 | -40.1 | -100.0 | -100.0 | -52.6 | -57.2 | 44.9 | **fail** (clock fault) |
| 2 | secondary, 50 ms | +6.7 | -39.7 | -100.0 | -100.0 | -100.0 | -66.6 | 48.6 | fail (clock fault) |
| 1 (2026-12-08), re-analysed afterwards | primary, 20 ms | +11.6 | +17.0 | +15.3 | +19.0 | +14.3 | +15.4 | 2.8 | not a pass (rule came later) |

All delays in ms, positive: camera later than controller. -100 ms is the edge of the search range, not a delay.

| Set 3 per take | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Board found (%) | 100 | 100 | 100 | 100 | 98.8 |
| Score peak (primary) | 0.43 | 0.51 | 0.51 | 0.51 | 0.42 |
| SD between 10 s segments (ms) | 4.4 | 5.2 | 1.7 | 4.3 | 1.3 |
| Median arrival time (ms) | 32.5 | 32.5 | 32.4 | 32.4 | 32.5 |

## Fault in set 2
- Median time from camera stamp to arrival: 32.5 ms in take 1, 267.7 to 267.8 ms in takes 2 to 5, so the Jetson wall clock moved about 235 ms between take 1 and 2 (measured). `record.py` reads the wall-clock offset for the camera once at start, so camera stamps did not follow; controller stamps did (code read).
- What moved the clock: unknown. `timedatectl` shows `System clock synchronized: no`, NTP service active.
- Martyn recalls pressing the headset's home button between takes (which gaps: not recorded; not pressed during set 3, which had no jump, so a link is neither shown nor ruled out). It cannot change the camera figure, which uses Jetson times only (code read). Controller receive minus headset stamp also rose at take 2, by 212 ms against take 1 (measured), which fits a Jetson clock step plus headset clock drift; about 15 to 20 ms of the difference to 235 ms is not explained.
- Check with a ±3 s search (50 ms): takes 2 to 5 give about -225 to -232 ms; adding 235.3 ms gives roughly +3 to +10 ms. Done after seeing the failure; not a result.
- A further take saved into set 2 (`take-06`, recorder not yet restarted) has the same fault and is not counted.

**Home button test (same day, one try).** Two takes of 14 and 15 s with the recorder running, Home pressed between them (reported by Martyn): camera arrival median 32.4 then 32.3 ms, no jump; controller gap changed by +9 ms. So pressing Home did not move the Jetson clock in this try. The cause of the jump stays unknown. Takes in `hometest/` of the data folder.

## Changes to the rule (made after set 2, before set 3)
Added check: a take is invalid if the median arrival time (whole take, first 30 or last 30 pictures) is more than 5 ms from 32.5 ms. The 5 ms limit is a proposal; all five set 3 takes were within 0.4 ms.

## Decision (Martyn, 2026-12-11)
Use +6.0 ms for takes recorded under the same setup and add a short T1 take at the start of each recording session, because the mean moved between sessions. Recorded in [[D06 Recording and synchronisation]]. Next measurement: gripper delay (T2, UMI sine test).

## Open
- Sets 1 and 3 are each repeatable at 20 ms but their means differ by about 9 to 11 ms (+15.4 or +16.8 vs +6.0 ms). Cause unknown. One delay number per session or per network path may be needed (reasoned only).
- Recorder fix before demonstration data: read the clock offset per picture and flag an unusual arrival time; prior work not read yet.
- Score hill width (rule asks for it): not printed by the script, not computed.
- Checks F (second estimator) and T1b (camera rotation vs CAD): open.

## Data
On station-jetson, `~/t1/set2/` (takes 1 to 6, boards) and `~/t1/set3/` (takes 1 to 5, boards, `delay.json`). Copied to the Mac `msc-thesis/data/rl5/2026-12-11-t1-sync-delay/` (md5 of 23 files OK); Jetson copy kept. Analysis code: `dex1-1-handheld` dce5215 (includes 914c25c).

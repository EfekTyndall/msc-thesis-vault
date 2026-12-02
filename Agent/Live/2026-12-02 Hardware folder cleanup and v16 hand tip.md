---
date: 2026-12-02
tags: [live, hardware, cleanup, rl4, hand-tip]
---
# Hardware folder cleanup and v16 hand tip

Record of the 2026-12-02 cleanup of `dex1-1-handheld/hardware/` and the switch of the RL4 (Robotiq pick-and-place) hand tip to the printed v16 rod. Changes in `dex1-1-handheld` are uncommitted and staged for Martyn's review; the `msc-thesis` and vault edits are uncommitted too.

## 1. Plain version

**Question and answer.** The hardware folder held 351 MB, much of it old test pieces and superseded versions, and the RL4 (Robotiq pick-and-place) setup file still described the old v14 rod although the v16 rod is printed. Answer: 80 MB of finished or superseded files were moved to an archive folder outside the repos, and the setup file now uses the v16 value.

**One concrete case.** The setup file `software/config/rl4_robotiq.json` tells the replay program where the point between the Dex1-1 dummy's finger pads sits relative to the PICO controller, so a recorded controller pose can be turned into a robot tool pose. With the v14 rod that point was (0.0380, 0.0374, -0.2327) m. The v16 rod raised the controller 50.95 mm and moved it 12.9 mm closer to the gripper, so the point is now (0.0378, -0.0115, -0.2006) m (value from `real-adapter/README.md`, read from the Fusion assembly `ASM real-path` v26; rotation unchanged). The two values differ by 48.9 mm along the controller's y axis (computed: 0.0374 minus -0.0115), so keeping the old value would shift every replayed pose by about that much.

**What it changes for the handheld vs VR comparison.** The handheld take is only as good as this fixed offset: a wrong offset shifts every replayed handheld pose in the same way. It does not change the VR side.

**What it depends on.** Checked: the value is copied from the README, the file still parses, and nothing else in the three repos used the v14 numbers. Not checked: the new value has not been replayed on the robot, and the v16 hold check (hand height, room in front of the controller) is not recorded.

## 2. What was moved (80 MB, 101 files)

Moved, not deleted, to `~/thesis/archive/hardware-2026-12-02/` with the same relative paths and a `MANIFEST.txt`. Move a file back to restore it.

| Group | Why |
|---|---|
| Seam test rings A0-A3, H1, H2, H2b and their print projects | Tests finished 2026-11-10: A2 (0.45 mm catch) won, hinge-hook route dropped |
| Sleeve variant B, v21 full-size halves, v24 back halves with inner offset, `_analysis` scratch files | B dropped 2026-11-09, v24 failed 2026-11-19, v21 replaced by v22 and v23 |
| Real-adapter v9 to v15 exports and plates (v13 plate 2b failed, v14 clamp plate) | v16 printed, v14 prototype replaced |
| D435i head v3, mount v1, `head-v4-print.stl`, plate 5 | Plate 6 flat PLA print is correct and in use; plate 5 came out about 1.5 % short |
| Eight RealSense D400 models other than the D435i | Only the D435i body is used |
| Glock shell files | Reference only; Martyn: the sleeve is a new design, no part derives from it |

Kept on purpose: the dummy-shell STLs (can be rebuilt with `make_shell.py`), the Robotiq 2F-85 STEP files (open pose, closed pose and the wrist coupling plate, for the future Robotiq clamp adapter), the full PICO scan (undecided, the 1 mm copy is what Fusion uses), `from-official-docs` (the MuJoCo script loads its URDF) and `from-unitree-ros` (D10 cites its path).

## 3. Martyn's own changes and how the repos were aligned

- `dummy-shell` renamed `dex1-1-dummy-shell`; `pico-4-ultra-glock-shell` removed; new `pico-4-ultra-official/` added. References updated in the `dex1-1-handheld` README, `.gitignore` and print queue, in `msc-thesis/docs/hardware-specs.md`, and in `Handover.md`.
- `pico-4-ultra-official/` holds the official PICO controller model from the [PICO Unity Integration SDK](https://github.com/Pico-Developer/PICO-Unity-Integration-SDK). Its `LICENSE.md` says all rights reserved by PICO Technology Co., Ltd., no reproduction or distribution without written permission (read 2026-12-02). The folder is git-ignored (only README and checksums can be tracked) and must stay out of the shared repo and the company handover.
- The live notes [[2026-11-24 Red Line roadmap]] and [[2026-11-29 Thesis draft gathering]] now say the v16 rod is printed (reported by Martyn 2026-12-02). Older Daily, Report and Research notes keep their original paths; they record what was true on their date.

## 4. Open

- Hold check of the printed v16 rod, then the D435i head swap ([[2026-11-30 Sync test plan]] needs the v16 CAD numbers).
- For the Robotiq clamp adapter (planned): `hand_tip` must be recomputed from that adapter's own CAD.
- Source and licence of the Robotiq and RealSense downloads are not recorded; both are treated as internal use only.
- AI use register: row and prompt P12 added for the config change (Martyn's choice, 2026-12-02); the contributions table has no row for it.

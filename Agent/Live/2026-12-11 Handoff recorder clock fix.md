---
date: 2026-12-11
tags: [live, handoff, sync, rl5]
---
# Handoff: recorder clock fix (RL5, D435i camera + recorder)

**Plain version.** The recorder reads the Jetson wall clock for the camera only once, at start. If the clock moves later, camera pictures keep the old time while controller samples get the new one. On 2026-12-11 that put 235 ms between them from set 2 take 2 on ([[2026-12-11 T1 sets 2 and 3 result]]). A demonstration recorded like this would pair each picture with the wrong pose, and nothing would warn.

1. **Where:** `dex1-1-handheld/software/recorder/record.py` l.219 (`mono_to_wall`, set once) and l.234 (`src = mono_to_wall + ...`); receive time l.223.
2. **Evidence:** camera arrival (receive minus source) 32.5 ms normally, 267.8 ms after the jump. Cause of the jump unknown (`System clock synchronized: no`); one Home-button try did not reproduce it.
3. **First step, before any code:** find how other recorders stamp camera and controller on one clock (UMI, ROS 2 `v4l2_camera` or `usb_cam`, the team bag recorder) and read their code. Not read yet; no reference named.
4. **Idea to check against it (reasoned only):** read the offset per picture; and flag a take when the median arrival time leaves 32.5 ± 5 ms (the limit used for set 3, a proposal).
5. **Also affected:** `software/sync/camera_pose_offset.py` l.35-58 `load_pose` fits one straight line to controller receive minus source per take, so a jump inside a take would bend it. A per-picture camera offset does not cover that.
6. **Check:** `record.py --fake` plus a test that shifts the wall clock offset between takes and inside a take; then one real take on station-jetson with arrival about 32 ms. Do not change the shared Jetson's clock without asking its users.
7. **Rules:** leave `dex1-1-handheld` changes uncommitted for Martyn's review; `/ponytail-review` after it works; no new dependencies without asking.
8. **Not part of this:** why T1 set 1 and set 3 means differ by about 10 ms (open); checks F (second estimator) and T1b (camera rotation vs CAD).

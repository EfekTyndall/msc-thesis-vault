---
date: 2026-11-30
tags: [live, sync, replay-ladder, rl5, plan]
---
# Sync test plan (camera vs PICO, gripper sine test)

Plan for the sync method locked in [[D06 Recording and synchronisation]] (2026-11-27). Plan written first; scripts built after Martyn's yes (dependencies OpenCV `aruco` and SciPy approved 2026-11-30): dex1-1-handheld PR #31, `software/sync/`. Desk self-test passes (synthetic data); nothing run on real data or hardware yet. Method comparison and prior work: [[2026-11-27 Latency sync method comparison]].

## 1. Plain version

**Question and answer.** The handheld records camera pictures and the PICO controller pose with different delays, so a picture and a pose with the same time stamp do not show the same moment. Answer: measure each delay once with a short test, write it as one number per device in a delay file, and shift every stream by its number when exporting. Two tests: **T1** (camera against PICO pose, with a printed checker board) and **T2** (gripper, UMI's sine test with the Robotiq now, the Dex1-1 later).

**T1 on one concrete case.** Martyn stands about 1 m from a printed checker board fixed to a wall, wearing the headset. In the right hand: the rod v16 with the D435i head and the PICO controller. He records one 60 s take with the recorder on the station Jetson, only turning the wrist (left-right, up-down, roll), slowly and quickly, with short pauses. The file holds camera pictures and controller poses. Afterwards a script (a) finds the board in every picture and computes how fast the camera turns, (b) computes how fast the controller turns from the PICO poses, (c) slides one speed curve over the other until the bumps line up. The slide distance is the camera-vs-PICO delay, for example "camera frames are 0.045 s later than the pose of the same moment". Analogy: two people film the same spinning top with watches that disagree; matching the moments where the top speeds up and slows down tells how far apart the watches are, without knowing either watch's true error. This is why PICO's own delay never needs to be known (it cancels), and also why the headset clock being 596 s off the Jetson does not matter.

**T2 on one concrete case.** The Robotiq is told to open and close in a smooth wave (the "sine") for 10 s while the program writes down when each width command was sent and when each width reading came back. Sliding the reading curve over the command curve gives the gripper delay, for example "readings arrive 0.04 s after the matching command". Analogy: clap a rhythm and see how late the echo returns.

**New things and why.**
- ChArUco board (checker board with small coded squares, from OpenCV, the same type UMI uses): lets a program measure the camera's orientation from any picture of it. Needed because the camera has no turning sensor of its own.
- OpenCV `aruco` module and SciPy: find the board, and do the curve sliding. Both are what UMI and hand_eye_calibration already use. Dependency check in section 8 (Martyn's yes needed).
- The delay file: one small versioned file holding one number per device, read by the export step (section 7).

**What it changes for the thesis comparison.** It makes the handheld data (picture + hand pose) match in time to about the 10 ms target, and gives a measured sync residual (gap A5 (no residual sync error reported in prior work)). It does not change the handheld vs VR-teleop comparison design; the teleop delay is a separate topic.

**What it depends on.** Checked: both curves exist in the recorder files (camera 30 Hz, controller about 80 Hz, section 3). Unverified: whether 30 Hz camera frames reach about 10 ms (needs the fine step, section 5); whether the PICO delay differs between motion start and steady motion (Warburton et al. 2023, other headsets: 21 to 42 ms vs 2 to 13 ms); the T2 gripper number is command to reading, which is not exactly physical motion to reading (section 9).

## 2. Is the marker-board check still needed? (Martyn's question, 2026-11-29)

**Yes.** The rigid mount fixes where the camera sits relative to the controller (geometry, from CAD). It does not tell when each device reports a motion. The rigid mount is what makes the test possible: both devices turn at exactly the same rate, so any shift between their two speed curves is pure timing. Only the board gives the camera an orientation (the PICO does not see through the camera). Bonus, no extra work: the same recording, once the delay is known, checks the printed head's orientation against CAD (T1b, section 6).

## 3. Facts used

| Fact | Status |
|---|---|
| PICO headset clock about 596 s off the Jetson clock | reported 2026-11-30 by the project chat, not re-measured here; the plan does not depend on its size |
| Controller samples arrive at about 80 Hz, not 90 | measured 2026-11-30 (PR #29 live test: 79 to 80 Hz); cause not checked |
| Camera 30.0 Hz, no hole in 10 min; receive minus source time 32.2 to 32.5 ms median, SD 1.4 ms | measured 2026-11-26/30 ([[2026-11-25 RL5 camera and recorder plan]]) |
| Recorder keeps both times: `log_time` = Jetson receive time, `publish_time` and `header.stamp` = source time (pose: headset clock; camera: kernel stamp on the wall clock) | `software/recorder/README.md`, `record.py` l.371-374 |
| Recorder buttons: A,A start; B,B stop; side grip x2 cancel; 2 s trimmed at export | dex1-1-handheld PR #29 (live-tested 2026-11-30) |
| D435i colour 69° x 42°, 30 fps | [Intel D435 table](https://intelrealsense.com/depth-camera) via [[2026-11-25 Camera View Dex1-1 and D435i field of view]]; at 848 x 480 assumed the same angle (unverified) |
| D435i camera pose in controller frame from CAD | `hardware/realsense-d435i/README.md`: rotation matrix valid for the old rod; rod v16 raised the controller 50.95 mm, so **the CAD translation must be re-read from ASM real-path v26 before T1b** (read-only Fusion look; Fusion must be reachable). Rotation assumed unchanged (head interface unchanged), to be confirmed in the same read |

## 4. References read (code, not run) and how ours follows or differs

| Reference | What it does in plain words | Ours |
|---|---|---|
| UMI `scripts/calibrate_gripper_latency.py` l.28-33, 47-63 ([Chi et al. 2024](https://github.com/real-stanford/universal_manipulation_interface), key `chi2024`, MIT) | 10 s sine, width 0 to 80 mm (l.32-33, angular rate 10/1.5 = 6.7 rad/s, about 1.06 Hz), waypoints scheduled 100 Hz with timestamps, the gripper's readings stored with receive time, then `get_latency` | Same shape. Differs: smaller swing, because UMI's peak speed 40 mm x 6.7 = 267 mm/s is above its own `move_max_speed=200` (l.41) and the Robotiq is slower (speed check in step G1) |
| UMI `umi/common/latency_util.py` l.5-26, 28-31, 34-43 | Both curves resampled to 1 ms steps (l.14, 24-26), normalised, cross-correlated, lag of the peak = delay | Used for T2 as is (MIT, copy with credit) and for the fine step of T1 |
| ethz-asl `hand_eye_calibration` `time_alignment.py` l.23-44, 47-60, 103-121, 124-180 (Furrer et al. 2018, key `furrer2018`) | Turn each pose list into rotation speed norms, clip and smooth, cross-correlate, peak gives the offset; whole samples only, step = the slower stream's mean interval (l.139-149) | T1 follows this for the camera and PICO. Differs: resample at 1 ms like UMI (not 33 ms steps), same smoothing width in seconds for both curves, parabola through the peak neighbours for the last fraction (as ExtremControl's `cross_correlation`, read 2026-11-27) |
| Kalibr `IccSensors.py` `findTimeshiftCameraImuPrior` l.217-274 (Furgale et al. 2013, key `furgale2013`) | Same idea with a spline fitted to the camera poses; comment l.208-215: turn rate norm is the same anywhere on a rigid body; sign convention `t_imu = t_cam + shift` (l.271-272) | Rationale only; no spline step now. Kalibr's full continuous refinement is the fallback if the 30 Hz step is too coarse |
| UMI `umi/common/cv_util.py` l.194-207 | ChArUco board: 8 x 5 squares, 50 mm, tags 30 mm, dictionary DICT_4X4_100 offset 50 | Same board, so the board and detection code are UMI's |
| `dual_quaternion_hand_eye_calibration.py` (hand_eye_calibration) | Solves the fixed camera-to-sensor rotation and translation from time-aligned pose pairs | T1b: compare its rotation with CAD |

Not found: any prior work that measures a gripper reading against camera pictures (no precedent for T3 in section 9). Deep research was not used for this plan (code read directly).

## 5. Parts and set-up

| Item | Detail |
|---|---|
| ChArUco board print | UMI board 8 x 5, 50 mm squares, 30 mm tags, board **400 x 250 mm** (`cv_util.py` l.194-207). Print 1:1 on **A3** matte paper, no "fit to page" and no padding (UMI ships no ready PDF: `scripts/gen_charuco_board.py` generates it at 300 dpi through `cv_util.py` l.209-218 `draw_charuco_board`, default `padding_mm=15`, giving 430 x 280 mm, which does not fit A3; generate with padding 0 for 400 x 250 mm; repo commit d095ba9, read 2026-12-01); glue flat on a rigid plate (5 mm foam board or aluminium composite). Measure the printed square with calipers and use that number. **Decision 2026-12-01 (Martyn has A4 only):** the same UMI board scaled to 35 mm squares, 21 mm tags, 280 x 175 mm on one A4 page (`--square 0.035`), camera about 0.6 to 0.7 m (at 0.7 m about 31 px per square, calculated, unverified on the real camera). PDF generated and checked: all 28 corners and 20 tags found by `board_pose.make_board(0.035)` on the rendered page (desk check, not a real picture). **Printed 2026-12-01, taped on a whiteboard; Martyn measured one square: 35 mm (as designed), so pass `--square 0.035`.** File `/mnt/project-files/sync-plan/charuco-umi-8x5-sq35mm-A4.pdf`, generator `gen_a4.py` there. Backup: the lab robominds board (4 large tags on a rigid plate, tag family and sizes unknown; needs a script change). Earlier fallback A3 40 mm / A4 280 x 200 mm superseded |
| Board stand | Fixed to a wall or a heavy stand; it must not move during a take. Even, matte light, no glare |
| Handheld | Rod v16 printed, D435i head v4 on it (4 x M3 x 16 + nuts; camera 2 x M3 x 10), PICO right controller rigidly fixed. **Assumption:** per Martyn's 2026-11-30 message no two-part sleeve is needed; the controller sits in the unused v23 front half plus tape or strap, which must hold without play (check, T1 step 3). Any play between camera and controller shows as noise |
| Computers | Station Jetson: recorder (PR #29 branch until merged), D435i plugged in there (plug it back into the station Pi before leaving, standing rule) |
| Headset | Charged, worn or neck-hung so it sees the controller the whole take |
| T2 | Robotiq 2F-85 on its 24 V supply, station Pi `ser2net` port 4001 (one client at a time; check nobody runs teleop), the RL4 Robotiq plug from the Jetson (same stamp convention as the recorder will use) |
| Camera intrinsics | Needed for the board pose. Option 1 (recommended): one 30 s ChArUco calibration take on the Jetson with OpenCV, no RealSense SDK needed. Option 2: factory values read on the Pi (`pyrealsense2` in `~/wrist`) before the camera moves. Rotation speed is little affected by small intrinsic errors (reasoned only) |
| View check | At 1.0 m, pinhole 69 x 42°: view 1.37 x 0.77 m; board 0.4 x 0.25 m. Margin allows about ±26° yaw and ±14° pitch before the board leaves the picture (calculated, unverified on the real camera); roll is free. A partly visible ChArUco board still gives a pose. 31 px per square at 848 px width |

## 6. Lab steps

**Before the lab (desk, Mac):** (a) software self-test: take an existing recorded take, shift the pose stamps by +0.037 s and +0.100 s, check the offset script returns both within 2 ms (proves the sliding code, not the hardware); (b) read CAD camera pose from ASM real-path v26 (read-only).

**T1, camera vs PICO (about 45 min):**
1. Fix the board, measure the square size, note the distance to the camera (about 1.0 m).
2. Plug the D435i into the Jetson, start `record.py --camera /dev/video4` (right controller). Look at one frame: board fully visible, no glare.
3. Rigidity check: hold the rod, push and twist the controller by hand against the head; nothing may move. Fix if it does.
4. Calibration take (30 s): move the camera slowly in front of the board, tilting in all directions (intrinsics, section 5). Not used for the delay.
5. Delay takes, 5 x 60 s. Start with A,A, stand still 3 s, then wrist turns, then still 3 s, stop with B,B. Pattern: takes 1 to 3: continuous turning, changing speed every 8 s (slow to fast, up to about 1 rad/s = 57°/s, unverified as the right ceiling for blur); takes 4 to 5: short bursts (1 s turn, 2 s pause) to expose the start-of-motion delay (Warburton et al. 2023). Keep the controller visible to the headset.
6. `inspect_take.py` on each take: camera 30 Hz, no hole over 100 ms, controller about 80 Hz; discard a take with a hole.
7. Copy takes to the Mac `msc-thesis/data/` (checksum), delete on the Jetson, add a line to `data/DATA.md` (standing rule: one data place). Plug the D435i back into the Pi.

**T2, gripper sine (about 30 min), Robotiq on the bench:**
G0. Read check: how fast can the Jetson read the Robotiq position through the Pi? Needs at least 50 Hz (RL4 read at about 20 Hz, unverified how much faster it goes).
G1. Speed check: read the 2F-85 speed limit from the manual (not in bib) and choose the swing so that peak speed stays at or below half of it.
G2. Run two waves of 10 s each, swing about the middle of the stroke: **0.5 Hz with 20 mm amplitude** and **1 Hz with 10 mm amplitude** (both peak about 63 mm/s; a delay that depends on rate is a gripper lag, not transport). Commands scheduled with stamps as UMI l.50-53; readings stored with Jetson receive time.
G3. Three runs of each (6 files), fingers clear, no object.
G4. Same copy and cleanup steps as T1 step 7.

## 7. Analysis and how each result is checked

| Step | Result | Check (pass) |
|---|---|---|
| A. Board pose per picture (ChArUco, intrinsics from step 4) | Camera rotation curve | At least 90 % of pictures with 6 or more board corners (my assumption); reprojection error reported |
| B. Put PICO samples on the Jetson clock (headset stamp plus the straight line fitted to receive minus stamp, as RL5 did for the Pi) | Coarse alignment, within a second | Fit residual under about 5 ms; drift reported (the headset clock is about 596 s off, fine) |
| C. Rotation speed curves, same smoothing width (0.05 s default) for both; resample 1 ms; cross-correlate within ±1 s; parabola refine | One offset per take (camera minus PICO) | Self-test (desk) recovers 0.037 s and 0.100 s within 2 ms |
| D. Repeatability | Mean and SD of the 5 takes | **SD at most 5 ms** (same bar as the RL5 plan's R5 row) and mean usable for the 10 ms target; otherwise Revisit-if of D06 (recording and synchronisation) applies: rotation matching cannot reach about 10 ms |
| E. Start vs steady | Offsets of the burst takes vs continuous takes | Difference at most 10 ms; if larger, a single number is not enough and that is reported as a finding |
| F. Independent consistency | Same takes with a second estimator (Kalibr-style spline fit or per-segment offsets) | Within 10 ms of step C. There is no outside reference clock; so no "true" value is claimed (limit stated in the thesis) |
| T1b. Head pose vs CAD | Camera-to-controller rotation from the dual quaternion hand-eye fit on the aligned poses; compare with CAD | Rotation difference at most 2° (my assumption: 2° at a 0.2 m lever is about 7 mm at the fingertip; D09 (calibration) tip offset tolerance is Martyn's call). Translation reported as information only (PICO position noise unknown) |
| T2. Gripper lag | `get_latency` per run (UMI `latency_util.py`) | SD over 3 runs at most 5 ms; 0.5 Hz and 1 Hz agree within 10 ms; reading rate at least 50 Hz |

**Delay file (proposal, no earlier design exists beyond "versioned delay file" in the RL5 plan and a `/meta` entry for its version).** `software/config/delays-<setup>-vN.json`, one entry per device: `{"camera_d435i": {"camera_minus_pose_s": ..., "sd_s": ..., "n_takes": 5, "method": "rotation matching", "board_distance_m": ..., "date": ..., "code_commit": ...}, "gripper_robotiq": {"reading_delay_s": ..., "sd_s": ..., "method": "UMI sine", ...}}`. Sign rule: the same real moment has stamp `t_cam` on the camera and `t_pose` on the pose; `camera_minus_pose_s = t_cam - t_pose`; export reads the pose at `t_cam - camera_minus_pose_s`. The export step only reads these numbers and knows no device, so the Dex1-1 and another camera plug in by adding their own entry. The recorder's `/meta` stores the delay-file version, every dataset records it next to the calibration version.

## 8. Scripts (built 2026-11-30, PR #31 open; desk-tested on synthetic data only)

All in `dex1-1-handheld` `software/sync/` via pull request, no Claude files; Martyn merges.
- `board_pose.py`: take file to camera rotation curve (ChArUco, UMI board code).
- `camera_pose_offset.py`: both curves, offset, plots, per-segment offsets, self-test option.
- `hand_eye_check.py`: rotation vs CAD (T1b).
- `gripper_sine.py` plus the UMI `get_latency` function (MIT, credited).
- Delay-file writer and reader.
Dependencies (approved by Martyn 2026-11-30): OpenCV `aruco` (`opencv-python-headless` 5.1 has `cv2.aruco`, checked on the cloud machine; the Jetson's version is unchecked), SciPy (UMI's `get_latency` needs it; not checked on the Jetson), the hand_eye_calibration code (reference only, not installed unless T1b needs its dual quaternion module).

## 9. Open points and risks

0. Desk finding: with abrupt on/off motion the synthetic offset was off by about 3 ms at 0.1 s smoothing (1.3 ms at 0.05 s), so smoother turning and 0.05 s smoothing are used.
1. **Gripper vs camera/pose gap (new).** D06 places the gripper "on PICO time". T1 aligns camera and pose with each other without knowing PICO's own delay; T2 aligns the gripper to the Jetson clock. The remaining gripper-vs-pose error is therefore PICO's own delay (plus the command-vs-physical-motion lag inside the T2 number), unmeasured and with no prior measurement (Warburton: 21 to 42 ms on other headsets; unverified for PICO). Option **T3 (recommended to decide after T1 and T2 numbers):** let the camera watch the Robotiq fingers while the sine runs; compare finger position in the picture with the gripper reading, which links gripper to camera and so to pose without PICO's absolute delay. No prior work found for this; reasoned only. Alternative: accept the residual and report it.
2. T2 measures command to reading, which includes the gripper's own motion lag; for aligning readings with pictures this is an upper bound of the reading delay (UMI uses the same quantity for `gripper_obs_latency`, `umi.yaml` l.5; whether UMI treats it as exact is not checked, its paper appendix not read).
3. Camera frame stamp is the kernel buffer time; which moment of the exposure it marks is unverified (the T1 number absorbs it).
4. 30 Hz camera: whole-sample steps would be 33 ms; the 1 ms resampling and parabola step should give better, unproven here; the 5-take SD is the check.
5. PICO prediction (SDK `GetControllerPredictPosition`, 0 = none, PICO docs via [[2026-11-27 Latency sync method comparison]]): the offset may differ between motion start and steady motion (check E).
6. Recorder PR #29 is not merged; the plan uses its branch.
7. v16 CAD numbers (section 3) must be re-read; the old rotation matrix is not reused blindly.

## 10. Sources

`chi2024`, `furrer2018`, `furgale2013`, `warburton2023`, `li2025`, `xu2025` (all in `literature.bib`). Code read 2026-11-30: UMI (`real-stanford/universal_manipulation_interface`, MIT), `ethz-asl/hand_eye_calibration`, `ethz-asl/kalibr` (default branches, cloned, not run). Not in bib: Robotiq 2F-85 manual (speed limit, to be read in G1), Intel D435 datasheet. Nothing to add to Zotero beyond [[2026-11-27 Sources to add to Zotero]].

## 11. Status 2026-12-01 (T1 first session, stopped for the day)

**Plain version.** T1 (camera vs PICO delay) was set up on the station Jetson and the calibration take passed. One delay take was recorded and failed the quality bar, so it was deleted. No delay number exists yet. Example: take 2 lost the board in about half of the pictures (the wrist turns were too fast or too large), so the camera's turning speed had holes and the two speed curves could not be matched (peak match 0.28, segments disagreeing by hundreds of ms). Tomorrow's takes are slower and smaller, and now have a live check so Martyn sees the board status while recording.

**Passed.**
- Station Jetson reachable, clone on main (dbe322f), D435i on the Jetson (V4L2 `/dev/video4`, 848 x 480, 30 fps), SciPy 1.15.3 and matplotlib 3.10.9 installed in `~/venvs/xrobotoolkit` (approved by Martyn 2026-12-01). OpenCV 5.1.0 with `aruco` was already there.
- Board on the whiteboard, 35 mm squares: 28 of 28 corners found at about 0.6 to 0.7 m (live view, Martyn).
- Calibration take: 37.9 s, camera 30.0 Hz with no hole, controller 89.2 Hz (the plan assumed about 80 Hz; PR #29 saw 79 to 80 Hz; now 89), receive minus source 32.4 ms. Intrinsics from 179 pictures, reprojection RMS 0.15 px (bar: under 1): fx 607.1, fy 609.0, cx 434.5, cy 237.7 at 848 x 480 (factory fx 605.6, fy 604.0 at 640 x 480).
- Files: `msc-thesis/data/rl5/2026-12-01-t1-sync-calibration/` (calibration take, `intrinsics.json`, md5 b4c6670e…, checked before deleting on the Jetson).

**Failed.** Take 2 (delay take, 49.9 s, files fine): board found (6 or more corners) in **53 %** of the pictures, bar 90 % (section 7 A). Deleted.

**Findings for next time.**
- The headset drops off the Jetson when taken off or asleep ("device missing" in the recorder log); the first 5 takes Martyn did were not recorded. Keep the headset on and awake; reconnect in the XRoboToolkit app to the Jetson (10.42.0.124 Wi-Fi) if the recorder prints "device missing".
- The recorder only encodes pictures during a take, so the camera cannot be seen without a helper. `~/t1-record.sh` (Mac) runs the unchanged recorder via `record_preview.py` (helper kept outside the repo, copy at `~/record_preview.py` on the Mac and `~/record_preview.py` on the Jetson) and shows a live page: picture with detected corners, REC time, board-found percentage, controller and camera rates. Not tested with a real take yet.
- The Jetson clock is wrong by days (shows 27 Nov); it has no network time. This does not matter for T1 (delay by rotation matching, clock offsets cancel) but is worth fixing before datasets are written.

**Left for tomorrow.**
1. Plug the D435i into the Jetson, make sure the PC Service runs (`cd /opt/apps/roboticsservice && QT_QPA_PLATFORM=offscreen nohup ./runService.sh &`), headset connected to 10.42.0.124.
2. On the Mac: `~/t1-record.sh` (opens http://localhost:8080 after 8 s; Ctrl-C ends it). Double-click A starts, B stops, side grip cancels.
3. Delay takes: 3 continuous (slow rocking of the wrist, half the speed of take 2, about ±15°, keep the frame green) and 2 burst takes (1 s turn, 2 s pause); each must show board found at 90 % or more.
4. Then `board_pose.py pose`, `camera_pose_offset.py` on the Jetson (intrinsics at `~/t1/intrinsics.json`), checks C to F (section 7), copy takes to `msc-thesis/data/`, checksum, delete on the Jetson, D435i back on the Pi, line in `data/DATA.md`.

## 12. Status 2026-12-08 (T1 delay takes run)
Five valid delay takes (3 continuous, 2 bursts) plus one rejected (board found 85 %): mean +16.8 ms, SD 7.5 ms against the 5 ms bar, so check D (repeatability) **failed**; no delay file written. Take 4 (+29.9 ms) is the outlier; without it SD would be about 1.9 ms, which is not a pass. Checks F (second estimator) and T1b (camera rotation vs CAD) not run. Data on the Mac, md5 checked. Details and open choices: [[2026-12-08 T1 camera delay result]].

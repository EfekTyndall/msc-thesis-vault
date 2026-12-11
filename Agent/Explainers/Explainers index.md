---
date: 2026-12-02
tags: [index]
---
# Explainers index

**How to use.** Obsidian hides `.html` files in its file list. This note lists every HTML explainer with a plain title, one line on what it shows, and a link. Click the link: it should open the page in your browser. If a link does nothing, install the community plugin "Show All Files" or open the file from Finder (folder `msc-thesis-vault/Agent/Explainers/`). The file:// links are untested in Obsidian.

Rule: when a new HTML explainer is added to `Agent/`, add its line here in the same commit.

## Explainers (`Agent/Explainers/`)

- [Trigger to Gripper](file:///Users/martyn/thesis/msc-thesis-vault/Agent/Explainers/2026-11-10%20Trigger%20to%20Gripper.html) (2026-11-10): how the PICO controller trigger drives a simulated Dex1-1 gripper in MuJoCo; signal path, checks, open questions.
- [Lab Wiring Explained](file:///Users/martyn/thesis/msc-thesis-vault/Agent/Explainers/2026-11-12%20Lab%20Wiring%20Explained.html) (2026-11-12): how lab computers, UR10e, Pi and grippers connect, and how the handheld can reuse that.
- [How Robot Policies Learn](file:///Users/martyn/thesis/msc-thesis-vault/Agent/Explainers/2026-11-18%20How%20Robot%20Policies%20Learn.html) (2026-11-18): refresher on policies, training data, VR teleop vs handheld data, absolute / delta / relative actions.
- [Robot Data Formats](file:///Users/martyn/thesis/msc-thesis-vault/Agent/Explainers/2026-11-23%20Robot%20Data%20Formats.html) (2026-11-23): file formats for demonstrations (MCAP, HDF5, LeRobot) and why the thesis records MCAP and trains from LeRobot.
- [From Recording to Robot](file:///Users/martyn/thesis/msc-thesis-vault/Agent/Explainers/2026-11-25%20From%20Recording%20to%20Robot.html) (2026-11-25): how a handheld recording becomes robot motion in the Replay Ladder, four steps.
- [Camera and Controller Sync Explained](file:///Users/martyn/thesis/msc-thesis-vault/Agent/Explainers/2026-12-01%20Camera%20and%20Controller%20Sync%20Explained.html) (2026-12-01): what the camera-to-controller delay is, why a checker board and wrist twist measure it, how UMI does it.
- [T1 Delay Visualizer](file:///Users/martyn/thesis/msc-thesis-vault/Agent/Explainers/2026-12-08%20T1%20delay%20visualizer.html) (2026-12-08): interactive five steps of the camera-vs-controller delay on real takes 3 and 4 (turning speed, cap and smooth, slide, score, best slide); sliders for smoothing, cap and slide.
- [T1 Sets 2 and 3 Explained](file:///Users/martyn/thesis/msc-thesis-vault/Agent/Explainers/2026-12-11%20T1%20sets%202%20and%203%20explained.html) (2026-12-11): the camera-vs-controller delay process on real take 3 (curves, zoom, slide and score), the five set 3 results (+6.0 ms, SD 3.2 ms, pass) and why set 2 failed (Jetson clock jump).

## Archived explainers (`Agent/Archive/`, replaced)

- [Why Sync Matters](file:///Users/martyn/thesis/msc-thesis-vault/Agent/Archive/2026-11-26%20Why%20Sync%20Matters.html) (2026-11-26): size of the error when pose and image are from different moments; RL5 (camera and recorder) test takes.
- [Latency in Prior Work](file:///Users/martyn/thesis/msc-thesis-vault/Agent/Archive/2026-11-27%20Latency%20in%20Prior%20Work.html) (2026-11-27): how UMI, DexUMI, ViTaMIn-B and FastUMI code handle delay.
- [Sync Explainer](file:///Users/martyn/thesis/msc-thesis-vault/Agent/Archive/2026-11-27%20Sync%20Explainer.html) (2026-11-27): the team's diag tool, UMI's method, and the thesis plan.

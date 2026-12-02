---
date: 2026-11-24
tags: [report, roadmap, red-line]
---
# Red Line roadmap

One path through the thesis: what comes first, what it unlocks, and where every open item belongs. Built from `msc-thesis/docs/thesis-plan.md` (§2 scope, §5 schedule and gates, §8 open items), [[Waiting]] and the Replay Ladder ([[2026-11-20 Interim hardware while the Dex1-1 is delayed]]), after the clean-up [[2026-11-24 Open items clean-up]].

**Now:** step 2, RL5 (D435i + recorder), plan [[2026-11-25 RL5 camera and recorder plan]]. Jetson Move passed 2026-11-25. **Done:** RL4 passed 2026-11-25 (Robotiq open/close during replay, sim then real). Everything else waits in [[Waiting]] under its step.

## Priority tags

| Tag | Meaning |
| --- | --- |
| 🔴 **blocks next step** | The current step cannot finish without it. Do these first. |
| 🟠 **important** | Needed later, but has lead time or feeds a decision; start when there is a gap. |
| ⚪ **can wait** | Not needed before a later step, or optional. Leave it. |

Tags are relative to the step the item sits in. When a step becomes current, its 🟠 items are re-checked.

## The path

```mermaid
flowchart TD
  H["Handheld prototype<br/>sleeve + adapter<br/>(built, inserts pending)"]:::done
  R13["RL1–RL3: replay in MuJoCo,<br/>URSim, real UR10e<br/>(passed 23 Nov)"]:::done
  R4["1. RL4: Robotiq open/close<br/>(passed 25 Nov)"]:::done
  R5["2. RL5: D435i + recorder<br/>(sync test)<br/>NOW"]:::now
  EX["3. Export to LeRobot"]:::later
  DX(["Dex1-1 delivery<br/>January, latest mid-Jan 2027, unconfirmed"]):::ext
  R6["4. RL6: swap to the Dex1-1<br/>RS-485, G9, final G2"]:::later
  G{{"GATE mid-Jan 2027<br/>replay succeeds with the Dex1-1<br/>hardware frozen"}}:::gate
  T["5. Task definition"]:::later
  DC["6. Data collection<br/>handheld + VR (Jan)"]:::later
  TR["7. Training C1–C4 + 80 rollouts (Feb)"]:::later
  W["8. Writing (Apr)"]:::later
  FW["SwapKit framework, option A<br/>(decided 24 Nov): plugs built<br/>inside RL4–RL6"]:::pending
  H --> R4
  R13 --> R4 --> R5 --> EX
  R5 --> R6
  DX --> R6 --> G
  EX --> G
  G --> DC
  T --> DC --> TR --> W
  FW -. gripper plug .-> R4
  FW -. camera plug + recorder .-> R5
  FW -. first plug swap .-> R6
  classDef done fill:#d9f2d9,stroke:#2e7d32
  classDef now fill:#ffe0b2,stroke:#e65100,stroke-width:3px
  classDef next fill:#fff3cd,stroke:#b8860b
  classDef later fill:#eeeeee,stroke:#757575
  classDef ext fill:#e3f2fd,stroke:#1565c0
  classDef gate fill:#fde2e2,stroke:#c62828
  classDef pending fill:#ffffff,stroke:#6a1b9a,stroke-dasharray: 4 3
```

Gate and dates: `msc-thesis/docs/thesis-plan.md` §5. Task definition (step 5) runs in parallel; it must be done before data collection.

## Steps

### Done: handheld prototype and RL1–RL3 (replay in MuJoCo, URSim, real UR10e)
- Prototype: plate 4 v23 front + plate 1 v22 back sleeve, real-adapter v14 (clamp-ring joint screwed 24 Nov), replaced by real-adapter v16 (printed, reported by Martyn 2026-12-02) ([[D10 Handheld mechanism]]).
- RL1–RL3 passed 23 Nov: real UR10e within 1.0 mm RMS of the MuJoCo prediction ([[2026-11-23 RL3 real UR10e replay procedure]]).

### 1. RL4: Robotiq open/close during replay (sim, then real) — PASSED 2026-11-25

Scope changed 2026-11-25 (Martyn): no pick; handheld episode replayed in simulation first, then slowly on the real UR10e with the Robotiq opening and closing; pick-and-place proposed for RL6 ([[2026-11-24 RL4 Robotiq pick-and-place procedure]], section 8).
**Needs first:** RL3 passed ✓. **Unlocks:** RL5 (a working gripper command in the replay), the first real-gripper trigger data. **Status:** passed 2026-11-25; G1 (trigger value vs travel) still open; G8 (press test) done 2026-11-27.

| Item | Tag | Where |
| --- | --- | --- |
| ~~RL4 procedure: find the Robotiq driver in the team repo, write the steps~~ **Done** (written 2026-11-24: [[2026-11-24 RL4 Robotiq pick-and-place procedure]]; RL4 passed 2026-11-25) | ✅ done | — |
| Gripper program, Robotiq plug (one shared trigger program + a plug per gripper; team driver = open/close); this is the SwapKit gripper plug, option A of [[D07 Software and data format]]. **Done** (RL4 passed 2026-11-25, PRs #22 and #23) | ✅ done | — |
| D09 (calibration) fingertip offset for the replay. **Done** (RL4 passed 2026-11-25) | ✅ done | — |
| G2 (trigger-to-gripper mapping), stage 1: binary on the Robotiq. **Done** (hysteresis close ≥ 0.9, open < 0.8, passed in RL4) | ✅ done | — |
| G1 (trigger value vs travel) run | 🟠 important (feeds G2) | Daily TODO |
| G8 (does pressing move the controller) press test. **Done 2026-11-27** ([[2026-11-27 G8 press test result]]); buttons recorded in D06 | ✅ done | — |
| M3 inserts and the screwed sleeve-boss joint (prototype holds up in longer runs) | 🟠 important | [[Waiting]], Purchases |

### 2. RL5: D435i + recorder
**Needs first:** RL4. **Unlocks:** raw MCAP recordings with images; the sync test; export (step 3). **Status:** plan written 2026-11-25 ([[2026-11-25 RL5 camera and recorder plan]], steps R1–R6); sync method in [[D06 Recording and synchronisation]] (2026-11-27).

| Item | Tag | Where |
| --- | --- | --- |
| ~~Camera CAM1 (plug in and check), CAM2 (test frames), CAM3 (recorder venv)~~ **Done 2026-11-26** (CAM1 and CAM2 done; CAM3 not needed, Waiting.md); the D435i is back on the station Pi | ✅ done | [[Waiting]], RL5 |
| Sync test: method locked 2026-11-27 (one delay number per device, shifted at export; camera matched to the PICO pose at a fixed marker board; gripper by UMI's sine test); test plan not yet written (Martyn says when) | 🔴 blocks next step | [[D06 Recording and synchronisation]], [[2026-11-27 Latency sync method comparison]] |
| SwapKit camera plug (D435i) and the recorder behind fixed interfaces, so the Dex1-1 camera is a plug swap later | 🔴 blocks next step | [[2026-11-24 SwapKit modular framework options]] |
| Jetson disk and the unused 256 GB SD card (ask the supervisor first) | ⚪ can wait (until recordings grow) | [[Waiting]], RL5 |
| ~~Move the real replay and the gripper from fractal-pc to the station Jetson~~ **Done 2026-11-25 (Jetson Move):** installed with Martyn's go (Miniforge env `replay`, ur_rtde built from source); take-01 replayed from the Jetson matches fractal-pc (identical commands, tracking RMS 6.49 vs 6.48 mm, same gripper commands within 33 ms). [[2026-11-25 Jetson Move replay install plan]] | ✅ done | — |
| Camera View (25 Nov): the flange D435i sees only the 2F-85 fingertips in the bottom ~30 % of the frame, unlike the Dex1-1 camera; RL5 images are for the sync test only, not for vision training | ⚪ can wait (note only) | [[Waiting]], RL5; [[2026-11-25 Camera View Dex1-1 and D435i field of view]] |

### 3. Export to LeRobot
**Needs first:** RL5 recordings. **Unlocks:** pilot training. **Status:** format decided in D07 (software and data format): raw MCAP, offline alignment, LeRobot export.

| Item | Tag | Where |
| --- | --- | --- |
| LeRobot version (v2.1 for both models, or two outputs) | 🟠 important (before pilot training) | [[Waiting]], Export |
| Video compression loss in the export | ⚪ can wait | [[Waiting]], Export |

### 4. Dex1-1 delivery and RL6 (swap to the Dex1-1)
**Needs first:** the gripper (around January, at the latest mid-January 2027, Martyn 2026-12-02, unconfirmed; the latest date equals the mid-January gate, so a slip leaves no time for RL6 before the gate: Robotiq-as-main-gripper fallback review point, no decision changed); RL5 for recording with it. **Unlocks:** the mid-January gate. **Status:** waiting on delivery. Fallback if the RS-485 check fails by mid-Jan: Robotiq as main gripper (last resort) or the printed copy ([[D01 Handheld gripper body]]).

| Item | Tag | Where |
| --- | --- | --- |
| RS-485 check (rate, supply, cable, mass); station 24 V supply load and voltage | 🔴 blocks next step | [[Waiting]], Dex1-1 delivery |
| RS-485-to-USB adapter (box first, else Storefront) | 🔴 blocks next step | [[Waiting]], Purchases |
| Delivery check list (stroke, version, back-drive, latency, mass, power, motor IDs) | 🔴 blocks next step | [[Waiting]], Dex1-1 delivery |
| G9 (force limit on contact): gauge tests, choose the limit | 🔴 blocks next step | [[Waiting]], Dex1-1 delivery |
| G2 stage 2: proportional vs binary, final choice | 🔴 blocks next step | [[Waiting]], Dex1-1 delivery |
| Gripper program, Dex1-1 plug: against a mock just before delivery, then real; RL6 is the first real SwapKit plug swap (Robotiq to Dex1-1) | 🟠 important | [[Waiting]], Dex1-1 delivery |
| Real-adapter checks, bow flex check (decides adapter material, before the freeze) | 🟠 important | [[Waiting]], Dex1-1 delivery |
| Cable clip; 3–5 m cable and balancer | 🟠 important | [[Waiting]] |
| Scale: weigh controller, prints, gripper | ⚪ can wait | [[Waiting]], Purchases |
| Camera View: measure the Dex1-1 camera field of view and lens distortion on arrival (wall or checkerboard); Unitree page 118×87° vs ~90×66° from the unitree_sim_isaaclab calibration, unverified which applies. Asking Unitree for the datasheet instead sends a message (Martyn's go) | ⚪ can wait (part of the delivery check) | [[Waiting]], Dex1-1 delivery; [[2026-11-25 Camera View Dex1-1 and D435i field of view]] |
| Camera View: occlusion check, do handheld parts block the Dex1-1 camera view (MuJoCo + Fusion CAD); before the hardware freeze at the gate | ⚪ can wait | [[Waiting]], Dex1-1 delivery; [[2026-11-25 Camera View Dex1-1 and D435i field of view]] |
| Handheld Rethink: weigh the delivered Dex1-1 on the handheld; if too heavy, the passive swappable-tip base becomes the main handheld | ⚪ can wait (part of the delivery check) | [[Waiting]], Dex1-1 delivery; [[2026-11-25 Handheld Rethink real gripper vs passive design]] |

### Gate (mid-January 2027)
Replayed demonstrations succeed on the robot with the Dex1-1; hardware frozen. If not met, all stretch goals are dropped (`msc-thesis/docs/thesis-plan.md` §5).

### 5. Task definition (parallel)
**Needs first:** Martyn describes the task. **Unlocks:** data collection (objects, tolerance, start-position grid). **Status:** earlier definition wrong (19 Nov), not restarted.

| Item | Tag | Where |
| --- | --- | --- |
| Task definition from scratch | 🟠 important (no hardware needed; good gap filler) | Daily TODO |

### 6. Data collection (January)
**Needs first:** gate passed, task defined, rejection rules written. **Unlocks:** training.

| Item | Tag | Where |
| --- | --- | --- |
| Rejection rules (decide after the Replay Ladder; evidence log running) | ⚪ can wait (until RL6 is done) | [[Waiting]], Later stages; [[2026-11-24 Demo rejection rules evidence log]] |
| Confirm with the team: teleop data format, policy family, camera views | 🟠 important | `msc-thesis/docs/thesis-plan.md` §8 |
| 20 rollouts per condition underpowered: keep or change | ⚪ can wait | [[Waiting]], Later stages |

### 7. Training and evaluation (February)
**Needs first:** data, export, a GPU with ≥ 24 GB. **Unlocks:** results table.

| Item | Tag | Where |
| --- | --- | --- |
| Larger team PC for fine-tuning (fractal-pc has 12 GB) | 🟠 important (lead time; Martyn asks) | Daily TODO |

### 8. Writing (alongside; final in April)

| Item | Tag | Where |
| --- | --- | --- |
| Related-work outline | ⚪ can wait | `msc-thesis/docs/thesis-plan.md` §8 |
| [S] items check in the PDFs before citing | ⚪ can wait | [[Waiting]], Writing |
| Zotero additions (ACT, robomimic, Diffusion Policy, Open X-Embodiment, LeRobot) | ⚪ can wait | [[Waiting]], Writing |
| Camera View: method text on matching the camera view between handheld and robot | ⚪ can wait | [[Waiting]], Writing; [[2026-11-25 Camera View Dex1-1 and D435i field of view]] |
| Handheld Rethink: Zotero additions and positioning against DM-UMI, HandUMI, RUMI | ⚪ can wait | [[Waiting]], Writing; [[2026-11-25 Handheld Rethink real gripper vs passive design]] |

## Off the path (no step depends on these)

| Item | When it becomes active | Where |
| --- | --- | --- |
| SwapKit portability test (option C: same episode on two grippers, measured) and H2 plug | March buffer, only if the gate is met; H2 stays stretch (thesis plan §2) | [[2026-11-24 SwapKit modular framework options]], [[D07 Software and data format]] |
| Printed-copy fallback | RS-485 check fails or delivery slips | [[Waiting]], Printed-copy fallback |
| Handheld Rethink fallback: adapted HandUMI with Dex1-1 tips, built alongside RL5 (D435i + recorder); jaw travel, camera choice, parts order, Feetech driver | Martyn chose to plan it (2026-11-25); orders and new dependencies need his go | [[Waiting]], Printed-copy fallback; [[2026-11-25 HandUMI fallback adaptation plan]] |
| Saved joint targets for replay: first run saves the computed joint angles and gripper events next to the take (`raw-joints.npz`, fingerprint of take, setup and code); later runs skip the 1–2 min calculation, safety checks re-run on the saved values. Built and tested on the Mac 2026-11-25 (load 0.16 s vs 34 s; same angles as the fractal-pc robot log within 2.5×10⁻¹⁴ rad); parked by Martyn (not needed for the Jetson Move). Code kept as a git stash on the Mac's dex1-1-handheld clone (`git stash list`: "Saved joint targets for replay") | When waiting for the calculation at the robot becomes a nuisance, or option B (calculate on the Mac) of [[2026-11-25 Jetson Move replay install plan]] is needed | dex1-1-handheld PR after Martyn's go |
| Grip sleeve closure survey | Sleeve stops snapping or slips | [[Waiting]], Later stages |
| Rough support faces under the clamp collar; ufw rule on fractal-pc | Next reprint / ever | [[Waiting]], Later stages |
| PICO Motion Trackers; H2 (humanoid) deployment; bimanual | Only if time allows (stretch, thesis plan §2) | [[Waiting]], Only if time allows |
| Handover clean-up of `dex1-1-handheld` | Thesis end | [[Waiting]], Thesis end; [[Handover]] |
| Graphify trial (github.com/Graphify-Labs/graphify, turns code and docs into a knowledge graph, works as a Claude Code skill): run once on `dex1-1-handheld` as a code map and explainer. Added 2026-11-26 (Martyn). Install is a new dependency and needs Martyn's OK; its output (`graphify-out/`) is never committed to `dex1-1-handheld` | After RL5 (D435i camera + recorder) passes | Martyn's go for the install |

## Rules

- A new item gets a home here (step + tag) before anyone works on it. If it belongs to a later step, it goes to [[Waiting]] under that step and work stays on the current step.
- New findings (a research note, a lab result): the same day, each item in the note's Open list gets a row here (step + tag) and a line in [[Waiting]]; the note's Open list links back here. Nothing is started unless it is 🔴 in the current step. First applied: Camera View, 2026-11-25.
- Daily TODO holds at most 3 tasks, taken from the current step, 🔴 first.
- A step is done when all its 🔴 items are done; then its 🟠 items are re-checked and the next step becomes "Now".

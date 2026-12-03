---
date: 2026-12-03
tags: [research, hardware, stand-in-handheld, grip-sleeve, ergonomics]
---
# Stand-in Handheld: sleeve hold and grip leverage

Related: [[2026-12-02 Stand-in Handheld plan]], [[2026-11-18 Plate 2c fit and sleeve slip diagnosis]], [[2026-11-09 Grip sleeve snap-fit closure]], [[2026-11-12 Real-path handheld improvement proposals]], [[D10 Handheld mechanism]].

Question (Martyn, 2026-12-03, photo in the project thread): the Robotiq head and clamp are printed and assembled. Lifted by the controller, (1) the PETG sleeve (plate 4 v23 front + plate 1 v22 back, snap seam + tape) opens under the gripper, and (2) the controller + sleeve grip is too short to hold the gripper's weight. Diagnose and propose fixes; nothing in Fusion is changed and nothing is printed.

Method: numbers from the vault notes linked above and the Robotiq manual values already recorded there; prior-work pages read 2026-12-03 (standard web reading, no deep research). Fusion was not reachable (read call timed out after 140 s), so the grip-centre position in rod v16 is **not measured**; it is an estimate from the photo and marked as such.

## 1. Plain version

**Question and answer.** Why does the sleeve open, and why does the grip feel too short? The sleeve's snap seam sits right in the path of the gripper's weight, and it was only ever sized to keep two halves closed around an empty controller; the Robotiq pulls about twice as hard on it as the Dex1-1 will. Fix the sleeve first (strap now, screws across the seams next), then judge the leverage again, because a sleeve that opens also makes the grip feel loose.

**Worked example (one lift).** Martyn holds the controller handle and lifts. The 0.92 kg gripper hangs about 150 mm in front of the controller's tracked point, plus the distance from that point back to the hand (about 50 mm, estimated from the photo). That is a twisting load of roughly 0.92 kg × 9.81 × 0.20 m ≈ **1.8 N·m** on the hand (gripper alone, horizontal). It enters the sleeve through the rod's boss on the front half. The front half tries to rotate around the controller; the back half is held to it only by the snap seam (0.45 mm catch); the seam lets go and the sleeve opens. Analogy: a pot handle held on by a hair clip instead of a rivet.

**Same lift with the Dex1-1 (later).** 0.55 kg, its centre of mass about 106 mm ahead of the tracked point (assumed, see §2): about 0.55 × 9.81 × 0.156 ≈ **0.84 N·m**, under half the Robotiq load. So the sleeve fix is needed for both grippers; a leverage fix may only be needed for the Robotiq.

**What each new item is for (one line each).**
- Hose clamp / strap around the sleeve: holds the halves shut by force, independent of print tolerance; a test before any CAD.
- M3 screws across the seams into the heat-set inserts (arrived 2026-12-01): a permanent version of the same.
- Forearm brace (GEAR UMI style): a part that rests on the forearm so the wrist does not carry the whole twist.
- Overhead balancer: a spring reel above the table that carries most of the weight (already on the purchase list, not in the lab).

**What changes for the thesis comparison.** Nothing in the recorded data changes while the gripper and camera stay where they are: tracked point, camera offset and hand-tip offset are untouched by a sleeve closure, a strap, a balancer or a brace bolted behind the grip. Operator effort is a measured outcome (NASA-TLX, [[2026-11-02 Research gaps]] A2), so any brace or balancer must be reported and kept the same for every handheld session. A longer grip or a moved gripper changes the offsets and needs new calibration.

**What the choice depends on.** Whether the sleeve still opens once strapped (test, unverified); how front-heavy it feels with a closed sleeve (Martyn's hand, unverified); whether the Dex1-1 arrives by mid-January (then Robotiq-only fixes have a short life).

## 2. Numbers (computed from recorded values)

| Item | Robotiq stand-in | Dex1-1 (v16) | Source |
| --- | --- | --- | --- |
| Gripper mass | 0.921 kg with coupling | 0.55 kg | Robotiq manual §5.2.3 (plan note §2); [Unitree](https://unitree.com/Dex1-1) |
| Pad middle ahead of tracked point | 234.4 mm (open) | 204.4 mm | Plan note §12, §19 offset (0.0415, −0.0133, −0.2303) m; D10 v16 |
| Gripper centre of mass ahead of tracked point | ≈ 150 mm (234.4 − 144.0 pad from coupling rim + 60 manual CoM) | ≈ 106 mm (204.4 − 143.3 fingertip from base + 45 assumed CoM) | Plan note §11; dex1-1-reference README; 45 mm assumed in the 2026-11-12 review, unverified |
| Tracked point to hand centre | ≈ 50 mm (estimate from the photo, **not measured**) | same | — |
| Moment at the hand, gripper only, axis horizontal | ≈ 1.8 N·m | ≈ 0.84 N·m | computed |
| Sleeve length in contact | ≈ 38 mm of 58 mm (relief band y 44–65 has 0.9 mm gap) | same | [[2026-11-18 Plate 2c fit and sleeve slip diagnosis]] |
| Handle length guideline | not less than 100 mm | | [CCOHS Tool Design](https://www.ccohs.ca/oshanswers/ergonomics/handtools/tooldesign.html) (not in bib) |
| Counterbalance guideline | frequently used tools over 0.5 kg | | [CCOHS Powered Hand Tools](https://www.ccohs.ca/oshanswers/safety_haz/power_tools/ergo.html) (not in bib) |

Rough load on the seam: the 1.8 N·m has to be reacted over the ~38 mm of real contact, i.e. a force pair of about 1.8 / 0.038 ≈ 47 N trying to rock the front half off the controller (idealised, reasoned only). The 2026-11-09 hook sizing gives about 24 N opening force per properly sized hook; the A2 seam (0.45 mm catch, no free beam) is weaker than that and was already reported to "open easily" with no gripper at all ([[Waiting]], 2026-11-30). So the opening is expected, not a print fault.

## 3. Diagnosis

1. **Sleeve opens: the snap seam is a structural joint by accident.** The rod bolts to the front half only (boss, 2 × M3, glued until the inserts go in). The whole gripper moment passes front half → controller → hand, and the back half is held only by the seam. The 2026-11-18 diagnosis already found the load entering where the sleeve is loosest (relief band) and the halves flexing; the Robotiq roughly doubles that load against the Dex1-1 dummy used then.
2. **Too little leverage: short grip, long lever.** About 38–58 mm of grip against the CCOHS 100 mm minimum, and the load centre about 200 mm ahead of the hand (CCOHS: centre of gravity should be at the gripping hand; "front-heavy" tools should be avoided). A short grip means the hand reacts the moment with high pressure at the grip ends. Part of the "no leverage" feeling may come from item 1: an opening sleeve lets the gripper tip. This is inferred, not tested.

## 4. Prior work

| Work | What it does about grip and front weight | Source |
| --- | --- | --- |
| UMI (chi2024) | 780 g, 3D-printed body; names weight and bulk as a limitation; no strap, second handle or balancer described | [arXiv 2402.10329](https://arxiv.org/html/2402.10329v3) Sec. III-A, VIII |
| TacUMI (cheng2026) | Rear handle "shaped as a standard robot flange", "centre of mass sits near the palm", thumb lock so the trigger need not be held | [arXiv 2601.14550](https://arxiv.org/html/2601.14550v1) Sec. III-A |
| FastUMI (zhaxizhuoma2025) | Carbon-fibre parts "minimizing weight"; no grip or strap detail | [arXiv 2409.19499](https://arxiv.org/html/2409.19499v2) Sec. II-D |
| UMI-3D (wang2026) | 1120 g; weight "can lead to user fatigue" | [[2026-11-02 Handheld trigger survey]] |
| NVIDIA GEAR UMI | Separate printed "handle" part that rail, encoder and cover are **screwed** to; a **wrist wrap strap** wound around the wrist and a "forearm mount" (purpose not stated) | [GEAR UMI hardware guide](https://research.nvidia.com/labs/gear/hardware-prototypes/GEAR_UMI/hardware.html), steps 1, 15, 20 (not in bib) |
| RUMI (avdiu2026) | Robotiq-matched handheld built as a replica with its own mechanism, not by carrying the real 2F-85 | literature.bib abstract |
| PICO Glock shell | Grip halves joined by separate connector parts, not snap-fits | `msc-thesis/hardware/pico-4-ultra-glock-shell/README.md` (via [[2026-11-09 Grip sleeve snap-fit closure]]) |
| Quest 2 gunstock ring | Loose printed ring made snug with electrical tape | (not in bib), via [[2026-11-18 Plate 2c fit and sleeve slip diagnosis]] |
| Two-piece shaft collars | Two halves screwed together hold more than one-piece | [Ruland](https://www.ruland.com/technical-resources/technical-articles/technical-article-what-are-shaft-collars) (not in bib) |

No UMI-family paper uses a clamped-on sleeve around a VR controller as the load-carrying grip, so the sleeve closure itself has no direct precedent; every prior design either prints or screws the handle to the gripper body.

## 5. Options

**Sleeve (problem 1)**

| Option | What | Source | Carries over to Dex1-1 | Cost |
| --- | --- | --- | --- | --- |
| S1. Strap test (no print) | Two worm-drive hose clamps or tight Velcro straps around the sleeve, clear of the rim and pommel LEDs and the grip-button window | Quest ring + tape; GEAR UMI strap | Yes, as a stop-gap | Minutes |
| S2. Screw the seams | 2 M3 per seam side into the arrived heat-set inserts (small outside bosses), so the halves clamp the controller with preload; also screw the rod boss (2 × M3 × 10) | Glock shell connectors, Ruland collars, GEAR UMI screwed handle; option C in the 2026-11-18 report | Yes, same sleeve | CAD on controller-grip, reprint both halves; check hand room |
| S3. Take the sleeve out of the load path | Rod carries a printed handle; the controller only rides on it | TacUMI flange handle, GEAR UMI handle; ViTaMIn-B puts the controller on a back connector | Yes | New handle part, new tracked-point offset and calibration |

**Leverage (problem 2), only after the sleeve is closed**

| Option | What | Source | Carries over | Changes offsets |
| --- | --- | --- | --- | --- |
| L1. Balancer | Overhead spring balancer on a hang point above the combined centre of mass | CCOHS (> 0.5 kg); P6 in the 2026-11-12 review; on the purchase list | Yes | No |
| L2. Forearm brace + strap | Printed brace bolted to the rod behind the grip, resting on the forearm, with a wrist strap | GEAR UMI forearm mount + strap | Yes | No (bolted behind the grip); limits wrist bending, which may change how demonstrations are made (unverified) |
| L3. Longer grip | Extend the grip below the pommel | CCOHS ≥ 100 mm | Yes | Maybe; must not cover the 2 pommel LEDs (D10) |
| L4. Move the gripper back toward the palm | Shorter lever | TacUMI, CCOHS | Robotiq: new head; Dex1-1: new rod | Yes; camera view changes |

## 6. Recommendation (reasoned only)

1. **Tomorrow, no print: S1.** Strap the sleeve with two hose clamps or Velcro, screw the rod boss into inserts if they are fitted, and lift again. Check: sleeve stays shut when the gripper is held horizontal and shaken; then say whether the grip still feels too short.
2. **Then S2** as the real fix, because the seam already opened without a gripper and the Dex1-1 also loads it (≈ 0.84 N·m). It keeps tracked point and offsets unchanged. CAD only after Martyn's go.
3. **Leverage: decide after step 1.** If it still feels too front-heavy, L2 (forearm brace, GEAR UMI precedent) is the only option that needs no purchase and no new calibration; L1 (balancer) is better for fatigue but is not in the lab. Avoid L3/L4 for the stand-in: they change offsets for a part that should only live until mid-January.

## 7. Open

- Grip-centre position in rod v16 (Fusion read when reachable) and real masses (scale still pending, [[Waiting]]).
- Whether a brace or balancer is used must be the same in every handheld session and reported (operator effort comparison).

## 8. Update after Martyn's test (2026-12-03, evening)

Martyn: Velcro does not fix it. Held normally, only the pinky and ring finger touch the sleeve; the rest of the hand is on the bare controller. When lifted, those two fingers are all that keeps the sleeve on, and on shaking the sleeve opens and falls. Martyn's choice: a longer grip and a sleeve that is 100 % secure.

**Reading (reasoned, not tested).** The sleeve is not in the hand's load path at all: it is a clip-on that the hand barely holds, so the gripper's weight reaches the hand only through the sleeve's friction on the controller. Strapping the clip cannot fix that; the grip itself must be the part the hand holds.

**Option B1 (recommended): full-wrap grip shell.** One printed grip the whole hand wraps (like the community gun shells D10 followed, Printables 1481698), longer than the controller grip (target at least 100 mm, CCOHS), closed by M3 screws into the heat-set inserts, with a printed stop so the controller cannot slide toward the pommel. Load path: hand to shell to rod; the controller only rides inside. Leverage (computed, idealised): the hand reacts the 1.8 N·m as a force pair of M / grip length, 47 N over 38 mm against about 18 N over 100 mm.
- Open design checks before CAD: (1) the PICO 4 Ultra pommel has 2 LEDs that D10 keeps uncovered, so a longer grip cannot simply extend past the pommel; the extension may have to go as a palm-heel or web rest beside the LEDs (tracking test needed); (2) trigger, grip-button and A/B window clearance; (3) tracked point and hand-tip offset must be recomputed and the calibration version bumped if the controller moves in the shell.
- Carries over to the Dex1-1 path (same shell, same rod).

**Option B2: screws only (S2).** Quicker, keeps the tracked point, but the sleeve stays a friction clip with two fingers on it and no extra length. Does not answer Martyn's "longer".

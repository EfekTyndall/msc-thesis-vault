---
date: 2026-12-04
tags: [report, hardware, stand-in-handheld, grip-shell, cad]
---
# Stand-in Handheld: grip shell, variant 2 (draft CAD, not saved, not printed)

> **Rejected by Martyn, 2026-12-04, 11:04.** Reasons: (1) the side screw lugs sit where the hand holds, so they affect comfort; (2) the yoke behind the pommel has no clear purpose to him. His point: the rod loads the sleeve from underneath and nothing on top counters it, so the hand must hold the whole sleeve surface. Two alternatives were named: a sleeve whose whole surface the hand can hold, or a controller mounted at the back with the trigger sent to the gripper some other way. Follow-up: [[2026-12-04 Stand-in Handheld grip alternatives]]. The sections below stay as the record of the draft.

Related: [[2026-12-03 Stand-in Handheld sleeve hold and grip leverage]] (option B1, full-wrap shell), [[2026-12-02 Stand-in Handheld plan]], [[2026-11-18 Plate 2c fit and sleeve slip diagnosis]], [[D10 Handheld mechanism]].

## 1. Plain version

**Question and answer.** Can the snap-fit sleeve be replaced by a shell that the hand actually holds, that cannot open, and that is longer? Yes, as a draft: two halves screwed together with 4 × M3 into heat-set inserts, and a frame behind the controller's pommel (a "yoke") that gives the heel of the hand about 34 mm more to push on, while the pommel itself stays open.

**Worked example (one lift).** The hand sits on top of the controller with the fingers wrapped under it and the index finger on the trigger (the hold in the 2026-11-19 prototype test). The 0.92 kg gripper pulls the front down with about 1.8 N·m (estimate from the 2026-12-03 note). The hand answers with fingers pulling up at the front and the heel of the hand pushing down at the back. With the sleeve, the back end was about y 70 in the controller frame (sleeve end) and the halves were held only by the snap. With the shell, the heel can push on the pad at y 86 to 104, and the moment from the rod reaches the back half through 4 screws instead of a snap.

**What each part is for.**
- Two halves split along the old seam plane, with a 0.4 mm gap left between them: the screws pull the halves onto the controller (like a two-piece shaft collar) before the gap closes, so the hold comes from screw force, not from print tolerance.
- 4 screw lugs on the sides (M3, inserts in the front half, heads in counterbores on the back half).
- Yoke: two side rails beside the pommel and a pad behind it; the pommel nub stays open upwards (towards the headset in the normal hold) and downwards.
- Rod boss copied unchanged from the sleeve front (2 × Ø4.1 × 7 insert holes at x −7, y 57 and 65, face z −31), so `real-adapter` v16 bolts on as before.

**What changes for the comparison.** The controller seat is the same lofted surface as sleeve A (same sections, 0.3 mm clearance), and the boss is in the same place, so the controller-to-rod pose, the tracked point and the hand-tip offset do not change (by construction; checked only in CAD). The hand position changes (longer grip), which is operator ergonomics, not data geometry. Whether the yoke or the hand hides the 2 pommel LEDs is not known: tracking must be checked before recording.

**What the choice depends on.** Where the 2 pommel LEDs are (asked 2026-12-04, unanswered); hand feel of the side lugs and the pad (print test); screws in stock (M3 × 10 planned, not checked).

## 2. Prior work used

| Work | What was taken | Source |
| --- | --- | --- |
| PICO 4 Ultra Glock shell (Printables 1481698, CC BY 4.0, local copy in `~/thesis/archive/hardware-2026-12-02/pico-4-ultra-glock-shell/`) | Grip parts joined by separate connectors, not snaps; a `lower-connector` frame (33 × 44 × 8 mm, open centre) around the pommel, so the grip continues past the pommel while the pommel stays uncovered; the back part makes the grip longer (115 mm, STL bounding box) | STL files and Printables PDF, read 2026-12-04 |
| GEAR UMI (NVIDIA) | Handle part with the rest screwed to it | hardware guide, via [[2026-12-03 Stand-in Handheld sleeve hold and grip leverage]] §4 (not in bib) |
| TacUMI (cheng2026) | Rear handle carries the load; centre of mass near the palm | arXiv 2601.14550 Sec. III-A, via the same note |
| Two-piece shaft collars (Ruland) | Two halves screwed together with a gap, clamping by screw force | via the same note (not in bib) |
| CCOHS hand-tool guideline | Handle length at least 100 mm | via the same note (not in bib) |

No UMI-family paper puts a screwed clamshell around a VR controller as the load path; the yoke around the pommel follows the Glock shell's lower connector, which is a community design, not a paper.

## 3. Geometry (Fusion, unsaved document "Untitled", component `grip-shell`, scan frame: y = controller axis, pommel at +y, z = seam normal, back half at +z)

- Wall: loft of sleeve A sections (`dex1-1-handheld/hardware/pico-4-ultra-scan/sleeve_sections_A.json`, inner 0.3 mm, outer 3.8 mm from the scan, y 12 to 70), so the outside of the grip has the size Martyn found comfortable in the v21/v22 tests.
- The full-ring relief band (0.9 mm gap at y 44 to 65) of the sleeve is not used. A local relief (0.8 mm, `sleeve_sections_relief.json`) is cut only on the underside, x −16 to 2, y 43.5 to 66.5, where the scan dips into the 0.3 mm surface under the boss.
- Grip-button window as in the sleeve (x ≥ 5, z −15 to 20, y ≤ 23.5).
- Seam gap: 0.4 mm, z −2.2 to −1.8.
- Lugs (Ø7.4, z −10.2 to +5.0) at (x, y) = (−31.1, 18), (−27.0, 62), (12.6, 30), (11.4, 62) mm, centre 5.0 mm outside the scan at z = −2; front half: insert hole Ø4.1 × 7.0 from the seam face (ruthex RX-M3x5.7, D10 hole rule); back half: Ø3.4 clearance and Ø6.5 counterbore from z +1.5. Screw: M3 × 10 socket head (head seat z +1.5 to tip z −8.5; insert z −2.2 to −7.9; reasoned, not checked in stock).
- Yoke (draft, back half): rails x −27.5 to −22.5 and 7.2 to 12.2, pad x −27.5 to 12.2, y 86 to 104, all z −1.8 to 14; pad edges R4. Opening around the pommel nub: at least 2 mm sideways (pommel x −20.4 to 5.2 at y 70), 7 mm behind its tip (y 79).
- Volumes: back half 26.6 cm³ (yoke about 14.4 of it), front half 13.5 cm³; sleeve A was 12.4 + 12.5 cm³.

## 4. Checks (all in CAD)

| Check | Result |
| --- | --- |
| Scan points (every second point, y 12 to 70, 4250) inside the shell wall | back 6 (y ≈ 25, x ≈ 7.5, the spot under the grip-button window already known since 2026-11-09, printed without binding then); front 0 after the local relief (12 before) |
| Scan points of the pommel (y > 60, 2496) inside the back half incl. yoke | 0; nearest pommel point to the back half 0.77 mm (at the shell end, y 70.5) |
| Gap controller scan to shell, median per 8 mm band, y 13 to 69 | 0.35 to 0.45 mm (sleeve v23: 0.39 to 0.47, but 0.89 to 0.92 in the relief band) |
| Overlap with every visible body of `ASM robotiq-path` v5 (rod, clamp, cap, coupling, gripper, head ring, camera) | none; control: front half moved 0.5 mm towards the rod gives 39 mm³ overlap with the rod, so the check sees contact |
| Timeline | all features healthy |

Not checked: real fit (print), screw stock, lug comfort, LED visibility, strength by test.

## 5. Loads and print direction (reasoned only, hand calculation)

- Screws: 1.8 N·m carried between the front lug pair (y 18 and 30) and the rear pair (y 62), about 38 mm apart: about 47 N per pair, about 24 N per screw on top of the preload.
- Yoke rails at the shell end: palm force about 19 N on the pad centre (1.8 N·m over about 95 mm from the trigger finger), 25 mm lever, two rails 5 × 15.8 mm: about 1.1 MPa; with an assumed factor 3, 3.4 MPa against PETG 35 MPa tensile (Spectrum sheet, direction not stated).
- **Back half, seam face on the bed** (`grip-shell-v2-draft-back-print-seam-down.stl`): the palm load bends the yoke and shell along y, inside the layers; screw heads press the lugs (compression). Needs support only inside the half-pipe.
- **Front half, on its side** (−x side down, `grip-shell-v2-draft-front-print-on-side.stl`): the rod boss and the 4 inserts are pulled along z; with the half on its side, z lies inside the layers. Seam-face-down would put both pulls across the layers (the failure seen on the Dex1-1 clamp base, [[2026-12-02 Stand-in Handheld plan]] §21). Needs support under the curved side.
- Files (local, git-ignored): `dex1-1-handheld/hardware/controller-grip/files/grip-shell-v2-draft-*.stl`, plus `*-scanframe.stl` copies. Not sliced.

## 6. Open

- Pommel LED positions (asked); the yoke shape follows the answer.
- Save the Fusion document as `1 Parts/grip-shell` (Martyn; saves by the connector did not create versions on 2026-12-03), then place it in `ASM robotiq-path` with the transform of `controller-grip:1/controller-scan:1` and hide the sleeve there.
- Lining: one layer of electrical tape (0.29 to 0.30 mm measured 2026-11-18) on the 0.3 mm clearance; TPU later needs the inner offset changed.
- Variant 1 (shell over the pommel LEDs) needs the tape-over-LED tracking test first; it would reuse lugs, screws, boss and seat.

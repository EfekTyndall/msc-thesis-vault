---
date: 2026-12-04
tags: [research, hardware, stand-in-handheld, grip, trigger]
---
# Stand-in Handheld: two grip alternatives after variant 2 was rejected

Related: [[2026-12-04 Stand-in Handheld grip shell variant 2]] (rejected), [[2026-12-03 Stand-in Handheld sleeve hold and grip leverage]], [[2026-11-18 Plate 2c fit and sleeve slip diagnosis]], [[2026-11-09 Grip sleeve snap-fit closure]], [[2026-11-02 Handheld trigger survey]], [[2026-11-25 Handheld Rethink real gripper vs passive design]], [[D10 Handheld mechanism]]. Status: **reasoned only**, nothing drawn, nothing measured.

## 1. Plain version

**Question and answer.** Martyn's point (2026-12-04): the rod attaches under the sleeve, so the gripper's weight enters from below, and nothing on top counters it unless the hand holds the whole sleeve. Variant 2 failed on comfort (screw lugs where the hand is) and on a yoke he could not see the purpose of. Two ways forward: (A) a sleeve whose whole outer surface is the hand's grip, with no lugs or screws on it; (B) take the controller out of the hand, mount it at the back, and send the trigger to the gripper another way. I recommend trying A first because it is the smaller change and answers the "hand holds all of it" point directly; B is the fallback and also the only option that reduces the twisting load a lot, at the price of a new trigger path and a new calibration.

**Worked example (one lift, numbers from the 2026-12-03 note).** The gripper pulls with 0.92 kg × 9.81 m/s² = 9.0 N about 150 mm ahead of the tracked point, and the hand sits about 50 mm behind it (estimates, not measured): moment about 1.8 N·m. The hand has to answer with a pair of opposite forces along the grip. Over a grip 58 mm long that is about 31 N; over 100 mm about 18 N (computed, idealised). In B the hand holds a handle right under the gripper's centre of mass, say 40 mm behind it (my assumption): moment 9.0 N × 0.04 m = 0.36 N·m, about five times less (computed from that assumption).

**What each part is for.**
- A: one-piece sleeve slid on from the pommel end. No seam means nothing can open. The grip tapers towards the pommel, so the controller's wider part acts as a stop one way; a small removable stop on the underside, in the shadow of the rod, stops it the other way. Lining (tape now, TPU later) takes up the gap.
- B: the controller is clamped to the rod as a tracker only; the hand holds a printed handle placed where it balances the gripper; a lever, button or sensor under a finger commands the gripper.

**What changes for the comparison.** A changes nothing in the recorded geometry if the controller stays where it is. B moves the tracked point, so the offset file and calibration version change, and the trigger signal comes from a different device, so it must be recorded and synchronised like the controller trigger is now. Operator effort improves in B (less moment) and is unchanged in A; either way it is a measured outcome (NASA-TLX, [[2026-11-02 Research gaps]] A2) and must be the same in every handheld session.

**What the choice depends on.** Where each finger actually sits on the controller today (not measured; Martyn's report: only ring and pinky touch the sleeve, the rest of the hand is on the bare controller); whether a one-piece sleeve stays on under the 1.8 N·m (needs a print test); how much Martyn accepts a second input device (B).

## 2. Prior work

| Work | What it does about the hand, the controller and the trigger | Source |
| --- | --- | --- |
| PICO 4 Ultra Glock shell | The shell is the grip; the controller sits in it; a printed trigger on a pin presses toward the controller; the front part has no screws on the hand surface, joints are separate connectors | Printables 1481698, STL files read 2026-12-04 |
| ViTaMIn-B (li2025) | The controller is not the grip: it sits on a connector at the back; the hand moves finger handles; width comes from the mechanism | [[2026-11-02 Handheld trigger survey]] row ViTaMIn-B |
| HandUMI (not in bib) | Controller on the wrist, hand in finger cradles that drive the jaws, width from a servo encoder; PICO 4 Ultra supported | [[2026-11-25 Handheld Rethink real gripper vs passive design]] |
| TacUMI (cheng2026) | Centre of mass near the palm; thumb lock so the trigger need not be held | arXiv 2601.14550 Sec. III-A, via the survey |
| UMI (chi2024), GEAR UMI | A printed handle is the part the hand holds; everything is screwed to it | via [[2026-12-03 Stand-in Handheld sleeve hold and grip leverage]] §4 |
| Slide-on one-piece sleeve | Proposed 2026-11-09 with a removable stop under the pommel; no precedent found | [[2026-11-09 Grip sleeve snap-fit closure]] option 3 |

No source found for a trigger-less controller used as a tracker with a separate trigger input on a handheld with a real gripper (not exhaustive). In ViTaMIn-B and HandUMI the width comes from the mechanism or an encoder, so for the Robotiq stand-in the trigger path would be new work. Martyn rejected a "separate pistol grip, controller mounted elsewhere" in D10 on 2026-11-02 ("two grips, awkward and heavier"); B revisits that, so it needs his explicit yes.

## 3. Options

| Option | What | Load path | Trigger | Changes offsets | Main risk | Source |
| --- | --- | --- | --- | --- | --- | --- |
| A1. One-piece slide-on sleeve, extended to where the hand sits | Single tube from the pommel end to just behind the tracking ring and trigger; underside stop; lining | Hand holds the full surface; weight enters under it | Controller trigger, as now | No | Sleeve twists or slides under 1.8 N·m; trigger and ring clearance limit how far forward it can go | Glock shell (grip is the shell), 2026-11-09 option 3 (reasoned) |
| A2. Clamshell again, screws only on the underside | Two halves, screws only in the rod-side boss region the hand does not touch | As A1, but seam can open | As now | No | Seam still opens between screws; the 2026-12-03 test is the failure case | Ruland collars (via 2026-12-03 note) |
| B1. Controller at the back, lever presses its trigger | Printed handle, controller clamped behind; a finger lever acts on the controller's own trigger | Hand holds the handle near the centre of mass | Mechanical, then as now | Yes (tracked point moves) | Lever geometry and force; D10 rejected a two-grip layout | Glock shell trigger, ViTaMIn-B |
| B2. Controller at the back, own sensor | Potentiometer or Hall lever to a microcontroller on the station; the Robotiq command and the log come from it | As B1 | New device, must be synchronised | Yes | New hardware and software before mid-January | HandUMI/ViTaMIn-B use encoders for width |

## 4. Recommendation (reasoned only)

1. **A1 first**: it is the one option that answers "the hand holds the whole sleeve" without touching the tracked point. Pre-conditions before any CAD: Martyn marks where his fingers sit on the controller (one photo of the hold), and states how far forward the sleeve may go (trigger, tracking ring).
2. Print test A1 in PETG with tape lining, shake test as on 2026-12-03, then lift test. If it still slips or the hold is bad, go to B (B1 before B2, as it needs no new electronics), accepting new calibration.
3. A2 is dropped unless A1 fails and B is refused.

## 5. Open

- Finger map of the current hold (not measured).
- Whether the Dex1-1, which loads the hand with 0.84 N·m, also needs the shorter lever (B) or only the sleeve fix (A).
- Whether B should be built before mid-January at all, given the Robotiq stand-in lives about six weeks.

## 6. Update after Martyn's hold photos and a slide-on check (2026-12-04, computed from the scan, reasoned for the rest)

**Photos (Martyn, 2026-12-04, three views of the hold).** Read from the pictures, not measured: the thumb lies on top over the thumbstick plate; the index, middle and ring fingertips sit on the bare white controller at and just in front of the green sleeve's front edge; the palm heel and the little finger are on the green sleeve near the pommel. So most of the hand holds the bare controller and the sleeve only takes the back end of the grip, as Martyn reported on 2026-12-03.

**Slide-on check (computed).** For a rigid one-piece sleeve slid on from the pommel end, every controller section behind the sleeve's front edge must fit inside the sleeve's front opening (inner profile = scan section plus 0.3 mm). Method: scan sections every 1.5 mm, polar radius per angle from the front-edge centre, centres following the fitted grip axis (drift 0.12 mm in x and 0.89 mm in z per 10 mm of y). Result: the grip swells between about y 35 and 45, so a front edge at y 12 (today's sleeve) is blocked by about 2.8 mm; y 20 by 1.4 mm; y 24 by 0.6 mm; y 30 is the first edge that passes (0.02 mm, i.e. no clearance); y 40 passes. With a straight push along y instead of the fitted axis the blocking is larger (4.96 mm at y 12, 0.64 mm at y 30). Model limits: rigid sleeve, no tilt, scan noise a few tenths of a millimetre.

**Consequence.** A rigid one-piece sleeve can only start at about y 30, which leaves the fingers' zone (y below about 30) bare, so option A1 as written (one-piece, extended to where the hand sits) does not work. A sleeve that covers the finger zone has to be in at least two pieces, so a seam and a closure remain. Remaining forms, none drawn or tested:
- Two pieces closed by screw lugs, as in variant 2 (rejected for comfort).
- Two pieces closed by a sliding dovetail along the seam and locked by an underside stop (no screws on the hand surface); no precedent found for this on a controller sleeve; fit depends on print tolerance at the 0.05 to 0.1 mm level, the problem of the A2 snap seam ([[2026-11-18 Plate 2c fit and sleeve slip diagnosis]]).
- A flexible one-piece sleeve (TPU) that stretches over the swell: it holds by friction but does not carry the torque rigidly.
- Option B (controller at the back).

## 7. Martyn's Google AI-mode chat (2026-12-07), compared with the options

Source: Google AI mode conversation shared by Martyn (four prompts: pommel covering, grip cover for a handheld data device, controller embedded in a PETG handle, motorised gripper). It cites only an LML Repair teardown and a Reddit camera test for the LED claim (links not opened) and a CGTrader scan; everything else carries no source. **Treated as unverified leads, reasoned only.**

| AI-mode advice | Our state | Use |
| --- | --- | --- |
| Do not cover the pommel and top-plate LEDs; flare the pommel opening 45° to 60° | Already a rule (D10 (handheld mechanism): keep LEDs uncovered) | Check the flare at the sleeve's pommel edge; check LEDs with a phone camera at home (unverified claim) |
| Two-piece clamshell, M3 screws into heat-set inserts, 0.5 mm radial offset with 0.5 mm silicone or foam lining | This is variant 2 (rejected for comfort) and the 2026-12-03 sleeve | No new evidence for the form; it does not address the finger zone or the 1.8 N·m twist |
| Key into rigid features (step under the trigger) | Not used yet; sleeve only wraps the shaft | Option for the dovetail or TPU form: a positive stop |
| Mechanical trigger lever on a pin pressing the controller trigger | Same as option B1 (Glock shell precedent) | Supports B1 as a known pattern, still no handheld-with-real-gripper precedent |
| Vibration isolation (TPU or rubber bobbins) between motor and controller | Not considered; Robotiq and Dex1-1 motors sit on the same rod | New question: does gripper motion add IMU noise to the PICO pose? Testable in the T1 or replay takes (lab) |
| Battery door must stay reachable without re-fitting | Not checked in the sleeve CAD | Check in Fusion on the next sleeve draft |
| Grip button as clutch or deadman | Team bindings already use side grip to cancel | No change |

Claims not usable without a source: "any opaque filament blocks the tracking signal", hall sensor interference at 40 to 50 mm, PETG Tg 75 to 80 °C, AA battery detail. Possible lead (not opened, not in bib): LML Repair PICO 4 Ultra controller teardown.

**Take.** The chat confirms rules already in the project and mostly points at the clamshell with screws that Martyn rejected; it gives no evidence that decides between dovetail, TPU and option B. Three small items are worth adding to the next draft: pommel flare, battery door reach, and a positive stop under the trigger.

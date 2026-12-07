---
date: 2026-12-07
tags: [research, hardware, stand-in-handheld, grip-sleeve, tracking, ergonomics, deep-research]
---
# Strong sleeve, tracking and ergonomics: deep research

Related: [[2026-12-04 Stand-in Handheld grip alternatives]], [[2026-12-03 Stand-in Handheld sleeve hold and grip leverage]], [[2026-12-04 Stand-in Handheld grip shell variant 2]], [[D10 Handheld mechanism]], [[2026-11-18 Plate 2c fit and sleeve slip diagnosis]]. Trigger: Martyn's request 2026-12-07, based on his Google AI-mode chat. Deep research was used (wider web, requested by Martyn); status: **reasoned from sources, nothing built or measured**.

## 1. Plain version

**Question and answer.** How do we get a sleeve that is strong, hurts tracking as little as possible, and feels good? The sources agree on one thing the AI chat missed: strength is a load-path question, not a closure question. Today the hand holds the bare controller and the sleeve is a clip-on, so the gripper's weight goes through a clip. A sleeve cannot be made strong enough by a better closure while the hand is not on it. Two routes follow: (R1) make the sleeve the thing the hand holds, with a closure that leaves the hand surface smooth; (R2) take the load off the sleeve completely by giving the hand a handle fixed to the rod, with the controller only riding on it as a tracker.

**One lift, both routes.** Gripper hangs about 150 mm ahead of the tracked point, 0.92 kg: about 1.8 N·m at the hand (computed, [[2026-12-03 Stand-in Handheld sleeve hold and grip leverage]]). R1: the hand squeezes the sleeve, the sleeve grips the controller, the rod pulls on the sleeve boss; every joint in that chain must hold. R2: the hand squeezes a handle that is part of the rod; the controller feels almost nothing, so its fit only needs to be accurate, not strong.

**For each new item.** Heat-set insert: a brass nut melted into the print so a screw has a strong thread. Flush band: a strap lying in a groove so the outside stays smooth. Tracking test: a short log of the PICO pose to see whether the sleeve makes the pose noisier.

**For the comparison.** Neither route changes what is recorded while the controller stays where it is; R2 as a rod-fixed handle may move the controller, so the offset file and the calibration version change. Operator effort is a measured outcome and must stay the same in every handheld session.

**Depends on (unverified).** How much a sleeve really hurts PICO tracking (no source quantifies it); whether the hand accepts the trigger path in R2.

## 2. What is known about tracking (sources)

| Fact | Source | Status |
| --- | --- | --- |
| PICO 4 Ultra controllers have no tracking ring; vendor says "Centaur multi-modal tracking" | [VRAR wiki](https://vrarwiki.com/wiki/PICO_4_Ultra) | Secondary source; it does not say how (LED, IMU) |
| IR LEDs: 6 around the top rim, 2 at the pommel | r/PicoXR video, count unverified ([[D10 Handheld mechanism]] Context) | Unverified count; fits the AI chat claim |
| Constellation controllers: camera blobs matched to known LED positions, then fused with inertial data; matching is worst when the controller is occluded, far, or at the field-of-view edge; loss can drop to 3DOF | [Meta, LED matching](https://developers.meta.com/horizon/blog/tracking-technology-explained-led-matching/), [Meta, constellation fidelity](https://developers.meta.com/horizon/blog/increasing-fidelity-with-constellation-tracked-controllers/) | Quest, not PICO: same principle only |
| Early reviews: PICO 4 Ultra tracking "less precise when held low at the user's side" | VRAR wiki citing PC Gamer | Anecdotal |
| Battery: two AA (not one as the AI chat says) | VRAR wiki | Check on the controller |
| Effect of a printed sleeve on pose noise or dropout | No study found (searched: controller occlusion, grip attachments, UMI-family papers) | **No precedent; our own test needed** |

Consequence: the design rule can only be "add no occlusion beyond what a hand already causes": rim and pommel LEDs open, flare the pommel opening (the AI chat's 45° to 60° is unsourced; use it as a start, not a fact). The amount of damage must be measured, not assumed.

## 3. What is known about strength

- M3 heat-set inserts in printed parts: 301 to 428 N tensile for a basic insert in PLA+ at 10 % to 40 % infill, 2 walls; 502 to 1080 N for a longer flanged one ([MDPI Appl. Sci. 14, 5172](https://mdpi.com/2076-3417/14/12/5172), Table 1). PETG was not tested, so PETG is unverified. Against the seam force of about 47 N estimated on 2026-12-03, inserts are not the weak link; the weak link was the snap seam. Screws are strong enough; variant 2 failed on comfort, not strength.
- Prior handhelds never rely on a clamp-on sleeve as the load path: GEAR UMI screws everything to a printed handle; TacUMI uses a rear handle shaped like a robot flange with the centre of mass near the palm (both in [[2026-12-03 Stand-in Handheld sleeve hold and grip leverage]] §4); ViTaMIn-B and HandUMI put the controller on a back connector or wrist (in [[2026-11-02 Handheld trigger survey]], [[2026-11-25 Handheld Rethink real gripper vs passive design]]).

## 4. What is known about ergonomics

| Guideline | Source |
| --- | --- |
| Power-grip handle diameter 50 to 60 mm; torque performance drops above about 5 cm; 50 mm is an upper limit in some studies | [Radwin 2007](https://ergo.wisc.edu/wp-content/uploads/sites/901/2020/04/Radwin-2007.pdf) (not in bib) |
| Longer handle reduces torque reaction force; index and middle fingers are strongest and should carry the load | same |
| Friction lowers the grip force needed; a flange at the handle end keeps the hand from slipping | same |
| Handle length not under 100 mm; centre of gravity at the gripping hand; counterbalance tools over 0.5 kg | [CCOHS Tool Design](https://www.ccohs.ca/oshanswers/ergonomics/handtools/tooldesign.html), [CCOHS Powered Hand Tools](https://www.ccohs.ca/oshanswers/safety_haz/power_tools/ergo.html) (not in bib) |

Our numbers (scan, [[2026-12-04 Stand-in Handheld grip alternatives]] §6): the grip is 34 to 41 mm across at y 25 and about 25 to 30 mm at y 70, so the controller alone is already thin for a power grip; a sleeve wall adds a few millimetres. Hold photos: only ring and little finger touch the sleeve, the strong index and middle fingers sit on the bare controller. That is the ergonomic fault: the strong fingers carry nothing and the weak ones carry everything.

## 5. Judging the AI chat

Usable: keep LEDs open; positive stop under the trigger; battery door reach (two AA, check where the door is); line with tape or thin foam; separate trigger lever is a known pattern. Not usable or unsourced: "any opaque filament blocks the signal", hall-sensor distance 40 to 50 mm, PETG glass transition 75 to 80 °C, vibration isolation (a fair question for the lab, no source). Its main recommendation (two-piece screwed clamshell) is variant 2.

## 6. Options

| Option | Route | Load path | Tracking effect | Ergonomics | Source | Change to offsets |
| --- | --- | --- | --- | --- | --- | --- |
| A. Sleeve moved forward so the index and middle fingers sit on it, closed by flush bands in grooves (two hose-clamp-like straps, or a sliding collar that wedges the halves) | R1 | hand → sleeve → controller → boss | Adds covered area at the rim end; rim LEDs must stay open (limits how far forward) | Strong fingers on the load; smooth surface | Closure principle: Ruland shaft collars (not in bib); no controller-sleeve precedent | None |
| B. Dovetail halves with underside stop | R1 | as A | as A | Smooth surface; fit at 0.05 to 0.1 mm | No precedent; the failure mode is the snap seam of 2026-11-18 | None |
| C. TPU one-piece stretch sleeve | R1 | friction only | as A | Soft, but not rigid | None found | None |
| D. Rod-fixed handle, controller as tracker behind it, trigger via a lever on the controller trigger | R2 | hand → handle → rod; controller carries no load | Hand covers the controller less; the controller can sit where its LEDs face the headset (reasoned) | Handle sized by the guidelines (50 mm, 100 mm or more, flange at the end) | TacUMI, GEAR UMI, ViTaMIn-B, HandUMI; Glock shell trigger | Yes: tracked point moves, new calibration version |

## 7. Recommendation (reasoned only)

1. Choose by the load path: only options A and D put the strong fingers on the load. D is the only one that makes the strength problem go away instead of managing it, and the one with the most precedent; its price is a new offset, a new calibration version, a trigger lever and a revisit of the D10 (handheld mechanism) rejection of "two grips".
2. A is the smallest change if D is refused; start with an A1 check in CAD of how far forward the sleeve can go before it covers rim LEDs.
3. B and C stay as fallbacks; no source says they would hold.
4. Before building either: run a tracking check, bare controller vs sleeve vs sleeve with gripper, logging the PICO pose (jitter and dropouts) at a fixed hold and a short sweep. No reference code or paper for this check was found; per the reference-before-building rule, I will name and ask before proposing the procedure. It needs the lab network and headset.

## 8. Add to Zotero

- Radwin et al. 2007, handle design chapter (not in bib), link above: handle diameter and length guidance.
- CCOHS Tool Design and Powered Hand Tools (web pages, optional).
- MDPI Appl. Sci. 14, 5172, heat-set insert strength (PLA+ only).
- Not added: LML Repair PICO 4 Ultra teardown (not opened, unverified).

## 9. Open

- Real LED count and position, battery type (two AA vs one) on the controller itself.
- Whether D is acceptable to Martyn; the grip form choice is his.
- Tracking-degradation test design (see §7.4).

## 10. Pommel-covering mounts (Martyn's picture, 2026-12-07)

Picture: ProtubeVR ProTas joystick mount for the PICO 4 Ultra: a rigid cup with a rubber liner; the controller goes in pommel first from the top, so the cup covers the lower grip and the pommel, and leaves the top face, rim and trigger area open ([product page](https://protubevr.com/en/joystick-and-throttle/571-protas-joystick-pico-4.html): "Insert your Pico 4 controller into the mount", black rubber inner layer; no statement about tracking, LEDs or coverage; vendor help PDF unreadable).

- **Why it can work (reasoned, unverified):** (1) in a joystick the controller stays up and in front of the headset, so rim and top-face LEDs face the cameras and the pommel LEDs are rarely needed; (2) the product is sold for the PICO 4 Ultra, which is indirect evidence that tracking is acceptable, but no tracking claim was found; (3) our D10 (handheld mechanism) rule "keep the pommel LEDs uncovered" rests on a Reddit video with an unverified LED count, not on a measurement.
- **Why it matters for the sleeve:** a cup closed at the pommel end is **one rigid piece with no seam**: the controller enters pommel first, so every section it passes is smaller than the mouth, the grip taper helps, and the swell that blocked our slide-on check ([[2026-12-04 Stand-in Handheld grip alternatives]] §6, which assumed a sleeve open at both ends sliding on from the pommel) does not apply. Open points: the mouth must clear the side lump at y 5 to 22 if the cup reaches that far; the controller needs a retaining stop at the mouth; batteries (two AA) need the door reachable.
- **What decides it:** whether the PICO headset still tracks the controller with the pommel covered in our hold (headset position and wrist angles in a take). No reference test found; reference-before-building rule: I name the question and ask before proposing a procedure.

**ActiveUMI check (2026-12-07, Martyn asked whether it uses a cup).** Read [arXiv 2510.01607 html](https://arxiv.org/html/2510.01607v1) and the [project page](https://activeumi.github.io/): the paper says the controller is "rigidly" mounted on a replica of the robot gripper (Sec. 3.1, Fig. 2), a modified Quest 3S controller with a micro-motor; it describes no cup, holder or covered area, discusses no occlusion or tracking loss (Sec. 4.5 reports pose error only), and no CAD is released. So a pommel cup in ActiveUMI is not confirmed by the paper; any image Martyn saw is not in these sources. Tracking in the paper is the headset triangulating the controller's IR LEDs (Sec. 3.1).

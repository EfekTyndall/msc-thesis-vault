---
date: 2026-12-07
tags: [report, hardware, stand-in-handheld, grip-sleeve, fusion]
---
# Sleeve front shell and rod merge: Fusion read-only check

Related: [[2026-12-07 Strong sleeve tracking and ergonomics deep research]], [[2026-12-03 Stand-in Handheld sleeve hold and grip leverage]], [[D10 Handheld mechanism]]. Martyn's request 2026-12-07: read-only check of two ideas: (1) the front half covers more of the controller's front, top, rim and buttons left free; (2) the front half and the rod become one part. Separate parts need screws or inserts.

Method: Fusion `ASM robotiq-path (v5~recovered)` (unsaved; nothing saved or changed), read-only scripts. Points exported from the controller scan mesh (alonym, CC BY), `sleeve-A barbed tongue` front and back bodies of `controller-grip v27`, and `real-adapter v16` bodies; distances computed in the cloud with numpy. Frame: controller scan frame (y along the grip, head negative, pommel positive; z negative = rod side). Buttons and LEDs are not modelled in the mesh, so the trigger zone is inferred from the shape (lowest point of the head underside). Picture: `Agent/Live/img/2026-12-07-fusion-check-side.png`.

## 1. Plain version

The sleeve is split into a rod-side front half and a palm-side back half; both seams lie on the side faces at the same height. The long seam is very likely in the strip Martyn marked (to confirm by looking). The front half could grow about 27 mm toward the head before the trigger zone, and a 3 mm wall there still leaves 22 to 34 mm for the fingers. Front half and rod merged would be 42 × 147 × 116 mm, small enough to print, but the two parts are printed in different orientations today, so the merged part needs a print-orientation decision. Bridging the controller's nose to the bow is not advised: that space is where the index finger reaches the trigger, and the rim LEDs run around the nose.

## 2. Numbers (measured in CAD)

| Item | Value | Note |
| --- | --- | --- |
| Sleeve length, both halves | y 12 to 70 (58 mm) | |
| Split plane | z ≈ −2 mm, seams on both side faces | |
| −x seam | y 12 to 62 | long seam; likely the palm-heel / finger-base side of the right controller (grip-button window is on +x), reasoned |
| +x seam | y 23.4 to 70 | short seam, grip-button side |
| Sleeve wall outside the controller at −x | 3.3 to 3.6 mm (y 20 to 50) | |
| Controller to rod under the sleeve | 9.8 to 11.7 mm (y 45 to 70) | filled by the front half and boss |
| Finger space, controller front face to bow | 25 to 37 mm (y −15 to +15) | |
| Trigger gap, head underside to bow | 16.3 mm at y ≈ −27 | matches 15.95 mm in D10 v16 |
| Head (nose) underside to bow | 20 to 25 mm (y −55 to −40) | index finger path to the trigger |
| Free front face before the trigger zone | y 12 to about −15 (≈ 27 mm) | contact length 58 → about 85 mm |
| Finger space left with a 3 mm front wall | about 22 to 34 mm | finger thickness not yet measured |
| Bounding box, rod + front half merged | 42 × 147 × 116 mm | well inside the H2S bed (bed size not rechecked) |

## 3. Joints today

Rod to front half: boss with 2 × M3 into heat-set inserts (Ø4.1 × 7 holes; glued until inserts are fitted). Front to back half: snap seams on both side faces. Controller to sleeve: shape fit plus tape.

## 4. Reading (reasoned only)

- Idea 1 (longer front half): feasible in space; contact grows by about half; the seams stay snaps, so it helps with load spreading, not with the opening.
- Idea 2 (rod and front half as one part): removes the boss joint; the back half becomes a lid, closed by screws in the −x strip (and on +x below the grip-button window, y > 23.5). Open: print orientation (rod printed flat on its side, sleeve halves upright on the pommel end); the junction at the boss must not load layers in peel.
- Separate parts: keep the existing 2 × M3 boss for rod to front half; any extension piece would need its own screws, so it is better grown as part of the front half.
- Nose-to-bow bridge: not advised (index-finger path, rim LEDs).

## 5. Open

- Red strip is the −x side, the long seam: confirmed by Martyn 2026-12-07.
- Finger thickness (Martyn, 2026-12-07, ruler, all three fingers about equal): about 4 mm at the middle of the fingertip segment and about 5 mm at the joint below. Martyn: the values are low because the soft finger flattens on the table, so they are pressed thicknesses; the unpressed thickness is larger and not measured (use 10 to 15 mm as a cautious assumption, unverified). Even at 10 to 15 mm, a 3 mm front wall leaves room in the y −15 to 12 zone (22 to 34 mm); the tight spot is the 16.3 mm trigger gap, not the finger zone.
- Trigger and LED positions are inferred, not measured; confirm on the controller.

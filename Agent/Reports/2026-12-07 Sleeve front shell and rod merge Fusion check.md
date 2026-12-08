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

## 6. Routes compared (2026-12-07, after Martyn's "no more ideas"; reasoned only)

Design goal: the sleeve must not open regardless of the gripper and object weight (Martyn); working design load about 4 N·m (Claude's assumption). Controller seat unchanged in R1 to R3, so tracked point, offsets and calibration stay as they are.

| Route | What | Closure on −x (palm strip, long seam y 12–62) | Closure on +x (grip-button side, y 23.4–70) | Contact length | Prints | Lab test needed | Main risk |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 Screws on today's halves | Add screw lugs in the −x strip | 2 × M3 into inserts | Snap, or screws only where no fingertip sits (unknown) | 58 mm | 2 sleeve halves | Lift and shake test | +x snap still opens; halves hinge about the screwed side |
| R2 Longer front half + screws | Front half grows to y ≈ −15, rest as R1 | as R1 | as R1 | ≈ 85 mm | 2 sleeve halves | as R1 | as R1, but the load is spread over more length |
| R3 Rod + front half as one part, back half as lid | Boss joint removed; lid screwed | as R1 | as R1 | ≈ 85 mm | Rod and front half in one print (42 × 147 × 116 mm) + lid | as R1 + print-orientation check | Layer direction at the former boss; reprints the whole rod |
| R4 One-piece pommel cup | Seam-free cup, rod at the bottom | none needed | none needed | up to y ≈ 12 | 1 cup + rod interface | Tracking with the pommel covered (tape test) first | Tracking; mouth must clear the side lump |

Recommendation: R2 first (sleeve-only change, keeps the rod, carries to the Dex1-1 because it uses the same v16 rod); run the R4 tape test on the same lab day because it costs no print; go to R3 only if the boss joint shows trouble. Open before CAD: where fingertips touch the +x side (decides screws vs snap there).

**Martyn, 2026-12-07:** screws only on the −x side (the strip no finger or palm touches); no screws on the +x side, which the palm and fingers fully cover. So the +x seam stays a snap in every route. Consequence (reasoned): with screws on one side only, the halves can open only by swinging about the screwed seam, so the +x snap must hold that swing; a deeper interlock on +x (inside the wall, nothing on the surface) is the candidate if the lift test shows it opening.

## 7. R2 draft in Fusion (2026-12-07, Martyn: "Go ahead"; NOT saved)

Plain version: the front half now reaches 12 mm further toward the controller head, and two screw blocks sit on the side no finger or palm touches. Each block is a pair: the lower one (front half) takes a heat-set insert, the upper one (back half) has a screw hole with a recess for the head. The +x side keeps its snap. Nothing was printed or saved.

Where: Fusion `controller-grip v27`, new component `sleeve-R2 draft` inside `controller-scan` (copy of sleeve-A; sleeve-A, sleeve-B and grip-sleeve left unchanged and hidden). Timeline 593 → 642 items. Document unsaved: saving waits for Martyn.

| Item | Value (CAD) |
| --- | --- |
| Front-half extension | y 12 → y 0 (loft of 4 sections at y 12/8/4/0, inner = scan + 0.4 mm, outer = scan + 3.85 mm, x < 5, z < −2) |
| Why y 0, not y −15 | ring LEDs may sit lower on the head; −15 only after checking the LEDs on the real controller. Contact length about 70 mm instead of 58 mm (not the 85 mm of §6) |
| Lugs | 2, at y 25 and y 45, on the −x seam only; 10 mm long (y), stick out 8.5 mm beyond the shell |
| Front lug | z −11 to −1.0, Ø4.1 × 7 mm insert hole from the seam face |
| Back lug | z −0.8 to +4.0, Ø3.4 through, counterbore Ø6.5 × 2.5 mm; gap 0.2 mm between lugs |
| Screw | M3 × 8 DIN 912 (2.3 mm clamp + 0.2 gap + about 5.5 mm in the insert; computed) |
| Front / back volume | 16.01 / 12.99 cm³, one solid each |
| Front-back overlap | 0.04 mm³ (contact only) |
| Controller clash | extension: 0 of 2 809 scan nodes in y 0–12.5 inside it; lug zone: same 35 scan nodes inside the sleeve as sleeve-A (pre-existing tight spots at x −26.4 to −24.6, not added by R2) |

Checks not done: trigger gap and finger room were not re-measured (extension kept inside the x < 5 limit of §2); seam groove left unchanged under the lugs (lug webs stop at z −3.5 on the front, start at z +0.5 on the back).
Picture: ![[2026-12-07-R2-draft-top.png]]

**Martyn, 2026-12-07 (rejects the §7 draft):** the lugs are on the wrong side: the palm covers −x. The palm-free strip of his hold photos is on the +x grip-button side, above today's seam (the seam itself is under the fingertips). So the +x seam moves up into the strip and the screws go there; −x keeps its snap. Also: extend the back half too (it carries the pull-out), make the extension flush with the sleeve surface (the §7 loft was built off the scan, so it stepped), and the lug boxes are far too big. Earlier "red strip = −x long seam" mapping was wrong (Claude's error). Proposal picture: ![[2026-12-07-R2-seam-move-proposal.png]] (seam about 8 mm higher on +x, screw points at y 32 and 56, blended bumps about 7 mm wide, at most 3 mm proud); waits for Martyn's check.

## 8. Seam move: assembly check before the redraw (2026-12-07, second thread; no CAD changed)

Plain version: the seam on the grip-button side (+x) cannot sit at Martyn's orange line (z about +12) over its whole length, because the front half would then curl over the controller near the pommel and the controller could not be put in. Proposed: on the line from the window down to y 40, then sloping to z +6 near the pommel. Waits for Martyn's OK.

- Orange line read from the marked picture, calibrated on the model sketch `R2 proposal marks +x` (about 10 px/mm): z ≈ +12, about 14 mm above today's seam (z −2).
- Controller (alonym scan) at +x is widest near z 0 to +2 (x 7.8 mm at y 32); at z +12 it is 4.6 mm (y 32) and −1.6 mm (y 64).
- 2D simulation (roll and shift in the cross-section plane, cuts at y 25, 32, 40, 48, 56, 64 moving together, 0.5 mm interference allowed; reasoned model, not a print test): flat seam up to z +8.5 assembles; flat z +9, +10, +12 does not; seam z (12, 12, 12, 10, 8, 6) at those cuts assembles.
- Wall of sleeve A along the new seam: 3.6 to 4.2 mm (CAD tessellation).
- M2 × 3 insert (CNC Kitchen): outer 3.6, hole 3.2, minimum wall 1.3 mm ([3DJake listing](https://3djake.com/cnc-kitchen/threaded-inserts-m2-standard), not in bib; the make bought via Storefront is open). Boss about 6 mm wide, about 2 mm proud (computed).
- Proposed screws: y 31 and y 50.

![[2026-12-07-R2-seam-layout-v2.png]]

## 9. R2 version 2 built in Fusion (2026-12-07, Martyn: "go"; NOT saved)

Plain version: the sleeve now splits higher up on the grip-button side, with two M2 screws there, and both halves reach 12 mm further toward the controller head. The palm side keeps its snap and has no screws. Nothing is printed. The screw bumps are larger than announced (2.7 and 3.3 mm instead of about 2 mm).

Where: `controller-grip v27`, new component `sleeve-R2 v2` (copy of sleeve A; the rejected `sleeve-R2 draft` is hidden, not deleted). Document unsaved.

| Item | Value (CAD) |
| --- | --- |
| +x seam | z +12 from the window (y 23.5) to y 40, flat at z +9.5 for y 47 to 53, z +6 at y 64, +4.5 at y 70; butt joint, 0.2 mm gap, old tongue, groove and pry notch removed |
| Screws | y 31 and y 50, axis tilted 25° along the wall; M2 × 3 insert (hole Ø3.2 × about 5) in the front half, Ø2.4 clearance and Ø4.2 head recess in the back half; M2 × 8 (computed) |
| Bumps | 6 mm wide, about 15 mm long along the screw, 2.7 mm (y 31) and 3.3 mm (y 50) proud of sleeve A; at least 1.2 mm material around each insert hole |
| Head end | y 0; old rounded end cut at y 14.5 and rebuilt from the outline there (0.05 mm inward to allow the union), rim rounded 1.2 mm |
| Solids | one solid each, front-back overlap 0 mm³; front 16.30, back 12.74 cm³ |
| Controller fit | scan nodes inside the sleeve: 502 (sleeve A) vs 548; the new ones are at most 0.11 mm deep (sleeve A up to 0.36 mm) |
| Assembly | 2D roll-and-shift simulation (cuts y 2 to 64): both halves go on; not a print test |
| Finger room under the controller (to the rod) | y 0 to 9: 30.7 to 33.8 mm (was 34.6 to 36.7); y 12: 29.8 (was 30.4); y −15 to −5 unchanged |
| Trigger gap (y −27) | unchanged, the sleeve ends at y 0; 16.7 mm by this script's method (earlier 16.3 mm) |

Open: the window outline has a small jog where the old rounded rim ends; the insert goes in at 25° to the seam face (sits slightly below it on one side); no tongue on the moved seam; M2 inserts and M2 × 8 screws to be bought; LED positions on the head still unverified.

![[2026-12-07-R2-v2-built.png]]

## 10. Head end redone after Martyn's review (2026-12-07; NOT saved)

Martyn: much better, but the extended edges looked like separate pieces and had no rounded edges. Change in `sleeve-R2 v2`: the old window frame and the two extension tabs on the grip-button side are replaced by one smooth opening (single outline from the head rim down to y 26 and back up), and its edges and the head rim are rounded (mostly 1.2 mm; some short edges 0.5 to 0.8 mm). The palm side is unchanged.

- Checks (CAD): one solid per half, overlap 0 mm³, front 15.38 and back 12.09 cm³; new controller contact at most 0.11 mm; 2D assembly simulation passes; finger room under the controller as in §9.
- Cost: less wall on the grip-button side near the head than in §9.
- Left: a thin face line at y 14.5 where old and new surfaces meet (step 0.05 mm, designed); one small corner in the rod-side edge of the opening.

![[2026-12-07-R2-v3-opening.png]]

## 11. Checks repeated on the official PICO model (2026-12-07)

Why: §1 to §10 measured against the alonym scan (CC BY), because the official PICO model in `controller-scan` is marked local use only and pictures go to the vault. Martyn asked why the scan was used. The same scripts were rerun with the official mesh (4,731 triangles, bounding box within 0.2 mm of the scan). No picture with the official model is stored here.

| Check | Scan | Official |
|---|---|---|
| Finger room under controller, y 0 / 6 / 12 / 15 (mm) | 33.8 / 31.6 / 29.8 / 28.9 | 33.8 / 31.6 / 29.8 / 28.9 |
| Trigger gap along z at y -27 (mm) | 16.71 | 16.69 |
| New contact with controller, max depth (mm) | 0.11 | 0.14 |
| Back half comes off (2D) | yes | yes |
| Front half comes off (2D), 0.5 mm local give | yes | no (stuck after 6.6 mm) |
| Front half comes off (2D), 0.75 mm local give | yes | yes |

Reading: all numbers agree except the front half removal, which needs about 0.25 mm more give on the official model. The conflict is between the y 25, 32 and 40 sections together (each passes alone), i.e. the raised button-side seam where the screws sit. A PETG half shell likely flexes this much (unverified, test on the first print); otherwise lower the seam 0.5 mm near y 25 to 40.

## 12. Opening tightened around the grip button (2026-12-07; NOT saved)

Martyn marked the free areas beside the grip button and asked for wall up to the button edge, with room to press it, no straight top edge, and the head edges of the official PICO model left uncovered. Layout agreed on a Fusion screenshot of the official model (thread only).

- Outline: the grip-button part of the official model (its own mesh shell), projected from the button side, offset 2.5 mm. The edge leaves the rim at each corner, sweeps down and follows the lower half of the button. On the back side above the button it follows the §10 edge, so the head flare next to the button stays open (a wall there would have had to follow the head flare outward).
- Build in `sleeve-R2 v2`: the §10 opening and its rounds are suppressed (not deleted). The button-side wall from the rim to y 24 (angles -57 to 69 deg around the grip axis) is replaced by one lofted wall: controller surface (official model, smoothed) plus the wall offset and thickness taken from the kept wall at the boundary, so it meets the old wall without a step. Split at the existing seam (front z < 11.8, back z > 12), opening cut, joined, rim and opening edges rounded R1.2 (short end edges 0.3 to 0.8).
- Checks against the official model: one solid per half, overlap 0 mm³, front 16.77 and back 12.43 cm³, no unhealthy features; nothing above the rim (lowest y 0.0); new controller contact max 0.17 mm (old sleeve 0.42); 2D assembly: both halves come off, front now with 0.5 mm local give (was 0.75 mm in §11); finger room and trigger gap unchanged from §9 (33.8 mm at y 0, 16.69 mm at y -27).
- Open: how pressing the button through the 2.5 mm gap feels (first print).

![[2026-12-07-R2-v4-button-opening.png]]


## 13. Palm-side screws replace the snap hold (2026-12-07, Martyn: "go"; NOT saved)

Why: Martyn reported that the barbed-tongue snap on the palm (−x) seam has been tested several times and does not hold. Of four options (palm screws, palm hinge, band in a groove, sliding collar), option 1 (palm screws) is built first; option 2 (hinge) follows as an alternative variant. Layout agreed on a Fusion screenshot of the official model (thread only).

- Reference: the button-side screws of §9 (same M2 × 3 heat-set insert, hole Ø3.2 × about 5, Ø2.4 clearance, Ø4.2 head recess, M2 × 8) and CNC Kitchen insert sizes (minimum wall 1.3 mm), as in §9.
- Layout: two M2 screws straight across the palm seam (axis along z, no tilt; the wall already runs across the seam there, unlike the curved button-side seam that needed 25°), at y 31 and 50, level with the button-side screws. Axis x −28.6 (y 31) and −27.2 (y 50), set so the insert keeps 1.4 mm wall to the inner skin. Head sunk in the front half (head seat 3.1 mm below the seam face at z −1), insert in the back half.
- Build in `sleeve-R2 v2`: a revolved pad per screw (same profile as the §9 bosses, Ø5.8), split at the seam face z −1 and joined to each half. Inside the pad (y ±2.7, z −3.4 to −1) the back tongue is removed and the front groove filled, so the screw clamps solid material; the tongue stays everywhere else for alignment. Pads blended R2.5 (back) and R1.5 (front, below z −3.3; the seam band is left sharp).
- Checks against the official model: one solid per half, overlap 0 cm³, front 16.82 and back 12.50 cm³, no unhealthy features; pads stand 1.9 mm (y 31) and 2.2 mm (y 50) proud of the skin, about 7 mm along the grip and 16 to 21 mm across the seam (tapered ends); new controller contact unchanged (max 0.17 mm, none at the pads); 2D assembly unchanged (both halves come off); finger room and trigger gap unchanged (33.8 mm at y 0, 16.69 mm at y −27).
- Open: comfort of the palm pads in the hand and the zero-clearance contact between the front fill and the cut tongue ends (first print); buy M2 × 8 screws and M2 × 3 inserts (2 more).

## 14. Palm-side pin hinge as an alternative to §13 (2026-12-07, Martyn: "go"; NOT saved)

Why: option 2 of the four closures, kept next to §13 so both can be printed and compared. In the timeline the §13 palm pads (items "palm pad …", "palm blend …") are suppressed, not deleted; the hinge items ("hinge …") follow them. To switch back to §13, suppress the hinge items and unsuppress the palm items.

- Reference: 2026-11-10 hinge-hook test ([[2026-11-09 Grip sleeve snap-fit closure]]): a hinge inside the 3.0–3.4 mm wall snapped because the controller leaves about 1 mm of room inside. This hinge sits on the outside of the wall instead. Clearances from vendor guides, not in bib: pin-to-bore 0.15–0.2 mm diametral for PETG ([Qidi](https://qidi3d.com/blogs/print-lab/fix-loose-3d-printed-hinge-pivot-points)), 0.2–0.3 mm moving gap ([Snapmaker](https://www.snapmaker.com/blog/3d-printed-hinges/)); to be confirmed by a test print.
- Build in `sleeve-R2 v2`: palm seam cleaned over y 14.5 to 64.5: all of the back half below the seam face z −1 (tongue and barb) removed, the front groove filled, so the seam is a flat face and the halves can swing apart. Five knuckles y 22 to 53.7 (6.1 mm long, 0.3 mm gaps), alternating front, back, front, back, front; knuckle Ø4.2, pin bore Ø2.2 for a 2 mm steel pin (wall 1.0 mm), 0.3 mm radial clearance cut around each knuckle in the other half. Axis is a straight line in the seam plane, 0.55 mm outside the skin at both ends and 0.21 mm in the middle.
- Checks against the official model: one solid per half, no voids, overlap 0 cm³, front 17.02 and back 12.33 cm³, no unhealthy features; outer skin outside the hinge unchanged (≤ 0.08 mm); knuckles 2.3 to 2.65 mm proud; inner wall left behind the clearance cut ≥ 0.9 mm (y 46, thinnest); 2D swing of the back half about the pin axis from 0 to 90° at 8 sections (y 23 to 53): no contact with the controller or the front half (one 0.25 mm raster cell at y 23, the check's resolution); controller contact, 2D removal, finger room and trigger gap unchanged from §12.
- Open: hand comfort of the 32 mm ridge along the palm (bigger than the §13 pads); thin end slivers (about 0.15 mm) where the tilted knuckle ends meet the wall at y 21.5, too thin to print, check in the slicer; pin retention (press fit or a drop of glue); first print.

## 15. Clean rebuild `sleeve-R3` (2026-12-08, Martyn: "Go" / "You can start"; NOT saved)

Plain version: the sleeve was drawn again from scratch as one smooth shell, then cut into two halves, instead of patching sleeve A again. The patch lines, the tongue and notch on the palm seam and the short hanging wall at the head are gone; both button-side screw bumps are now the same shape with the same rounding. Both palm closures exist as separate body pairs in the same component: (a) two palm screws, (b) pin hinge. Nothing is printed; the Fusion document is not saved.

Where: `controller-grip v29`, new component `sleeve-R3` (same frame as the controller model). `sleeve-R2 v2` is unchanged and only hidden. Bodies: `R3a front/back` (palm screws), `R3b front/back` (hinge); hidden helper bodies: `R3 cavity (check body)`, `R3 tool cutter front/back`.

How it was built (reasoned, then checked in CAD):
- Shell: 36 sections (y 0 to 70, every 2 mm) of the official PICO model, outer envelope per section, smoothed (8 harmonics around, 2 mm along the grip, kept on or outside the controller), offset 0.2 mm (inside) and 3.7 mm (outside), so the wall is 3.5 mm; one loft each. R2 v2 had the same inner surface to within 0.1 to 0.4 mm (median per section).
- Same as R2 v2: grip-button opening (outline copied from §12), rim at y 0, rod block (x −14 to 0, y 53 to 69, z −31, two Ø4.1 × 7 holes).
- Changed: the head top edge now ends at x −2 in one flat face with a 3 mm round where it meets the rim (removes the hanging wall); rim and opening rounded R1.2 in one feature.
- Seams: grip-button side is one spline (z 12.3 at y 14, 12.0 at 30, 11.2 at 40, 9.5 at 50, 7.2 at 60, 4.5 at 70), palm side flat at z −1, 0.2 mm gap, no tongue or groove.
- Button-side screws: one boss shape (the §9 profile, Ø5.8) at y 31 and y 50, axis along the wall (33° from vertical, same for both), axis 3.35 mm out from the inner skin at the seam; one R1.2 blend for both; M2 insert hole Ø3.2 × 5 in the front half, Ø2.4 clearance and Ø4.2 head recess in the back half.
- (a) palm screws: same boss shape, vertical axis at x −28.6 (y 31) and −26.6 (y 50), 2.8 mm from the inner skin; head recess in the front half, insert in the back half.
- (b) hinge: 5 knuckles y 22 to 53.7 (6.1 mm, 0.3 mm gaps; front, back, front, back, front), Ø4.2, axis in the seam plane 0.55 mm outside the skin, 0.3 mm clearance around each knuckle; pin bore Ø2.2, top knuckle closed (first 1 mm solid), bottom knuckle Ø1.9 for a tight pin; pin about 31 mm × Ø2 steel.

Checks (CAD, official model):

| Check | Result |
|---|---|
| Solids | one solid per half, 0 mm³ front/back overlap (both variants) |
| Faces (front / back) | R3b 61 / 60, R3a 57 / 58 (R2 v2: 162 / 111); faces under 0.5 mm²: R3b front 2, R3a front 1, backs 0 (R2 v2: 54 / 21) |
| Volume (front / back, cm³) | R3a 17.74 / 11.94, R3b 17.88 / 11.92 (R2 v2 17.02 / 12.33) |
| Controller nodes inside the sleeve | 4 in the front (≤ 0.03 mm), 7 in the back, deepest 0.27 mm at x 3.6, y 22.2, z 15.3 (edge of the opening above the grip button), others ≤ 0.11 mm |
| Hinge swing (b), back half 0 to 90° about the pin, 15 sections y 23 to 53.5 | no contact with the controller or the front half (only 0.35 mm in the two sections that cut the slanted knuckle ends inside the 0.3 mm gaps, a section effect) |
| Finger room under the controller (from §9 numbers, corrected by the change of the underside height) | y 0: about 33.3 mm, y 6: 31.7, y 12: 30.2, y 15: 29.1 (R2 v2 33.8 / 31.6 / 29.8 / 28.9); derived, not re-measured to the rod |
| Trigger gap (y −27) | unchanged, the sleeve still ends at y 0 (16.69 mm, §11) |
| Removal | not rerun as a motion check; reasoned: inner surface and seam heights match R2 v2 (above), which came off with 0.5 mm local give (§12) |

Open: (a) the back-half palm bosses have no blend (every radius from 0.4 to 1.2 mm failed in Fusion, the front halves have R1.2), and a face line runs on the back skin from the y 50 palm boss toward the head; (b) is clean. One tiny face (about 1 mm²) where the opening meets the rim at the bottom of the front half. Pin retention, comfort of the palm ridge or pads, and the insert outer diameter are to be checked on the first print. Build script and section data stay local next to the official model (git-ignored).

![[2026-12-08-R3-button-side.png]]
![[2026-12-08-R3b-hinge-palm-side.png]]
![[2026-12-08-R3a-palm-screws.png]]

## 16. R3 step 2: screw margin, clean-up, removal motion check (2026-12-08, Martyn: "Do the steps"; NOT saved)

Plain version: the four M2 screw points got deeper insert holes and thicker bosses, the last rough spots were cleaned up, and the removal was simulated instead of reasoned. The back half slides off the controller freely. The front half has to flex its button-side edge by about 1 to 1.8 mm to come off (both variants), because that edge reaches over the widest part of the controller.

Where: `controller-grip v30` (Martyn saved v30 after §15), component `sleeve-R3` rebuilt by the local build script. Document NOT saved after this step.

Changes:
- M2 insert holes Ø3.2 × 6 mm (was 5; label minimum L + 1 = 5.0 mm, ruthex box label RX-M2x4: d1 3.6, hole 3.2, minimum wall 1.3 mm).
- All four M2 bosses Ø6.4 (was 5.8), so the wall around the insert hole is 1.6 mm; button-side bosses start 1 mm lower and palm bosses end 2 mm higher to keep that wall along the deeper hole.
- Boss axes moved 0.25 mm outward (button side +x, palm side −x) after the first rebuild showed only 1.14 mm from the insert hole to the controller pocket.
- Opening outline: bottom end moved past the rim (y −1.2, z −18), which removed the tiny face at the rim.
- Shell loft seam line moved to the underside (lowest point of each section), away from the bosses; palm boss blends now made after the split, per half and per boss.

Checks (CAD, official model):

| Check | Result |
|---|---|
| Solids | one solid per half, 0 mm³ front/back overlap (R3a and R3b) |
| Insert hole wall to controller pocket (0.2 mm clearance surface) | button side 1.46 to 1.47 mm, palm side 1.38 to 1.41 mm (minimum wall on label 1.3 mm) |
| Usable insert depth from the seam face | 5.5 to 5.9 mm (seam surface is sloped across the hole) |
| Blends | button bosses R2.0 (was R1.2); palm bosses R1.5, one 2 mm stretch on the front y 31 boss R0.6 |
| Faces under 0.5 mm² | R3b front 1 (0.18 mm², hinge end at y 54), R3a back 2 (≤ 0.15 mm², palm boss tip); 4 zero-area faces at the button-side head recess ends (no effect on print) |
| Removal, back half: controller pulled straight out (−z), 17 sections y 3 to 67 | ≤ 0.52 mm into the 0.2 mm clearance surface, only at the rim (y 3); tilted 10° or more: free |
| Removal, front half: pull, tilted 0 to 25° | 4.0 mm straight, best 1.6 mm at 20° tilt |
| Removal, front half: swing about the palm edge (hinge axis, or the palm screw line once the screws are out), 1 to 90° | free for y 3 to 19; y 23 to 67: 1.0 to 1.4 mm (2.0 mm at y 23), all at the inner edge of the button-side seam (x about 5, z 5 to 12) |

Method: 2D sections of the halves from Fusion (every 2 mm), controller = the 0.2 mm clearance surface (so every value includes 0.2 mm of clearance); each half moved step by step, overlap = deepest point of the half inside that surface. Rotation of the controller in the hand and flex of the whole half are not modelled.

What it means: the back half is fine. The front half comes off only if its button-side edge flexes outward by about 1 to 1.8 mm (value minus the 0.2 mm clearance), a snap fit along the button-side seam. This did not show in the §15 hinge check, which only looked at the knuckles. If a snap is not wanted, a chamfer about 1.5 mm deep on the inner edge of the front half's button-side seam would make the swing free (reasoned only, not built).

![[2026-12-08-R3-step2-button-bosses.png]]
![[2026-12-08-R3-step2-palm-bosses.png]]

---
date: 2026-12-07
tags: [handoff]
---
# Sleeve R2 thread handoff (2026-12-07)

1. Goal: Stand-in Handheld sleeve that never opens under gripper and object weight, with little tracking impact and good ergonomics.
2. Route R2, CORRECTED: palm covers −x (snap, no screws). Palm-free strip = +x grip-button side above today's seam; move the +x seam up into it, small blended screw points there; extend BOTH halves flush. First draft (−x lugs) rejected.
3. Fusion: `controller-grip v27`, component `sleeve-R2 draft` drawn 2026-12-07, document NOT saved; save only on Martyn's OK. `ASM robotiq-path (v5~recovered)` is also open and unsaved: never save it.
4. Numbers: [[2026-12-07 Sleeve front shell and rod merge Fusion check]] §7 (extension y 12 → 0, lugs y 25 and 45, M3 × 8, no new controller clash).
5. Extension stops at y 0 because ring LEDs may sit lower; going to y −15 needs an LED check on the real controller.
6. Side-by-side grip with lever: rejected (buttons must stay under the holding hand), see D10 (handheld mechanism) history.
7. One-piece pommel cup: needs the pommel-cover tracking check in the lab first (Daily 2026-12-07, next lab day).
8. Research: [[2026-12-07 Strong sleeve tracking and ergonomics deep research]], [[2026-12-04 Stand-in Handheld grip alternatives]].
9. Next: Martyn reviews the draft; if OK, save, export STL, print both halves in PETG, insert coupon first, then lift-and-shake test with the Robotiq.
10. Open: trigger gap and finger room not re-measured after the extension; design load about 4 N·m is an assumption.

## Update 2026-12-07 12:30 (decisions for the redraw)
- Seam on the +x grip-button side (y 23.5 to 70) moves to Martyn's orange line, about 12 mm above today's seam (z about +10 to +12 in the sleeve-A frame, read from his marked picture ![[2026-12-07-R2-seam-move-proposal.png]]; confirm on the model). −x keeps its snap seam, no screws.
- Joint at the moved seam: M2 heat-set inserts (Martyn chose on the card over self-tappers and a dovetail). Insert dimensions still to read from the maker's sheet (unverified); inserts must be bought via Storefront (lab stock has M3 only, per earlier notes).
- Both halves extend toward the head (y 12 to 0), built off the sleeve's own y 12 end outline so the surface is flush (first loft used the scan offset and stepped).
- Screw points small and blended, no boxes. Draft component `sleeve-R2 draft` (unsaved) holds the rejected first try; start the redraw from sleeve-A again.

## Update after the redraw (2026-12-07)
- Built as `sleeve-R2 v2` in `controller-grip v27`, unsaved; details in [[2026-12-07 Sleeve front shell and rod merge Fusion check]] §9. Waits for Martyn to look at it; then save, export STL, insert coupon, print.

## Update 2026-12-08 (thread handoff, second)
1. State: `sleeve-R2 v2` in `controller-grip v27`, NOT saved. Two palm-seam variants in one timeline: §13 palm M2 screws (items "palm …", now suppressed) and §14 palm pin hinge (items "hinge …", active). Report §13 and §14 of [[2026-12-07 Sleeve front shell and rod merge Fusion check]].
2. Pin: plain 2 mm steel rod, about 31 mm, top knuckle to be closed and bottom bore tightened (not built yet, waits for Martyn). Inserts: Martyn has M2 × 4; outer diameter to check at the lab (holes modelled for about 3.6 mm OD).
3. Martyn's review 2026-12-08 (four marked screenshots): remove the leftover tongue, groove and notch on the palm seam (head ring y 0–14.5 and both hinge ends), remove the short "hanging wall" where the rim round meets the opening round on the back half, remove all patch lines and steps (wedge fill y 0–24, v2 seam-move piece, 17–19° kinks of the button-side seam polyline at y 40, 47, 53), and make the two button-side screw bosses identical (today boss y 31 has an R2.5 blend, boss y 50 fell back to R0.8, and they sit on different seam heights z 11.9 and 9.4). Valid for both variants.
4. Measured 2026-12-08: front 162 faces, 54 smaller than 0.5 mm²; back 111 faces, 21 smaller than 0.5 mm². The patching comes from stacking edits on sleeve-A (A2 tongue, v2 seam move, v3/v4 wall replacement).
5. Proposed next step (waits for Martyn's go): rebuild clean as a new component `sleeve-R3` (keep `sleeve-R2 v2` untouched): one smooth shell from the smoothed official controller plus offset and thickness (the §12 loft method over the whole length), smooth spline seams, flat palm seam, same opening outline (§12), same rim, rod block and hinge or pad geometry, two identical bosses per seam; then rerun fit, removal, swing, finger room and trigger gap.

## Update 2026-12-08 (R3 built)
- `sleeve-R3` built in `controller-grip v29` (NOT saved): smooth shell from the official model, two halves, identical button-side bosses, variants (a) palm screws `R3a front/back` and (b) hinge `R3b front/back`. Details and checks: [[2026-12-07 Sleeve front shell and rod merge Fusion check]] §15. `sleeve-R2 v2` unchanged (hidden).
- Note: the `sleeve-R2 v2` occurrence is shifted (0.74, −2.31, −2.61) mm from the controller frame in the open document (unsaved move; all other sleeves sit at 0); R3 sits at 0.
- Next: Martyn reviews R3a and R3b; on OK save, export STL, print.
## Update 2026-12-08 (R3 step 2)
- Martyn saved `controller-grip v30` after the first R3 build; R3 then rebuilt with Ø3.2 × 6 insert holes, Ø6.4 bosses, cleaned opening and palm blends (NOT saved). Removal simulation: back half free, front half needs about 1 to 1.8 mm edge flex on the button side. Details: [[2026-12-07 Sleeve front shell and rod merge Fusion check]] §16.
- Next: Martyn decides snap (as is) or inner chamfer; then save, STL export, print.
- 2026-12-08 (Martyn chose "keep the snap"): `controller-grip` saved as v31; 4 STLs exported to dex1-1-handheld `hardware/controller-grip/print-files/sleeve-R3/` (local, ignored); print item, settings and screws in dex1-1-handheld `hardware/PRINT-TEST-QUEUE.md` §1 (fb7b591). Next: Martyn prints R3a and R3b.
- 2026-12-08 13:20 UTC: button-boss lower tip poked through the skin at y 31 (Martyn screenshot); tip shortened to a blunt end 2 mm below the insert hole, both bosses, rebuilt, rechecked (1 solid per half, 0 overlap, hole wall 1.46 to 1.47 mm), STLs re-exported, saved as `controller-grip` v32.
- 2026-12-08 evening (Martyn's marked screenshots): front rim step and back head-top dent removed; button-boss ends changed to apex cones so both match; R3a palm bosses given one shared R1.5 round (all four) and R0.5 screw-hole entry rounds (both), so y31 and y50 look the same. Uniformity check (Fusion face read): all bosses of one type have identical radii, cone angles and rounds in R3a and R3b; visible area differs at most 5 % (wall shape only). Saved as `controller-grip` v33; 4 STLs re-exported 17:01 CET (watertight, 0 open edges; volumes R3a front 17.87, back 12.03, R3b front 17.93, back 11.94 cm³). Next: Martyn prints.

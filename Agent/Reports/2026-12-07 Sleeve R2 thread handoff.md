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

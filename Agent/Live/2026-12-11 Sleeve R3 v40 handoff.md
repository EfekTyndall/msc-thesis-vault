# Sleeve R3 v40 handoff (2026-12-11)

1. State: Fusion `controller-grip` v40 (doc now at v41), component `sleeve-R3`; STLs `dex1-1-handheld/hardware/controller-grip/print-files/sleeve-R3-v40/` (local); plan §29 in [[2026-12-02 Stand-in Handheld plan]].
2. v40 = grip-side boss ends like the palm side + front half extended to y −7.8 mm as part of the shell (morphed loft sections, trim sketch `R3 head-end edge`, R1.2 rim round, R2 corner at the grip-button window). Martyn: "Looks good! OK" (2026-12-10).
3. Printed 2026-12-10 (all four halves, one plate, front halves on the pommel end, 2 h 9 min, 72.3 g).
4. R3a (screw palm): looks as before, M2 screws sit on all four bosses; insert fit and play still open (inserts not set).
5. R3b (pin-hinge palm): bosses good; hinge knuckle faces that touched support need sanding; 1.75 mm filament passes the back knuckles (CAD Ø2.2) but not the front ones, worst the lowest one.
6. CAD: front knuckles Ø2.2, Ø2.2 and Ø1.9 (y 47.5–54.1, press fit for the Ø2 steel pin); on the pommel end the Ø1.9 one is lowest, so it is small on purpose, but it printed more than 0.15 mm under size.
7. Open choice for Martyn: ream the printed holes (2.0 mm drill for the press knuckle, 2.2 mm for the others) or change CAD (larger holes, or a gap/chamfer on knuckle faces against support) and reprint R3b front. Reasoned only, no measurement of printed hole sizes yet.
8. Still to check after inserts: snap on/off, play, grip button and LEDs free, middle finger on the extension, trigger travel.
9. Print queue item "Sleeve R3, v40" in `dex1-1-handheld/hardware/PRINT-TEST-QUEUE.md` holds the details (commit 9caae2e).
10. Fusion scripting notes: fillet edge reassignment unreliable, delete and recreate at the same timeline position; long scripts time out, check state with a read-only script.

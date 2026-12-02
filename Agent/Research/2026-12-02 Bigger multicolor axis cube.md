---
tags: [agent, research]
date: 2026-12-02
---
# Bigger multicolor axis cube (X red, Y green, Z blue)

Status: reasoned from the file and sources below; nothing sliced or printed yet. No Fusion edit made.

## Plain version
**Question and answer.** The manager asks for a bigger axis cube with one colour per axis. Yes, both are easy: the size is one number in Bambu Studio (uniform scale), and colour per axis is done by painting the three arrows in Bambu Studio and printing with one AMS (4 spools: body + red + green + blue). Recommended: scale to about 120–130 mm and paint with the AMS (option A below).

**What the cube is.** Not our own CAD. It is the MakerWorld teaching model "Axis cube, school aid" by davk00 (file `Axis cube, school aid.STL`, 85 × 85 × 85 mm, 5004 triangles, one connected mesh, 3 arrows marked X, Y, Z, helper axes A, B, C, "use supports"). Printed in PLA on 2026-11-30 for the manager ([[2026-11-30]] daily note, thread "Print the axis cube in PLA"). It is a show-and-tell aid, not a measurement part.

**One concrete case, per option.**
- A, AMS painting: in Bambu Studio paint the X arrow red, Y green, Z blue, slice, press Print. The printer swaps spools by itself at every colour change and throws away some filament on each swap (a purge). One print, about 1 working session.
- B, separate parts glued: print the cube grey, then each arrow in its own colour, glue them on. Needs the arrows cut off the mesh first (needs a mesh edit; the cube is one piece).
- C, paint or marker: print one colour, colour the arrows with paint or a marker. No printer feature needed; looks hand-made and the engraved letters can be inked.

**Why it matters for the thesis comparison:** nothing. The cube is not used for any measurement; size and colour change nothing in the data. See the last section.

## Facts (with sources)
- Convention: rviz draws X red, Y green, Z blue ("the X axis is indicated in red, the Y axis is indicated in green, and the Z axis is indicated in blue", [rviz TF display](https://mirror.umd.edu/roswiki/rviz(2f)DisplayTypes(2f)TF.html), not in bib). So X red, Y green, Z blue matches what the team sees in ROS tools.
- Precedent for coloured printed axes: MakerWorld "3D XYZ Axes" prints separate X red, Y green, Z blue pieces for an AMS and glues them with CA gel; the centre joint is the weak point ([model page](https://makerworld.com/models/878822), not in bib). Printables "XYZ Cartesian Coordinate Frame": multicolour filament, or one white print coloured in with a marker ([page](https://www.printables.com/model/1007785-xyz-cartesian-coordinate-frame), not in bib). Printables "XYZ Axis Block": separate parts, "color coded for each axis" ([page](https://printables.com/model/553929-xyz-axis-block), not in bib).
- H2S and AMS: the H2S supports AMS (1st gen), AMS 2 Pro and AMS HT, up to 24 colours; no AMS Lite ([Bambu wiki H2S FAQ](https://wiki.bambulab.com/en/h2/manual/h2s-faq), not in bib). The lab has an AMS 2 Pro (PETG was dried in it, project memory 2026-11-17), so 4 slots are available. Whether the H2S has one or two nozzles is not stated on those pages (unverified there; project notes say 0.4 mm single nozzle).
- Bambu Studio painting: tools are Circle, Sphere, Triangle, Height range, Fill (bucket, spreads over connected facets, optional edge detection) and Gap fill ([Bambu wiki colour painting](https://wiki.bambulab.com/en/software/bambu-studio/color-painting-tool), not in bib). The page does not say how it behaves on this mesh: whether the arrow facets can be selected cleanly is unverified until tried.
- Cutting waste on AMS prints: "Flush into objects' infill", a larger layer height (0.2 → 0.24 mm cut flush 69 g → 43 g in the SparkLab test), and fewer colour changes ([SparkLab, A1 with AMS Lite, not in bib](https://sparklab.unbc.ca/courses/bambu-lab-a1/bambu-lab-a1-advanced/bambu-lab-a1-advanced-how-to-save-filament-and-time-when-printing-multi-color-with-ams/)). The numbers are from another printer; expect the same direction, not the same grams.
- Licence: MakerWorld "Standard Digital File License", quoted in a forum thread: no sharing or distributing "any other derivative work", no charging money ([forum](https://forum.bambulab.com/t/understanding-makerworlds-standard-digital-file-license/257609), secondary source, licence text not checked on MakerWorld). Scaling and painting inside the slicer for our own printed copy is not a shared derivative file; do not upload the scaled or cut mesh anywhere. Unverified.

## Options
| | A: scale + AMS paint (recommended) | B: cut arrows, print separate, glue | C: scale, one colour, paint/marker |
|---|---|---|---|
| Work | Scale, paint 3 arrows, slice | Cut mesh into 4 parts (outside Bambu Studio or its cut tool), 4 plates or one multi-object plate, glue | Print, then paint |
| Needs | AMS 2 Pro with grey/white, red, green, blue PLA | Same colours, glue (CA gel) | Paint pen / marker |
| Risk | Painting on one mesh may need touch-up; colour bleed at edges; purge waste | Glue joint is the weak point (MakerWorld "3D XYZ Axes"); cutting breaks the print-in-place rotating discs if they are part of the design (unverified) | Looks hand-made |
| Precedent | MakerWorld multicolour axes | MakerWorld 3D XYZ Axes, Printables axis block | Printables coordinate frame |

Recommendation: A. Fall back to C if painting the mesh is messy, since it needs no printer feature. B only if the arrows need to be removable.

## What a bigger size changes
- Print time and filament scale roughly with volume: the saved 85 mm slice was about 81 min and 37 g (from the file, P1S profile). At 130 mm (×1.53) the volume is ×3.6, so very roughly 4–5 h and 130 g of PLA, plus purge for colour changes (estimate, unverified until sliced).
- Fit: the H2S plate is far larger than 130 mm; the cube prints flat on one face as before, supports under the arrows. Tall arrows may need a taller print but the H2S height is not the limit (unverified, check in the slicer).
- Scaling is uniform, so the print-in-place gaps scale too (gap grows ×1.53); rotating parts get looser, they do not jam. Letters and arrow tips get easier to print at larger size, which helps the weak point in the first print (tiny letters).
- Measurement: none. The cube is not used for camera, PICO or frame calibration in any decision, test plan or note I found (searched vault, msc-thesis docs and dex1-1-handheld). The marker board for the camera check is a separate ChArUco sheet ([[2026-11-30 Sync test plan]]). If it was ever to be used as a frame reference, the real dimensions would have to be measured after printing, because the slicer scale and PLA shrinkage differ from CAD.

## Open questions for Martyn
1. Which PLA colours are in the lab (red, green, blue, and a neutral body colour)? I did not ask; the AMS needs 4 loaded.
2. Target size: 120–130 mm suggested (about 1.5×). Is there a size limit from where it will stand?

## Next step if A is chosen (about 10 minutes of Martyn's time at the Mac, in Bambu Studio)
Open the original file, scale uniformly to the target, paint with the Fill tool with edge detection (X red, Y green, Z blue, body neutral), enable flush into infill, slice, check the preview for colour bleed, print. No Fusion needed.

## Update 2026-12-02: manager's requests (2× size, "Daimler Truck" text)
- Scale 2× = cube 80 mm, whole model 170 mm (volume ×8; estimate unverified until sliced).
- The original text "SOŠ SLAVIČÍN" is engraved 2 mm deep on the +X face of the 40 mm cube (y 7.2–37.4, z −32.3 to −16.2 mm in the file frame; measured from the mesh). Filled with a box, mesh checked closed and face area 1600 mm². Filled STL: `/mnt/project-files/axis-cube/axis-cube-text-filled.stl` (not in Git, licence).
- New text via Bambu Studio Text tool as negative part, Daimler font from Martyn. Not yet tried on this mesh.
- PLA available now: light green, yellow, grey, white; red and blue awaited from colleagues.

## Outcome 2026-12-02 (print result)
- AMS slots after sync: 1 blue (Bambu PLA Silk+), 2 grey, 3 orange, 4 green; X orange, Y green, Z blue, base grey. Red not available, orange stands in for X.
- One plate, arrows painted, 2× size: about 15 h and 305 g (Martyn's slice): purge 90.6 g and 6 h 38 min, because the X and Y arrows and the cube share about 117 layers, three colours per layer (about 350 swaps). Flush into infill plus 0.24 mm layers gave 14 h 56 min: swaps, not purge volume, set the time.
- Single plate with "By object" sequence: about 17 h (Martyn's slice).
- Final approach: four parts (cube, X, Y, Z arrows) with 10 × 10 mm pegs into 10.4 mm sockets (0.2 mm clearance per side), glued, one colour per plate, four plates; files in `~/thesis/axis-cube/` on the Mac (not in Git, licence). Result of that slice: see Martyn's next report.
- Learned: colour swaps per layer, not grams, drive multicolour print time on a single-nozzle printer; split into one-colour parts when colours overlap in height.

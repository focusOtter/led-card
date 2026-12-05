# led-card — Project Plan

Cricut-cut cardstock greeting card with sewn LED sequins, conductive thread, and a sewable CR2032 coin-cell holder.

## Goals

- Produce a clean Cricut-cut cardstock greeting card with outer cut, fold score line, decorative light windows, and alignment guides for the sewn components.
- Build a reliable passive 3 V parallel LED circuit using sewable LED sequins, stainless steel conductive thread, and a sewable CR2032 coin-cell holder.
- Keep the build repeatable with clear Cricut Design Space settings, non-crossing stitch routing, and an assembly guide with photos.

## Scope

### In scope
- Sewn LED circuit spec, BOM, and non-crossing conductive-thread routing (`hardware/circuit/`).
- Cricut cut and score SVG files for the card base and inner insulating liner (`hardware/cricut/`).
- Physical prototype fit check, continuity/polarity verification, and fold-cycle durability QA.
- Assembly and sewing guide with build photos.

### Out of scope
- 3D printing.
- Microcontrollers, programmable animations, or firmware (passive coin-cell circuit only in this iteration).
- Soldering or custom PCBs.
- Web app or companion software.

## Hardware

- **Cardstock:** Heavyweight cardstock (65–80 lb / 176–216 gsm) for the base card, plus an inner cardstock liner or vellum diffuser to cover rear stitches.
- **LEDs:** Sewable 3 V LED sequins with onboard current-limiting resistors (e.g. Adafruit LED Sequins), wired in parallel.
- **Traces:** 2-ply or 3-ply stainless steel conductive thread, knotted and sealed with clear nail polish or fabric glue.
- **Power:** Sewable CR2032 coin-cell holder (switched holder preferred) with a 3 V CR2032 coin cell.

## Interfaces between parts

- **Circuit (`hardware/circuit/`) ↔ Cricut cut file (`hardware/cricut/`):** The circuit spec defines the exact LED sequin pad spacing, CR2032 holder footprint, and stitch-path clearance (minimum 5 mm between `+` and `-` rails with zero crossings). The Cricut SVG places decorative light windows and alignment/stitch marks to match those coordinates at 1:1 scale.
- **Inner liner (`hardware/cricut/`) ↔ Sewn circuit (`hardware/circuit/`):** The insulating backing layer covers the rear conductive thread traces so folding the card cannot short `+` to `-`, while leaving clean access to the CR2032 holder and switch.
- **QA (`qa`) ↔ Hardware (`hardware`):** Continuity, polarity, short-circuit, and repeated fold-cycle checks verify both the cut dimensions and sewn traces before final assembly.
- **Content (`content`) ↔ Hardware (`hardware`):** The assembly guide documents Cricut Design Space import/score settings, stitch order, knot sealing, and build photos.

## Milestones

1. **Plan & board** — Repo setup, full README, this plan, discipline labels, GitHub Project board (`Todo`, `Doing`, `Review`, `Done`), and initial task issues.
2. **Circuit design** — Finalize BOM, parallel LED sequin schematic, pad coordinates, and non-crossing conductive-thread layout (#1).
3. **Cricut cut file** — Create 1:1 SVG cut/score files and inner insulating liner aligned to the circuit footprint (#2).
4. **Prototype & QA** — Cut cardstock, sew components, verify continuity, brightness, and fold-cycle durability (#3).
5. **Docs & build guide** — Write Cricut + sewing assembly walkthrough and upload build photos (#4).

## Assets

- **Google Drive asset folder:** https://drive.google.com/drive/folders/1xM-4NR6xNa6d3tBrJYqgjLbeyvVE3NDF
- **GitHub Project board:** _Adding link once GitHub Project board is created_

## Ownership

- **Project tag:** `app-led-card` (tag every session working on this project with `app-led-card`).
- **Tracking:** Work is tracked as GitHub issues on the project board (`Todo` / `Doing` / `Review` / `Done`), labeled by discipline: `web`, `firmware`, `hardware`, `qa`, `content`.

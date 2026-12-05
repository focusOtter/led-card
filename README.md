# led-card

Cricut-cut cardstock greeting card with sewn LED sequins, conductive thread, and a sewable CR2032 coin-cell holder.

- **Project plan:** [docs/PLAN.md](docs/PLAN.md)
- **Project board:** [Cricut LED Card board](https://github.com/orgs/focusOtter/projects/6)
- **Issues:** [focusOtter/led-card/issues](https://github.com/focusOtter/led-card/issues)
- **Assets (Google Drive):** [Cricut LED Card folder](https://drive.google.com/drive/folders/1xM-4NR6xNa6d3tBrJYqgjLbeyvVE3NDF)

## Overview

A passive, paper-and-thread light-up greeting card built without a microcontroller or 3D printing:

- **Cardstock body:** Cut and scored on a Cricut from heavyweight cardstock (65–80 lb), with decorative light windows and an inner insulating liner.
- **Sewn LED circuit:** Sewable LED sequins wired in parallel with stainless steel conductive thread to a sewable CR2032 coin-cell holder.
- **No soldering or 3D printing:** Every electrical connection is stitched directly through alignment guides cut into the cardstock.

## Architecture & Circuit

```mermaid
flowchart LR
  subgraph Cardstock["Cricut-Cut Cardstock Layers"]
    Front["Front Panel<br/>Decorative Cutouts + Score Fold"]
    Middle["Circuit Layer<br/>Alignment & Stitch-Hole Guides"]
    Liner["Inner Insulating Liner<br/>Covers Rear Traces + Battery Access"]
  end

  subgraph Circuit["Parallel 3 V Sewn Circuit"]
    Bat["Sewable CR2032 Holder<br/>3 V Coin Cell + Switch"]
    Pos["+ Conductive Thread Rail"]
    Neg["- Conductive Thread Rail"]
    LED1["LED Sequin 1<br/>(Onboard Resistor)"]
    LED2["LED Sequin 2<br/>(Onboard Resistor)"]
    LED3["LED Sequin 3<br/>(Onboard Resistor)"]

    Bat -->|"+"| Pos
    Pos --> LED1
    Pos --> LED2
    Pos --> LED3
    LED1 --> Neg
    LED2 --> Neg
    LED3 --> Neg
    Neg -->|"-"| Bat
  end

  Middle -. "pad & hole coordinates" .-> Circuit
  Front -. "light windows align with" .-> LED1
  Liner -. "insulates back of" .-> Pos
```

## Planned Repository Layout

```text
led-card/
├── docs/
│   ├── PLAN.md              # Project goals, scope, interfaces, and milestones
│   └── social-preview.png   # GitHub repository social preview (1280x640)
├── hardware/
│   ├── circuit/             # BOM, parallel schematic, and conductive-thread routing
│   └── cricut/              # Cricut Design Space SVG cut/score files and liner
└── README.md
```

## Bill of Materials (Target)

| Part | Notes |
| --- | --- |
| Heavyweight cardstock (65–80 lb) | Card base and inner insulating liner |
| Sewable LED sequins (3 V) | Built-in current-limiting resistor (e.g. Adafruit LED Sequins) |
| Conductive thread | 2-ply or 3-ply stainless steel thread |
| Sewable CR2032 coin-cell holder | Switched sewable holder + 3 V CR2032 lithium cell |
| Clear nail polish or fabric glue | Seals conductive-thread knots against fraying |

## Milestones

1. **Plan & board** — Repo setup, `docs/PLAN.md`, discipline labels, GitHub Project board, and task issues.
2. **Circuit design** — Final BOM, parallel schematic, and non-crossing stitch routing (#1).
3. **Cricut cut file** — Cardstock cut/score SVG and inner insulating liner matching the circuit footprint (#2).
4. **Prototype & QA** — Cut test piece, sew circuit, and verify continuity, brightness, and fold-cycle durability (#3).
5. **Docs & build guide** — Cricut Design Space settings, sewing walkthrough, and build photos (#4).

## Conventions

- **Session tag:** Tag every Devin session working on this project with `app-led-card`.
- **Tracking:** All work is tracked as GitHub issues on the project board (`Todo`, `Doing`, `Review`, `Done`) and labeled by discipline (`web`, `firmware`, `hardware`, `qa`, `content`).

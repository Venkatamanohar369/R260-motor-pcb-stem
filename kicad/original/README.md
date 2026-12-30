# R260 Motor Breakout — Original Baseline (`Rev A`, KiCad 10 Archive)

> **Archived Previous Work:** Active development has shifted to **Altium Designer** at the repository root ([`../../original/`](../../original) and [`../../upgraded/`](../../upgraded)). See [`../README.md`](../README.md) for the KiCad 10 archive overview.

KiCad 10 baseline recreation (`Rev A`) of the **already-existing `25 × 30 mm` R260 brushed DC motor (`3–6 V DC`) breakout board**, maintained alongside the upgraded revision in [`../upgraded/`](../upgraded) with identical project settings, tightened DRC rules, BOM schema, and documentation structure. The cylindrical R260 motor mounts vertically on the back (`B.Cu`) with four bottom pins on a `9.00 × 25.40 mm` provisional off-grid pitch (the upgraded revision updates this to `10.16 × 25.40 mm` for direct breadboard fit).

Original board design: EdgeFX. Redrawn and upgraded in KiCad by Venkata Manohar G. (90% work done by the user; 10% AI used for calculations, improvements, and suggestions).

> **Status Overview**
> - **Physical Original Board ([`../../original/photos/`](../../original/photos)):** Already-existing physical PCB — **printed, tested, and working well** on real hardware (shows a leaded axial `1N4148` diode on `D1` and unpopulated `0.1µF` pads on `C1`).
> - **KiCad 10 Baseline Recreation (`./`, `Rev A`):** Restored from repository history and aligned to the same `.kicad_pro` ruleset as [`../upgraded/`](../upgraded) (`0` ERC errors, `0` DRC errors, `0` warnings, schematic parity clean). **Reference baseline only — not an exact dimensional reproduction and not recommended for ordering** (uses off-grid `9.00 × 25.40 mm` headers, provisional dimensions, and a small-signal `1N4148`).

---

## Original Board Photos & Baseline Renders

| Original Board — Tested, Printed & Working (Front) | Original Board — Tested, Printed & Working (Motor Side) | Upgraded 2D Copper & Silkscreen |
| :---: | :---: | :---: |
| ![Original R260 motor breakout PCB front](../../original/photos/lower.jpeg) | ![Original R260 motor breakout PCB with cylindrical R260 motor mounted on the rear](../../original/photos/upper.jpeg) | ![Upgraded R260 motor breakout F.Cu and F.Silkscreen 2D layout render](../upgraded/R260_Motor_Breakout_F.Cu_combined_top_2d_view.png) |

| Baseline 2D Copper & Silkscreen (`F.Cu` + `F.SilkS`) | Baseline Front 3D View (`F.Cu`) | Baseline Rear 3D View (`B.Cu`) |
| :---: | :---: | :---: |
| ![Original baseline F.Cu and F.Silkscreen 2D view](./kicad_renders/R260_Motor_Breakout_F.Cu_combined_top_2d_view.png) | ![Original baseline front 3D view](./kicad_renders/R260_Motor_Breakout_F.Cu_top_3d_view.png) | ![Original baseline rear 3D view](./kicad_renders/R260_Motor_Breakout_F.Cu_bottom_3d_view.png) |

---

## Key Differences vs. Upgraded Revision (`Rev C`)

Both revisions share the `25 × 30 mm` outline, `8.0 mm` central cutout, `6.0 mm` motor pads at `18.0 mm` pitch, and identical KiCad 10 `.kicad_pro` DRC/netclass rules (`Power_Motor`: `0.3 mm` clearance, `0.20 mm` min copper clearance, `0.15 mm` min silkscreen clearance, courtyard checks enabled):

1. **Flyback diode (`D1`):** `original/` models `1N4148` (`MiniMELF` / `SOD-80` at `~150 mA` $I_{F(AV)}$; leaded axial on [`../../original/photos/lower.jpeg`](../../original/photos/lower.jpeg)). [`upgraded/`](../upgraded) upgrades to Vishay `VS-10WQ045FNHM3` (`10 A, 45 V` DPAK Schottky).
2. **Brush-noise capacitor (`C1`):** Unpopulated on the physical original board and labeled `100nF` (`0805` provisional) in the baseline recreation (`0.1µF` silkscreen). [`upgraded/`](../upgraded) populates KEMET `C0805C104K5RACTU` (`0.1 µF, 50 V, 0805` X7R).
3. **Header grid (`J1`–`J4`):** Baseline uses `9.00 × 25.40 mm` (off-grid; `X = 8.00 / 17.00`, `Y = 2.30 / 27.70 mm`). [`upgraded/`](../upgraded) uses `10.16 × 25.40 mm` (`4 × 10` on `2.54 mm` breadboard grid).
4. **Thermal reliefs, silkscreen & copper tracks:** Baseline keeps `14` `F.Cu` tracks inside solid-connected zones with front-side silkscreen only (`PS+`, `PS-`, `0.1uF`, `1N4148`, `SS`, `+`, `-`). [`upgraded/`](../upgraded) removes the redundant tracks, adds thermal reliefs, adds `F.SilkS` refdes, and adds `B.SilkS` polarity labels.

---

## Project Files

| File / Folder | Description |
| :--- | :--- |
| [`R260_Motor_Breakout.kicad_pro`](./R260_Motor_Breakout.kicad_pro) | KiCad 10 project file & DRC/netclass rules (matches [`../upgraded/`](../upgraded) identically) |
| [`R260_Motor_Breakout.kicad_sch`](./R260_Motor_Breakout.kicad_sch) | Schematic (`Rev A`; printable PDF in [`R260_Motor_Breakout_Schematic.pdf`](./R260_Motor_Breakout_Schematic.pdf)) |
| [`R260_Motor_Breakout.kicad_pcb`](./R260_Motor_Breakout.kicad_pcb) | 2-layer PCB baseline layout (`25 × 30 mm`, `1.6 mm` FR-4, split `F.Cu` pours + `14` tracks) |
| [`BOM.csv`](./BOM.csv) | Bill of Materials (same 8-column schema as [`../upgraded/BOM.csv`](../upgraded/BOM.csv)) |
| [`gerbers/`](./gerbers) | Reference baseline Gerbers, drill files, drill maps, job file, and [`R260_Motor_Breakout_Gerbers.zip`](./gerbers/R260_Motor_Breakout_Gerbers.zip) *(reference only — see warnings below)* |
| [`fp-lib-table`](./fp-lib-table) & [`R260_Motor_Breakout.pretty/`](./R260_Motor_Breakout.pretty) | Project footprint library table and provisional `Motor_R260_THT_Provisional` footprint |
| [`../../original/photos/`](../../original/photos) & [`kicad_renders/`](./kicad_renders) | Physical board photos (`lower.jpeg`, `upper.jpeg`) and baseline 2D/3D KiCad renders |

---

## Bill of Materials

See [`BOM.csv`](./BOM.csv) for full fields (matching [`../upgraded/BOM.csv`](../upgraded/BOM.csv) schema):

| Ref | Qty | Value / Part | Package / Footprint | Notes |
| --- | --- | --- | --- | --- |
| `C1` | 1 | `100nF` (`0.1uF` silk) | `Capacitor_SMD:C_0805_2012Metric` | Unpopulated on physical board; `0805` provisional in KiCad baseline |
| `D1` | 1 | `1N4148` | `Diode_SMD:D_MiniMELF` | `~150–200 mA` $I_{F(AV)}$; leaded axial on photo, `MiniMELF` in KiCad baseline (`K` → `PS+`, `A` → `PS-`) |
| `M1` | 1 | `R260` | `R260_Motor_Breakout:Motor_R260_THT_Provisional` | `3–6 V DC` brushed motor (`~20 mm` OD, `18.0 mm` pitch, `1.0 × 2.4 mm` slots provisional) |
| `J1`–`J2` | 2 | `PS+`, `PS-` | `Connector_PinHeader_2.54mm:PinHeader_1x01_P2.54mm_Vertical` | Power supply pins (`9.00 × 25.40 mm` provisional off-grid pitch) |
| `J3`–`J4` | 2 | `NC_SUPPORT_1`, `NC_SUPPORT_2` | `Connector_PinHeader_2.54mm:PinHeader_1x01_P2.54mm_Vertical` | Electrically isolated mechanical support pins |

---

## Safety Limits & Baseline Notes

- **Do not reverse supply polarity or use an H-bridge (when `D1` is fitted):** `D1` sits directly across `PS+` and `PS-` as a unidirectional flyback clamp. Reversing polarity or using a bidirectional H-bridge shorts the supply through `D1`.
- **`1N4148` surge rating unverified:** Small-signal `1N4148` (`~150–200 mA` $I_{F(AV)}$) suitability for motor inductive spikes is unverified until stall current and inductance are measured.
- **Off-grid headers & provisional dimensions:** The `9.00 × 25.40 mm` header pitch does not drop directly into a `2.54 mm` breadboard, and `1.0 × 2.4 mm` motor tab slots, `~20 mm` OD, and `C1`/`D1` pad dimensions are provisional. Prefer [`../upgraded/`](../upgraded) for new builds after a `1:1` paper fit check.
- **Breadboard contact rating (`~2 A`) & spinning shaft hazard:** Avoid pulling stall current through breadboard rows or MCU GPIO pins, and keep clear of the rotating shaft.

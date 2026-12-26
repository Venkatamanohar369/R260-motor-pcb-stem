# R260 Motor Breakout — Original Hardware & Upgrade Notes

KiCad 10 baseline recreation of an **already-existing `25 × 30 mm` R260 brushed DC motor breakout board**, plus its power/EMI and breadboard-grid upgrade in [`upgraded/`](../upgraded). The KiCad baseline files were redrawn on PC to approximate the existing original board, and [`upgraded/`](../upgraded) is an upgrade of that design. The cylindrical R260 motor mounts vertically on the back of the board with four bottom pins: the KiCad baseline uses a `9.00 × 25.40 mm` header spacing (off-grid; does not fit a `2.54 mm` solderless breadboard directly), while the upgraded revision updates the header grid to `10.16 × 25.40 mm` so the pins drop straight into a solderless breadboard.

Original board design: EdgeFX. Redrawn and upgraded in KiCad by Venkata Manohar G. (90% work done by the user; 10% AI used for calculations, improvements, and suggestions).

> **Status Overview**
> - **Original Existing Board (`./`):** Already-existing physical PCB — **printed, tested, and working well** on real hardware (photos in [`photos/`](./photos), KiCad baseline renders in [`kicad_renders/`](./kicad_renders)).
> - **Upgraded Revision ([`../upgraded/`](../upgraded)):** Upgraded directly from that KiCad design. Passes KiCad 10 ERC and DRC (with schematic parity); **not yet fabricated or hardware-tested**, and several mechanical dimensions remain provisional pending a `1:1` printout fit check.

## Original Existing Board vs. Upgraded Layout

| Original Board — Tested, Printed & Working (Front) | Original Board — Tested, Printed & Working (Motor Side) | Upgraded 2D Copper & Silkscreen |
| :---: | :---: | :---: |
| ![Original R260 motor breakout PCB front](./photos/lower.jpeg) | ![Original R260 motor breakout PCB with cylindrical R260 motor mounted on the rear](./photos/upper.jpeg) | ![Upgraded R260 motor breakout F.Cu and F.Silkscreen 2D layout render](../upgraded/R260_Motor_Breakout_F.Cu_combined_top_2d_view.png) |

Directories:
- [`photos/`](./photos) — Photos of the **original board (`lower.jpeg`, `upper.jpeg`), which is printed, tested, and working well** (shows a leaded axial `1N4148` diode on `D1` and unpopulated `0.1uF` pads on `C1`).
- [`kicad_renders/`](./kicad_renders) — 2D/3D renders of the KiCad baseline recreation (models `D1` as `MiniMELF`, `C1` as unpopulated `0805`, and `J1`–`J4` on a `9.00 × 25.40 mm` grid).
- [`../upgraded/`](../upgraded) — Upgraded KiCad 10 project built from that baseline ([schematic](../upgraded/R260_Motor_Breakout.kicad_sch), [schematic PDF](../upgraded/R260_Motor_Breakout_Schematic.pdf), [PCB](../upgraded/R260_Motor_Breakout.kicad_pcb), [project](../upgraded/R260_Motor_Breakout.kicad_pro)), custom libraries, 3D motor model, [`BOM.csv`](../upgraded/BOM.csv), [`gerbers/`](../upgraded/gerbers), and updated renders.

## Design Upgrades Over the Original Board

Keeping the original `25 × 30 mm` outline, `8.0 mm` central cutout, and `6.0 mm` motor pads at `18.0 mm` pitch:

1. **Higher-rated flyback diode (`1N4148` → `VS-10WQ045FNHM3`):** Replaced the small-signal `1N4148` (a leaded axial `1N4148` on the physical board in [`photos/lower.jpeg`](./photos/lower.jpeg), modeled as `MiniMELF` at `about 150 mA` average rectified in the KiCad baseline recreation) with a Vishay `10 A / 45 V` DPAK Schottky rectifier (`Pins 1, 3` Anode → `PS-`; `Pins 2, 4` Cathode tab, marked `K` on silkscreen → `PS+`) so motor inductive spikes do not overstress the clamp diode.
2. **Populated brush-noise capacitor (`C1`, `0.1 µF` `0805` X7R, `50 V`):** Added a KEMET `C0805C104K5RACTU` capacitor across `PS+` and `PS-` (unpopulated in both [`photos/lower.jpeg`](./photos/lower.jpeg) and the KiCad baseline recreation, which modeled `C1` pads as `0805`) to filter high-frequency commutator noise.
3. **Breadboard-compatible header grid (`9.00 × 25.40 mm` → `10.16 × 25.40 mm`):** Re-spaced `J1`–`J4` horizontally from the off-grid `9.00 mm` baseline pitch to `10.16 mm` (`4 × 2.54 mm`) and shifted all four headers down `0.50 mm` in `Y` to clear the DPAK package while keeping the `25.40 mm` (`10 × 2.54 mm`) vertical pitch and keeping all courtyards inside the `25 × 30 mm` outline.
4. **Thermal reliefs, silkscreen & copper cleanup:** Added `0.5 mm`-gap thermal reliefs on headers `J1`–`J4`, capacitor `C1`, and `D1` anode pads `1` and `3` for easier hand soldering while keeping solid copper pours on motor pads `M1` and `D1` cathode tab `4`, added `B.SilkS` polarity marks (`PS+`, `PS-`, `+`, `-`) and `F.SilkS` refdes, and removed `14` redundant tracks embedded inside the copper zones.

## Bill of Materials

Full BOM is in [`../upgraded/BOM.csv`](../upgraded/BOM.csv):

| Ref | Qty | Value / Part | Package / Footprint | Notes |
| --- | --- | --- | --- | --- |
| `C1` | 1 | `0.1µF` (`C0805C104K5RACTU`) | `C_0805_2012Metric` | 50 V X7R decoupling cap across `PS+` / `PS-` |
| `D1` | 1 | `VS-10WQ045FNHM3` | `DPAK_TO-252AA_Vishay_95519` | 10 A, 45 V Schottky flyback diode (`K` → `PS+`, `A` → `PS-`); DNP for H-bridge |
| `M1` | 1 | `R260` | `Motor_R260_THT_Provisional` | 3–6 V DC brushed motor (~20 mm OD; `1.0 x 2.4 mm` slots provisional) |
| `J1`–`J2` | 2 | `PS+`, `PS-` | `PinHeader_1x01_P2.54mm_Vertical` | Power supply pins (`10.16 x 25.40 mm` provisional grid) |
| `J3`–`J4` | 2 | `NC_SUPPORT_1`, `NC_SUPPORT_2` | `PinHeader_1x01_P2.54mm_Vertical` | Electrically isolated mechanical support pins |

## Electrical Limits & Safety Notes

- **Do not reverse supply polarity or use an H-bridge (when `D1` is fitted):** `D1` sits directly across `PS+` and `PS-` as a flyback clamp, not reverse-battery protection. Reverse voltage or bipolar H-bridge switching will forward-bias `D1` and short the supply. For bidirectional H-bridge control, mark `D1` as DNP.
- **Breadboard contact rating (`~2 A`):** Standard solderless breadboards are typically rated around `2 A`. Motor stall current is not yet measured; avoid pulling heavy continuous or stall current through breadboard contacts or microcontroller GPIO pins.
- **Mechanical rotation hazard:** Keep fingers, hair, and loose clothing clear of the spinning motor shaft when powered.
- **Provisional dimensions to verify before ordering:** The `~20 mm` circular motor OD, `~37–38 mm` overall length, `10.16 x 25.40 mm` header spacing, and `1.0 x 2.4 mm` motor tab slots should be confirmed against a `1:1` printout and physical hardware test.

# R260 Motor Breakout

KiCad 10 digital recreation of an **already-existing 25 x 30 mm R260 brushed DC motor breakout board** and its power/EMI upgrade, **primarily used by kids** for 3–6 V STEM kits, science projects, and breadboard prototyping. We designed the KiCad files on PC to match the existing original board, and [`upgraded(main file)/`](<../upgraded(main file)>) is an upgrade of that file. The cylindrical R260 motor mounts vertically on the back of the board so the four bottom pins drop straight into a solderless breadboard without loose wires.

> **Status Overview**
> - **Original Existing Board (`original/`):** Already-existing physical PCB — **tested, printed, and working well** on real hardware (see photos in [`original/photos/`](./original/photos)), recreated into KiCad baseline renders in [`original/kicad_renders/`](./original/kicad_renders).
> - **Upgraded Revision (`../upgraded(main file)/`):** Upgraded directly from that KiCad file. KiCad 10 ERC and DRC pass with 0 errors and 0 warnings. The upgraded layout has **not** been fabricated or hardware-tested yet, and several mechanical dimensions remain provisional pending a 1:1 printout fit check.

## Original Existing Board vs. Upgraded Layout

| Original Board — Tested, Printed & Working (Front) | Original Board — Tested, Printed & Working (Motor Side) | Upgraded 2D Copper & Silkscreen |
| :---: | :---: | :---: |
| ![Original R260 motor breakout PCB front showing 1N4148 diode and unpopulated 0.1µF pads](./original/photos/lower.jpeg) | ![Original R260 motor breakout PCB with cylindrical R260 motor mounted on the rear](./original/photos/upper.jpeg) | ![Upgraded R260 motor breakout F.Cu and F.Silkscreen 2D layout render](<../upgraded(main file)/R260_Motor_Breakout_F.Cu_combined_top_2d_view.png>) |

Folders in this repository:
- [`original/photos/`](./original/photos) — Photos of the **original board (`lower.jpeg`, `upper.jpeg`), which is printed, tested, and working well**.
- [`original/kicad_renders/`](./original/kicad_renders) — 2D/3D renders of the KiCad baseline file recreated from the original `1N4148` board.
- [`upgraded(main file)/`](<../upgraded(main file)>) — Upgraded KiCad 10 project built from that baseline ([schematic](<../upgraded(main file)/R260_Motor_Breakout.kicad_sch>), [schematic PDF](<../upgraded(main file)/R260_Motor_Breakout_Schematic.pdf>), [PCB](<../upgraded(main file)/R260_Motor_Breakout.kicad_pcb>), [project](<../upgraded(main file)/R260_Motor_Breakout.kicad_pro>)), custom libraries, 3D motor model, [`BOM.csv`](<../upgraded(main file)/BOM.csv>), [`gerbers/`](<../upgraded(main file)/gerbers>), and updated renders.

## Design Upgrades Over the Original Board

Keeping the original 25 x 30 mm outline, 8.0 mm central cutout, 6.0 mm motor pads at 18.0 mm pitch, and 4-pin bottom footprint:

1. **Higher-rated flyback diode (`1N4148` → `VS-10WQ045FNHM3`):** Replaced the small-signal `1N4148` with a Vishay `10 A / 45 V` DPAK Schottky rectifier (`Pins 1, 3` Anode → `PS-`; `Pins 2, 4` Cathode tab, marked `K` on silkscreen → `PS+`) so motor inductive spikes do not overstress the clamp diode.
2. **Populated brush-noise capacitor (`C1`, `0.1µF` 0805 X7R, 50 V):** Added a KEMET `C0805C104K5RACTU` capacitor across `PS+` and `PS-` (left unpopulated on the original board) to filter high-frequency commutator noise.
3. **Thermal reliefs & copper cleanup:** Added 0.5 mm-gap thermal reliefs on headers `J1`–`J4` and capacitor `C1` for easier hand soldering while keeping solid copper pours on motor pads `M1` and diode `D1` for current and heat spreading. Shifted `J1`–`J4` down 0.75 mm to clear the DPAK package and removed 14 redundant tracks embedded inside the copper zones.

## Pros & Cons (Original vs. Upgraded)

| Aspect | Original Board (`original/`) | Upgraded Revision (`upgraded(main file)/`) |
| --- | --- | --- |
| **Hardware Proof** | **Pro:** Printed, tested, and working well in real use. | **Con:** ERC/DRC clean, but not yet fabricated or tested physically. |
| **Flyback Protection** | **Con:** Uses a small `1N4148` (~200–300 mA avg), easy to stress on heavy stalls. | **Pro:** `VS-10WQ045FNHM3` (`10 A / 45 V`) handles heavy inductive kicks safely. |
| **EMI Filtering** | **Con:** `0.1µF` cap pads left empty on the original board. | **Pro:** Populated `0.1µF` X7R cap reduces brush noise on breadboard rails. |
| **H-Bridge / Reverse Polarity** | **Con:** Same rail-clamp wiring — reversing polarity shorts `D1`. | **Con:** Still unidirectional only when `D1` is populated (mark `D1` DNP for H-bridge). |
| **Kid-Friendly Use** | **Pro:** Plugs straight into a breadboard at safe 3–6 V DC; no loose wires. | **Pro:** Adds thermal reliefs for easier soldering; **Con:** Exposed PCB/shaft still requires normal kid supervision. |

## Bill of Materials

Full BOM is in [`upgraded(main file)/BOM.csv`](<../upgraded(main file)/BOM.csv>):

| Ref | Qty | Value / Part | Package / Footprint | Notes |
| --- | --- | --- | --- | --- |
| `C1` | 1 | `0.1µF` (`C0805C104K5RACTU`) | `C_0805_2012Metric` | 50 V X7R decoupling cap across `PS+` / `PS-` |
| `D1` | 1 | `VS-10WQ045FNHM3` | `DPAK_TO-252AA_Vishay_95519` | 10 A, 45 V Schottky flyback diode (`K` → `PS+`, `A` → `PS-`); DNP for H-bridge |
| `M1` | 1 | `R260` | `Motor_R260_THT_Provisional` | 3–6 V DC brushed motor (~20 mm OD; `1.0 x 2.4 mm` slots provisional) |
| `J1`–`J2` | 2 | `PS+`, `PS-` | `PinHeader_1x01_P2.54mm_Vertical` | Power supply pins (`10.16 x 25.40 mm` provisional grid) |
| `J3`–`J4` | 2 | `NC_SUPPORT_1`, `NC_SUPPORT_2` | `PinHeader_1x01_P2.54mm_Vertical` | Electrically isolated mechanical support pins |

## Electrical Limits & Kid-Safety Notes

- **Kid supervision & soldering:** Have an adult solder the SMD components and header pins. Keep fingers, hair, and loose clothing clear of the spinning motor shaft when powered.
- **Do not reverse supply polarity or use an H-bridge (when `D1` is fitted):** `D1` sits directly across `PS+` and `PS-` as a flyback clamp, not reverse-battery protection. Reverse voltage or bipolar H-bridge switching will forward-bias `D1` and short the supply. For bidirectional H-bridge control, mark `D1` as DNP.
- **Breadboard contact rating (~2 A):** Standard solderless breadboards are typically rated around 2 A. Motor stall current is not yet measured; avoid pulling heavy continuous or stall current through breadboard contacts or microcontroller GPIO pins.
- **Provisional dimensions to verify before ordering:** The `~20 mm` circular motor OD, `~37–38 mm` overall length, `10.16 x 25.40 mm` header spacing, and `1.0 x 2.4 mm` motor tab slots should be confirmed against a 1:1 printout and physical hardware test.

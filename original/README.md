# R260 Motor Breakout — Original Baseline (`Rev A`, Altium Designer)

Altium Designer baseline recreation (`Rev A`) of the **already-existing `25 × 30 mm` R260 brushed DC motor (`3–6 V DC`) breakout board**, maintained alongside the upgraded revision in [`../upgraded/`](../upgraded). The cylindrical R260 motor mounts vertically on the back with four bottom pins on a provisional off-grid pitch (`9.00 × 25.40 mm`; the upgraded revision updates this to `10.16 × 25.40 mm` for direct breadboard fit).

Original board design: EdgeFX. Redrawn and migrated to Altium Designer by Venkata Manohar G. (90% work done by the user; 10% AI used for calculations, improvements, and suggestions).

> **Status Overview**
> - **Physical Original Board ([`photos/`](./photos)):** Already-existing physical PCB — **printed, tested, and working well** on real hardware (shows a leaded axial `1N4148` diode on `D1` and unpopulated `0.1µF` pads on `C1`).
> - **Altium Designer Baseline (`./`, `Rev A`):** Native Altium Designer reference project (`.PrjPcb`, `.SchDoc`, `.PcbDoc`, `.SchLib`, `.PcbLib`). **Reference baseline only — not recommended for ordering** (uses off-grid headers, provisional mechanical dimensions, and a small-signal `1N4148`).

---

## Original Board Photos & Altium Renders

| Original Board — Tested, Printed & Working (Front) | Original Board — Tested, Printed & Working (Motor Side) |
| :---: | :---: |
| ![Original R260 motor breakout PCB front](./photos/lower.jpeg) | ![Original R260 motor breakout PCB with cylindrical R260 motor mounted on the rear](./photos/upper.jpeg) |

| Altium 2D Layout (`Rev A`) | Altium 3D Render (`Rev A`) |
| :---: | :---: |
| ![Original baseline Altium 2D layout](./images/2dlayout.png) | ![Original baseline Altium 3D render](./images/3dlayout.png) |

---

## Key Differences vs. Upgraded Revision (`Rev C`)

Both revisions share the `25 × 30 mm` outline, `8.0 mm` central cutout, and `6.0 mm` motor pads at `18.0 mm` pitch:

1. **Flyback diode (`D1`):** Models `1N4148` (`MiniMELF`, `~150–200 mA` average rectified; leaded axial on [`photos/lower.jpeg`](./photos/lower.jpeg)). [`upgraded/`](../upgraded) upgrades to Vishay `VS-10WQ045FNHM3` (`10 A, 45 V` DPAK Schottky).
2. **Brush-noise capacitor (`C1`):** Unpopulated on the physical original board and labeled `0.1uF` (`0805` provisional) in the baseline. [`upgraded/`](../upgraded) populates KEMET `C0805C104K5RACTU` (`0.1 µF, 50 V, 0805` X7R).
3. **Header grid (`J1`–`J4`):** Baseline uses provisional off-grid spacing (`9.00 × 25.40 mm`). [`upgraded/`](../upgraded) aligns headers to `10.16 × 25.40 mm` (`4 × 10` on `2.54 mm` breadboard grid).
4. **Thermal reliefs & silkscreen:** Baseline uses solid pours and minimal silkscreen labels (`PS+`, `PS-`, `0.1uF`, `1N4148`, `SS`, `+`, `-`). [`upgraded/`](../upgraded) adds thermal reliefs on header/capacitor/anode pads and explicit component reference designators (`J1`–`J4`, `C1`, `D1`).

---

## Project Files

| File / Folder | Description |
| :--- | :--- |
| [`R260_Motor_Breakout.PrjPcb`](./R260_Motor_Breakout.PrjPcb) | Altium Designer project file |
| [`R260_Motor_Breakout.PrjPcbStructure`](./R260_Motor_Breakout.PrjPcbStructure) | Altium Designer document hierarchy metadata |
| [`R260_Motor_Breakout.SchDoc`](./R260_Motor_Breakout.SchDoc) | Schematic document (`Rev A`) |
| [`R260_Motor_Breakout.PcbDoc`](./R260_Motor_Breakout.PcbDoc) | 2-layer PCB layout (`25 × 30 mm`) |
| [`R260_Motor_Breakout.SchLib`](./R260_Motor_Breakout.SchLib) | Project schematic symbol library |
| [`R260_Motor_Breakout.PcbLib`](./R260_Motor_Breakout.PcbLib) | Project PCB footprint library |
| [`images/`](./images) | Altium Designer 2D (`2dlayout.png`) and 3D (`3dlayout.png`) renders |
| [`photos/`](./photos) | Physical original board photos (`lower.jpeg`, `upper.jpeg`) |

---

## Safety Limits & Baseline Notes

- **Do not reverse supply polarity or use an H-bridge (when `D1` is fitted):** `D1` sits directly across `PS+` and `PS-` as a unidirectional flyback clamp. Reversing polarity or using a bidirectional H-bridge shorts the supply through `D1`.
- **`1N4148` surge rating unverified:** Small-signal `1N4148` (`~150–200 mA` average rectified) suitability for motor inductive spikes is unverified until stall current and inductance are measured.
- **Off-grid headers & provisional dimensions:** The provisional off-grid header pitch does not drop directly into a `2.54 mm` breadboard, and `1.0 × 2.4 mm` motor tab slots, `~20 mm` OD, and `C1`/`D1` pad dimensions are provisional. Prefer [`../upgraded/`](../upgraded) for new builds after running Altium DRC and a `1:1` paper fit check.
- **Breadboard contact rating (`~2 A`) & spinning shaft hazard:** Avoid pulling stall current through breadboard rows or MCU GPIO pins, and keep clear of the rotating shaft.

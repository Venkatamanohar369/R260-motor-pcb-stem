# R260 Motor Breakout — Upgraded Revision (`Rev C`, Altium Designer)

Primary **Altium Designer** project for the upgraded `25 × 30 mm`, 2-layer **R260 brushed DC motor (`3–6 V DC`)** breakout board, built from the [`../original/`](../original) baseline. The cylindrical R260 motor mounts vertically on the back, while the four bottom header pins (`10.16 × 25.40 mm` grid) are arranged for a standard `2.54 mm` solderless breadboard.

Original board design: EdgeFX. Redrawn, migrated, and upgraded in Altium Designer by Venkata Manohar G. (90% work done by the user; 10% AI used for calculations, improvements, and suggestions).

> **Status Overview**
> - **ECAD Platform:** Active native **Altium Designer** project (`.PrjPcb`, `.SchDoc`, `.PcbDoc`, `.SchLib`, `.PcbLib`).
> - **Hardware & Export Status:** **Not yet fabricated or tested on physical hardware.** Fabrication outputs (Gerbers, NC drill, BOM) have not yet been exported from Altium — run ERC/DRC in Altium Designer and verify mechanical fit before ordering.

---

## Altium Designer Renders

| 3D Board View (`Rev C` — `D1`, `C1`, `J1`–`J4`) | 2D Copper & Silkscreen Layout (`Rev C`) |
| :---: | :---: |
| ![Upgraded R260 motor breakout Altium 3D view](./images/3dlayout.png) | ![Upgraded R260 motor breakout Altium 2D layout](./images/2dlayout.png) |

---

## Key Upgrades Over the Original Baseline

Preserving the `25 × 30 mm` outline, `8.0 mm` central cutout, and `6.0 mm` motor pads at `18.0 mm` pitch:

1. **10 A Schottky flyback diode (`D1`):** Replaced the `1N4148` (leaded axial in [`../original/photos/lower.jpeg`](../original/photos/lower.jpeg), `MiniMELF` in the baseline) with a Vishay [`VS-10WQ045FNHM3`](https://www.vishay.com/docs/94737/vs10wq045f.pdf) (`10 A, 45 V` DPAK TO-252AA, marked `10WQ045` on silkscreen; Pins `1, 3` Anode → `PS-`, Pins `2, 4` Cathode tab `K` → `PS+`).
2. **Populated brush-noise capacitor (`C1`):** Populated KEMET `C0805C104K5RACTU` (`0.1 µF, 50 V, 0805` X7R) across `PS+` and `PS-` (unpopulated on the original board).
3. **Breadboard-compatible header grid (`J1`–`J4`):** Aligned horizontally to `10.16 mm` (`4 × 2.54 mm`) and vertically to `25.40 mm` (`10 × 2.54 mm`) so all components fit within the `25 × 30 mm` board outline.
4. **Thermal reliefs & silkscreen:** Thermal reliefs on `J1`–`J4`, `C1`, and `D1` anode pads with solid copper on the `D1` cathode tab (`4 PS+`), plus updated component reference designators (`J1`–`J4`, `C1`, `D1`) alongside `PS+`, `PS-`, `0.1uF`, `10WQ045`, `+`, `-`, and `SS`.

---

## Project Files

| File / Folder | Description |
| :--- | :--- |
| [`R260_Motor_Breakout.PrjPcb`](./R260_Motor_Breakout.PrjPcb) | Altium Designer project file |
| [`R260_Motor_Breakout.PrjPcbStructure`](./R260_Motor_Breakout.PrjPcbStructure) | Altium Designer document hierarchy metadata |
| [`R260_Motor_Breakout.SchDoc`](./R260_Motor_Breakout.SchDoc) | Schematic document (`Rev C`) |
| [`R260_Motor_Breakout.PcbDoc`](./R260_Motor_Breakout.PcbDoc) | 2-layer PCB layout (`25 × 30 mm`) |
| [`R260_Motor_Breakout.SchLib`](./R260_Motor_Breakout.SchLib) | Project schematic symbol library |
| [`R260_Motor_Breakout.PcbLib`](./R260_Motor_Breakout.PcbLib) | Project PCB footprint library |
| [`images/`](./images) | Altium Designer 2D (`2dlayout.png`) and 3D (`3dlayout.png`) renders |

---

## Component Summary

*(Reference summary; generate the final production BOM directly from Altium Designer before ordering.)*

| Ref | Qty | Value / MPN | Package | Notes |
| --- | --- | --- | --- | --- |
| `C1` | 1 | `0.1µF` (`C0805C104K5RACTU`) | `0805` SMD | `50 V` X7R decoupling capacitor across `PS+` / `PS-` |
| `D1` | 1 | `VS-10WQ045FNHM3` | `DPAK` (`TO-252AA`) | `10 A, 45 V` Schottky flyback diode (`K` → `PS+`, `A` → `PS-`); DNP for H-bridge |
| `M1` | 1 | `R260` | Slotted THT (provisional) | `3–6 V DC` brushed motor (`~20 mm` OD, `18.0 mm` pitch, `1.0 × 2.4 mm` slots provisional) |
| `J1`–`J2` | 2 | `PS+`, `PS-` | `1×1` `2.54 mm` Pin Header | Power supply pins (`10.16 × 25.40 mm` grid) |
| `J3`–`J4` | 2 | `NC_SUPPORT_1`, `NC_SUPPORT_2` | `1×1` `2.54 mm` Pin Header | Electrically isolated mechanical support pins |

---

## Safety Limits & Pre-Fabrication Checks

- **Fixed polarity only (with `D1` populated):** `D1` is reverse-biased across `PS+`/`PS-`. Reversing supply polarity or using an H-bridge shorts the supply through `D1` (omit `D1` / mark DNP for bidirectional control).
- **Mandatory assembly order (`C1`/`D1` → `J1`–`J4` → `M1`):** `J1`–`J4` sit close to the `~20 mm` motor housing, so mounting `M1` first blocks soldering-iron access to the header pins. Solder `C1` and `D1` first, then `J1`–`J4`, and mount `M1` last.
- **`D1` height & breadboard seating:** `VS-10WQ045FNHM3` height is `2.18–2.39 mm` (`~2.5 mm` with solder), nearly flush with standard `2.54 mm` header standoffs. Trim protruding `M1` tabs `< 2.0 mm` and verify seating on a physical breadboard.
- **Unverified motor fit, stall current & pre-fab export:** Confirm `~20 mm` motor OD, `8.0 mm` central cutout, `18.0 mm` pitch, and `1.0 × 2.4 mm` slots with a `1:1` printout; measure motor stall current against the `~2 A` breadboard contact rating; verify silkscreen/header-side orientation in Altium Designer (note the 3D render shows headers on the top side while the 2D view shows stacked `+`/`-` labels); and run Altium ERC/DRC before exporting Gerbers, drill files, and BOM.

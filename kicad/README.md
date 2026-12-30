<div align="center">

# R260 Motor Breakout — Previous KiCad 10 Archive

**Archived pre-migration KiCad 10 design files (`Rev A` baseline and `Rev C` upgraded revision), preserved for reference after shifting active development to Altium Designer.**

<p>
  <img src="https://img.shields.io/badge/Status-Archived_Previous_Work-64748B" alt="Archived Previous Work" />
  <img src="https://img.shields.io/badge/KiCad_10-2_Layer_FR--4-314CB0?logo=kicad&amp;logoColor=white" alt="KiCad 10 2-Layer FR-4" />
  <img src="https://img.shields.io/badge/Active_Project-Altium_Designer-A5915F?logo=altiumdesigner&amp;logoColor=white" alt="Active Project Altium Designer" />
</p>

<p>
  <a href="../"><strong>Active Altium Project (Root)</strong></a> ·
  <a href="./upgraded"><strong>KiCad Upgraded (Rev C)</strong></a> ·
  <a href="./original"><strong>KiCad Original (Rev A)</strong></a> ·
  <a href="./CONNECTIONS.md"><strong>Connections Reference</strong></a>
</p>

</div>

---

> **Transition Note:** Active development of the R260 brushed DC motor breakout board has moved to **Altium Designer** (the industry-standard ECAD platform) at the repository root ([`../upgraded/`](../upgraded) and [`../original/`](../original)). Everything inside `kicad/` is preserved **as previous KiCad 10 work** for historical continuity, reference manufacturing packages, and design traceability.

## Archive Renders

| KiCad 10 Upgraded (`Rev C`, Front 3D) | KiCad 10 Original Baseline (`Rev A`, Front 3D) |
| :---: | :---: |
| ![Archived KiCad 10 upgraded 3D render](./upgraded/R260_Motor_Breakout_F.Cu_top_3d_view.png) | ![Archived KiCad 10 original baseline 3D render](./original/kicad_renders/R260_Motor_Breakout_F.Cu_top_3d_view.png) |

---

## Archive Contents

| Path | Description |
| :--- | :--- |
| [`upgraded/`](./upgraded) | Previous **KiCad 10 (`Rev C`)** project ([`README.md`](./upgraded/README.md), `.kicad_pro`, `.kicad_sch`, `.kicad_pcb`, `.kicad_sym`, `.pretty/`, `BOM.csv`, schematic PDF, [`gerbers/`](./upgraded/gerbers), and 2D/3D renders). Passed KiCad 10 ERC/DRC (`0` errors, `0` warnings); not fabricated or tested on hardware. |
| [`original/`](./original) | Previous **KiCad 10 (`Rev A`)** baseline recreation ([`README.md`](./original/README.md), `.kicad_pro`, `.kicad_sch`, `.kicad_pcb`, `.pretty/`, `BOM.csv`, schematic PDF, reference [`gerbers/`](./original/gerbers), and [`kicad_renders/`](./original/kicad_renders)). Physical board photos remain at [`../original/photos/`](../original/photos). |
| [`CONNECTIONS.md`](./CONNECTIONS.md) | Pin-to-pin net table, exact coordinates, and assembly suggestions for the archived KiCad 10 `Rev C` layout. |

## Quick Summary (Archived KiCad 10 Revisions)

| Feature | [`original/`](./original) (`Rev A`) | [`upgraded/`](./upgraded) (`Rev C`) |
| :--- | :--- | :--- |
| **Outline & Motor Pads** | `25 × 30 mm`, `8.0 mm` cutout, `18.0 mm` pitch | Preserved |
| **Header Grid (`J1`–`J4`)** | `9.00 × 25.40 mm` (off-grid provisional) | `10.16 × 25.40 mm` (`4 × 10` breadboard grid) |
| **Flyback Diode (`D1`)** | `1N4148` `MiniMELF` (axial in hardware photo) | Vishay `VS-10WQ045FNHM3` (`10 A, 45 V` DPAK Schottky) |
| **EMI Capacitor (`C1`)** | `100nF` (`0805` provisional, unpopulated on real board) | KEMET `C0805C104K5RACTU` (`0.1 µF, 50 V, 0805` X7R) |
| **Verification Status** | ERC/DRC clean in KiCad 10 (reference baseline only) | ERC/DRC clean in KiCad 10 (unfabricated / untested) |

## Credits
Original board design: EdgeFX. Redrawn and upgraded in KiCad 10 (prior to migrating to Altium Designer) by Venkata Manohar G. (90% work done by the user; 10% AI used for calculations, improvements, and suggestions).

---
*Looking for the current active design? Return to the [main Altium Designer README](../README.md).*

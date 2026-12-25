# R260 Motor Breakout

KiCad 10 reverse-engineering and upgrade of an **EdgeFX R260 brushed DC motor breakout board** (`25 x 30 mm`), designed to stand upright on a solderless breadboard with the circular R260 motor mounted on the back.

> **Status:** Design complete in KiCad (`0` ERC / `0` DRC errors). **NOT fabricated or hardware tested.**

---

## Folder Contents

- [`original/`](./original) — Photographs of the original EdgeFX donor PCB ([`photos/`](./original/photos)) and KiCad 2D/3D renders of the original `1N4148` reconstruction ([`kicad_renders/`](./original/kicad_renders)).
- [`upgraded(main file)/`](<../upgraded(main file)>) (at repository root) — Upgraded KiCad 10 project ([`.kicad_pro`](<../upgraded(main file)/R260_Motor_Breakout.kicad_pro>), [`.kicad_sch`](<../upgraded(main file)/R260_Motor_Breakout.kicad_sch>), [`.kicad_pcb`](<../upgraded(main file)/R260_Motor_Breakout.kicad_pcb>)), local symbol/footprint libraries & 3D model, matching [`BOM.csv`](<../upgraded(main file)/BOM.csv>), and 2D/3D renders.

---

## What Was Reverse-Engineered & Upgraded

Starting from photos and physical measurements of the **EdgeFX** board (keeping its `25 x 30 mm` outline, `8.0 mm` central cutout, `6.0 mm` motor pads at `18.0 mm` pitch, and four 1-pin bottom headers):

1. **Upgraded Flyback Diode (`1N4148` → `VS-10WQ045FNHM3`):** Replaced the small `1N4148` (only rated for a few hundred mA) with a `10 A / 45 V` DPAK Schottky rectifier (`Pins 1, 3` Anode → `PS-`; `Pins 2, 4` Cathode tab, marked `K` on silkscreen → `PS+`) so motor inductive spikes will not overload the diode.
2. **Fitted Decoupling Capacitor (`C1`, `0.1 uF` `0805` X7R `50 V`):** Populated across `PS+` and `PS-` (empty pads on the donor sample) to suppress high-frequency brush noise.
3. **Thermal Reliefs & Copper Cleanup:** Added `0.5 mm`-gap thermal reliefs on `J1-J4` and `C1` for easier soldering while keeping solid copper on `M1` and `D1` for current/heat flow, shifted `J1-J4` down `0.75 mm` to clear `D1`, and removed `14` redundant embedded tracks.

*AI tools were used to help review, verify, and edit the KiCad layout and documentation.*

---

## Important Limits, Provisional Dimensions & Warnings

- **Breadboard Current Limit (~2 A):** Standard solderless breadboards are rated for about `2 A`. Motor stall current is unmeasured; do not push heavy continuous motor current through breadboard spring contacts or MCU GPIO pins.
- **Do Not Reverse Supply Polarity:** `D1` is a flyback clamp across `PS+` and `PS-`, not reverse-battery protection. Reversing polarity (or driving with a reversing H-bridge while `D1` is populated) shorts the supply.
- **Provisional Dimensions:** User estimates (`~20 mm` circular motor OD, `~37-38 mm` overall length, `25 x 30 mm` board, `8.0 mm` cutout, `6.0 mm` pads) and provisional defaults (`10.16 x 25.40 mm` header grid and `1.0 x 2.4 mm` tab slots) are pending `1:1` printout and hardware testing.

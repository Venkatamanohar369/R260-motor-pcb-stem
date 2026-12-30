# R260 Motor Breakout — Upgraded Revision (`Rev C`, KiCad 10 Archive)

> **Archived Previous Work:** Active development has shifted to **Altium Designer** at the repository root ([`../../upgraded/`](../../upgraded) and [`../../original/`](../../original)). See [`../README.md`](../README.md) for the KiCad 10 archive overview.

Archived **KiCad 10** project for the upgraded `25 × 30 mm`, 2-layer **R260 brushed DC motor (`3–6 V DC`)** breakout board, built from the [`../original/`](../original) baseline recreation. The cylindrical R260 motor mounts vertically on the back (`B.Cu`), while the four bottom header pins (`10.16 × 25.40 mm` grid) plug straight into a standard `2.54 mm` solderless breadboard.

Original board design: EdgeFX. Redrawn and upgraded in KiCad by Venkata Manohar G. (90% work done by the user; 10% AI used for calculations, improvements, and suggestions).

> **Status Overview**
> - **KiCad 10 ERC & DRC:** Passes `0` errors, `0` warnings (with schematic parity, tightened `0.20 mm` copper / `0.15 mm` silkscreen clearance rules, and courtyard checks enabled in [`.kicad_pro`](./R260_Motor_Breakout.kicad_pro) — shared identically with [`../original/`](../original)).
> - **Hardware Status:** **Not yet fabricated or tested on physical hardware** — mechanical fit and motor stall current remain unverified pending a `1:1` printout and hardware test.

---

## PCB Renders (Top, Motor Side & 2D Layers)

| Front 3D View (`F.Cu` — `D1`, `C1`, `J1`–`J4`) | Rear 3D View (`B.Cu` — R260 Motor Side) |
| :---: | :---: |
| ![Upgraded R260 motor breakout front 3D view](./R260_Motor_Breakout_F.Cu_top_3d_view.png) | ![Upgraded R260 motor breakout rear motor-side 3D view](./R260_Motor_Breakout_B.Cu_motor_3d_view.png) |

| 2D Top Copper & Silkscreen (`F.Cu` + `F.SilkS`) | 2D Solder Mask & Silkscreen (`F.Mask` + `F.SilkS`) |
| :---: | :---: |
| ![Upgraded R260 motor breakout F.Cu and F.Silkscreen 2D view](./R260_Motor_Breakout_F.Cu_combined_top_2d_view.png) | ![Upgraded R260 motor breakout F.Mask and F.Silkscreen 2D view](./R260_Motor_Breakout_F.Mask_F.SilkS_2d_view.png) |

---

## Key Upgrades Over the Original / Baseline

Preserving the `25 × 30 mm` outline, `8.0 mm` central cutout, and `6.0 mm` motor pads at `18.0 mm` pitch:

1. **10 A Schottky flyback diode (`D1`):** Replaced the `1N4148` (leaded axial in [`../../original/photos/lower.jpeg`](../../original/photos/lower.jpeg), `MiniMELF` at `about 150 mA` $I_{F(AV)}$ in the KiCad baseline) with a Vishay [`VS-10WQ045FNHM3`](https://www.vishay.com/docs/94737/vs10wq045f.pdf) (`10 A, 45 V` DPAK TO-252AA; Pins `1, 3` Anode → `PS-`, Pins `2, 4` Cathode tab `K` → `PS+`).
2. **Populated brush-noise capacitor (`C1`):** Populated KEMET `C0805C104K5RACTU` (`0.1 µF, 50 V, 0805` X7R) across `PS+` and `PS-` (unpopulated in the original photo and KiCad baseline).
3. **Breadboard-compatible header grid (`9.00 × 25.40 mm` → `10.16 × 25.40 mm`):** Re-spaced `J1`–`J4` horizontally from the off-grid `9.00 mm` baseline pitch to `10.16 mm` (`4 × 2.54 mm`) and shifted them `0.50 mm` down in `Y` so `D1` clears both `M1` and `J3` while keeping all courtyards inside the `25 × 30 mm` outline and preserving the `25.40 mm` (`10 × 2.54 mm`) vertical pitch.
4. **Thermal reliefs, silkscreen & pour cleanup:** Added `0.5 mm`-gap thermal reliefs on `J1`–`J4`, `C1`, and `D1` anode pads `1` and `3` while keeping solid copper pours on `M1` and `D1` cathode tab `4`; added back-side (`B.SilkS`) polarity labels (`PS+`, `PS-`, `+`, `-`) visible when plugged into a breadboard plus `F.SilkS` refdes (`J1`–`J4`, `C1`, `D1`); and removed `14` redundant tracks inside the `F.Cu` zones.

---

## Project Files

| File / Folder | Description |
| :--- | :--- |
| [`R260_Motor_Breakout.kicad_pro`](./R260_Motor_Breakout.kicad_pro) | KiCad 10 project file and DRC/netclass rules (`Power_Motor`: `0.3 mm` clearance) |
| [`R260_Motor_Breakout.kicad_sch`](./R260_Motor_Breakout.kicad_sch) | Schematic (`Rev C`; printable PDF in [`R260_Motor_Breakout_Schematic.pdf`](./R260_Motor_Breakout_Schematic.pdf)) |
| [`R260_Motor_Breakout.kicad_pcb`](./R260_Motor_Breakout.kicad_pcb) | 2-layer PCB layout (`25 × 30 mm`, `1.6 mm` FR-4, split `F.Cu` pours) |
| [`BOM.csv`](./BOM.csv) | Full Bill of Materials with MPNs and datasheet links |
| [`gerbers/`](./gerbers) | Fabrication Gerbers, drill files, job file, and [`R260_Motor_Breakout_Gerbers.zip`](./gerbers/R260_Motor_Breakout_Gerbers.zip) |
| [`R260_Motor_Breakout.kicad_sym`](./R260_Motor_Breakout.kicad_sym) & [`R260_Motor_Breakout.pretty/`](./R260_Motor_Breakout.pretty) | Custom project symbol, DPAK & provisional R260 footprints, and provisional `.wrl` 3D motor model |
| [`../CONNECTIONS.md`](../CONNECTIONS.md) | Pin-to-pin net table, coordinates, and assembly suggestions |

---

## Bill of Materials

See [`BOM.csv`](./BOM.csv) for full fields:

| Ref | Qty | Value / MPN | Package / Footprint | Notes |
| --- | --- | --- | --- | --- |
| `C1` | 1 | `0.1µF` (`C0805C104K5RACTU`) | `Capacitor_SMD:C_0805_2012Metric` | 50 V X7R decoupling capacitor across `PS+` / `PS-` |
| `D1` | 1 | `VS-10WQ045FNHM3` | `R260_Motor_Breakout:DPAK_TO-252AA_Vishay_95519` | 10 A, 45 V Schottky flyback diode (`K` → `PS+`, `A` → `PS-`); DNP for H-bridge |
| `M1` | 1 | `R260` | `R260_Motor_Breakout:Motor_R260_THT_Provisional` | 3–6 V DC brushed motor (`~20 mm` OD, `18.0 mm` pitch, `1.0 × 2.4 mm` slots provisional) |
| `J1`–`J2` | 2 | `PS+`, `PS-` | `Connector_PinHeader_2.54mm:PinHeader_1x01_P2.54mm_Vertical` | Power supply pins (`10.16 × 25.40 mm` grid) |
| `J3`–`J4` | 2 | `NC_SUPPORT_1`, `NC_SUPPORT_2` | `Connector_PinHeader_2.54mm:PinHeader_1x01_P2.54mm_Vertical` | Electrically isolated mechanical support pins |

---

## Safety Limits & Remaining Hardware Checks

- **Fixed polarity only (with `D1` populated):** `D1` is reverse-biased across `PS+`/`PS-`. Reversing supply polarity or using an H-bridge shorts the supply through `D1` (omit `D1` / mark DNP for bidirectional control).
- **Mandatory assembly order (`C1`/`D1` → `J1`–`J4` → `M1`):** `J1`–`J4` pads on `B.Cu` sit `1.35–2.35 mm` outside a `~20 mm` motor housing, so `M1` blocks iron access to `J1`–`J4` once mounted. Solder `C1` and `D1` on `F.Cu` first, then `J1`–`J4` on `B.Cu`, then `M1`.
- **`D1` height & breadboard seating:** `VS-10WQ045FNHM3` height is `2.18–2.39 mm` (`~2.5 mm` with solder), nearly flush with standard `2.54 mm` header standoffs (`~2.54 mm`). Trim protruding `M1` tabs `< 2.0 mm` on `F.Cu` and verify seating on a physical breadboard.
- **Unverified motor fit & stall current:** Confirm `~20 mm` motor OD, `8.0 mm` central cutout, `18.0 mm` pitch, and `1.0 × 2.4 mm` slots with a `1:1` printout, and measure motor stall current against the `~2 A` breadboard contact rating before continuous use.

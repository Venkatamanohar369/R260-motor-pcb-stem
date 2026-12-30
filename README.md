<div align="center">

# R260 Brushed DC Motor Breakout (Altium Designer)

**Compact `25 × 30 mm`, 2-layer Altium Designer breakout PCB for an R260 cylindrical brushed DC motor (`3–6 V DC`), with the motor mounted vertically on the back and four bottom pins arranged on a `10.16 × 25.40 mm` grid (upgraded revision) for a solderless breadboard.**

<p>
  <img src="https://img.shields.io/badge/Altium_Designer-2_Layer_FR--4-A5915F?logo=altiumdesigner&amp;logoColor=white" alt="Altium Designer 2-Layer FR-4" />
  <img src="https://img.shields.io/badge/Original-Tested_%26_Working-16A34A" alt="Original Tested and Working" />
  <img src="https://img.shields.io/badge/Upgraded-Altium_Design_(Untested)-F59E0B" alt="Upgraded Altium Design Untested" />
</p>

<p>
  <a href="./original"><strong>Original Board</strong></a> ·
  <a href="./upgraded"><strong>Upgraded Revision</strong></a> ·
  <a href="#original-vs-upgraded"><strong>Comparison</strong></a> ·
  <a href="#key-specifications-upgraded"><strong>Specifications</strong></a> ·
  <a href="#safety--design-limits"><strong>Safety Limits</strong></a> ·
  <a href="#project-layout"><strong>Project Layout</strong></a>
</p>

<img src="./upgraded/images/3dlayout.png" alt="Upgraded R260 motor breakout 3D PCB render in Altium Designer" width="480" />

<br />
<sub><em>Upgraded 2-layer R260 motor breakout rendered in Altium Designer (<code>25 × 30 mm</code>) — <code>VS-10WQ045FNHM3</code> Schottky clamp &amp; <code>0.1 µF</code> EMI filter, unfabricated design.</em></sub>

</div>

---

## Why Altium Designer
Active development of this board has shifted to **Altium Designer** as the industry-standard ECAD platform for schematic capture, PCB layout, and manufacturing handoff. Both the baseline (`original/`) and upgraded (`upgraded/`) revisions are now maintained natively as self-contained Altium Designer projects (`.PrjPcb`, `.SchDoc`, `.PcbDoc`, `.SchLib`, `.PcbLib`).

## Credits
Original board design: EdgeFX. Redrawn, migrated, and upgraded in Altium Designer by Venkata Manohar G. (90% work done by the user; 10% AI used for calculations, improvements, and suggestions).

> **Status:**
> - **Original ([`original/`](./original), `Rev A`):** Already-existing physical PCB — **printed, tested, and working well** (photos in [`original/photos/`](./original/photos) show a leaded axial `1N4148` diode and unpopulated `C1` pads). Includes the Altium Designer baseline project modeling `D1` as `1N4148` (`MiniMELF`), unpopulated `C1` (`0.1uF`), and provisional off-grid header spacing.
> - **Upgraded ([`upgraded/`](./upgraded), `Rev C`):** Upgraded Altium Designer project (`1N4148` → `VS-10WQ045FNHM3`, unpopulated `C1` → `0.1 µF` populated, `J1`–`J4` aligned to a `10.16 × 25.40 mm` breadboard grid, thermal reliefs on signal/header pads and `D1` anodes, solid copper on `D1` cathode tab, and updated silkscreen reference designators). **Not yet fabricated or tested on hardware; manufacturing outputs (Gerbers/drill/BOM) are not yet exported from Altium.**

## Original vs. Upgraded

| Feature | Original Baseline ([`original/`](./original)) | Upgraded ([`upgraded/`](./upgraded) — Not Fabricated or Tested) |
|---|---|---|
| **ECAD Project** | Altium Designer (`.PrjPcb`, `.SchDoc`, `.PcbDoc`, `.SchLib`, `.PcbLib`) | Altium Designer (`.PrjPcb`, `.SchDoc`, `.PcbDoc`, `.SchLib`, `.PcbLib`) |
| **Outline & Motor Pads** | `25 × 30 mm`, `8.0 mm` center cutout, `18.0 mm` motor pitch | Preserved |
| **Header Grid (`J1`–`J4`)** | Provisional off-grid spacing (`9.00 × 25.40 mm`; does not fit a `2.54 mm` breadboard directly) | `10.16 × 25.40 mm` (`4 × 10` on `2.54 mm` breadboard grid) |
| **Flyback Diode (`D1`)** | **Physical photo:** leaded axial `1N4148`<br>**Altium baseline:** `1N4148` `MiniMELF` (`~150 mA` average rectified) | Vishay `VS-10WQ045FNHM3` (`10 A, 45 V` DPAK Schottky, silkscreen `10WQ045`, `K` to `PS+`) |
| **EMI Capacitor (`C1`)** | **Physical photo & baseline:** `0.1 µF` pads unpopulated (`0805` provisional) | KEMET `C0805C104K5RACTU` (`0.1 µF, 50 V, 0805` X7R across `PS+`/`PS-`) |
| **Copper & Silkscreen** | Split top copper pours; basic labels (`PS+`, `PS-`, `0.1uF`, `1N4148`, `SS`, `+`, `-`) | Thermal reliefs on `J1`–`J4`, `C1`, and `D1` anodes; solid copper on `D1` cathode tab (`4 PS+`); refdes `J1`–`J4`, `C1`, `D1` |

## Key Specifications (`upgraded/`)
- **Board Outline:** `25 × 30 mm`, 2-layer FR-4 (`1.6 mm`, `1 oz` copper min / `2 oz` recommended, HASL/ENIG), `8.0 mm` center cutout.
- **Motor (`M1`):** R260 brushed DC (`3–6 V DC` nominal, `~20 mm` OD, `~37–38 mm` length, `6.0 mm` pads at `18.0 mm` pitch, `1.0 × 2.4 mm` tab slots).
- **Protection & Filtering:** `D1` (`VS-10WQ045FNHM3`, `10 A, 45 V` DPAK, cathode `K` → `PS+`, anode `A` → `PS-`), `C1` (`0.1 µF, 50 V, 0805` X7R).
- **Headers (`J1`–`J4`):** `PS+`, `PS-`, and isolated mechanical support pins (`J3`, `J4`) on a `10.16 × 25.40 mm` grid.

## Safety & Design Limits
- **Reverse polarity / H-bridge shorts `D1`:** `D1` sits reverse-biased across `PS+`/`PS-` for unidirectional clamping. Reversing supply polarity or using a reversing H-bridge shorts `D1` (omit `D1` / mark DNP for bidirectional control).
- **Breadboard current limit (`~2 A`):** Standard solderless breadboard spring contacts are rated around `2 A`. Motor stall current is not yet measured; do not draw stall current through breadboard rows or MCU GPIO pins.
- **Mandatory assembly order (`C1`/`D1` → `J1`–`J4` → `M1`):** Once the cylindrical motor is mounted on the rear, its body blocks soldering-iron access to `J1`–`J4`. Solder `C1` and `D1` first, then `J1`–`J4`, and mount `M1` last.
- **`D1` height & header seating:** The DPAK `VS-10WQ045FNHM3` package height is `2.18–2.39 mm` (`~2.5 mm` with solder), leaving minimal margin relative to standard `2.54 mm` header standoffs. Trim protruding `M1` tabs below `~2.0 mm` and verify seating on a physical breadboard.
- **Unverified mechanical fit & Altium DRC/fab check:** `~20 mm` OD, `~37–38 mm` length, `10.16 × 25.40 mm` header grid, and `1.0 × 2.4 mm` motor tab slots are provisional. Before ordering PCBs, run a fresh Altium Designer ERC/DRC check, verify header orientation/silkscreen layers and `1:1` paper fit, and generate fabrication outputs (Gerbers, NC drill, BOM).

## Project Layout

| Path | Contents |
|---|---|
| [`upgraded/`](./upgraded) | Primary **Altium Designer (`Rev C`)** project ([`upgraded/README.md`](./upgraded/README.md), `.PrjPcb`, `.PrjPcbStructure`, `.SchDoc`, `.SchLib`, `.PcbDoc`, `.PcbLib`), and 2D/3D renders ([`upgraded/images/`](./upgraded/images)). |
| [`original/`](./original) | **Altium Designer (`Rev A`)** baseline project ([`original/README.md`](./original/README.md), `.PrjPcb`, `.PrjPcbStructure`, `.SchDoc`, `.SchLib`, `.PcbDoc`, `.PcbLib`), 2D/3D renders ([`original/images/`](./original/images)), and tested physical hardware photos ([`original/photos/`](./original/photos)). |

## Related Board
- **96 White LED Array (12V):** [Venkatamanohar369/96_LED_Array_PCB_Remastered_by_VMG](https://github.com/Venkatamanohar369/96_LED_Array_PCB_Remastered_by_VMG)

---
<sub><em>Previous pre-migration design files are archived separately under <a href="./kicad"><code>kicad/</code></a>.</em></sub>

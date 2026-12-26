<div align="center">

# R260 Brushed DC Motor Breakout (KiCad 10)

**Compact `25 × 30 mm`, 2-layer KiCad 10 breakout PCB for an R260 cylindrical brushed DC motor (`3–6 V DC`), with the motor mounted vertically on the back and four bottom pins arranged on a `10.16 × 25.40 mm` grid (upgraded revision) for a solderless breadboard.**

<p>
  <a href="https://github.com/Venkatamanohar369/R260-motor-pcb-stem/stargazers"><img src="https://img.shields.io/github/stars/Venkatamanohar369/R260-motor-pcb-stem?style=flat&amp;color=gold" alt="GitHub Stars" /></a>
  <a href="https://github.com/Venkatamanohar369/R260-motor-pcb-stem/network/members"><img src="https://img.shields.io/github/forks/Venkatamanohar369/R260-motor-pcb-stem?style=flat" alt="GitHub Forks" /></a>
  <a href="https://github.com/Venkatamanohar369/R260-motor-pcb-stem/issues"><img src="https://img.shields.io/github/issues/Venkatamanohar369/R260-motor-pcb-stem" alt="Open Issues" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/KiCad_10-2_Layer_FR--4-314CB0?logo=kicad&amp;logoColor=white" alt="KiCad 10 2-Layer FR-4" />
  <img src="https://img.shields.io/badge/Motor-R260_Brushed_DC_(3--6V)-EA580C" alt="R260 Brushed DC 3-6V" />
  <img src="https://img.shields.io/badge/Protection-VS--10WQ045FNHM3_10A-2563EB" alt="10A Schottky Flyback Diode" />
  <img src="https://img.shields.io/badge/Original-Tested_%26_Working-16A34A" alt="Original Tested and Working" />
  <img src="https://img.shields.io/badge/Upgraded-ERC%2FDRC_Clean_(Untested)-F59E0B" alt="Upgraded ERC/DRC Clean" />
</p>

<p>
  <a href="./original"><strong>Original Board</strong></a> ·
  <a href="./upgraded"><strong>Upgraded Revision</strong></a> ·
  <a href="#original-vs-upgraded"><strong>Comparison</strong></a> ·
  <a href="#key-specifications-upgraded"><strong>Specifications</strong></a> ·
  <a href="#safety--design-limits"><strong>Safety Limits</strong></a> ·
  <a href="#known-issues-not-yet-fixed"><strong>Known Issues</strong></a> ·
  <a href="#project-layout"><strong>Project Layout</strong></a> ·
  <a href="./CONNECTIONS.md"><strong>Connections</strong></a>
</p>

<img src="./upgraded/R260_Motor_Breakout_F.Cu_top_3d_view.png" alt="Upgraded R260 motor breakout top 3D PCB render" width="640" />

<br />
<sub><em>Upgraded 2-layer R260 motor breakout render (<code>25 × 30 mm</code>) — <code>VS-10WQ045FNHM3</code> Schottky clamp &amp; <code>0.1 µF</code> EMI filter, unfabricated design.</em></sub>

</div>

---

## Credits
Original board design: EdgeFX. Redrawn and upgraded in KiCad by Venkata Manohar G. (90% work done by the user; 10% AI used for calculations, improvements, and suggestions).

> **Status:**
> - **Original ([`original/`](./original)):** Already-existing physical PCB — **printed, tested, and working well** (photos in [`original/photos/`](./original/photos) show a leaded axial `1N4148` diode and unpopulated `C1` pads; KiCad baseline renders in [`original/kicad_renders/`](./original/kicad_renders) model `D1` as `MiniMELF` and use a `9.00 × 25.40 mm` header spacing).
> - **Upgraded ([`upgraded/`](./upgraded)):** Built from that KiCad baseline design (`1N4148` → `VS-10WQ045FNHM3`, unpopulated `C1` → `0.1 µF` populated, `J1`–`J4` re-spaced from `9.00 × 25.40 mm` to `10.16 × 25.40 mm` and shifted down `0.75 mm`, thermal reliefs). Passes KiCad 10 ERC and DRC (with schematic parity); **not yet fabricated or tested on hardware.**

## Original vs. Upgraded

| Feature | Original / KiCad Baseline ([`original/`](./original)) | Upgraded ([`upgraded/`](./upgraded) — Not Fabricated or Tested) |
|---|---|---|
| **Outline & Motor Pads** | `25 × 30 mm`, `8.0 mm` center cutout, `18.0 mm` motor pitch | Preserved |
| **Header Grid (`J1`–`J4`)** | **KiCad baseline:** `9.00 × 25.40 mm` (off-grid; does not fit a `2.54 mm` breadboard directly) | `10.16 × 25.40 mm` (`4 × 10` on `2.54 mm` breadboard grid; shifted down `0.75 mm` in `Y` to clear `D1`) |
| **Flyback Diode (`D1`)** | **Physical photo:** leaded axial `1N4148`<br>**KiCad baseline:** `1N4148` `MiniMELF` (`about 150 mA` average rectified) | Vishay `VS-10WQ045FNHM3` (`10 A, 45 V` DPAK Schottky, `K` to `PS+`) |
| **EMI Capacitor (`C1`)** | **Physical photo & KiCad baseline:** `0.1 µF` pads unpopulated (modeled as `0805` in KiCad baseline) | KEMET `C0805C104K5RACTU` (`0.1 µF, 50 V, 0805` X7R across `PS+`/`PS-`) |

## Key Specifications (`upgraded/`)
- **Board Outline:** `25 × 30 mm`, 2-layer FR-4 (`1.6 mm`, `1 oz` copper min / `2 oz` recommended, HASL/ENIG), `8.0 mm` center cutout.
- **Motor (`M1`):** R260 brushed DC (`3–6 V DC` nominal, `~20 mm` OD, `~37–38 mm` length, `6.0 mm` pads at `18.0 mm` pitch, `1.0 × 2.4 mm` tab slots).
- **Protection & Filtering:** `D1` (`VS-10WQ045FNHM3`, `10 A, 45 V` DPAK, cathode `K` → `PS+`, anode `A` → `PS-`), `C1` (`0.1 µF, 50 V, 0805` X7R).
- **Headers (`J1`–`J4`):** `PS+`, `PS-`, and isolated `NC_SUPPORT_1` / `NC_SUPPORT_2` on a `10.16 × 25.40 mm` grid.

## Safety & Design Limits
- **Reverse polarity / H-bridge shorts `D1`:** `D1` sits reverse-biased across `PS+`/`PS-` for unidirectional clamping. Reversing supply polarity or using a reversing H-bridge shorts `D1` (omit `D1` / mark DNP for bidirectional control).
- **Breadboard current limit (`~2 A`):** Standard solderless breadboard spring contacts are rated around `2 A`. Motor stall current is not yet measured; do not draw stall current through breadboard rows or MCU GPIO pins.
- **Unverified mechanical fit:** `~20 mm` OD, `~37–38 mm` length, `10.16 × 25.40 mm` header grid, and `1.0 × 2.4 mm` motor tab slots are provisional—verify with a `1:1` printout and physical hardware before fabrication.

## Known issues (not yet fixed)
- **No back-side polarity marks (`B.SilkS` is empty):** All `+` / `−` and `PS+` / `PS−` silkscreen labels are on `F.SilkS`, which faces down and is hidden when plugged into a breadboard. Reversing supply polarity or using an H-bridge shorts the supply through `D1`.
- **Mandatory assembly order (`C1`/`D1` → `J1`–`J4` → `M1`):** `J1`–`J4` solder pads on `B.Cu` sit `1.10–2.60 mm` outside a `~20 mm` motor body, so the motor housing blocks soldering-iron access to `J1`–`J4` once `M1` is installed. Solder `C1` and `D1` on `F.Cu` first, then `J1`–`J4` on `B.Cu`, and mount `M1` last. (`D1` anode pads `1` and `3` also connect solidly to the copper pour without thermal reliefs.)
- **`D1` height may affect breadboard seating:** The DPAK `VS-10WQ045FNHM3` package height is `2.18–2.39 mm` (`~2.5 mm` with solder), leaving minimal margin below standard `2.54 mm` pin-header plastic standoffs (`~2.54 mm`). Trim protruding `M1` tabs on `F.Cu` below `~2.0 mm`, and verify `D1` clearance against the breadboard surface and `J3` housing (`0.81 mm` from `D1` Tab copper / `0.93 mm` from body; `J3`/`J4` courtyards also extend `0.22 mm` past the `30.00 mm` bottom edge).
- **Motor fit and stall current unmeasured:** `M1` mechanical dimensions (`~20 mm` OD, `8.0 mm` central cutout, `18.0 mm` terminal pitch, `1.0 × 2.4 mm` tab slots) and `R260` stall current are unmeasured on hardware; verify fit with a `1:1` printout and measure stall current before continuous or breadboard use (`~2 A` contact limit).

## Project Layout

| Path | Contents |
|---|---|
| [`upgraded/`](./upgraded) | Main **KiCad 10** project ([`upgraded/README.md`](./upgraded/README.md), [`.kicad_pro`](./upgraded/R260_Motor_Breakout.kicad_pro), [schematic](./upgraded/R260_Motor_Breakout.kicad_sch), [schematic PDF](./upgraded/R260_Motor_Breakout_Schematic.pdf), [PCB](./upgraded/R260_Motor_Breakout.kicad_pcb)), libraries, [`BOM.csv`](./upgraded/BOM.csv), [`gerbers/`](./upgraded/gerbers) ([zip](./upgraded/gerbers/R260_Motor_Breakout_Gerbers.zip)), and renders. |
| [`original/`](./original) | Original vs. upgraded engineering notes ([`original/README.md`](./original/README.md)), hardware photos ([`original/photos/`](./original/photos)), and KiCad baseline renders ([`original/kicad_renders/`](./original/kicad_renders)). |
| [`CONNECTIONS.md`](./CONNECTIONS.md) | Pin-to-pin net table, coordinates, and assembly notes for [`upgraded/`](./upgraded). |

## Related Board
- **96 White LED Array (12V, KiCad 10):** [Venkatamanohar369/96_LED_Array_PCB_Remastered_by_VMG](https://github.com/Venkatamanohar369/96_LED_Array_PCB_Remastered_by_VMG)

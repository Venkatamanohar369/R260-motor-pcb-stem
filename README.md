# R260-motor-pcb-stem — R260 Brushed DC Motor Breakout (KiCad 10)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![KiCad](https://img.shields.io/badge/KiCad-10.0-314CB0.svg)](https://www.kicad.org/)
[![Original Board](https://img.shields.io/badge/Original%20Board-Printed%2C%20Tested%20%26%20Working-brightgreen.svg)](<./original(old file)/README.md>)
[![Audience: Kids & STEM](https://img.shields.io/badge/Built%20For-Kids%20%26%20STEM%20Kits-orange.svg)](#built-for-kids--stem-learning)

Open-hardware **KiCad 10** PCB designs **mainly built and used by kids** for hands-on STEM learning, school science projects, and 3–6 V breadboard robotics. The primary board is a compact **25 x 30 mm R260 brushed DC motor breakout** with the motor mounted upright on the back and breadboard-spaced power and support pins along the bottom edge.

> **Hardware Validation Summary**
> - **Original Existing Board (`original(old file)/original/`):** An **already-existing physical PCB** that is **tested, printed, and working well** on kids' STEM builds (see real board photos in [`original(old file)/original/photos/`](<./original(old file)/original/photos>)), recreated in KiCad on PC as our digital baseline ([`kicad_renders/`](<./original(old file)/original/kicad_renders>)).
> - **Upgraded Revision (`upgraded(main file)/`):** An upgrade built directly from that KiCad design file — preserving the proven mechanical outline, motor cutout, and 4-pin breadboard footprint while upgrading the flyback diode (`1N4148` → `VS-10WQ045FNHM3`) and populating the `0.1µF` EMI capacitor (`C1`). Passes KiCad 10 ERC and DRC (0 errors, 0 warnings); **upgraded revision is not yet fabricated or tested on hardware.**

| Top View (3D Render) | Motor Side View (3D Render) |
| :---: | :---: |
| ![R260 motor breakout top 3D PCB render showing VS-10WQ045FNHM3 diode, 0.1µF capacitor, and header pins](<./upgraded(main file)/R260_Motor_Breakout_F.Cu_top_3d_view.png>) | ![R260 motor breakout bottom 3D render showing cylindrical R260 DC motor mounted on the rear](<./upgraded(main file)/R260_Motor_Breakout_B.Cu_motor_3d_view.png>) |

## Built for Kids & STEM Learning

This board exists so **kids and beginners** can plug an R260 DC motor straight into a solderless breadboard without fighting loose, fragile motor wires or bent tabs:
- **Safe low-voltage range (3–6 V DC):** Designed for AA battery packs and USB-level 5 V supplies commonly used in classrooms and home kits.
- **No dangling motor leads:** Four sturdy header pins (`PS+`, `PS-`, and two isolated support pins) hold the motor upright and stable on a breadboard.
- **Adult supervision tips:** Keep fingers, hair, and loose clothing away from the spinning shaft; have an adult handle soldering and double-check `+`/`-` polarity before powering on.

## Pros & Cons (Quick Honest Take)

| Pros | Cons / Trade-offs |
| --- | --- |
| **Kid-friendly breadboard drop-in:** Sturdy 4-pin layout eliminates frayed wires and shaky alligator clips. | **One-direction drive only (with `D1` populated):** Reversing power or using an H-bridge shorts `D1` (omit `D1` for bidirectional control). |
| **Proven base geometry:** Original board is already printed, tested, and working reliably. | **Breadboard current limit (~2 A):** Not meant for heavy stalled-motor loads through breadboard springs or MCU GPIO pins. |
| **Upgraded surge & noise protection:** `10 A` Schottky flyback diode (`VS-10WQ045FNHM3`) + `0.1µF` cap protect nearby kid projects/microcontrollers. | **Upgraded board unfabricated:** `VS-10WQ045FNHM3` + `C1` layout passes KiCad ERC/DRC, but physical fit (`1.0 x 2.4 mm` slots, `10.16 x 25.40 mm` grid) still needs a 1:1 print check. |

See [original(old file)/README.md](<./original(old file)/README.md>) for the full Original vs. Upgraded comparison.

## Repository Structure

| Path | Description |
| --- | --- |
| [`upgraded(main file)/`](<./upgraded(main file)>) | Main **KiCad 10** project ([schematic](<./upgraded(main file)/R260_Motor_Breakout.kicad_sch>), [schematic PDF](<./upgraded(main file)/R260_Motor_Breakout_Schematic.pdf>), [PCB layout](<./upgraded(main file)/R260_Motor_Breakout.kicad_pcb>), [project file](<./upgraded(main file)/R260_Motor_Breakout.kicad_pro>)), local symbol/footprint libraries, 3D motor model, [`BOM.csv`](<./upgraded(main file)/BOM.csv>), [`gerbers/`](<./upgraded(main file)/gerbers>), and 2D/3D renders. |
| [`original(old file)/`](<./original(old file)/README.md>) | Hardware design notes, safety limits, photos of the **already-existing tested & working original board** ([`photos/`](<./original(old file)/original/photos>)), and KiCad renders of its `1N4148` baseline recreation ([`kicad_renders/`](<./original(old file)/original/kicad_renders>)). |
| [`LICENSE`](./LICENSE) | MIT License governing all PCB design files, BOMs, and documentation. |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Guidelines for opening the project in KiCad 10, running ERC/DRC, and submitting hardware test reports or improvements. |

## Key Specifications (R260 Motor Breakout)

| Parameter | Specification |
| --- | --- |
| **Primary Use Case** | Kids' STEM robotics kits, classroom prototyping, and breadboard DC motor experiments |
| **Motor Support** | R260 cylindrical brushed DC motor (3–6 V DC nominal, ~20 mm body OD, ~37–38 mm length) |
| **Board Outline** | 25 x 30 mm, 2-layer PCB with 8.0 mm central motor boss cutout |
| **Flyback Diode (`D1`)** | Vishay `VS-10WQ045FNHM3` (10 A, 45 V DPAK / TO-252AA Schottky rectifier, cathode `K` to `PS+`) |
| **EMI Suppression (`C1`)** | KEMET `C0805C104K5RACTU` (0.1µF, 50 V, 0805 X7R ceramic capacitor across `PS+` and `PS-`) |
| **External Pins (`J1`–`J4`)** | `PS+`, `PS-`, and two isolated mechanical support pins (`NC_SUPPORT_1`, `NC_SUPPORT_2`) on a 10.16 x 25.40 mm grid (provisional) |
| **Original Board Status** | **Tested, printed, and working well** (physical hardware verified) |
| **Upgraded Board Status** | KiCad 10 ERC and DRC pass (0 errors, 0 warnings, schematic parity checked); upgraded layout awaits fabrication and hardware testing |

## Getting Started & Fabrication

1. **Open the project:** Launch **KiCad 10** and open [`upgraded(main file)/R260_Motor_Breakout.kicad_pro`](<./upgraded(main file)/R260_Motor_Breakout.kicad_pro>).
2. **Verify mechanical fit (recommended):** Print the PCB layout at **1:1 scale** on paper and test-fit your physical R260 motor tabs (`1.0 x 2.4 mm` slots) and breadboard header pitch (`10.16 x 25.40 mm`) before ordering.
3. **Manufacturing & reference files (ready to order):**
   - **Schematic PDF:** [`upgraded(main file)/R260_Motor_Breakout_Schematic.pdf`](<./upgraded(main file)/R260_Motor_Breakout_Schematic.pdf>).
   - **Gerbers & Drill:** Generated and ready in [`upgraded(main file)/gerbers/`](<./upgraded(main file)/gerbers>) (individual Protel Gerber layers, Excellon PTH/NPTH `.drl` files, `.gbrjob`, drill maps, plus [`R260_Motor_Breakout_Gerbers.zip`](<./upgraded(main file)/gerbers/R260_Motor_Breakout_Gerbers.zip>) ready for direct fab upload).
   - **BOM:** Provided in [`upgraded(main file)/BOM.csv`](<./upgraded(main file)/BOM.csv>).
   - **Photos & Renders:** Original physical hardware photos in [`original(old file)/original/photos/`](<./original(old file)/original/photos>) and upgraded 2D/3D KiCad renders in [`upgraded(main file)/`](<./upgraded(main file)>).
   - **Recommended PCB specs:** 2-layer FR-4, 1.6 mm thickness, 1 oz copper minimum (2 oz recommended for higher motor stall currents), HASL or ENIG finish.

## Quick Usage & Safety Notes

- **Fixed-polarity drive only:** `D1` is wired reverse-biased across `PS+` and `PS-` for unidirectional flyback clamping. Reversing supply polarity or connecting a reversing H-bridge while `D1` is populated will short the supply. (Leave `D1` unpopulated / DNP if using an H-bridge.)
- **Breadboard current limit (~2 A):** Standard solderless breadboard spring contacts are rated around 2 A. Do not run stall-level motor current through breadboard rails or microcontroller GPIO pins.
- **Provisional mechanical fit:** Motor slot dimensions (`1.0 x 2.4 mm`) and header spacing (`10.16 x 25.40 mm`) should be checked against a 1:1 paper printout and your physical motor before ordering boards.

## Contributing & License

Contributions, 1:1 fit measurements, and fabrication/hardware test reports for the upgraded revision are welcome — see [CONTRIBUTING.md](./CONTRIBUTING.md).

This project is open-source hardware released under the [MIT License](./LICENSE).

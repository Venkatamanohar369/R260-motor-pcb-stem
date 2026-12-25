# DIY STEM Kit PCBs — R260 Brushed DC Motor Breakout (KiCad 10)

Open-hardware KiCad 10 PCB designs for breadboard prototyping and 5 V STEM robotics kits. The primary board is a compact **25 x 30 mm R260 brushed DC motor breakout** with the motor mounted upright on the back and breadboard-spaced support and power pins along the bottom edge.

| Top View (3D Render) | Motor Side View (3D Render) |
| :---: | :---: |
| ![R260 motor breakout top 3D PCB render showing VS-10WQ045FNHM3 diode, 0.1µF capacitor, and header pins](<./upgraded(main file)/R260_Motor_Breakout_F.Cu_top_3d_view.png>) | ![R260 motor breakout bottom 3D render showing cylindrical R260 DC motor mounted on the rear](<./upgraded(main file)/R260_Motor_Breakout_B.Cu_motor_3d_view.png>) |

## Repository Structure

| Path | Description |
| --- | --- |
| [`upgraded(main file)/`](<./upgraded(main file)>) | Main **KiCad 10** project ([schematic](<./upgraded(main file)/R260_Motor_Breakout.kicad_sch>), [PCB layout](<./upgraded(main file)/R260_Motor_Breakout.kicad_pcb>), [project file](<./upgraded(main file)/R260_Motor_Breakout.kicad_pro>)), local symbol/footprint libraries, 3D motor model, [`BOM.csv`](<./upgraded(main file)/BOM.csv>), and 2D/3D renders. |
| [`R260_Motor_Breakout/`](./R260_Motor_Breakout/README.md) | Hardware design notes, safety limits, original board photos ([`photos/`](./R260_Motor_Breakout/original/photos)), and KiCad renders of the baseline `1N4148` reconstruction ([`kicad_renders/`](./R260_Motor_Breakout/original/kicad_renders)). |

## Key Specifications (R260 Motor Breakout)

| Parameter | Specification |
| --- | --- |
| **Motor Support** | R260 cylindrical brushed DC motor (3–6 V DC nominal, ~20 mm body OD, ~37–38 mm length) |
| **Board Outline** | 25 x 30 mm, 2-layer PCB with 8.0 mm central motor boss cutout |
| **Flyback Diode (`D1`)** | Vishay `VS-10WQ045FNHM3` (10 A, 45 V DPAK / TO-252AA Schottky rectifier, cathode `K` to `PS+`) |
| **EMI Suppression (`C1`)** | KEMET `C0805C104K5RACTU` (0.1µF, 50 V, 0805 X7R ceramic capacitor across `PS+` and `PS-`) |
| **External Pins (`J1`–`J4`)** | `PS+`, `PS-`, and two isolated mechanical support pins (`NC_SUPPORT_1`, `NC_SUPPORT_2`) on a 10.16 x 25.40 mm grid (provisional) |
| **Validation Status** | KiCad ERC and DRC pass (0 errors, 0 warnings, schematic parity checked). **Not yet fabricated or tested on hardware.** |

## Quick Usage & Safety Notes

- **Fixed-polarity drive only:** `D1` is wired reverse-biased across `PS+` and `PS-` for unidirectional flyback clamping. Reversing supply polarity or connecting a reversing H-bridge while `D1` is populated will short the supply.
- **Breadboard current limit (~2 A):** Standard solderless breadboard spring contacts are rated around 2 A. Do not run stall-level motor current through breadboard rails or microcontroller GPIO pins.
- **Provisional mechanical fit:** Motor slot dimensions (`1.0 x 2.4 mm`) and header spacing (`10.16 x 25.40 mm`) should be checked against a 1:1 paper printout and your physical motor before ordering boards.

See [R260_Motor_Breakout/README.md](./R260_Motor_Breakout/README.md) for the full design breakdown and comparison with the original donor board.

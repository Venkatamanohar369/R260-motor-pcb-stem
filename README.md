# DIY STEM Kit PCBs

Hardware projects and PCB reconstructions for `5 V` STEM kits and breadboard prototyping.

## Repository Layout

### 1. [`upgraded(main file)/`](<./upgraded(main file)/BOM.csv>) — Upgraded R260 Motor Breakout (KiCad 10)
Main upgraded KiCad 10 project (`25 x 30 mm`) for the EdgeFX R260 brushed DC motor breakout (`VS-10WQ045FNHM3`, fitted `0.1 uF` `0805` capacitor, thermal reliefs on headers/capacitor, solid motor/diode pads, circular motor courtyard & 3D body):
- KiCad files: [`.kicad_pro`](<./upgraded(main file)/R260_Motor_Breakout.kicad_pro>), [`.kicad_sch`](<./upgraded(main file)/R260_Motor_Breakout.kicad_sch>), [`.kicad_pcb`](<./upgraded(main file)/R260_Motor_Breakout.kicad_pcb>), local libraries, [`BOM.csv`](<./upgraded(main file)/BOM.csv>), and renders.
- **Status:** KiCad ERC and DRC pass (`0` errors, `0` warnings). **Not fabricated or hardware tested;** several mechanical dimensions remain provisional.

### 2. [`R260_Motor_Breakout/`](./R260_Motor_Breakout/README.md) — Documentation & Original Board Reference
- [`R260_Motor_Breakout/README.md`](./R260_Motor_Breakout/README.md) — Project overview, upgrade rationale, breadboard (`~2 A`) and polarity safety warnings.
- [`R260_Motor_Breakout/original/`](./R260_Motor_Breakout/original) — Donor PCB photographs ([`photos/`](./R260_Motor_Breakout/original/photos)) and best 2D/3D KiCad renders of the original `1N4148` reconstruction ([`kicad_renders/`](./R260_Motor_Breakout/original/kicad_renders)).

### 3. [`96_LED_Array_Driver/`](./96_LED_Array_Driver) (Altium Designer)
Altium Designer schematic and PCB project files (`96_LED_Array_Driver.PrjPcb`, `96_LED_Array_Driver.SchDoc`, `96_LED_Array_Driver.PcbDoc`).

# DIY STEM Kit PCBs

Hardware projects and PCB reconstructions for `5 V` STEM kits and breadboard prototyping.

## Projects

### 1. [`R260_Motor_Breakout/`](./R260_Motor_Breakout/README.md) (KiCad 10)
Reverse-engineering and upgrade of an **EdgeFX R260 brushed DC motor breakout** (`25 x 30 mm`):
- [`R260_Motor_Breakout/original/`](./R260_Motor_Breakout/original) — Donor PCB photographs and hand sketches.
- [`R260_Motor_Breakout/upgraded/`](./R260_Motor_Breakout/upgraded) — Upgraded KiCad 10 schematic, PCB (`VS-10WQ045FNHM3`, fitted `0.1 uF` `0805` capacitor, thermal reliefs on headers/capacitor, solid motor/diode pads, circular motor courtyard & 3D body), local libraries, [`BOM.csv`](./R260_Motor_Breakout/upgraded/BOM.csv), and renders.
- **Status:** KiCad ERC and DRC pass (`0` errors, `0` warnings). **Not fabricated or hardware tested;** several mechanical dimensions remain provisional.

### 2. [`96_LED_Array_Driver/`](./96_LED_Array_Driver) (Altium Designer)
Altium Designer schematic and PCB project files (`96_LED_Array_Driver.PrjPcb`, `96_LED_Array_Driver.SchDoc`, `96_LED_Array_Driver.PcbDoc`).

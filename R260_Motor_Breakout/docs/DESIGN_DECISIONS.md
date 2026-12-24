# R260 Motor Breakout — Rev A to Rev B Engineering Design Decisions

**Date:** 2026-12-25  
**Active Revision:** **Rev B — STEM Kit Edition (`25.0 × 45.0 mm`, `2 oz` copper)**  
**Archived Baseline:** [archive/RevA_Original](../archive/RevA_Original) (`25.0 × 30.0 mm`)

---

## 1. Why Rev B Was Created Instead of Modifying Rev A In-Place

Rev A faithfully reconstructed the reverse-engineered `25.0 × 30.0 mm` donor board geometry (`M1` `8.0 mm` center hole, `6.0 mm` motor pads at `18.0 mm` pitch, `10WQ045` DPAK, `0805` `C1`, and four `2.54 mm` pins at `9.0 mm` provisional spacing). However, safely qualifying the board for **student STEM kits, 5 V supplies, and breadboard prototyping** introduced two hard mechanical conflicts that could not fit on `25.0 × 30.0 mm` without shrinking pads or violating clearances:

1. **Breadboard Current Limit vs. `7 A` Motor Target:** Standard solderless breadboards (e.g., **BusBoard BB830**) are rated for **`~2 A`**. Routing `7 A` peak R260 startup/stall current through `2.54 mm` header pins plugged into breadboard spring contacts creates a fire/melt hazard.
2. **Minimum Clearances Around Motor Housing & DPAK:** Adding a keyed `>= 10 A` connector, clear student warning silkscreen, and `2.54 mm` grid breadboard pins required expanding the board **length only (`+15.0 mm`, `30.0 → 45.0 mm`)** while **preserving the exact `25.0 mm` width, `8.0 mm` central cutout, `6.0 mm` motor pads, and `18.0 mm` motor pitch**.

---

## 2. Key Component & Layout Decisions

| Area | Decision | Technical Justification |
| :--- | :--- | :--- |
| **Direct High-Current Connector (`J5`)** | **Phoenix Contact `1755736` (`MSTBVA 2,5/ 2-G-5,08`) + mating screw plug `1757019` (`MSTB 2,5/ 2-ST-5,08`)** | Rated **`12 A` IEC / `15 A` UL** (`320 V`), accepts **`24–12 AWG` (`0.2–2.5 mm²`)** wires with just a classroom screwdriver, uses an asymmetric shrouded keyway so battery plugs cannot be inserted reversed once wired, and matches standard KiCad 10 footprint (`1.40 mm` PTH drills, `2.08 × 3.60 mm` pads) centered symmetrically across `/PS+` (`9.96 mm`) & `/PS−` (`15.04 mm`). |
| **Vertical vs. Horizontal Header** | **Vertical (`MSTBVA`) inside PCB outline** | Keeps the shroud `100%` inside the `25.0 × 45.0 mm` outline (`Y = 0.90..10.50 mm`), well above the `20 mm` motor cylinder zone (`Y = 18.80..38.80 mm`), eliminating cantilevered edge leverage during classroom plugging. |
| **Breadboard Header Grid (`J1`–`J4`)** | **`10.16 mm` (`4 × 2.54 mm`) X × `27.94 mm` (`11 × 2.54 mm`) Y** | Aligns `J1`–`J4` (`X = 7.42 / 17.58 mm`, `Y = 14.50 / 42.44 mm`) to an exact solderless `0.1"` (`2.54 mm`) breadboard grid across the center ravine without bending pins (`Rev A` used unverified `9.0 mm × 25.9 mm`). |
| **Breadboard Pin Functional Separation** | **`J1`/`J2` = `SENSE+`/`SENSE−` (`S+`/`S−` monitoring taps); `J3`/`J4` = `NC`** | Separates high-current motor feeding (`J5` `PS+`/`PS−`) from breadboard functions (`DMM/ADC` voltage sensing and mechanical support), reinforced by mandatory `F.SilkS` warning text. |
| **Flyback Diode (`D1`)** | **Vishay `VS-10WQ045FNHM3` (`DPAK / TO-252AA`), `Config A Default` / `Config B DNP`** | Retains official `95519` 4-terminal land pattern (`Pins 1,3=A → PS−`, `Pins 2,4=K → PS+`) on **`4.50 cm²` `2 oz` `F.Cu` pours** per rail; explicitly prohibits H-bridge use with `D1` populated. |
| **Board Stackup & Routing** | **`2 oz` (`70 µm`) `F.Cu`/`B.Cu`, `1.44 mm` FR4 core (`1.60 mm` total), `F.Cu` zone-only** | Doubles copper cross-section vs. `1 oz`, removes all `14` redundant `0.8 mm` tracks (`0` DRC/unconnected issues), and leaves `B.Cu` free of unnecessary routing. |

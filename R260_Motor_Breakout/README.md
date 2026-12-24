# R260 Motor Breakout — STEM Kit Edition (Rev B)

> [!IMPORTANT]
> **Release Status:** **ENGINEERING REVIEW COMPLETE — FABRICATION RELEASE PENDING HARDWARE VALIDATION**
> All CAD, schematic, PCB layout, copper/thermal calculations, Gerber/drill outputs, and repository checks are complete (`0` ERC/DRC errors). **Physical prototype hardware testing and motor measurements have NOT been performed yet** — do not manufacture without prototype validation.

> [!CAUTION]
> **READ BEFORE CONNECTING POWER (`MOTOR POWER: DIRECT WIRED INPUT — NOT THROUGH BREADBOARD`)**
> 1. Connect your **regulated 5 V supply (`3–6 V DC` range)** ONLY through **`J5` (`PS+` / `PS−`)**, using the keyed **Phoenix Contact `MSTB 2,5/2-ST-5,08` screw-terminal plug**.
> 2. **NEVER route motor power through a solderless breadboard** (a standard breadboard such as BusBoard BB830 is rated for only `~2 A`, while an R260 motor startup/stall spike is designed for a **`7 A` peak target**).
> 3. **NEVER drive the motor directly from a microcontroller GPIO pin.** Use an appropriately rated external switch or unidirectional MOSFET/relay driver.
> 4. **Fixed-polarity ONLY (`D1` populated):** Do **not** reverse `PS+`/`PS−`, do **not** exceed `6 V`, do **not** mechanically stall the motor, and do **not** drive from a reversing H-bridge when `D1` is installed.

---

## 1. What This Board Does

The **R260 Motor Breakout (Rev B — STEM Kit Edition, `25.0 × 45.0 mm`, `2 oz` copper)** adapts an **R260 brushed DC motor (`3–6 V DC`, `5 V` nominal)** for safe classroom prototyping and breadboard experiments:

- Holds the R260 motor securely through its **`8.0 mm` central boss opening** and two heavy **`6.0 mm` soldered motor terminal pads (`+` / `−`)**.
- Feeds high startup/running motor current safely over broad **`2 oz` (`70 µm`) copper pours** from the keyed **direct wired terminal block `J5` (`12 A` IEC / `15 A` UL)** — keeping high currents **completely off the breadboard**.
- Protects your power switch or MOSFET with **`D1` (`Vishay VS-10WQ045FNHM3`, `10 A / 45 V` DPAK Schottky flyback diode)** wired reverse-biased across the motor rails.
- Suppresses brush electrical noise right at the supply input with **`C1` (`KEMET C0805C104K5RACTU`, `100 nF`, `50 V`, `X7R`)**.
- Provides `2.54 mm` breadboard-grid bottom pins (**`J1`/`J2` `S+`/`S−` voltage sense taps** + **`J3`/`J4` `NC` mechanical support legs**) aligned on `10.16 mm` (`4 × 0.1"`) × `27.94 mm` (`11 × 0.1"`) centers for mounting and multimeter/oscilloscope monitoring.

---

## 2. Electrical Limits & Operating Rules (Students & Instructors)

| Parameter / Rule | Specification | Why It Matters |
| :--- | :--- | :--- |
| **Nominal / Range Voltage** | **`5 V` regulated DC (`3–6 V` max)** | Above `6 V` risks motor overheating and excessive startup surge. |
| **Peak Current Design Target** | **`7 A` short-duration peak** | Conservative target from comparable R260 motors (**unmeasured on your sample; NOT rated for `7 A` continuous**). |
| **Polarity & Flyback (`D1`)** | **Fixed-polarity ONLY (`Cathode → PS+`, `Anode → PS−`)** | `D1` is a **flyback clamp**, *not* reverse-battery protection. Reversing `PS+`/`PS−` forward-biases `D1` and shorts the supply! |
| **H-Bridge Incompatibility** | **Remove `D1` (`DNP`) for H-bridge use** | Reversing motor voltage with `D1` installed shorts the H-bridge outputs. Order **Configuration B (`D1 = DNP`)** for bidirectional drivers. |
| **High-Frequency PWM** | **Avoid repetitive HF switching unvalidated** | Continuous freewheeling heats `D1` on this `4.50 cm²` single-sided pad; validate thermal margin before sustained HF PWM. |
| **Motor Stalling** | **NEVER stall or lock rotor** | Locked-rotor stall draws maximum current continuously and can overheat motor, wires, and diode. |
| **Breadboard Pins (`J1`–`J4`)** | **`S+`/`S−` monitor only; `J3`/`J4` `NC`** | Ordinary `2.54 mm` breadboard spring contacts overheat or melt at high motor currents (`> 2 A`). |

---

## 3. How to Wire Power Safely (`J5` Keyed Screw Plug)

1. Strip `~7 mm` of insulation from **`20–16 AWG` (`0.5–1.5 mm²`, supports `24–12 AWG`)** stranded copper battery/supply leads (`Red = +5 V`, `Black = 0 V / GND`).
2. Loosen the screws on the **Phoenix Contact `1757019` (`MSTB 2,5/ 2-ST-5,08`)** plug, insert the wire matching the PCB silkscreen labels **`PS+` (left, Pin 1)** and **`PS−` (right, Pin 2)**, and tighten snugly with no stray copper whiskers.
3. Plug the keyed connector straight down into **`J5` (`1755736` `MSTBVA 2,5/ 2-G-5,08`)**. Because the header is shrouded and keyed, it **only fits one way** once wired correctly.
4. Put an appropriately rated switch, relay, or low-side N-MOSFET (rated `> 10 A` pulsed, low $R_{DS(\text{on})}$) in series with the battery/supply feed — **do NOT power from a microcontroller pin**.

---

## 4. How `D1` and `C1` Protect Your Circuit

- **`D1` (`VS-10WQ045FNHM3`, `10 A / 45 V` Schottky DPAK):** When an external switch or MOSFET turns **OFF**, the spinning motor's magnetic field tries to keep current flowing (`inductive kick`), causing a dangerous negative voltage spike. `D1` gives that inductive current a safe `~0.41–0.53 V` recirculation loop back through the motor (`Pins 1, 3 Anode → PS−`; `Pins 2, 4 Cathode Tab → PS+`), protecting your switch/Arduino circuit.
- **`C1` (`100 nF`, `50 V`, `X7R`, `0805`):** Soldered `6 mm` from `J5` across `PS+` and `PS−`, shunting high-frequency motor commutator brush sparks (`EMI`) cleanly before they radiate along your battery leads.

---

## 5. Student Inspection & Bring-Up Checklist

1. **Visual Polarity Check:** Confirm `D1` metallic tab faces **left (`PS+`)** toward the `8.0 mm` hole edge and two leads face **right (`PS−`)**. Confirm `C1` is intact cleanly across the middle gap.
2. **Continuity Test (`DMM Diode Mode`, NO Battery Connected):**
   - Measure `PS+` to `PS−`: red probe on `PS−`, black on `PS+` reads `~0.15–0.30 V` (Schottky forward drop, *with motor disconnected* — with motor connected, parallel winding DC resistance is very low). Reverse probes read higher blocking impedance (`motor disconnected`) and verify **no solder short** across the `0.50 mm` central gap or `J3`/`J4` `NC` pins.
3. **Motor Polarity Test:** Confirm motor terminal `+` goes to the left `6.0 mm` pad (`/PS+`) and `−` to the right `6.0 mm` pad (`/PS−`).
4. **Breadboard Mounting:** Insert bottom headers (`J1`–`J4`) into unused breadboard rows (`10.16 mm × 27.94 mm` spacing). Leave `J3` and `J4` isolated; optionally attach a multimeter or `100 kΩ` ADC divider to `S+`/`S−` (`J1`/`J2`) for voltage sensing only.

---

## 6. Repository Contents & Design Package

| Folder / File | Purpose |
| :--- | :--- |
| [R260_Motor_Breakout.kicad_pro](./R260_Motor_Breakout.kicad_pro) · [.kicad_sch](./R260_Motor_Breakout.kicad_sch) · [.kicad_pcb](./R260_Motor_Breakout.kicad_pcb) | **Active Rev B STEM Kit Edition (`25.0 × 45.0 mm`, `2 oz` copper)** |
| [BOM.csv](./BOM.csv) | Dual-variant BOM (**Config A Default** & **Config B `D1 DNP`**) with verified MPNs & datasheets |
| [FINAL_COMPLETION_AND_RELEASE_STATUS.md](./FINAL_COMPLETION_AND_RELEASE_STATUS.md) | Formal completion criteria & manufacturing hold notice |
| [docs/](./docs) | [Design Decisions](./docs/DESIGN_DECISIONS.md) · [Copper, Thermal & Verification Report](./docs/HIGH_CURRENT_DESIGN_AND_VERIFICATION_REPORT.md) · [Cleanup Report](./docs/REPOSITORY_CLEANUP_REPORT.md) · Historical Rev A Audits |
| [reference/](./reference) | Original donor PCB photographs ([Physical_Images](./reference/Physical_Images)) & sketches ([Drawing_Sketch](./reference/Drawing_Sketch)) |
| [renders/](./renders) | Verified [2D layer views](./renders/final_2D) and [3D PCB renders](./renders/final_3D) |
| [fabrication/](./fabrication) | Unreleased review-only [Gerbers](./fabrication/Gerbers), [Drill](./fabrication/Drill), and [Previews](./fabrication/Preview) (`HOLD` pending hardware test) |
| [archive/RevA_Original/](./archive/RevA_Original) | Preserved original `25.0 × 30.0 mm` reverse-engineered Rev A project |

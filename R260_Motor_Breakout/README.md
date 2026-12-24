# R260 Motor Breakout PCB — High-Current Engineering Revision (`R260_Motor_Breakout`)

> [!WARNING]
> **Status: Manufacturing-Review-Ready Prototype Package (HOLD Fabrication Pending Mechanical & Electrical Verification)**
> This repository is an **independent learning & engineering reconstruction** of an R260 DC motor breakout PCB (`25.0 × 30.0 mm` portrait, square corners, `1.6 mm` provisional thickness, green solder mask, `2 oz / 70 µm` outer copper target), upgraded for high-current transient protection (`7 A` short-duration peak design target).
>
> **Do NOT release to fabrication yet:** while schematic ERC (`0` violations) and PCB DRC (`0` violations, `0` unrouted items, `0` schematic parity issues) pass, the fitted motor's stall current, winding inductance, drive topology, bottom-side underside clearance, header pitch (`9.0 mm` provisional vs. `10.16 mm`), and `M1` slot dimensions remain unverified on the physical hardware.

---

## 1. Electrical Design Envelope & Operating-Mode Restriction

- **Supply / Motor Rating:** `3–6 V DC` R260 brushed DC motor.
- **Design Current Target:** **`7 A` short-duration peak** (based on comparable R260 brushed motors; **not** measured on this specific sample and **not** rated for continuous `7 A` operation without thermal characterization).
- **Copper Weight:** **`2 oz` (`70 µm`)** outer copper specified in the KiCad board stackup (`F.Cu` & `B.Cu`, total nominal thickness `1.60 mm`).
- **Copper Architecture:** Single-copper-layer functional routing (`F.Cu` zones only; **all 14 redundant `0.8 mm` tracks removed**; `B.Cu` retains zero tracks, zero zones, and zero vias inside a standard 2-layer KiCad PCB stack).

> [!CAUTION]
> **CRITICAL ASSEMBLY WARNING — Diode Operating-Mode Restriction (`D1`)**
> `D1` (`Vishay VS-10WQ045FNHM3`, `10 A`, `45 V` Schottky rectifier) is wired **reverse-biased directly across `PS+` (`Pins 2, 4` Cathode) and `PS−` (`Pins 1, 3` Anode)**.
> - **Configuration A — Fixed-Polarity Unidirectional Drive (`Populate D1`):** Install `VS-10WQ045FNHM3` for low-side PWM or unidirectional switching freewheel suppression. **Never reverse supply polarity.**
> - **Configuration B — Bidirectional / H-Bridge Drive (`D1 = DNP`):** Do **NOT** populate `D1`. Reversing motor polarity across `PS+`/`PS−` would forward-bias `D1` and short-circuit the H-bridge driver! Retain `C1` (`100 nF`) only and rely on the H-bridge's internal body-diode / synchronous clamp paths.

---

## 2. Upgraded Components & Datasheets

| Ref | Function | Upgraded Part / MPN | Package / KiCad Footprint | Key Electrical & Pin Mapping | Source / Datasheet |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`D1`** | Freewheel Schottky Diode (`Config A` only; `DNP` in `Config B`) | **Vishay `VS-10WQ045FNHM3`** | DPAK (`TO-252AA`), `R260_Motor_Breakout:DPAK_TO-252AA_Vishay_95519` | `10 A` $I_{F(AV)}$, `45 V` $V_{RRM}$, $V_F \le 0.53\text{ V}$ @ `10 A, 125 °C`; `Pins 1,3 (A) → /PS-`, `Pins 2,4 (K/Tab) → /PS+` | [94737 Datasheet](https://www.vishay.com/docs/94737/vs10wq045f.pdf) · [95519 Land Pattern](https://www.vishay.com/docs/95519/95519.pdf) |
| **`C1`** | Supply HF Decoupling (`Config A & B`) | **KEMET `C0805C104K5RACTU`** | `0805` (`2012 Metric`), `Capacitor_SMD:C_0805_2012Metric` | `100 nF ±10%`, `50 VDC`, `X7R`; `Pin 1 → /PS+`, `Pin 2 → /PS-` | [C0805C104K5RACTU](https://connect.kemet.com:7667/gateway/IntelliData-ComponentDocumentation/1.0/download/datasheet/C0805C104K5RACTU.pdf) |
| **`M1`** | Brushed DC Motor (`+`/`−` + `8 mm` boss) | R260 DC Motor (MPN unconfirmed) | `R260_Motor_Breakout:Motor_R260_THT_Provisional` | `Pin 1 (+) → /PS+`, `Pin 2 (−) → /PS-`, `8.0 mm` central NPTH hole | Physical measurements & sketches |
| **`J1` / `J2`** | Supply Header Pins | `1×1` `2.54 mm` Vertical Header | `Connector_PinHeader_2.54mm:PinHeader_1x01_P2.54mm_Vertical` | `J1 → /PS+`, `J2 → /PS-` (`9.0 mm` provisional spacing) | Physical measurements |
| **`J3` / `J4`** | Mechanical Support Pins | `1×1` `2.54 mm` Vertical Header | `Connector_PinHeader_2.54mm:PinHeader_1x01_P2.54mm_Vertical` | Electrically isolated (`NC` flags in schematic) | Physical measurements |

---

## 3. Component Placement (`25 × 30 mm` Portrait, Origin = Top-Left)

| Ref | Value | `(X, Y, Rot)` (mm) | Notes |
| :--- | :--- | :--- | :--- |
| `J1` | `PS+` | `(8.00, 2.30, 0°)` | Top-left supply header |
| `J2` | `PS-` | `(17.00, 2.30, 0°)` | Top-right supply header (`9.0 mm` pitch) |
| `C1` | `100nF` | `(12.50, 7.80, 0°)` | `0805` X7R `50 V` across `/PS+` & `/PS-` |
| `M1` | `R260` | `(12.50, 15.00, 0°)` | `8.0 mm` NPTH center, `6.0 mm` THT pads at `X = 3.50 / 21.50` (`18.0 mm` pitch) |
| `D1` | `VS-10WQ045FNHM3` | `(9.75, 22.78, 180°)` | Vishay `95519` DPAK; thermal tab `(8.49, 22.78)` fused into `/PS+`; anode pads `(14.75, 20.49 & 25.07)` fused into `/PS-` |
| `J3` | `NC_SUPPORT_1` | `(8.00, 28.20, 0°)` | Shifted `+0.50 mm` down from provisional `27.70 mm` to clear full `D1` DPAK courtyard |
| `J4` | `NC_SUPPORT_2` | `(17.00, 28.20, 0°)` | Preserves `9.0 mm` pitch to `J3` & `0.95 mm` pad-to-edge margin |

---

## 4. Copper Geometry, Thermal Summary & Verification

See [HIGH_CURRENT_DESIGN_AND_VERIFICATION_REPORT.md](./HIGH_CURRENT_DESIGN_AND_VERIFICATION_REPORT.md) for complete math, derivations, and physical clearance checks.

- **Copper Pour Performance (`5.8 mm` min-neck baseline, `30 mm` path @ `20 °C`):**
  - `1 oz (35 µm)` reference: $A = 0.203\text{ mm}^2 \implies R = 2.55\text{ m}\Omega$, $\Delta V_{7\text{A}} = 17.8\text{ mV}$, $P_{7\text{A}} = 0.125\text{ W}$.
  - **`2 oz (70 µm)` selected:** $A = 0.406\text{ mm}^2 \implies R = 1.27\text{ m}\Omega$, $\Delta V_{7\text{A}} = 8.92\text{ mV}$, $P_{7\text{A}} = 0.0624\text{ W}$ per rail (`2.55 mΩ` / `17.8 mV` / `0.125 W` round-trip).
  - Filled `F.Cu` zone areas: **`~2.71 cm²`** on `/PS+` and **`~2.71 cm²`** on `/PS−`, with continuous `0.50 mm` center isolation gap and `3.0 mm` corner chamfers.
- **Validation Status:**
  - Schematic ERC (`run_erc`): **`0` errors, `0` warnings, `0` info**
  - PCB DRC (`run_drc` + `kicad-cli pcb drc --refill-zones --schematic-parity`): **`0` violations, `0` unconnected items, `0` schematic parity issues**
  - Courtyard overlap check (`check_courtyard_overlaps`): **`0` overlaps, `0` boundary violations**

### Generated Visual & Review Exports

- **Schematic & PCB Views:**
  - [R260_Motor_Breakout_F.Cu_combined_top_2d_view.png](./R260_Motor_Breakout_F.Cu_combined_top_2d_view.png)
  - [R260_Motor_Breakout_F.Cu_only_2d_view.png](./R260_Motor_Breakout_F.Cu_only_2d_view.png)
  - [R260_Motor_Breakout_F.Mask_F.SilkS_2d_view.png](./R260_Motor_Breakout_F.Mask_F.SilkS_2d_view.png)
  - [R260_Motor_Breakout_F.Cu_top_3d_view.png](./R260_Motor_Breakout_F.Cu_top_3d_view.png)
  - [R260_Motor_Breakout_F.Cu_bottom_3d_view.png](./R260_Motor_Breakout_F.Cu_bottom_3d_view.png)
- **Production Review Preview (HOLD — Not Released for Manufacturing):**
  - [Production_Preview/Gerbers](./Production_Preview/Gerbers) (`F.Cu`, `B.Cu`, `F.Paste`, `F.Silkscreen`, `B.Silkscreen`, `F.Mask`, `B.Mask`, `Edge.Cuts`, `F.Fab`, `.gbrjob` declaring `0.07 mm / 2 oz` copper)
  - [Production_Preview/Drill](./Production_Preview/Drill) (Separate `PTH.drl` & `NPTH.drl` + `.svg` drill maps)
  - [Production_Preview/R260_Motor_Breakout_Gerber_Drill_Preview.png](./Production_Preview/R260_Motor_Breakout_Gerber_Drill_Preview.png) · [Production_Preview/R260_Motor_Breakout_Schematic_Preview.png](./Production_Preview/R260_Motor_Breakout_Schematic_Preview.png) · [Production_Preview/R260_Motor_Breakout_F.Paste_preview.png](./Production_Preview/R260_Motor_Breakout_F.Paste_preview.png)

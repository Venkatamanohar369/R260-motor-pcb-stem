# R260 Motor Breakout — High-Current Design Calculations, Thermal & Verification Report

**Project Directory:** `D:\Github Projects\diy-stem-kit-pcbs\R260_Motor_Breakout`  
**Revision Date:** 2026-12-24  
**Backup Created Prior to Upgrade:** [Backups/pre_highcurrent_upgrade_20261224_2327](./Backups/pre_highcurrent_upgrade_20261224_2327)  
**Manufacturing Status:** **HOLD — Review Package Only (Not Approved for Release)**

---

## 1. Electrical Design Envelope & Operating Restrictions

| Parameter | Value / Specification | Evidence / Basis |
| :--- | :--- | :--- |
| **Motor Type** | R260 brushed DC motor (`3–6 V DC`) | User physical inspection & project specification |
| **Short-Duration Peak Current Target** | **`7 A` peak** | Engineering design target for comparable R260 motors (**not** measured on this unit; **not** verified for continuous `7 A` operation) |
| **Copper Specification** | **`2 oz` (`70 µm`)** `F.Cu` & `B.Cu`, `1.60 mm` nominal FR4 stackup | Selected for `7 A` peak drop & heat spreading; encoded in `.kicad_pcb` stackup & `.gbrjob` |
| **Signal Layer Usage** | **Single-layer functional copper (`F.Cu` solid zones only)** | `0` signal tracks (`14` redundant `0.8 mm` tracks removed), `0` vias, `0` copper objects on `B.Cu` |

### Operating-Mode Restriction (Unidirectional vs. Bidirectional H-Bridge)

`D1` is connected **directly across `PS+` and `PS−`** (`Pins 2, 4` Cathode → `/PS+`; `Pins 1, 3` Anode → `/PS−`):
- **Configuration A (Fixed-Polarity / Unidirectional PWM):** Populate `D1` (`Vishay VS-10WQ045FNHM3`). Reversing input polarity forward-biases `D1` directly across the supply.
- **Configuration B (Bidirectional / Reversing H-Bridge):** Mark `D1` as **DNP (Do Not Populate)**. Keep `C1` (`100 nF`, `50 V`, `X7R`, `0805`). Use the H-bridge driver's internal body diodes or external four-quadrant clamp network.

---

## 2. Main Power Copper Resistance, Voltage Drop & Loss Calculations

### 2.1 Reference Neck Comparison (`w = 5.8 mm`, `L = 30 mm`, $\rho_{20^\circ\text{C}} = 1.7241 \times 10^{-8}\text{ }\Omega\cdot\text{m}$, $\alpha = 0.00393\,^\circ\text{C}^{-1}$)

| Copper Weight (`t`) | Cross-Section $A = w \cdot t$ | $R$ @ `20 °C` | $\Delta V$ @ `7 A, 20 °C` | $P_{\text{loss}}$ @ `7 A, 20 °C` | $R$ @ `75 °C` | $\Delta V$ @ `7 A, 75 °C` | $P_{\text{loss}}$ @ `7 A, 75 °C` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`1 oz` (`35 µm`) Reference** | `0.2030 mm²` | `2.548 mΩ` | `17.84 mV` | `0.1248 W` | `3.099 mΩ` | `21.69 mV` | `0.1518 W` |
| **`2 oz` (`70 µm`) Selected (Single Rail)** | `0.4060 mm²` | **`1.274 mΩ`** | **`8.92 mV`** | **`0.0624 W`** | **`1.549 mΩ`** | **`10.85 mV`** | **`0.0759 W`** |
| **`2 oz` (`70 µm`) Round-Trip (`PS+ + PS−`)** | `0.4060 mm²` | **`2.548 mΩ`** | **`17.84 mV`** | **`0.1248 W`** | **`3.099 mΩ`** | **`21.69 mV`** | **`0.1518 W`** |

### 2.2 Actual Updated PCB Copper Zone Geometry Audit

- **Polygon Extension:** Extended `/PS+` and `/PS−` bottom boundaries from `Y = 23.80 mm` to `Y = 26.25 mm` while preserving the symmetrical `3.0 mm` lower chamfers (`(0.4, 23.25)→(3.4, 26.25)` and `(21.6, 26.25)→(24.6, 23.25)`), `0.50 mm` continuous midline isolation (`X = 12.25..12.75 mm`), and `0.30 mm` clearance around the `8.0 mm` central NPTH hole (`R = 4.30 mm` copper keepout circle).
- **Measured `F.Cu` Zone Areas (from `1200×1440` `F.Cu` export):**
  - `/PS+` copper area: **`271.3 mm²` (`2.71 cm²`)**
  - `/PS−` copper area: **`271.3 mm²` (`2.71 cm²`)**
- **Bottleneck Inspection Along Main Current Path (`J1/J2 → M1/1, M1/2`):**
  - Around `C1` (`Y = 5.60..10.95 mm`): each side arm spans `11.85 mm` (`X = 0.40..12.25` / `12.75..24.60`) above `M1`.
  - Beside central `8.0 mm` cutout (`Y = 15.0 mm`): gross width between `X = 0.40` and `8.20 mm` is `7.80 mm`; subtracting the `1.00 mm` wide `M1` THT slot leaves **`6.80 mm`** net solid copper (`> 5.8 mm` nominal width).
  - Extreme top supply-header finger (`Y = 1.10..5.60 mm`, `X = 5.10..9.20 mm`): **`4.10 mm` gross width** (`3.10 mm` net around the `1.00 mm` drill hole over `~4.5 mm` length), contributing only **`0.358 mΩ`** (`2.50 mV` drop, `0.0175 W` at `7 A, 20 °C`) in `2 oz` copper. Note that actual contact resistance of a `2.54 mm` square header pin (typically `10–30 mΩ`) will exceed PCB copper resistance if a single header pin is used at `7 A` continuous.
- **Redundant Track Removal Verified:** All `14` embedded `0.8 mm` tracks have been removed from `R260_Motor_Breakout.kicad_pcb`. `summarize_net_copper` confirms `trackCount = 0`, `viaCount = 0`, `zoneCount = 1`, `shape = "zones_only"` on both `/PS+` and `/PS−`, with `solid` zone connections to every pad and `0` unconnected items in KiCad DRC.

---

## 3. Diode Upgrade (`VS-10WQ045FNHM3`) & Parameterized Thermal Analysis

### 3.1 Vishay `94737` Datasheet Parameters (`VS-10WQ045FNHM3`)

- **Device Type:** Surface-mount Schottky rectifier, `DPAK` (`TO-252AA`), single-die: **Pins 1 & 3 = Anode**, **Pin 2 (cropped) & Pin 4 (tab) = Cathode**.
- **Ratings:** $V_{RRM} = 45\text{ V}$, $I_{F(AV)} = 10\text{ A}$, $T_J = -40\text{ to }+175\,^\circ\text{C}$.
- **Forward Drop Model (`94737`):** $V_{F(\text{TO})} = 0.255\text{ V}$, $r_t = 22\text{ m}\Omega$ (at $T_J = 175\,^\circ\text{C}$), $V_{F,\max} = 0.53\text{ V}$ @ $10\text{ A}, T_J = 125\,^\circ\text{C}$.
  - At $I_{\text{pk}} = 7\text{ A}$: piecewise linear $V_F(7\text{ A}) \approx 0.255 + 7 \times 0.022 = \mathbf{0.409\text{ V}}$; conservative ceiling $V_{F,\max} = \mathbf{0.53\text{ V}}$.
- **Surge Capability:** $I_{FSM} = 400\text{ A}$ ($5\,\mu\text{s}$ sine / $3\,\mu\text{s}$ rect.) and $75\text{ A}$ ($10\text{ ms}$ sine / $6\,\mu\text{s}$ rect. in datasheet: `10 ms` sine) — `7 A` peak sits `>10×` below the `10 ms` non-repetitive surge limit.
- **Thermal Resistances:** $R_{\theta JC} = 2.0\,^\circ\text{C/W}$ (DC), $R_{\theta JA} = 50\,^\circ\text{C/W}$ (datasheet mounted on `1 in² = 6.45 cm²`, `2 oz` pad).

> [!IMPORTANT]
> **Thermal Area Caveat on This Breakout (`2.71 cm²` Single-Sided Copper)**
> Our `/PS+` zone fused to `Pad 4` (`Cathode`) provides **`2.71 cm²`** of `2 oz` copper on `F.Cu` only (~`42%` of Vishay's `6.45 cm²` `1 in²` reference area, with no thermal vias to `B.Cu`). Therefore, actual still-air $R_{\theta JA}$ on this PCB is likely **higher than `50 °C/W`** (estimated `~65–80 °C/W` unverified without thermal camera/thermocouple measurement).

### 3.2 Conduction Loss & Continuous Duty-Cycle Bound

Let instantaneous conduction dissipation during a $7\text{ A}$ freewheel interval be:
- Nominal model ($V_F = 0.409\text{ V}$): $P_{\text{inst}} = 7\text{ A} \times 0.409\text{ V} = \mathbf{2.86\text{ W}}$
- Conservative ceiling ($V_F = 0.53\text{ V}$): $P_{\text{inst}} = 7\text{ A} \times 0.53\text{ V} = \mathbf{3.71\text{ W}}$

For average diode conduction duty cycle $D_{\text{fw}} \in [0, 1]$ at ambient temperature $T_A$ and maximum allowed junction temperature $T_{J,\text{limit}}$ (using `150 °C` design target vs. `175 °C` abs. max):

$$T_J = T_A + (D_{\text{fw}} \cdot V_F \cdot I_{\text{pk}}) \cdot R_{\theta JA} \le T_{J,\text{limit}}$$

| Thermal Scenario | $R_{\theta JA}$ | $T_A$ | $P_{\max}$ ($T_J \le 150\,^\circ\text{C}$) | Max Continuous $D_{\text{fw}}$ @ $7\text{ A}, 0.53\text{ V}$ |
| :--- | :---: | :---: | :---: | :---: |
| **Datasheet 1 in² Coupon, Cool Room** | `50 °C/W` | `25 °C` | `2.50 W` | **`67.4%`** |
| **Datasheet 1 in² Coupon, Warm Enclosure** | `50 °C/W` | `50 °C` | `2.00 W` | **`53.9%`** |
| **Conservative Miniature-PCB Derated Estimate (`2.71 cm²`, `F.Cu` only)** | `75 °C/W` (est.) | `50 °C` | `1.33 W` | **`35.9%`** |

### 3.3 Parameterized Inductive Flyback Model (Unmeasured Inductance $L$)

Because the R260 armature inductance $L$ and armature resistance $R_m$ are **not measured**, inductive energy is expressed symbolically in terms of $L$ (H):

1. **Single turn-off inductive energy stored at $I_{\text{pk}} = 7\text{ A}$:**
   $$E_L = \frac{1}{2} L I_{\text{pk}}^2 = 24.5 \cdot L\text{ [Joules]}$$
   For example, across a hypothetical range $L \in [50\,\mu\text{H},\; 1\text{ mH}]$, $E_L \in [1.23\text{ mJ},\; 24.5\text{ mJ}]$ — orders of magnitude below `VS-10WQ045FNHM3`'s `10 ms` surge thermal capacity.
2. **Repetitive PWM freewheeling dissipation at switching frequency $f_{\text{sw}}$ and switch duty cycle $D_{\text{sw}}$:**
   Assuming continuous armature current $I_m \le 7\text{ A}$ freewheels exclusively through `D1` during the off-time $(1 - D_{\text{sw}})$ (low-side PWM unidirectional drive):
   $$P_{\text{diode,PWM}} \approx V_F(I_m) \cdot I_m \cdot (1 - D_{\text{sw}}) \le 3.71\text{ W} \cdot (1 - D_{\text{sw}})$$
   **Suitability Verdict:** `VS-10WQ045FNHM3` is electrically well-suited for `7 A` short-duration peak pulses and moderate-duty low-side PWM flyback when the diode average dissipation stays below `~1.3 W` continuous on this `2.71 cm²` single-sided board (`D_fw <= ~35%` at `7 A`, `50 °C` ambient). It is **not** verified for sustained high-duty (`>50%` continuous) `7 A` freewheeling at elevated ambient without adding thermal vias/`B.Cu` copper or reducing ambient temperature.

---

## 4. Physical, Footprint & Visual Clearance Verification

- **Vishay `95519` Land Pattern Implemented (`DPAK_TO-252AA_Vishay_95519.kicad_mod`):**
  - `Pad 4` (Cathode thermal tab): `6.23 × 6.74 mm` at PCB `(8.49, 22.78) mm`, net `/PS+` (`F.Cu`, `F.Mask`).
  - `Pad 2` (Cathode tie): `1.00 × 1.00 mm` at `(10.85, 22.78) mm` inside `Pad 4`, net `/PS+`.
  - `Pad 1 & Pad 3` (Anode leads): `2.38 × 1.50 mm` at `(14.75, 25.07)` & `(14.75, 20.49) mm`, `4.58 mm` center-to-center (`2 × 2.29 mm` BSC), net `/PS−`.
  - `F.Paste`: 4 segmented panes (`2.70 × 2.80 mm` each, `30.24 mm²` total = `72.0%` coverage on `41.99 mm²` thermal pad) + full paste on `Pad 1, 3`.
- **Mechanical Conflict Check & Resolution (`J3`/`J4` Setback):**
  - Retaining the `8.0 mm` central NPTH hole (`Y = 15.00 ± 4.00 → 19.00 mm`) left `6.905 mm` between the motor hole (`Y = 19.00 mm`) and the previous provisional `J3`/`J4` courtyard (`Y = 25.905 mm`). Because Vishay `95519` DPAK courtyard is `7.24 mm` tall (`6.74 mm + 2 × 0.25 mm`), placing `J3`/`J4` at `27.70 mm` caused a courtyard conflict (`0.335 mm`) unless either the DPAK thermal pad was shrunk (forbidden) or `J3`/`J4` moved `0.50 mm` toward the bottom edge.
  - **Implemented Resolution:** Moved `J3` & `J4` by `+0.50 mm` to `(8.00, 28.20)` and `(17.00, 28.20)`, preserving their `9.0 mm` pair spacing, keeping `0.95 mm` copper-pad-to-board-edge clearance (`> 0.53 mm` header plastic-to-edge margin), and preserving the full unshrunk Vishay `95519` land pattern with `0` courtyard overlaps.
  - **Note on `TO-252-2.step` 3D Model:** KiCad's generic `TO-252-2.step` draws a short protruding center lead stub (`Pin 2`) pointing toward `X ≈ 13 mm` above the solder-masked `/PS−` zone edge (`~0.5 mm` Z-clearance above PCB). On the physical `VS-10WQ045FN` (`95519`), `Pin 2` is cropped near the plastic body (`< 0.6 mm`).
- **Photo-Calibrated Geometry Consistency (`25 × 30 mm`):** Left/right symmetry across `X = 12.50 mm` is preserved across `J1`/`J2`, `C1`, `M1`, `J3`/`J4`, and both copper pour polygons (`271.3 mm²` each); `D1` is naturally asymmetric (`DPAK` tab left on `/PS+`, leads right on `/PS−`) cleanly fitting the lower bay beneath the `8.0 mm` boss cutout.
- **Mechanical Dimensions Still Unverified Pending Physical Calipers:**
  1. Actual `J1`–`J2` and `J3`–`J4` underside header setback (`2.30 mm` / `1.80 mm`) and `9.0 mm` vs. `10.16 mm` breadboard pitch.
  2. Exact `M1` metal tab cross-section (`1.0 × 2.4 mm` provisional oval slot) and housing bottom standoff / `D1` DPAK height (`2.39 mm` max) under motor end-bell clearance.
  3. Confirmation of `0805` `C1` copper pads (`1.00 × 1.45 mm`) and actual `B.Cu` side of the original donor sample.

---

## 5. Final Verification Results

| Check | Tool / Command | Result |
| :--- | :--- | :--- |
| **Schematic ERC** | KiCad MCP `run_erc` | **`0` Errors, `0` Warnings, `0` Info** |
| **PCB DRC (JSON + Parity + Refill)** | `kicad-cli pcb drc --refill-zones --schematic-parity --severity-all` & MCP `run_drc` | **`0` Violations, `0` Unconnected Items, `0` Schematic Parity Issues** |
| **Courtyard Overlaps** | MCP `check_courtyard_overlaps` (`include_boundary: true`) | **`0` Overlaps, `0` Boundary Violations (`7` footprints)** |
| **Net Copper Audit** | MCP `summarize_net_copper` (`/PS+`, `/PS-`) | Both `zones_only` on `F.Cu` (`0` tracks, `0` vias, `1` zone each) |
| **Board Stackup** | MCP `get_stackup` & `R260_Motor_Breakout-job.gbrjob` | `2` copper layers (`0.07 mm / 2 oz` each), `1.44 mm` FR4 core, **`1.60 mm` nominal thickness** |
| **Drill Output** | `Production_Preview/Drill/` (`PTH.drl` & `NPTH.drl`) | `4 × 1.00 mm` header PTH (`(8,2.3)`, `(17,2.3)`, `(8,28.2)`, `(17,28.2)`), `2 × 1.0×2.4 mm` oval slots (`(3.5,15)`, `(21.5,15)`), `1 × 8.00 mm` center NPTH (`(12.5,15)`) |

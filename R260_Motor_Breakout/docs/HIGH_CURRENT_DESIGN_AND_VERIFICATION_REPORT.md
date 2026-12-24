# R260 Motor Breakout — Rev B High-Current Copper, Thermal & Verification Report

**Project Directory:** `D:\Github Projects\diy-stem-kit-pcbs\R260_Motor_Breakout`  
**Active Revision:** **Rev B STEM Kit Edition (`25.0 × 45.0 mm`, `2 oz` copper, `1.60 mm` FR4)**  
**Manufacturing Release Status:** **ENGINEERING REVIEW COMPLETE — FABRICATION RELEASE PENDING HARDWARE VALIDATION**

---

## 1. Confirmed vs. Unverified Dimensions & Operating Envelope

| Category | Item | Status |
| :--- | :--- | :--- |
| **Rev B Board & Copper** | `25.0 × 45.0 mm` square-corner portrait PCB, `1.60 mm` stackup (`2 × 0.07 mm / 2 oz` copper + `1.44 mm` FR4 + `2 × 0.01 mm` mask), `3.0 mm` copper corner chamfers, `0.50 mm` midline isolation | **Confirmed CAD Spec** |
| **Connector (`J5`) & `D1` / `C1`** | `Phoenix Contact 1755736` (`MSTBVA 2,5/2-G-5,08`, `12 A IEC / 15 A UL`, `1.40 mm` drills); `Vishay VS-10WQ045FNHM3` (`95519` land pattern); `KEMET C0805C104K5RACTU` (`0805`) | **Verified Datasheets & KiCad Footprints** |
| **Donor Motor Geometry (`M1`)** | `8.0 mm` central NPTH cutout, `6.0 mm` circular pads at `18.0 mm` pitch (`X = 3.50 / 21.50 mm`, `Y = 28.80 mm`), `2.0 mm` radial pad-to-cutout gap | **User-Confirmed Donor Geometry** |
| **Provisional / Unmeasured** | `M1` oval slot (`1.0 × 2.4 mm`), R260 stall current vs. **`7 A` peak design assumption (unmeasured)**, armature inductance $L$, `D1` DPAK height (`2.39 mm` max) clearance under assembled motor housing, donor `B.Cu` underside | **UNMEASURED / Design Assumption** |

---

## 2. Main Power Copper Calculations (`2 oz / 70 µm`)

Using annealed copper resistivity $\rho_{20^\circ\text{C}} = 1.7241 \times 10^{-8}\text{ }\Omega\cdot\text{m}$ and $\alpha = 0.00393\,^\circ\text{C}^{-1}$ ($\rho_{75^\circ\text{C}} = 2.097 \times 10^{-8}\text{ }\Omega\cdot\text{m}$), at peak design current $I_{\text{pk}} = 7\text{ A}$:

| Copper Path / Baseline | Width $w$ | Length $L$ | Thickness $t$ | Cross-Section $A$ | Peak $J$ @ `7 A` | $R$ @ `20 °C` | $\Delta V$ @ `7 A, 20 °C` | $P$ @ `7 A, 20 °C` | $R$ @ `75 °C` | $P$ @ `7 A, 75 °C` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`1 oz` Reference Baseline** | `5.80 mm` | `30.0 mm` | `35 µm` | `0.2030 mm²` | `34.48 A/mm²` | `2.548 mΩ` | `17.84 mV` | `0.1248 W` | `3.099 mΩ` | `0.1518 W` |
| **`2 oz` Reference Baseline** | `5.80 mm` | `30.0 mm` | `70 µm` | `0.4060 mm²` | `17.24 A/mm²` | **`1.274 mΩ`** | **`8.92 mV`** | **`0.0624 W`** | `1.549 mΩ` | `0.0759 W` |
| **Rev B Min Neck Beside `8 mm` Cutout (`J5 → M1`)** | `6.80 mm` *(net of `1 mm` slot)* | `22.6 mm` | `70 µm` | **`0.4760 mm²`** | `14.71 A/mm²` | **`0.819 mΩ`** | **`5.73 mV`** | **`0.0401 W`** | `0.996 mΩ` | `0.0488 W` |
| **Rev B Broad Zone Around `J1/J2` (`J5 → M1`)** | `10.15 mm` *(net of `1.7 mm` pad)* | `22.6 mm` | `70 µm` | **`0.7105 mm²`** | `9.85 A/mm²` | **`0.548 mΩ`** | **`3.84 mV`** | **`0.0269 W`** | `0.667 mΩ` | `0.0327 W` |

- **Actual Filled Zone Areas (measured from `1200 × 2160` `F.Cu` export):**
  - `/PS+` copper pour: **`449.9 mm²` (`4.50 cm²`)**
  - `/PS−` copper pour: **`450.0 mm²` (`4.50 cm²`)**
- **Copper Design Caveat:** Even though PCB copper IR losses at `7 A` are negligible (`< 0.1 W` total across both rails, `< 15 A/mm²` in `2 oz` copper), **copper resistance calculations alone do not guarantee thermal safety** of solder joints, connector pin contact resistance, or `D1` junction temperature under sustained PWM or locked-rotor conditions.

---

## 3. Diode (`VS-10WQ045FNHM3`) Thermal & Symbolic Transient Analysis

### 3.1 Official Vishay Datasheet (`94737`) Parameters

- **Package & Pinout:** `DPAK (TO-252AA)`, single die: **Pins 1, 3 = Anode (`/PS−`)**; **Pin 2 (cropped stub) & Pin 4 (tab) = Cathode (`/PS+`)**.
- **Ratings:** $V_{RRM} = 45\text{ V}$, $I_{F(AV)} = 10\text{ A}$ (rated under manufacturer test conditions at $T_C \le 133\,^\circ\text{C}$), $T_J = -40\text{ to }+175\,^\circ\text{C}$.
- **Forward Voltage:** $V_{F,\max} = 0.53\text{ V}$ @ `10 A`, $T_J = 125\,^\circ\text{C}$; linear model $V_{F(\text{TO})} = 0.255\text{ V} + I_F \cdot 22\text{ m}\Omega$ (`0.409 V` at `7 A`).
- **Thermal Resistances:** $R_{\theta JC} = 2.0\,^\circ\text{C/W}$ (DC); $R_{\theta JA} = 50\,^\circ\text{C/W}$ *(datasheet mounting pad condition — **not directly guaranteed for this `4.50 cm²` single-sided PCB without thermal vias**)*.
- **Surge Limits:** $I_{FSM} = 400\text{ A}$ (`5 µs` sine / `3 µs` rect.) and `75 A` (`10 ms` sine).

### 3.2 Symbolic Inductive Flyback Energy & Operating Restrictions

Because the R260 armature winding inductance $L$ is **unknown**, stored magnetic energy at $I_{\text{pk}} = 7\text{ A}$ is kept **strictly symbolic**:

$$E = \frac{1}{2} L I^2 = 0.5 \times L \times (7\text{ A})^2 = 24.5 \cdot L\text{ [J]}$$

Instantaneous forward power dissipation during a short-duration `7 A` freewheel event is:

$$P_{\text{inst}} = V_F \cdot I_{\text{pk}} \approx (0.409\text{ to }0.53\text{ V}) \times 7\text{ A} = \mathbf{2.86\text{ to }3.71\text{ W}}$$

With a steady-state ambient $T_A$, diode conduction power is $P_{\text{avg}} = \frac{T_J - T_A}{R_{\theta JA}}$. **No continuous duty-cycle limit is claimed or guaranteed by the manufacturer for uncharacterized PCB copper (`F.Cu`-only `4.50 cm²` pour without thermal characterization).** Accordingly, the following operating restrictions apply:

- **Treat `7 A` as a short-duration peak target only** (e.g., motor startup transient), never continuous.
- **Do not stall or mechanically block the motor.**
- **Do not operate above `6 V DC` (`5 V` nominal regulated supply).**
- **Do not reverse supply polarity** (`D1` is a flyback diode, not reverse-battery protection).
- **Do not use an H-bridge or bidirectional driver with `D1` populated (`Config B` requires `D1 = DNP`).**
- **Avoid repetitive high-frequency PWM switching** unless complete driver + diode thermal performance is measured on the physical assembly.

---

## 4. Verification Matrix (`0` CAD Errors / Warnings)

| Verification Check | Tool / Method | Observed Outcome |
| :--- | :--- | :--- |
| **Schematic ERC & Validation** | MCP `run_erc(severity: all)` & `validate_schematic` | **`0` Errors, `0` Warnings, `0` Info; `valid: true` (`8` components)** |
| **PCB DRC + Zone Refill + Parity** | `kicad-cli pcb drc --refill-zones --schematic-parity --severity-all` | **`0` Violations, `0` Unconnected Items, `0` Schematic Parity Issues** |
| **Courtyard Overlaps & Boundary** | MCP `check_courtyard_overlaps` | **`0` Overlaps, `0` Boundary Violations (`8` footprints in `25 × 45 mm`)** |
| **Copper Pour & Net Isolation** | MCP `summarize_net_copper` (`/PS+`, `/PS-`) & `get_component_pads` | Both `zones_only` on `F.Cu` (`0` tracks, `0` vias); all `14` assigned pads verified |
| **Drill Output (Separate PTH/NPTH)** | [R260_Motor_Breakout-PTH.drl](../fabrication/Drill/R260_Motor_Breakout-PTH.drl) & [NPTH.drl](../fabrication/Drill/R260_Motor_Breakout-NPTH.drl) | `4 × 1.00 mm` PTH (`J1`–`J4`), `2 × 1.40 mm` PTH (`J5`), `2 × 1.0 × 2.4 mm` slots (`M1`), `1 × 8.00 mm` NPTH |
| **Gerber & Stackup Job File** | [R260_Motor_Breakout-job.gbrjob](../fabrication/Gerbers/R260_Motor_Breakout-job.gbrjob) | `2` copper layers (`0.07 mm / 2 oz` each), `1.44 mm` FR4, **`1.60 mm`** finished thickness |
| **Visual Inspection** | Inspected 2D layers, `F.Paste`, Top/Bottom 3D renders, Gerber/Drill & Schematic previews | Zero silkscreen-over-pad clipping, full DPAK/MSTBVA/0805/M1 clearance confirmed |

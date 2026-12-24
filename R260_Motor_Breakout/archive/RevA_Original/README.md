# R260 Motor Breakout PCB — KiCad 10 Reverse-Engineering Reconstruction (`R260_Motor_Breakout`)

> [!WARNING]
> **Status: Work in Progress – Reverse Engineering (Not Manufacturing-Ready)**
> This repository is an ongoing **independent learning project** to reverse-engineer and reconstruct an R260 DC motor breakout PCB used in an EdgeFX STEM kit. **This is not an official EdgeFX design, and it is not claimed to be an exact dimensional reproduction yet.**
>
> The KiCad 10 schematic and PCB (`25.0 × 30.0 mm` portrait, square corners, `1.6 mm` provisional thickness, green solder mask) have been reconstructed from the user's handwritten measurement drawings in [Drawing Sketch](./Physical%20Images/Drawing%20Sketch) and the reference photographs in [Physical Images](./Physical%20Images), passing schematic ERC (`0` violations) and PCB DRC (`0` violations). However, **several secondary caliper dimensions (edge setbacks, SMD pad dimensions, motor slot size, `B.Cu` underside) and motor electrical ratings remain unverified**. Do **not** fabricate this board until all remaining measurements are confirmed.

> [!NOTE]
> **Disclaimer & Redistribution Notice**
> - **Independent Project:** This is an independent learning project, not an official EdgeFX design, and does not imply endorsement by or affiliation with EdgeFX.
> - **Redistribution:** No original EdgeFX schematics or proprietary design files are included in this repository. Reference photographs and sketches are stored in [Physical Images](./Physical%20Images). Public redistribution of the original board layout should not be assumed to be permitted; obtain EdgeFX permission before publishing any reproduced layout. (The `EdgeFX` silkscreen brand mark visible in the reference photo is intentionally omitted from the KiCad PCB.)

---

## 1. Confirmed vs. Provisional Design Parameters (`25 × 30 mm` Portrait)

Origin `(0, 0)` = top-left PCB corner (`+X` right `0..25 mm`, `+Y` down `0..30 mm`).

| Category | Recorded Items |
| :--- | :--- |
| **User-Confirmed & Drawing Measurements** | **PCB:** `25.0 mm` wide (`X`) × `30.0 mm` long (`Y`), square `90°` `Edge.Cuts` corners, `1.6 mm` provisional standard thickness (`1.0–2.0 mm` range), green solder mask. **Motor (`M1`):** R260 `3–6 V DC`, `~20 mm` body diameter, `~37–38 mm` overall axial motor+shaft length (`Z`-axis below `B.Cu`), `8.0 mm` central NPTH cutout at `(12.50, 15.00)`, two `6.0 mm` circular THT terminal pads at `(3.50, 15.00)` and `(21.50, 15.00)` (`18.0 mm` center-to-center, `9.0 mm` per side from center, `2.0 mm` edge-to-edge gap to central cutout). **Copper Pours:** Left L-shaped (`/PS+`) and right reverse-L-shaped (`/PS−`) `F.Cu` polygons with `3.0 mm` corner chamfers (`solid` pad ties, `0.50 mm` isolation gap). **Components:** `D1` `1N4148` SMD (`Cathode → PS+`, `Anode → PS−`), `C1` `0.1 µF` SMD across `PS+`/`PS−`, `J1`/`J2` (`PS+`/`PS−`) at top, `J3`/`J4` (`NC1`/`NC2`) isolated at bottom. |
| **Provisional / Pending Caliper Check** | `J1`–`J2` and `J3`–`J4` **`9.0 mm`** (`0.9 cm`) center-to-center pair spacing (`X = 8.00 / 17.00 mm`) and `2.30 mm` edge setback (`Y = 2.30 / 27.70 mm`); `M1` oval terminal slot (`1.0 × 2.4 mm`); `D1` physical copper pad size (`Diode_SMD:D_MiniMELF`); `C1` package/pad size (`Capacitor_SMD:C_0805_2012Metric`); exact copper pour outer edge margins (`0.40 mm` / `1.10 mm`) and neck widths; PCB thickness (`1.6 mm`). |
| **Unverified / Electrical** | `B.Cu` underside inspection beneath motor; copper weight (`1 oz` vs. `2 oz`); `C1` voltage/dielectric; fitted motor MPN, continuous/stall current, inductance, and `1N4148` flyback transient suitability. |

---

## 2. Electrical Topology & `1N4148` Suitability Flag

- **Schematic ([R260_Motor_Breakout.kicad_sch](./R260_Motor_Breakout.kicad_sch)):**
  - `/PS+`: `J1` (`PS+`), `M1/1` (`+`), `C1/1`, `D1/1` (**Cathode `K`**).
  - `/PS-`: `J2` (`PS-`), `M1/2` (`−`), `C1/2`, `D1/2` (**Anode `A`**).
  - `J3` (`NC_SUPPORT_1`) and `J4` (`NC_SUPPORT_2`): KiCad No-Connect (`X`) flags, electrically isolated.

> [!CAUTION]
> **Reverse-Polarity & `1N4148` Transient Suppression Warning**
> 1. **Unidirectional Only:** Reversing supply polarity or driving with a bidirectional H-bridge forward-biases `D1` (`1N4148`) across `PS+` and `PS−`.
> 2. **Surge Rating Unverified:** `1N4148` (`~150–200 mA` $I_{F(AV)}$) suitability for motor inductive transient suppression is **unverified** until the fitted motor's stall current, winding inductance, and drive topology are measured.

---

## 3. Component Coordinates (`25 × 30 mm` Portrait)

See [BOM.csv](./BOM.csv) and [UPDATED_PHYSICAL_MEASUREMENT_AUDIT.md](./UPDATED_PHYSICAL_MEASUREMENT_AUDIT.md) for full details.

| Ref | Function | Value | KiCad Footprint | `(X, Y, Rot)` (mm) |
| :--- | :--- | :--- | :--- | :--- |
| `M1` | R260 Motor (`+`/`−` + `8 mm` cutout) | `R260` | `R260_Motor_Breakout:Motor_R260_THT_Provisional` | `(12.50, 15.00, 0°)` |
| `C1` | `0.1 µF` SMD Capacitor | `100nF` | `Capacitor_SMD:C_0805_2012Metric` | `(12.50, 7.80, 0°)` |
| `D1` | `1N4148` MiniMELF Diode (`K→PS+`) | `1N4148` | `Diode_SMD:D_MiniMELF` | `(12.50, 22.20, 0°)` |
| `J1` | `PS+` Header (`1×1` `2.54 mm`) | `PS+` | `Connector_PinHeader_2.54mm:PinHeader_1x01_P2.54mm_Vertical` | `(8.00, 2.30, 0°)` |
| `J2` | `PS-` Header (`1×1` `2.54 mm`) | `PS-` | `Connector_PinHeader_2.54mm:PinHeader_1x01_P2.54mm_Vertical` | `(17.00, 2.30, 0°)` |
| `J3` | `NC1` Mechanical Support (`1×1`) | `NC_SUPPORT_1` | `Connector_PinHeader_2.54mm:PinHeader_1x01_P2.54mm_Vertical` | `(8.00, 27.70, 0°)` |
| `J4` | `NC2` Mechanical Support (`1×1`) | `NC_SUPPORT_2` | `Connector_PinHeader_2.54mm:PinHeader_1x01_P2.54mm_Vertical` | `(17.00, 27.70, 0°)` |

---

## 4. Verification & Generated Views

| File / Check | Status | Details |
| :--- | :--- | :--- |
| **Schematic ERC (`run_erc`)** | **Passed (`0` violations)** | `0` Errors, `0` Warnings, `0` Info |
| **PCB DRC (`run_drc`)** | **Passed (`0` violations)** | `refillZones: true`, `schematicParity: true`; `0` Errors, `0` Warnings, `0` Info |
| **FreeRouting + Ratsnest** | **Passed (`0` unrouted)** | `16` `F.Cu` tracks (`0.8 mm`, `0` vias) + `2` filled L / reverse-L `F.Cu` zones |
| **2D & 3D PCB Views** | **Generated** | [R260_Motor_Breakout_2d_view.png](./R260_Motor_Breakout_2d_view.png) & [R260_Motor_Breakout_3d_view.png](./R260_Motor_Breakout_3d_view.png) |
| **Audit Reports** | **Saved** | [UPDATED_PHYSICAL_MEASUREMENT_AUDIT.md](./UPDATED_PHYSICAL_MEASUREMENT_AUDIT.md) & [PHYSICAL_COMPARISON_REPORT.md](./PHYSICAL_COMPARISON_REPORT.md) |
| **Manufacturing Export** | **Held** | **Not manufacturing-ready** until Section 5 remaining measurements are confirmed |

---

## 5. Remaining Measurements Before Manufacturing

1. **Pin geometry (`J1`–`J4`):** Verify `9.0 mm` vs. `10.16 mm` breadboard pitch, exact `Y` edge setbacks, pin cross-section, and underside pad/drill diameters.
2. **Motor (`M1`) & passive pads (`D1`, `C1`):** Measure `M1` metal tab width/thickness and PCB slot dimensions; measure `D1` and `C1` copper pad widths, lengths, and gaps; confirm PCB thickness (`1.0–2.0 mm`).
3. **Underside & Electrical:** Inspect `B.Cu` under the motor; measure motor stall current, winding inductance, copper weight, and drive topology to validate `1N4148` transient margin.

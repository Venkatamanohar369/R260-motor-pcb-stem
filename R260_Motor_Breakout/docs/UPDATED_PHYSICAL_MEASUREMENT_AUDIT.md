# R260 Motor Breakout — Updated Physical Measurement Audit & Reconstruction Proposal

**Date:** 2026-12-24  
**Project Directory:** `D:\Github Projects\diy-stem-kit-pcbs\R260_Motor_Breakout`  
**Coordinate Convention:** Top-left PCB corner = `(0.0, 0.0) mm`; `+X` increases rightward; `+Y` increases downward; all dimensions in `mm`.

> [!WARNING]
> **Audit Only — Pending User Approval & Not Manufacturing-Ready**
> Per project instructions, **no KiCad schematic, PCB, footprint, copper zone, or routing files were modified** during this audit. Several critical geometric discrepancies and unresolved measurements between the handwritten drawings, photographs, and current KiCad layout are documented below for review and explicit approval before any KiCad changes are applied.

---

## 1. Sources Inspected

1. **Handwritten Drawings (`Physical Images/Drawing Sketch/`):**
   - **Diagram 1:** `Physical Images/Drawing Sketch/20261224_221706.jpg.jpeg`
   - **Diagram 2:** `Physical Images/Drawing Sketch/WhatsApp Image 2026-12-24 at 8.42.19 PM.jpeg` *(note: shares filename with the side-view motor photo in `Physical Images/`, distinct `2.79 MB` sketch file)*
2. **Original Physical PCB Photographs (`Physical Images/`):**
   - `Physical Images/WhatsApp Image 2026-12-24 at 8.42.19 PM.jpeg` (side profile)
   - `Physical Images/WhatsApp Image 2026-12-24 at 8.42.24 PM.jpeg` (top view)
   - `Physical Images/WhatsApp Image 2026-12-24 at 8.42.30 PM.jpeg` (flat top view)
3. **Existing Project Files:**
   - `R260_Motor_Breakout.kicad_pcb`, `R260_Motor_Breakout.kicad_sch`, `R260_Motor_Breakout.pretty/Motor_R260_THT_Provisional.kicad_mod`, `BOM.csv`, `README.md`, `PHYSICAL_COMPARISON_REPORT.md`.

---

## 2. Evidence Classification: Confirmed vs. Drawing-Extracted vs. Photo-Observed vs. Unverified

### 2.1 Confirmed User Measurements (Prompt + Diagrams)
- **PCB Outline:** `25 mm` width × `30 mm` length (`25 × 30 mm`), `1.6 mm` provisional standard thickness, green solder mask.
- **Motor (`M1`):** R260 brushed DC motor, `3–6 V DC`, `~20 mm` motor body diameter, `~37–38 mm` overall axial motor + shaft length perpendicular to PCB (`Z`-axis mechanical envelope, not an `X/Y` footprint dimension).
- **Motor Cutout & Pads:** Central inner circular feature **`8 mm` diameter** (`0.8 cm`); two side circular motor-terminal mounting features **`6 mm` diameter** each (`0.6 cm`); gap between central `8 mm` circle and each `6 mm` motor circle in Diagram 1 = **`2 mm` (`0.2 cm`)**.
- **Components & Topology:** `D1` = `1N4148` SMD (`Cathode → PS+`, `Anode → PS−`); `C1` = `0.1 µF` SMD capacitor across `PS+` and `PS−`; `NC1` & `NC2` mechanically present and electrically isolated; `PS+` & `PS−` active supply pins.

### 2.2 Dimensions & Notes Extracted Directly from Handwritten Drawings
- **Board orientation in BOTH Diagram 1 and Diagram 2:** **Portrait (`25.0 mm` wide along `X` × `30.0 mm` long along `Y`)**:
  - Top edge (`25 mm` span): two `PS` pins (`PS+`, `PS−`).
  - Bottom edge (`25 mm` span): two `NC` pins (`NC1`, `NC2`).
  - Left & Right of central `8 mm` cutout: the two `6 mm` motor terminal features.
  - Above central cutout (between `PS` pins and center): `0.1 µF` SMD capacitor pads.
  - Below central cutout (above `NC` pins): `1N4148` diode (`Black` cathode side and `VCC` polarity note shown underneath).
- **Diagram 1 (`20261224_221706.jpg.jpeg`) annotations:**
  - `2.5 cm` (`25 mm`) top edge, `3 cm` (`30 mm`) side edge.
  - `0.8 cm diameter` (`8 mm`) pointing to central circle.
  - `0.6 diameter` (`6 mm`) pointing to side motor terminal circle.
  - `distance is 0.2 cm` (`2 mm`) pointing to the radial gap between the `8 mm` central circle and the `6 mm` motor terminal circles.
  - `Auto adjust the distance` pointing to the pin-to-motor spacing arrows.
  - `This small copper square -> uses the exact values of pins used in ESP boards` (standard `2.54 mm` pitch male header pin pad/drill geometry).
- **Diagram 2 (`Drawing Sketch/WhatsApp Image 2026-12-24 at 8.42.19 PM.jpeg`) annotations:**
  - `2.5 CM` top edge, `3 CM` left edge.
  - **`0.3 CM` (`3 mm`)** arrow pointing to the **top-right angled/chamfered corner edge of the copper-pour polygon** (four angled/chamfered outer copper corners, while the outer `25 × 30 mm` PCB border is drawn rectangular).
  - **`0.9 CM` (`9 mm`)** written between the two top `PS` pin squares along the `2.5 CM` edge.
  - **`distance 0.9 cm`** arrow at the bottom edge pointing to the lower span/projection below `1N4148` / between `NC` pins.
  - **`0.8 diameter`** pointing to the central circular cutout.
  - **`0.1 uF SMD capacitor`** pointing to the two SMD pads above the central octagonal motor area.
  - **`1N4148`** box below with **`Black`** (left) and **`VCC`** (right) polarity labels, and two distinct **L-shaped (left)** and **reverse-L-shaped (right)** copper regions wrapping around the central motor area.

### 2.3 Physical Observations from Photographs (`Physical Images/`)
- **Board orientation (`8.42.24 PM.jpeg`, `8.42.30 PM.jpeg`):** Photographed in landscape (`30 mm` horizontal × `25 mm` vertical; pixel ratio `1221 / 1022 = 1.195 ≈ 30 / 25`). Rotating the photos **90° CCW** aligns them directly with Diagrams 1 & 2 (`0.1uF` and `PS` pins at top, `1N4148` and `NC` pins at bottom, motor terminals left and right)!
- **Diode `D1` package (`8.42.30 PM.jpeg` at native `2296 × 4080`):** Confirmed **leadless glass SMD `MiniMELF` (`SOD-80` / `LL-34`)** with flush silver cylindrical end-caps soldered in fillets onto two SMD pads (not axial wire leads). Black cathode band faces the `+` (`PS+`) copper pour; orange internal die faces `−` (`PS−`). *(Note: Diagram 2 places `Black` on the left and `VCC` on the right; confirm whether `PS+` is on the left or right in portrait view—rotating `8.42.30 PM.jpeg` 90° CCW puts `+`/`PS+` on the **left** and `−`/`PS−` on the **right**, which matches `Black` = cathode on the left!)*
- **Capacitor `C1` (`8.42.30 PM.jpeg`):** Unpopulated rectangular HASL pads with flanking silkscreen lines consistent with `0805` (`C_0805_2012Metric`), solid copper tie.
- **Outer PCB Corners vs. Copper Corners (`8.42.30 PM.jpeg`):** The outer FR4 PCB (`Edge.Cuts`) has sharp rectangular `90°` corners; the **copper pour polygon** inside has `~45°` angled/chamfered corners (`0.3 cm` in Diagram 2).
- **Motor Pads & Boss (`8.42.19`, `8.42.24`, `8.42.30 PM.jpeg`):** Slotted THT tabs soldered onto large circular HASL pads (`solid` copper connection, no thermal-relief spokes); yellow plastic boss centered in the circular cutout with narrow radial clearance.
- **External Pins (`J1`–`J4`):** Four `1×1` black-shrouded vertical male `2.54 mm` pins. Notice in `8.42.30 PM.jpeg`: the vertical distance along the `25 mm` edge between `J1` and `J2` (and between `J3` and `J4`) measures `~10.9 mm` visually (`4 × 2.54 mm = 10.16 mm` center-to-center, whose **inner pad-to-pad edge gap** is `~8.5–9.0 mm`, matching `0.9 cm` drawn between the inner edges of the two squares in Diagram 2!).

### 2.4 Critical Geometric Discrepancy: `9 mm` Motor Terminal Spacing vs. Diagram 1
> [!CAUTION]
> **Geometric Conflict Requiring Clarification Before KiCad Edit:**
> The prompt states *"Distance between the two motor terminal centres: 9 mm"* alongside *"Central inner circular feature: 8 mm diameter"* and *"Two side circular motor-terminal mounting features: 6 mm diameter each"*.
> - **Geometry check:** If two `6 mm` diameter pads (`radius = 3.0 mm`) had centres only `9.0 mm` apart (`±4.5 mm` from board centre), their inner edges would sit at `4.5 - 3.0 = 1.5 mm` from board centre—**overlapping `2.5 mm` inside the `8 mm` (`radius = 4.0 mm`) central cutout!**
> - **Diagram 1 check:** Diagram 1 explicitly marks the gap between the `8 mm` (`0.8 cm`) central hole and each `6 mm` (`0.6 cm`) motor pad as **`2 mm` (`0.2 cm`)**. That puts **each motor terminal centre at `4.0 + 2.0 + 3.0 = 9.0 mm` from the PCB centre**, making the **distance between the two motor terminal centres `2 × 9.0 = 18.0 mm`** (with total span `8 + 2(2) + 2(6) = 24.0 mm` across the `25.0 mm` width, leaving `0.5 mm` margin to each edge)!
> - **Photo check (`8.42.30 PM.jpeg`):** Visually, the two motor terminal pads are on opposite sides of the `~8–9 mm` central hole (`~16.6–18.0 mm` centre-to-centre), never `9 mm` centre-to-centre. Meanwhile, **`0.9 cm` (`9 mm`)** in Diagram 2 explicitly labels the spacing between the **`PS` / `NC` pin pairs**.

---

## 3. Existing KiCad Design vs. Updated Reference Tables

*(All coordinates below use top-left PCB corner = `(0, 0)`, `+X` right, `+Y` down.)*

### 3.1 Component Coordinate Table
*(Existing KiCad board is `30.0 × 25.0 mm` landscape; Proposed layout below follows Diagrams 1 & 2 portrait `25.0 × 30.0 mm` — `90°` CCW rotation of the photographed board so `PS+` is top-left, `PS−` is top-right, `C1` is above center, `D1` is below center, `M1+` is left, `M1−` is right.)*

| Ref | Component | Existing KiCad (`30 × 25 mm` Landscape) `(X, Y, Rot)` | Proposed Layout (`25 × 30 mm` Portrait per Drawings) `(X, Y, Rot)` | Coordinate Status |
| :--- | :--- | :--- | :--- | :--- |
| `M1` | R260 Motor (`+`/`−` + boss) | `(15.00, 12.50)` mm, `0°` | `(12.50, 15.00)` mm, `90°` (or `-90°` so Pad 1 `+` is left) | **Center confirmed (`25/2, 30/2`)** |
| `C1` | `0.1 µF` SMD Capacitor | `(21.90, 12.50)` mm, `270°` | `(12.50, 8.10)` mm, `0°` (horizontal above `M1` boss) | **Provisional** (photo/drawing proportion) |
| `D1` | `1N4148` SMD Diode | `(7.80, 12.50)` mm, `270°` | `(12.50, 22.20)` mm, `0°` (horizontal below `M1` boss, `K` left `PS+`) | **Provisional** (photo/drawing proportion) |
| `J1` | `PS+` Pin Header (`1×1`) | `(27.70, 7.42)` mm, `0°` | `(7.42, 2.30)` mm *(10.16 mm pair)* **or** `(8.00, 2.30)` mm *(9.0 mm pair)* | **Needs pin-pitch confirmation** |
| `J2` | `PS−` Pin Header (`1×1`) | `(27.70, 17.58)` mm, `0°` | `(17.58, 2.30)` mm *(10.16 mm pair)* **or** `(17.00, 2.30)` mm *(9.0 mm pair)* | **Needs pin-pitch confirmation** |
| `J3` | `NC1` Pin Header (`1×1`) | `(2.30, 7.42)` mm, `0°` | `(7.42, 27.70)` mm *(10.16 mm pair)* **or** `(8.00, 27.70)` mm *(9.0 mm pair)* | **Needs pin-pitch confirmation** |
| `J4` | `NC2` Pin Header (`1×1`) | `(2.30, 17.58)` mm, `0°` | `(17.58, 27.70)` mm *(10.16 mm pair)* **or** `(17.00, 27.70)` mm *(9.0 mm pair)* | **Needs pin-pitch confirmation** |

### 3.2 Motor Mounting Geometry Table (`M1`)

| Feature | Existing KiCad (`Motor_R260_THT_Provisional`) | Drawing / Confirmed Reference | Discrepancy & Proposed Correction | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Central Inner Hole** | `9.4 mm` dia NPTH at `(15.0, 12.5)` | **`8.0 mm` (`0.8 cm`) diameter** (Diagrams 1 & 2 + prompt) | Change NPTH drill to **`8.0 mm`** at `(12.5, 15.0)` | **Confirmed (`8.0 mm`)** |
| **Terminal Pad Outer Dia** | `6.2 mm` circular THT pads | **`6.0 mm` (`0.6 cm`) diameter** (Diagram 1 + prompt) | Change circular pad diameter to **`6.0 mm`** | **Confirmed (`6.0 mm`)** |
| **Gap (Center Hole to Pad)** | `0.50 mm` | **`2.0 mm` (`0.2 cm`)** per side (Diagram 1) | Adjust gap to `2.0 mm` (if `18.0 mm` pitch confirmed) | **Confirmed in Diagram 1** |
| **Terminal Center Spacing** | `16.6 mm` (`±8.3 mm` from center) | **`18.0 mm` (`±9.0 mm`)** derived from Diagram 1 (`4+2+3=9 mm` per side) vs. **`9.0 mm`** total in prompt (impossible) | **Hold for confirmation:** use `18.0 mm` (`±9.0 mm` from center), **not** `9.0 mm` total | **Conflict — Needs Approval** |
| **Terminal Slot / Hole** | `2.4 × 1.0 mm` oval drill | THT slotted metal motor tabs (`8.42.19 PM.jpeg`) | Keep `2.4 × 1.0 mm` provisional slot until tab measured | **Unverified** |
| **Motor Body & Shaft** | Not modeled in 2D pads (`30×25` board) | `~20 mm` body OD; `~37–38 mm` overall axial length in `Z` | Document as 3D Z-envelope below `B.Cu` only | **Confirmed (`Z`-axis)** |

### 3.3 Four-Pin Coordinate Table (`J1`–`J4`)
*(Using ESP-style `2.54 mm` header pad/drill = `1.70 × 1.70 mm` square pad, `1.00 mm` drill per Diagram 1 note; `25.40 mm` vertical span between `PS` and `NC` rows vs. `9.0 mm` vs. `10.16 mm` pair spacing.)*

| Pin | Net / Role | Existing KiCad (`30×25`) | Option A (`10.16 mm` = `4×2.54 mm` breadboard pitch, `~8.46 mm` inner gap) | Option B (`9.0 mm` exact center-to-center per Diagram 2) | Existing vs. Proposed |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `J1` | `/PS+` | `(27.70, 7.42)` mm | `(7.42, 2.30)` mm | `(8.00, 2.30)` mm | Confirm `9.0 mm` = center-to-center vs. inner-edge gap (`10.16 mm` pitch) |
| `J2` | `/PS−` | `(27.70, 17.58)` mm | `(17.58, 2.30)` mm | `(17.00, 2.30)` mm | Same as above |
| `J3` | `NC1` (isolated) | `(2.30, 7.42)` mm | `(7.42, 27.70)` mm | `(8.00, 27.70)` mm | Same as above; confirm edge setback (`2.30 mm` est.) |
| `J4` | `NC2` (isolated) | `(2.30, 17.58)` mm | `(17.58, 27.70)` mm | `(17.00, 27.70)` mm | Same as above |

### 3.4 Copper Polygon Vertex Coordinates (`F.Cu`)

#### Existing KiCad Copper Zones (`30.0 × 25.0 mm` Landscape)
- **`/PS+` (`ab9bb0e7...`, `solid`, `0.30 mm` clearance):**
  `(6.3, 12.25)`, `(6.3, 4.0)`, `(8.5, 1.0)`, `(21.0, 1.0)`, `(23.3, 4.0)`, `(23.3, 6.2)`, `(28.9, 6.2)`, `(28.9, 8.7)`, `(23.3, 8.7)`, `(23.3, 12.25)` (`162.43 mm²`)
- **`/PS-` (`3e969a54...`, `solid`, `0.30 mm` clearance):**
  `(6.3, 12.75)`, `(23.3, 12.75)`, `(23.3, 16.3)`, `(28.9, 16.3)`, `(28.9, 18.8)`, `(23.3, 18.8)`, `(23.3, 21.0)`, `(21.0, 24.0)`, `(8.5, 24.0)`, `(6.3, 21.0)` (`162.43 mm²`)

#### Proposed Custom L-Shaped & Reverse-L-Shaped Copper Polygons (Diagram 2, `25.0 × 30.0 mm` Portrait)
*(Reflects Diagram 2's two distinct `L` and reverse-`L` shapes wrapping around the central `8.0 mm` motor boss area with `3.0 mm` (`0.3 cm`) angled outer corners, `0.50 mm` central isolation gap at `X = 12.50 mm`, `solid` pad connections, `PS` top supply legs, and `NC` bottom pins left isolated on bare FR4. All non-confirmed offsets marked provisional.)*

- **Left L-Shaped Copper Region (`/PS+`, `F.Cu`, `solid` pad tie, `0.30 mm` clearance):**
  1. `(6.20, 1.10)` — top-left supply pin capture (`J1` top) *(provisional edge margin `1.10 mm`)*
  2. `(8.60, 1.10)` — inner edge of `PS+` capture
  3. `(8.60, 4.50)` — neck down toward `C1` left pad
  4. `(12.25, 4.50)` — midline stop (`0.25 mm` left of `X=12.5` for `0.50 mm` gap across `C1`)
  5. `(12.25, 10.60)` — central octagonal motor-boss top boundary (`0.40 mm` above `8 mm` cutout/keepout)
  6. `(8.50, 10.60)` — top-left chamfer around central area
  7. `(8.50, 19.40)` — *(note: `M1/1` `+` terminal at `(3.50, 15.00)` sits inside the main left wing `X: 0.8..8.5, Y: 10.6..19.4`)*
  8. `(12.25, 19.40)` — central bottom boundary (`D1` cathode pad at `Y ≈ 22.2`)
  9. `(12.25, 23.80)` — midline stop across `D1`
  10. `(3.80, 23.80)` — horizontal foot of `L` above `NC1` (`Y = 27.70` kept clear!)
  11. `(0.80, 20.80)` — bottom-left **`3.0 mm` (`0.3 cm`)** angled chamfer (`dx = 3.0, dy = 3.0`)
  12. `(0.80, 4.10)` — left vertical outer edge (`0.8 mm` from `X = 0`)
  13. `(3.80, 1.10)` — top-left **`3.0 mm` (`0.3 cm`)** angled chamfer (`dx = 3.0, dy = 3.0`)
  *(Note: In Diagram 2, the upper-left corner inside `(0.8, 1.1)`–`(6.2, 1.1)` extends to capture `J1`, forming the upper-left chamfer `3.0 mm` from `(0.8, 4.1)` to `(3.8, 1.1)` and continuing right to `J1` at `X = 7.42..8.6`!)*

- **Right Reverse-L-Shaped Copper Region (`/PS-`, `F.Cu`, `solid` pad tie, `0.30 mm` clearance):**
  Exact mirror across `X = 12.50 mm` (with `0.50 mm` gap `X = 12.25..12.75 mm`):
  1. `(12.75, 4.50)`, `(16.40, 4.50)`, `(16.40, 1.10)`, `(21.20, 1.10)`, `(24.20, 4.10)` *(top-right `3.0 mm` chamfer)*, `(24.20, 20.80)`, `(21.20, 23.80)` *(bottom-right `3.0 mm` chamfer)*, `(12.75, 23.80)`, `(12.75, 19.40)`, `(16.50, 19.40)`, `(16.50, 10.60)`, `(12.75, 10.60)`.

*(Wait: Verify against `8.42.30 PM.jpeg`! Look closely at the central area in `diag2_full.png` vs `8.42.30 PM.jpeg`: in `8.42.30 PM.jpeg`, the left and right copper zones actually **cover the motor terminals solid**, leaving only the `8 mm` central hole bare and the `0.50 mm` gap between `PS+` and `PS−`! In the proposed polygon above, `X = 0.80..12.25` covers `M1/1` at `(3.50, 15.00)` completely solid while leaving the `8 mm` NPTH hole `(12.50, 15.00)` clear by KiCad hole clearance AND leaving `J3`/`J4` at `Y = 27.70` completely outside `Y <= 23.80`!)*

### 3.5 Footprint Discrepancy Table

| Ref | Existing KiCad Footprint | Physical Reference Observation | Discrepancy | Recommended Action |
| :--- | :--- | :--- | :--- | :--- |
| `M1` | `Motor_R260_THT_Provisional` (`6.2 mm` pads, `16.6 mm` pitch, `9.4 mm` NPTH) | `8.0 mm` central cutout, `6.0 mm` terminal pads, `2.0 mm` gap (`18.0 mm` pitch per Diagram 1) | `9.4` vs `8.0 mm` hole; `6.2` vs `6.0 mm` pad; `16.6` vs `18.0 mm` pitch | Update to `8.0 mm` NPTH, `6.0 mm` pads, `18.0 mm` pitch (pending approval of `9` vs `18 mm`) |
| `D1` | `Diode_SMD:D_MiniMELF` (`SOD-80`, `3.50 mm` pitch) | Leadless glass `MiniMELF` (`SOD-80` / `LL-34`) with cylindrical metal end-caps (`8.42.30 PM.jpeg`) | **Package matches**; only exact physical pad dimensions unmeasured | Retain `Diode_SMD:D_MiniMELF` (provisional dims) |
| `C1` | `Capacitor_SMD:C_0805_2012Metric` (`1.0 × 1.45 mm`, `1.90 mm` pitch) | Unpopulated rectangular pads + flanking silkscreen lines (`0805`-like) | Evidence supports `0805`; exact pad dims unmeasured | Retain `C_0805_2012Metric` (provisional dims) |
| `J1`–`J4` | `PinHeader_1x01_P2.54mm_Vertical` (`1.7 mm` sq pad, `1.0 mm` drill) | ESP-style `2.54 mm` `1×1` vertical square pins (`1×1` silkscreen box visible) | Package matches; exact X/Y positions & `9 mm` vs `10.16 mm` spacing pending | Update coordinates once `9 mm` vs `10.16 mm` and orientation confirmed |

### 3.6 Measurements That Remain Unverified
1. Exact interpretation of **`9 mm`** on motor terminals (`9 mm` per side = `18 mm` between terminals, vs. `9 mm` between terminals which physically collides with the `8 mm` center cutout) and **`9 mm`** on `PS`/`NC` pins (`9.0 mm` center-to-center vs. `~8.5 mm` inner-edge gap of `10.16 mm` `2.54 mm`-grid pins).
2. Exact definition of **`3 mm` (`0.3 cm`)** corner annotation (copper pour `3 × 3 mm` chamfer leg vs. hypotenuse vs. offset from PCB edge; confirm `Edge.Cuts` remains sharp `90°`).
3. Exact `X/Y` distances from PCB outer edges to `J1`–`J4` pin centers, and `J1`–`J4` underside pad/drill diameters.
4. Exact `M1` motor tab dimensions (`width × thickness`), PCB slot dimensions (`length × width`), and outer margin of copper pours from PCB edges (`0.8 mm` / `1.1 mm` provisional).
5. Exact `D1` and `C1` physical copper pad width, length, and gap; `C1` voltage/dielectric rating; `B.Cu` underside copper inspection; copper weight (`1 oz` vs. `2 oz`).
6. Motor exact MPN, continuous/stall current, winding inductance, and drive topology.

---

## 4. Electrical Verification Summary (Current Project State)

- **Schematic ERC (`run_erc`):** `0` Errors, `0` Warnings, `0` Info.
- **PCB DRC (`run_drc` baseline):** `0` Errors, `0` Warnings (`R260_Motor_Breakout_drc_violations.json`).
- **PS+ and PS− Isolation:** `0.50 mm` gap between zones; `0` shorts.
- **Diode Polarity:** `D1` Pin 1 (`K`) → `/PS+`; `D1` Pin 2 (`A`) → `/PS−` (matches `8.42.30 PM.jpeg` black cathode band on `+`).
- **Capacitor Connectivity:** `C1` connected across `/PS+` and `/PS−`.
- **NC Pin Isolation:** `J3` and `J4` have KiCad No-Connect (`X`) flags, single-pad `unconnected` nets, and zero copper contact with `/PS+` or `/PS−`.
- **Motor Terminal Connections:** `M1/1` → `/PS+`, `M1/2` → `/PS−`, `M1/` (NPTH) → unconnected.
- **Schematic-to-PCB Parity:** Verified (`schematicParity: true` in DRC, `0` parity errors).

> [!CAUTION]
> **Unverified Transient-Suppression Suitability (`1N4148`):**
> `1N4148` (`~150–200 mA` $I_{F(AV)}$ small-signal diode) is **flagged as electrically unverified for motor inductive flyback suppression** until the R260 motor's **stall current, operating current, winding inductance, and drive topology** (unidirectional switch vs. PWM freewheeling vs. H-bridge) are established. Reversing polarity or using a bidirectional H-bridge will forward-bias `D1` across the power supply.

---

## 5. Approval Questions Before Implementing KiCad Corrections

Before modifying `R260_Motor_Breakout.kicad_pcb` or footprints, please confirm:
1. **Board Orientation in KiCad:** Should the KiCad PCB be rotated to **portrait (`25.0 × 30.0 mm`, `PS` top, `NC` bottom, matching Diagrams 1 & 2)** or kept in **landscape (`30.0 × 25.0 mm`, matching upright `SS`/`1N4148`/`0.1uF` photo orientation)**?
2. **Motor Terminal Center Spacing:** Confirm **`18.0 mm`** center-to-center (`9.0 mm` from center per side = `4 mm` hole radius + `2 mm` gap + `3 mm` pad radius per Diagram 1), since `9.0 mm` total center-to-center physically overlaps inside the `8.0 mm` central hole.
3. **`0.9 cm` (`9 mm`) Pin-Pair Spacing:** Confirm whether `J1`–`J2` and `J3`–`J4` are **`9.0 mm` center-to-center** or **`10.16 mm` (`4 × 2.54 mm` ESP/breadboard grid)** with `~8.5–9.0 mm` inner gap.
4. **`0.3 cm` (`3 mm`) Angled Corners:** Confirm this applies to the **four chamfered corners of the copper pour polygons** (matching Diagram 2 and photos), keeping the outer `Edge.Cuts` PCB rectangle sharp.

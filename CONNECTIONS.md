# Component Connections & Suggestions (`R260_Motor_Breakout`)

Simple pin-to-pin connection reference and practical suggestions for the **upgraded KiCad 10** board in [`upgraded/`](./upgraded).

> **Board Overview:** `25 x 30 mm`, 2-layer PCB (`F.Cu` split copper pours, no separate tracks).  
> **Status:** Passes KiCad 10 ERC/DRC (0 errors, 0 warnings); not yet fabricated or tested on hardware.

---

## 1. Exact Component-to-Component Connections

### Net-by-Net Summary

- **`PS+` (Positive Supply Rail)**
  - `J1` (`Pin 1`) ↔ `C1` (`Pin 1`) ↔ `M1` (`Pad 1`, `+`) ↔ `D1` (`Pin 2` `K` & `Pin 4` `K_TAB`)
  - *Copper:* Left-side `F.Cu` pour (`J1` and `C1` use thermal relief; `M1` and `D1` use solid copper).

- **`PS-` (Negative Supply / Ground Rail)**
  - `J2` (`Pin 1`) ↔ `C1` (`Pin 2`) ↔ `M1` (`Pad 2`, `-`) ↔ `D1` (`Pin 1` `A1` & `Pin 3` `A2`)
  - *Copper:* Right-side `F.Cu` pour (`J2` and `C1` use thermal relief; `M1` and `D1` use solid copper).

- **No-Connect (Mechanical Support Only)**
  - `J3` (`Pin 1`, `NC_SUPPORT_1`) — Isolated (no copper connection)
  - `J4` (`Pin 1`, `NC_SUPPORT_2`) — Isolated (no copper connection)

### Pin-to-Pin Table

| Ref | Part / Value | Pin / Pad | Connects To (Net) | Connected Component Pins | Board Position (`X, Y` mm) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`J1`** | `PS+` (1x1 Header) | `1` | `PS+` | `C1.1`, `M1.1 (+)`, `D1.2 (K)`, `D1.4 (Tab)` | `(7.42, 3.05)` |
| **`J2`** | `PS-` (1x1 Header) | `1` | `PS-` | `C1.2`, `M1.2 (-)`, `D1.1 (A1)`, `D1.3 (A2)` | `(17.58, 3.05)` |
| **`J3`** | `NC_SUPPORT_1` | `1` | *No Connect* | None (mechanical support only) | `(7.42, 28.45)` |
| **`J4`** | `NC_SUPPORT_2` | `1` | *No Connect* | None (mechanical support only) | `(17.58, 28.45)` |
| **`C1`** | `0.1µF` 50 V (`0805`) | `1` | `PS+` | `J1.1`, `M1.1`, `D1.2`, `D1.4` | `(11.55, 7.80)` |
| **`C1`** | `0.1µF` 50 V (`0805`) | `2` | `PS-` | `J2.1`, `M1.2`, `D1.1`, `D1.3` | `(13.45, 7.80)` |
| **`M1`** | `R260` DC Motor | `1` (`+`) | `PS+` | `J1.1`, `C1.1`, `D1.2`, `D1.4` | `(3.50, 15.00)` |
| **`M1`** | `R260` DC Motor | `2` (`-`) | `PS-` | `J2.1`, `C1.2`, `D1.1`, `D1.3` | `(21.50, 15.00)` |
| **`D1`** | `VS-10WQ045FNHM3` | `2`, `4` (`K`, `Tab`) | `PS+` | `J1.1`, `C1.1`, `M1.1` | `(10.85, 23.00)` / `(8.49, 23.00)` |
| **`D1`** | `VS-10WQ045FNHM3` | `1`, `3` (`A1`, `A2`) | `PS-` | `J2.1`, `C1.2`, `M1.2` | `(14.75, 25.29)` / `(14.75, 20.71)` |

*Grid notes:* Header pitch is `10.16 mm` (horizontal) × `25.40 mm` (vertical). `M1` also has an `8.0 mm` center cutout at `(12.50, 15.00)` for the motor rear boss.

---

## 2. Simple Suggestions

### Before Ordering / Assembling
- **Do a 1:1 paper print fit check:** Verify the `1.0 × 2.4 mm` motor tab slots (`18.0 mm` apart), `8.0 mm` center hole, and `10.16 × 25.40 mm` header spacing against your physical motor and breadboard.
- **Check `D1` vs. `J3` clearance & assembly order:** `D1` Tab copper (`Pad 4`) sits `0.81 mm` (`0.93 mm` package body) from `J3`'s plastic header base—solder `C1`/`D1` first, then `J1`–`J4` on `B.Cu`, and mount `M1` last (the motor housing blocks iron access to `J1`–`J4` once installed). Also trim `M1` tabs `< 2.0 mm` on `F.Cu` and check breadboard seating clearance under `D1` (`2.18–2.39 mm` height vs. `~2.54 mm` header standoffs).
- **Measure motor stall current:** Standard breadboard pins handle `~2 A` max. If your motor stalls above `2 A`, avoid running heavy stall current through breadboard spring rows or MCU pins.

### Safety & Usage
- **Fixed polarity only (with `D1` installed):** Reversing `+` and `-` or using an H-bridge will short the supply through `D1`. Leave `D1` unpopulated (DNP) if you need bidirectional/H-bridge drive.
- **Add a bulk cap for microcontroller projects:** `C1` (`0.1µF`) filters brush noise; adding a `100–470 µF` electrolytic cap on the breadboard rails helps stop Arduino/ESP32 brownouts at motor startup.
- **Color-code headers:** Use a red `1x1` header on `J1` (`PS+`) and black on `J2` (`PS-`) so polarity is obvious at a glance.

### For the Next PCB Revision
- **Add `+` / `-` on the back silkscreen (`B.SilkS`):** Currently `B.SilkS` is empty; when plugged into a breadboard, the front silkscreen faces down and is hidden, so no polarity marks are visible from the top.
- **Add `C1` and `D1` refdes on `F.SilkS`:** Right now only `0.1µF`, `10WQ045`, and `K` are printed on the front silkscreen.
- **Use thermal reliefs on `D1` pins `1` and `3`:** Solid copper pours on `D1` act like a heatsink during hand soldering; thermal spokes on the anode leads make DIY assembly easier.
- **Consider `2 oz` copper (or a `B.Cu` pour):** Improves current handling and reduces voltage drop at `3–6 V`. (If adding a `B.Cu` pour, keep a copper keepout under the metal motor housing to prevent shorts.)

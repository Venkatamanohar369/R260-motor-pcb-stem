# R260 Motor Breakout PCB — Work in Progress – Reverse Engineering (`R260_Motor_Breakout`)

> [!WARNING]
> **Status: Work in Progress – Reverse Engineering (Not Production-Ready)**
> This repository is an ongoing **independent learning project** to reverse-engineer and redraw an R260 DC motor breakout PCB used in an EdgeFX STEM kit. **This is not an official EdgeFX design, and it is not claimed to be an exact reproduction yet.**
>
> Based on the physical board inspection report dated **24 December 2026**, several earlier provisional BOM assumptions were contradicted by physical photographs. Circuit topology, component identifications, and PCB dimensions remain **provisional/unverified** pending multimeter continuity tests and caliper measurements. Final schematic, PCB layout, ERC/DRC verification, and manufacturing files (Gerber/NC Drill) are pending. Do **not** fabricate this board in its current state.

> [!NOTE]
> **Disclaimer & Redistribution Notice**
> - **Independent Project:** This is an independent learning project, not an official EdgeFX design, and does not imply endorsement by or affiliation with EdgeFX.
> - **Redistribution:** No original EdgeFX schematics, photographs, or proprietary design files are included in this repository. Public redistribution of the original board layout should not be assumed to be permitted; obtain EdgeFX permission before publishing any reproduced layout.

---

## 1. Project Overview & Evidence Classification

To avoid mixing verified facts with provisional candidates, this documentation separates information into four categories:

| Category | Meaning in This Project |
| :--- | :--- |
| **Physical Observation** | Features directly reported from inspection/photographs of the physical PCB (24 December 2026). |
| **Datasheet / Candidate Reference** | Possible part matches (`LL4148`, `RC-260RA-18130`) identified from markings or motor frame size; **not** verified on the physical parts. |
| **Hypothesis / Assumption** | Provisional circuit connectivity or layout assumptions awaiting multimeter continuity tests. |
| **Unverified Detail** | Missing dimensions, missing electrical specifications, or uncertain component presence requiring measurement. |

---

## 2. Physical Observations vs. Previous Provisional Assumptions

Physical photographs of the board (24 December 2026) contradict earlier provisional assumptions in the following ways:

- **`D1` (Diode):** Previously assumed to be a through-hole `DO-41` `1N5819-E3/54`. Physical inspection reports an SMD **MiniMELF / SOD-80**-style package marked **`1N4148`**. `LL4148` (e.g., Vishay) is recorded solely as a **provisional candidate**; exact manufacturer, MPN, and physical dimensions are **UNVERIFIED**.
- **`C1` (Capacitor):** Previously assumed to be a `100 nF` `2.54 mm`-pitch radial ceramic capacitor (`C315C104K5R5TA`). Physical inspection reports PCB pads marked **`0.1uF`**, but actual capacitor presence is **uncertain**, and manufacturer, MPN, package, voltage rating, and dielectric are **unknown**.
- **`J1` (Breadboard Pin Connections):** Previously assumed to be two `1×2` `2.54 mm` headers (`61300211121`) paired across a `7.62 mm` trench. Physical inspection shows **four separate pin positions near the PCB corners**. Do **not** assume the pins are electrically connected in pairs or assign a final footprint until measured.
- **`M1` (Motor):** A **`260`-size motor can** is visible, but the exact motor part number is unreadable. Mabuchi `RC-260RA-18130` is retained **only as an unconfirmed possible candidate**; its datasheet dimensions and electrical ratings are not verified measurements of the fitted motor.

---

## 3. Electrical Topology Status (HYPOTHESIS — Unconfirmed)

> [!IMPORTANT]
> **Unconfirmed Electrical Hypothesis**
> The original board's exact circuit has **not** been confirmed. `R260_Motor_Schematic.SchDoc` currently contains zero wires, zero net labels, and only two unlinked generic simulation symbols (`C1`, `D1`). No schematic wiring has been created or modified from this hypothesis.

Current working **hypothesis** based on visual inspection of copper areas and pad markings:
- Motor terminals connect to two large copper areas marked **`+`** and **`−`**.
- Capacitor **`C1`** (pads marked `0.1uF`) **may** be connected across **`+`** and **`−`**.
- Diode **`D1`** (marked `1N4148`, provisional candidate `LL4148`) **may** be connected across **`+`** and **`−`**.
- If `D1` is connected as a conventional flyback diode, its **cathode is expected to face `+`**.

> [!CAUTION]
> **Reverse-Polarity & H-Bridge Warning**
> A single diode connected across the motor supply can become forward-biased if the motor polarity is reversed. **Do not use this board directly with an H-bridge configured for bidirectional motor operation until its topology is verified.**

---

## 4. Component Table

See [BOM.csv](./BOM.csv) for the full machine-readable table with audit notes.

| Designator | Physical Observation | Candidate / Reference (Unverified) | Manufacturer & MPN Status | Footprint Status | Verification Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `M1` | `260`-size motor can visible; part number unreadable | Candidate only: Mabuchi `RC-260RA-18130` | **UNCONFIRMED** | `MOTOR_R260_THT` (**UNVERIFIED**) | `UNCONFIRMED` — dimensions & electrical specs unmeasured; missing in `SchDoc` & `PcbLib` |
| `C1` | PCB pads marked `0.1uF`; component presence uncertain | None confirmed | **UNKNOWN** | `UNVERIFIED_TBD` (none assigned) | `UNVERIFIED` — presence, package, voltage & dielectric unknown |
| `D1` | SMD MiniMELF/SOD-80-style package; marking reported as `1N4148` | Provisional candidate: Vishay `LL4148` | **UNVERIFIED** | `MiniMELF_SOD-80` (**PROVISIONAL_UNMEASURED**) | `UNVERIFIED_PROVISIONAL_CANDIDATE` — package dims, polarity & suitability unverified |
| `J1` | Four separate pin positions near PCB corners | None confirmed (prior `61300211121` assumption superseded) | **UNKNOWN** | `UNVERIFIED_TBD` (none assigned) | `UNVERIFIED` — pin pairing, spacing, pad & pin dimensions unmeasured |

---

## 5. Electrical Requirements & Pending Trace-Width Parameters

No fixed PCB trace width is assumed. Final conductor sizing for the `+` and `−` power paths cannot be calculated until the actual motor ratings, circuit topology, and manufacturing parameters are verified:

- **Pending Electrical & Layout Inputs for Trace-Width Calculation:**
  1. Confirmed motor operating voltage, continuous running current, and stall current from the fitted motor (not assumed from candidate datasheets).
  2. Verified copper weight/thickness (e.g., `1 oz / 35 µm` vs. `2 oz / 70 µm`), allowable temperature rise ($\Delta T$), and maximum ambient temperature ($T_{\text{amb}}$).
  3. Duty cycle / stall duration, allowable IR voltage drop ($\Delta V$), and actual copper area / trace geometry observed on the original PCB.
- **Note on `D1` Suitability:** If `D1` is confirmed to be an `LL4148` / `1N4148`-class small-signal diode across the motor, its continuous and surge current capability versus the actual fitted motor's inductive flyback current must also be evaluated before finalizing any redesign.

---

## 6. Project & File Verification Status Matrix

| Project File / Check | Current Status | Observed Audit Details |
| :--- | :--- | :--- |
| [R260_Motor_Breakout.PrjPcb](./R260_Motor_Breakout.PrjPcb) | **Linked / Uncompiled** | Links `SchDoc` (`[Document1]`), `PcbDoc` (`[Document2]`), `SchLib` (`[Document3]`), and `PcbLib` (`[Document4]`); interactive Altium compilation not yet run |
| [R260_Custom_Footprints.PcbLib](./R260_Custom_Footprints.PcbLib) | **Linked / Empty** | Already linked as `[Document4]` in `.PrjPcb`, but contains only blank placeholder `PCBComponent_1` (`0` pads); all individual component footprints are missing |
| [R260_Custom_Components.SchLib](./R260_Custom_Components.SchLib) | **Incomplete** | Contains only `MOTOR_R260` (default designator `*`, no footprint model link); `C1`, `D1`, and `J1` symbols and footprint models are missing |
| [R260_Motor_Schematic.SchDoc](./R260_Motor_Schematic.SchDoc) | **Incomplete** | Contains only floating generic `Simulation Generic Components.IntLib` `C1` (`100nf`) and `D1` (`1N4148`) with no `PCBLIB` footprints; `M1`, `J1`, wires, and nets are missing |
| [R260_Motor_PCB.PcbDoc](./R260_Motor_PCB.PcbDoc) | **Empty** | Blank default `6000 × 4000 mil` board template; `0` components, `0` nets, `0` pads, `0` tracks |
| **ERC / DRC / Gerbers** | **Not Run / Not Generated** | Blocked until physical measurements, multimeter continuity checks, schematic completion, and footprint creation are done |

---

## 7. Required Measurement Checklist (Pending)

### Electrical (Multimeter / Continuity / Diode-Test)
- [ ] Continuity from each `+` pin to the `+` motor terminal.
- [ ] Continuity from each `−` pin to the `−` motor terminal.
- [ ] Diode pad connections to the copper areas (`+` and `−` or other nodes).
- [ ] Capacitor pad connections to the copper areas (`+` and `−` or other nodes).
- [ ] Diode polarity using diode-test mode, with appropriate isolation if in-circuit readings are ambiguous.

### Mechanical (Calipers / Physical Board Measurements)
- [ ] PCB width, height, and thickness.
- [ ] Four pin positions and spacing.
- [ ] Pin diameter and pad/hole dimensions.
- [ ] Motor terminal positions and slot dimensions.
- [ ] Motor centre boss hole diameter.
- [ ] Diode pad dimensions.
- [ ] Capacitor pad dimensions.

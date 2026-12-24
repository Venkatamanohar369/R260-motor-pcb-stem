# DIY STEM Kit PCBs (`diy-stem-kit-pcbs`)

Educational electronics and PCB design projects for `5 V` battery-powered STEM kits, breadboard prototyping, and motor/driver modules.

---

## Projects in This Repository

### 1. [`R260_Motor_Breakout/`](./R260_Motor_Breakout/README.md) — **Rev B STEM Kit Edition** (KiCad 10)

> [!IMPORTANT]
> **Release Status:** **ENGINEERING REVIEW COMPLETE — FABRICATION RELEASE PENDING HARDWARE VALIDATION**
> CAD, ERC (`0` violations), PCB DRC (`0` violations), Gerbers, and Excellon drills are verified, while **physical prototype assembly and bench hardware testing have NOT yet been performed**.

- **Application:** `3–6 V DC` (`5 V` nominal regulated) fixed-polarity **R260 brushed DC motor** breakout (`7 A` peak *design assumption*, not measured).
- **Board & Stackup:** `25.0 × 45.0 mm` portrait PCB, **`2 oz` (`70 µm`)** outer copper on `1.44 mm` FR4 core (`1.60 mm` nominal), `F.Cu` zone-only signal routing.
- **Key Parts:**
  - **`J5` Direct Power Input:** Phoenix Contact `1755736` (`MSTBVA 2,5/ 2-G-5,08`, `12 A` IEC / `15 A` UL, keyed shrouded header) + mating plug `1757019` (`24–12 AWG`). **MOTOR POWER: DIRECT WIRED INPUT — NOT THROUGH BREADBOARD.**
  - **`D1` Flyback Schottky Diode:** Vishay `VS-10WQ045FNHM3` (`10 A`, `45 V`, DPAK `TO-252AA`; **Config A Fixed-Polarity = Populate**, **Config B H-Bridge = DNP**).
  - **`C1` EMI Decoupling:** KEMET `C0805C104K5RACTU` (`100 nF`, `50 V`, `X7R`, `0805`).
  - **`J1`–`J4` Breadboard Grid (`10.16 × 27.94 mm`):** `J1`/`J2` (`S+`/`S−` low-current monitoring only) + `J3`/`J4` (`NC` mechanical support).

| Resource | Path |
| :--- | :--- |
| **Student & Instructor Guide** | [R260_Motor_Breakout/README.md](./R260_Motor_Breakout/README.md) |
| **Dual-Config BOM** | [R260_Motor_Breakout/BOM.csv](./R260_Motor_Breakout/BOM.csv) |
| **Completion & Hold Status** | [R260_Motor_Breakout/FINAL_COMPLETION_AND_RELEASE_STATUS.md](./R260_Motor_Breakout/FINAL_COMPLETION_AND_RELEASE_STATUS.md) |
| **Design, Copper & Thermal Reports** | [R260_Motor_Breakout/docs/](./R260_Motor_Breakout/docs) |
| **2D & 3D Visuals** | [renders/final_2D/](./R260_Motor_Breakout/renders/final_2D) · [renders/final_3D/](./R260_Motor_Breakout/renders/final_3D) |
| **Gerbers, Drills & Review Previews** | [fabrication/](./R260_Motor_Breakout/fabrication) *(Hold pending hardware validation)* |
| **Donor Photos & Sketches** | [reference/](./R260_Motor_Breakout/reference) |
| **Archived Rev A (`25 × 30 mm`)** | [archive/RevA_Original/](./R260_Motor_Breakout/archive/RevA_Original) |

---

### 2. [`96_LED_Array_Driver/`](./96_LED_Array_Driver) — Altium Designer Project

- Contains Altium Designer project, schematic, and PCB source files (`96_LED_Array_Driver.PrjPcb`, `96_LED_Array_Driver.SchDoc`, `96_LED_Array_Driver.PcbDoc`).

---

## Repository Hygiene & Ignored Files

Local tool caches, KiCad user preferences (`.kicad_prl`, `fp-info-cache`), temporary logs, and timestamped backup snapshots (`Backups/`, `.mcp-backups/`, `.history/`, `History/`) are excluded via [`.gitignore`](./.gitignore).

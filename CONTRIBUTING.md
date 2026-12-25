# Contributing to R260-motor-pcb-stem

Thanks for helping improve these open-hardware KiCad 10 designs!

## Ways to Contribute

- **Hardware build & test reports:** If you fabricate and assemble the upgraded `R260_Motor_Breakout` board (or verify a 1:1 printout fit against a physical R260 motor), please share measurements, photos, or test results via an issue or pull request.
- **Schematic & PCB improvements:** Footprint refinements, silkscreen clarity fixes, or alternate motor variants.
- **Documentation & BOM updates:** Part availability alternatives, datasheet links, or assembly notes.

## Design Guidelines (KiCad 10)

1. Open [`upgraded(main file)/R260_Motor_Breakout.kicad_pro`](<./upgraded(main file)/R260_Motor_Breakout.kicad_pro>) in **KiCad 10** (avoid downgrading project file formats).
2. Keep local project libraries self-contained inside [`upgraded(main file)/R260_Motor_Breakout.pretty`](<./upgraded(main file)/R260_Motor_Breakout.pretty>) and [`upgraded(main file)/R260_Motor_Breakout.kicad_sym`](<./upgraded(main file)/R260_Motor_Breakout.kicad_sym>).
3. Run both **ERC** (Schematic) and **DRC** (PCB Editor) and confirm **0 errors and 0 warnings** after any design change.
4. Keep [`upgraded(main file)/BOM.csv`](<./upgraded(main file)/BOM.csv>) and the 2D/3D renders synchronized with any component, footprint, or silkscreen changes.
5. Do not commit KiCad lock files (`*.lck`), local project state (`*.kicad_prl`), backups, or temporary logs (these are excluded in [`.gitignore`](./.gitignore)).

## License

By contributing, you agree that your contributions will be licensed under the project's [MIT License](./LICENSE).

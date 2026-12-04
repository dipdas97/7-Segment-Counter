# 7-Segment Counter using CD4033 & NE555

A digital counter PCB designed in KiCad using an **NE555** timer (`U1`) to generate clock pulses, a **CD4033** decade counter/driver (`U2`), and a single-digit **7-segment display** (`U3`).

## Main Components & Circuit Overview
- **Clock Generator:** `NE555` (`U1`) timer generating clock pulses for counting
- **Counter & 7-Segment Driver:** `CD4033` (`U2`) decoding count pulses to drive the display segments
- **Display & Controls:** Single-digit 7-segment display (`U3`), switch (`SW1`), and power/input connector (`J1`)
- **Passives:** Capacitors (`C1`, `C2`) and resistors (`R1`–`R3`)

## Repository Files
- `*.kicad_pro`, `*.kicad_sch`, `*.kicad_pcb` — KiCad project, schematic, and PCB layout files
- `*.gbr` — Gerber fabrication files (`F_Cu`, `B_Cu`, `F_Mask`, `B_Mask`, `F_Silkscreen`, `B_Silkscreen`, `Edge_Cuts`)
- `*.drl` & `*.gbrjob` — Drill and Gerber job files

## Status
- Schematic, PCB layout, 3D preview, and Gerber/drill files generated in KiCad (excluding `*.lck`, `*.kicad_prl`, and `*_Paste.gbr`).

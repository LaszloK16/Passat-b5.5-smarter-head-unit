# Passat B5.5 Smarter Head Unit

An ESP32-based retrofit for the factory VW MCD navigation head unit in a 2003 Passat 3BG (B5.5). The goal is to preserve the original appearance and controls while adding Bluetooth audio, track control, optional FIS information and read-only vehicle diagnostics.

**Status (2026-12-17): procurement / design review.** Components ordered according to the owner; no assembled or vehicle-tested hardware yet. This repository is not a validated installation guide. Do not connect a prototype to vehicle buses before electrical validation.

## Documentation

- [Procurement BOM](hardware/BOM.csv) — purchased/planned quantities including spares; not a released schematic BOM.
- [Architecture and scope](docs/architecture.md)
- [Design decisions and trade-offs](docs/decisions.md)
- [Candidate vehicle pinout](docs/pinout.md)
- [Hardware validation and bring-up](docs/validation.md)
- [Reference material](docs/references.md)
- [Development roadmap](docs/roadmap.md)
- [Schematic status](hardware/schematics/README.md)
- [A0-W2 provisional orthogonal wiring diagrams and placement](hardware/wiring/A0-W2/README.md) — current drawing revision; PNG, SVG, wire list and pin inventory.
- [A0-W1 provisional placement and wiring](hardware/wiring/A0-W1/README.md) — superseded drawing revision, preserved for reference.

## Constraints

Keep the original MCD, use reversible adapters or removable branches, avoid cutting factory wires, and preserve factory safety functions. Start with bench-tested audio and CDC. CAN starts in passive receive-only mode; K-Line diagnostics are separately gated and read-only in project scope. Future OTA updates apply to our ESP32 only, not vehicle ECUs.

Documentation is in English for public reuse. Exact connector pinouts and electrical assumptions remain subject to inspection of the actual vehicle. No firmware or validated electrical diagrams are released at this stage.

# AGENTS.md

## Project mission

Develop this project from the first prototype as a community-oriented open-source VW retrofit, not as a one-off modification for the owner's car. Preserve the factory appearance, head unit and controls while making modern functionality accessible to other VW enthusiasts. A 2003 Passat 3BG (B5.5) with the factory MCD is the initial reference platform, not proof of compatibility with other vehicles.

## Engineering principles

- Prioritize reliability, electrical safety, reproducibility, maintainability and understandable designs over feature count.
- Keep the first prototype simple. Measure actual boot time, consumption, temperature and stability before adding speculative optimizations (hold-up capacitors, thermal coupling, etc.).
- Preserve reversible installation: no cutting factory wiring, no interference with factory safety functions, and no dependency on Internet or cloud services for normal operation.
- Keep hardware assumptions, connector pinouts and protocol assumptions explicit. Distinguish proposed designs, bench-validated results and vehicle-validated results. Never present untested compatibility as confirmed.
- Document the rationale for significant architectural decisions, known limitations and unresolved issues. Avoid undocumented workarounds and unnecessary hard-coded vehicle-specific parameters.

## Hardware and vehicle safety

- Follow the staged bring-up in docs/validation.md. Validate power rails, polarity, electrical interfaces, startup/shutdown behavior and backfeeding on an isolated bench before connecting to the car.
- Keep CAN passive/listen-only by default; any future active infotainment communication requires explicit review, electrical/protocol validation and controlled stationary testing. Do not send arbitrary frames or interact with safety-critical systems. K-Line diagnostics remain separately gated and read-only.
- Maintain revisioned schematics, pin inventories, wiring diagrams and BOMs with exact part numbers, ratings, sourcing alternatives and explicit verification status. Keep hardware and matching firmware profiles traceable.
- Prefer fail-safe outputs and recovery behavior. Do not treat software listen-only as a substitute for electrical validation.

## Firmware and architecture

- Reuse established libraries and vendor drivers where practical. Audit their licenses, dependencies and compatibility before adoption; preserve required notices and attribution.
- Separate Bluetooth/audio, radio CDC, vehicle interfaces (CAN/FIS), configuration and system services behind clear interfaces. Use vehicle/head-unit profiles where useful rather than duplicating the core.
- Favor bounded resources, predictable timing, safe startup states, watchdog recovery and power-loss-tolerant configuration. Measure resource use on target hardware.
- Keep normal operation autonomous. Any future management interface should be optional, authenticated and expose validated commands rather than unrestricted hardware writes. Prefer client-side UI and historical analysis where appropriate. OTA, if implemented, applies only to our ESP32.
- Keep all optional entertainment/Easter egg (Tism Mode) logic on the companion device, including gesture detection, stall-like event detection, achievements, sound selection, image capture/rendering, persistence and settings. The firmware remains a headless, autonomous retrofit controller and generic telemetry/communication gateway; do not add feature-specific novelty logic to it. Expose bounded, authenticated interfaces with timestamps/freshness, validity and capability information. Keep safety checks, output arbitration, rate limiting and validated vehicle-facing protocol handling on the ESP32; a disconnected or buggy app must not affect core audio/CDC operation or bypass vehicle safety constraints.
- Pin dependencies and toolchain versions; provide reproducible build instructions, automated build checks and meaningful tests. Use mocks and isolated protocol tests where possible. Record actual hardware test evidence; do not invent results.

## Open-source delivery

- Maintain documentation in English for public reuse, with clear prerequisites, assembly steps, flashing instructions, troubleshooting and known limitations.
- Aim for an installation path that does not require programming experience, with versioned firmware binaries and matching hardware documentation when validated releases become available.
- Maintain a compatibility matrix separating candidate, bench-tested and vehicle-tested configurations; do not imply support for all VW/VAG models.
- Select and document compatible open-source software and hardware licenses before releases; do not assume public repository visibility is itself a license. Do not redistribute third-party material without permission.
- Never commit credentials, private vehicle identifiers or personal diagnostic logs. Keep examples sanitized.
- Make changes reviewable and contribution-friendly. Update affected documentation and tests alongside implementation; keep experimental features disabled by default.

## Current development priority

Bring up the original hardware design in stages: power supply, ESP32, Bluetooth/I2S audio, CDC integration, then validated vehicle/display functionality. Optional management, power buffering and thermal enhancements are deferred until justified by measurements or a specific requirement. Do not claim that the current procurement/design-stage prototype is a released or validated installation.

# Architecture and scope

## Target
Factory MCD in a 2003 Volkswagen Passat 3BG (B5.5). Preserve factory cosmetics, audio controls, navigation, warning displays and original harness. Use the already ordered Mini-ISO adapter and reversible parallel branches where necessary; the exact vehicle variant is not yet identified.

## Logical architecture
- Original ESP32-WROOM-32 development board: Bluetooth Classic A2DP sink, AVRCP controller/metadata, CDC emulation, optional TWAI/CAN, UART diagnostics and Wi-Fi OTA.
- PCM5102A module: external I2S DAC for stereo line-level audio, with a separate filtered supply branch. Verify module power pins and output level; do not assume 3.3 V is correct for every breakout.
- Vehicle power: protected fused input, candidate high-side P-MOSFET switching controlled by radio signal, 5 V buck. Separate DAC filtering and regulator if appropriate.
- CDC: reproduce the factory changer protocol, pass head-unit track commands to AVRCP, and generate only documented changer status fields. Buffer and protect both directions.
- FIS: optionally use identified infotainment CAN or 3LB to display metadata only in the radio information area. Preserve factory warnings and navigation. Do not connect both by assumption.
- K-Line: optional dedicated ISO 9141 electrical transceiver for read-only diagnostic requests; radio connector access must be verified. No ECU coding, security access, flashing or actuation in this project's scope.

## Data flow
Phone -- A2DP --> ESP32 -- I2S --> DAC -- analog L/R --> MCD.
MCD -- CDC commands --> ESP32 -- AVRCP --> phone.
Phone -- AVRCP metadata --> ESP32 -- validated display interface --> FIS (optional).
Vehicle -- passive CAN / explicitly requested read-only K-Line diagnostics --> ESP32 -- local display or telemetry (optional).

## Software boundaries
Use independent modules for audio, CDC timing, CAN receive, FIS formatting, K-Line sessions, power lifecycle, OTA and configuration. Separate timing-critical CDC processing from Bluetooth and Wi-Fi work; use bounded queues and measure latency. Unknown bus messages are ignored, never blindly retransmitted. Default outputs disabled at boot/reset/brownout. Avoid simultaneous external diagnostic sessions.

OTA updates the adapter only, with authentication, integrity checks, rollback, recoverable USB access and stationary/maintenance-only updates. Verify flash partition size on the actual 4 MB board; Bluetooth and Wi-Fi coexistence and DSP headroom require measurement.

Metadata depends on the phone and app. CDC numeric fields are not arbitrary text. FIS metadata is an extension, not a prerequisite for audio. Local configuration and telemetry are later goals; not implemented.

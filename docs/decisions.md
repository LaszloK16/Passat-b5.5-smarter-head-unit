# Design decisions and trade-offs

Recorded 2026-12-17. These are engineering decision summaries, not claims of successful validation.

| ID | Decision | Rationale / rejected alternative | Status |
|---|---|---|---|
| D01 | Preserve factory MCD | Avoid aftermarket head unit and altered dashboard appearance; retain factory controls | Accepted |
| D02 | Use CDC audio input and emulation | Factory source selection and track controls; passive AUX activation by grounding data lines was considered but rejected as unverified and potentially harmful | Chosen; protocol and levels to verify |
| D03 | Use purchased Mini-ISO harness | Avoid fabricating crimp contacts or cutting original wires; removable adapter can be modified on bench | Ordered per owner |
| D04 | Initially MH-M28, then MH-M18 | M28 simple analog receiver; M18 exposes KEY resistor-based controls and mute indication, suitable with Arduino CDC emulation | Superseded |
| D05 | Initially Arduino Nano + MH-M18 | Low cost and established AVR CDC firmware; external MOSFET/resistor key simulation; no documented track metadata interface | Superseded |
| D06 | Original ESP32 + PCM5102A | Classic A2DP/AVRCP metadata, software media control, I2S audio, native TWAI, Wi-Fi OTA; no resistor ladder or separate Nano needed. Added DAC cost and 3.3 V signal constraints. C3/S3 lack Classic A2DP | Accepted |
| D07 | External DAC | Prefer line-level external conversion over ESP32 internal low-resolution DAC; actual noise and input headroom must be measured | Accepted |
| D08 | CR-4030S-05 instead of MINI560-PRO-5V | Earlier cart showed long lead time for MINI560; selected alternative has advertised wider input range and smaller footprint. Neither module alone is qualified for automotive transients | Purchased candidate |
| D09 | Protected and switched 12 V input | Fuse, series Schottky, TVS and MOSFET driver were selected to reduce reverse-polarity and transient risk, prevent permanent operation. C17 enable and C16 load limit are unresolved | Provisional |
| D10 | Separate audio supply filtering | Keep ESP32 RF/current transients away from DAC; LC network only on audio branch. Avoid assuming more capacitance always helps; check resonance and regulator stability | Provisional |
| D11 | TJA1055T/3 for CAN | Candidate for legacy fault-tolerant 100 kbit/s infotainment network; built-in ESP32 TWAI means no MCP2515 needed. Not suitable by assumption for every bus | Conditional |
| D12 | L9637D for K-Line | Physical single-wire battery-level interface; ESP32 handles UART/diagnostic sessions. Access through radio wiring may avoid an OBD plug. IC sourced separately | Conditional |
| D13 | Reversible branches | CAN and K-Line need parallel access, not series interception for ordinary bus participation. User prefers taps. No factory wire cutting; insulation-displacement taps remain conditional on wire size and long-term reliability | Accepted intent |
| D14 | FIS integration as later stage | CDC offers numeric/status fields, not documented arbitrary text. FIS may support dedicated radio text via CAN or 3LB; exact cluster and arbitration unknown | Conditional |
| D15 | One ESP32 prototype with spares | Original plan was two Arduino builds; final plan is one ESP32/DAC with spare passives and selected ICs. Avoid overclaiming the purchase covers every future feature | Accepted |
| D16 | Build rather than buy commercial CDC adapter | Commercial solutions offer faster plug-and-play audio; own hardware provides learning, metadata integration, diagnostics and extensibility | Accepted |
| D17 | No mandatory logic analyzer purchase | Reuse existing reverse-engineered protocols; use measurement equipment if available or required for unresolved electrical/timing questions | Accepted; measurements remain mandatory |
| D18 | Document before schematic release | AI-rendered draft is not electrically trustworthy. Use an editable reviewed schematic and independent physical wiring plan, not an illustration as a netlist | Accepted |

# Validation gates and open hardware issues

No vehicle connection is authorized by this document. Bench testing and electrical review precede installation.

## Known issues in the earlier illustrative schematic
- SN74AHCT125N is a **5 V** buffer (4.5–5.5 V operating supply), not a 3.3 V powered buffer. Use its active-low output enable, correct pinout and defined disabled state. It is not a two-way level shifter.
- P-MOSFET gate clamp must be across gate/source (Zener cathode at source); do not use the generated image as wiring guidance. No power rail may be shorted to ground.
- The previous image omitted the LC filter and connected some audio/data nets incorrectly; the exact DAC breakout pinout and power rail need verification.
- TJA1055T/3 needs correct BAT, VCC, RTH, RTL, STB, EN, WAKE, INH and logic connections according to NXP. RXD/ERR pull-ups belong on the logic side as specified; do not copy the drawn CAN-H/L resistor network. Determine termination from the existing network; no arbitrary 120 ohms or 3.3 kOhm bus termination.
- L9637D has separate supply functions (VS and VCC) and an actual 8-pin pinout. Verify the logic supply range, thresholds, unused LI/LO handling and application circuit from ST. Do not connect raw 12 V to a logic pin.
- 3LB lines cannot be directly wired to ESP32 solely because they are named clock/data/enable.

## Bench gates
1. Inspect received modules and exact datasheets; confirm pinouts, component polarity, SMD adapter package widths, and module power input. Draw editable schematic and run ERC. Make independent net-to-net checklist.
2. Power stage: use current-limited isolated bench supply, dummy load, and multimeter. Verify fuse coordination, reverse polarity, default-off behavior, gate-source voltage, C17 control behavior, 5 V rail regulation and brownout response. Check input current, thermal behavior and shutdown leakage. Do not deliberately short or apply vehicle surge tests without suitable test equipment.
3. Validate automotive supply protection: 1.5KE18A plus fuse/Schottky is not a qualified load-dump or jump-start solution. Check TVS stand-off at charging voltage, clamp at realistic surge current, energy budget, buck limits, negative pulses, cranking dropout. Redesign if needed. Prevent USB/vehicle supply backfeed.
4. Audio: verify DAC supply and onboard regulator/jumpers, I2S format, signal amplitude, output DC and required attenuation/coupling, common ground and shielding. Check 5 V bulk capacitance and LC resonance, startup inrush and stability. Route antenna away from metal and audio away from switching nodes.
5. CDC: verify signal levels and direction; avoid overvoltage/injection into an unpowered ESP32. Prove timing under concurrent Bluetooth load and proper changer source selection. Test power transitions and steering-wheel behavior.
6. CAN: validate actual bus physical layer before fitting transceiver. Check power-off bus loading, fail-safe modes, reset defaults, and termination design. Start hardware receive-only/listen-only on identified infotainment bus, no transmit. FIS transmission only after message ownership and coexistence validated; preserve navigation and all warnings.
7. K-Line: validate VS/VCC, idle/recessive behavior, pull-up/loading, off-state isolation, and RX/TX thresholds. First use an isolated bench fixture. On car, only known read-only requests when stationary and no external tester is active. No coding, clearing DTCs, actuation or ECU programming.
8. Installation: verify mechanical fit, enclosure insulation, strain relief, fuse access, antenna clearance, thermal margins and parked quiescent current. Check factory controls and diagnostics before/after installation.
9. OTA: authenticate updates, verify integrity, retain rollback and wired recovery, and make all bus outputs safe during reset/update. No OTA while driving.

## Acceptance
Record measured voltages, current, waveforms where needed, audio test results, observed protocol behavior and exact hardware revision. A check mark requires evidence; none of these gates has been passed yet. If available equipment cannot resolve a gate, obtain suitable test equipment rather than guessing.

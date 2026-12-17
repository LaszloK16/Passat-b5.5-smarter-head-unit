# Revision A0 — electrical design for bench review

[Open schematic (SVG)](rev-A0.svg) · [Pin-to-net list (CSV)](rev-A0-netlist.csv)

The SVG is an editable vector schematic, not an AI-generated picture. Identical net names are connected across sections; each passive has its own symbol and terminal nets; module and IC pins are numbered or named. CSV is the companion connectivity record, not a KiCad ERC report. All links JP1–JP10 are open initially. Provide removable links/test points rather than connecting the vehicle. DNP parts are deliberately not populated. No vehicle electrical validation, simulation or KiCad ERC has been performed.

## Decisions / corrections in A0

- C16/C17 are hypotheses only. Bench power and enable injected at VIN12 and ENABLE12. Radio supply rating and polarity/enable sequence remain unresolved. Q1 S/G/D and Zener direction explicitly mapped.
- U5 is a 5 V AHCT buffer; its output enable defaults disabled through R5. Q3 is a second 2N5551 already in procurement stock. The CDC RX divider is valid only for a confirmed 5 V push-pull driver; optional BAT85 clamps are DNP pending rail-injection analysis. Physical disconnection remains necessary for off-state testing. CDC series resistors are trial values.
- Separate 3.3 V audio regulator, separate ESP32 board 3V3 output. L1 only in DAC supply branch. C9 is DNP until output capacitor stability is checked. Confirm GY-PCM5102 module markings, SCK strap and line-level attenuation needs.
- CAN /3 receiver and error outputs use 3.3 k pull-ups to the ESP32 logic supply. Unused WAKE ties to BAT; INH left open. Separate BAT supply filter. RTH/RTL terminate only to their corresponding bus wires and remain DNP until system sizing is confirmed. JP6 is a hardware TX disconnect. Do not add a generic 120 ohm resistor. Passive TWAI listen-only first.
- L9637D VCC from 3V3_LOG and VS from switched protected supply. LI tied low, LO unused. TX defaults high. Optional tester-side 510 ohm / 1 W pull-up is DNP until needed and evaluated; not in procurement. Do not enable active requests until bench verification and exclusive read-only diagnostic session.
- The 3LB alternative remains an isolated header. No direct GPIO wiring. If needed, design its interface in a later revision.
- Existing BOM is procurement stock, not an exact assembly BOM. C14 10 nF / 50 V is an additional reference-design item (NXP example); R23 is an optional additional component. Verify SO14/ESD adapter footprints, jumpers, exact 2N5551-CF lead order and all board header labels.
- Fuse/TVS/Schottky alone are not certified automotive protection. Assess surge energy, supply source and shutdown leakage. No live vehicle connection until review and testing are complete.

## Data sheets used
- [TI SN74AHCT125](https://www.ti.com/lit/ds/symlink/sn74ahct125.pdf), pin functions and power supply requirements.
- [NXP TJA1055](https://www.nxp.com/docs/en/data-sheet/TJA1055.pdf), pin table and static characteristics; [AH0801](https://www.nxp.com/docs/en/application-note/AH0801.pdf), Fig. 9 and unused WAKE guidance.
- [ST L9637](https://www.st.com/resource/en/datasheet/l9637.pdf), pin table, electrical limits and ISO application circuit.
- [Hestore DAC](https://www.hestore.hu/prod_10043341.html), [regulator](https://www.hestore.hu/prod_10037586.html), [buck](https://www.hestore.hu/prod_10045889.html), [ESP32 board](https://www.hestore.hu/prod_10047987.html).
- [Hardware validation](../../docs/validation.md) and [candidate vehicle pinout](../../docs/pinout.md).

The next revision must replace provisional labels with verified pinouts, address backfeed and automotive transients, and produce a KiCad schematic with ERC and a separate point-to-point physical assembly drawing.
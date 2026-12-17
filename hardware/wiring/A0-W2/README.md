# A0-W2 — provisional orthogonal wiring layout

Current **drawing revision**, superseding [A0-W1](../A0-W1/README.md). This is an orthogonal physical wiring / perfboard layout, not an electrically validated schematic or installation guide. All nine views use the same component placement and show physical connector positions and pin labels; the solder-side view mirrors the component-side geometry. The original owner-reviewed Hungarian artwork and accompanying files are preserved byte-for-byte.

**Do not connect to a vehicle until validated.** Verify the delivered modules and connector pinouts, keep CAN and K-Line transmit jumpers open and vehicle leads disconnected during initial bench testing, and follow the [validation gates](../../../docs/validation.md). Refer to [the Hungarian assembly notes](OLVASS_EL.md) for exceptions, DNP components and unresolved electrical questions.

## Drawings

| Sheet | PNG | SVG |
|---|---|---|
| Component placement | [PNG](beultetes.png) | [SVG](beultetes.svg) |
| Complete wiring | [PNG](huzalozas.png) | [SVG](huzalozas.svg) |
| Solder side (mirrored) | [PNG](forrasztasi_oldal.png) | [SVG](forrasztasi_oldal.svg) |
| Power | [PNG](power.png) | [SVG](power.svg) |
| Ground | [PNG](gnd.png) | [SVG](gnd.svg) |
| CDC | [PNG](cdc.png) | [SVG](cdc.svg) |
| CAN | [PNG](can.png) | [SVG](can.svg) |
| K-Line | [PNG](kline.png) | [SVG](kline.svg) |
| Audio | [PNG](audio.png) | [SVG](audio.svg) |

## Assembly records

- [Wire list (CSV)](atkotesek.csv): 144 connection records, including 13 optional wires; one row per insulated wire.
- [Pin inventory (CSV)](labjegyzek.csv): 206 endpoint records.
- [Hungarian assembly notes](OLVASS_EL.md)
- [Recorded geometric checks (JSON)](rajzi_ellenorzes.json): orthogonal routing, no duplicate pad coordinates, no foreign pad crossings or collinear overlaps between different nets. These are geometric checks, **not** electrical ERC or a physical-fit test.

Wire colors identify functional groups, not individual nets. White gaps indicate crossings without a connection. Consult the wire list for exact endpoints. The PNG files are 4320 × 4370 px; SVGs are scalable.

Related: [A0 electrical notes](../../schematics/rev-A0.md), [procurement BOM](../../BOM.csv), [hardware validation](../../../docs/validation.md).

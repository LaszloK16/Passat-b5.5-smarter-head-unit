# A0-W1 — provisional placement and wiring

**Superseded drawing revision:** see [A0-W2](../A0-W2/README.md) for the current orthogonal wiring layout. This directory is retained for historical reference.

This directory preserves the 144 connection records from the A0-W1 drawing package and provides SVG views regenerated directly from those endpoint coordinates. These SVGs are **coordinate-derived views**, not byte-identical copies of the original local PNG/SVG artwork; outlines are approximate. No electrical change or validation is implied. The original 20-file ZIP is available in the project conversation.

**Do not connect to a vehicle until validated.** DNP entries are not to be fitted yet. See [A0 electrical notes](../../schematics/rev-A0.md), [validation gates](../../../docs/validation.md), and the [Hungarian assembly notes](OLVASS_EL.md).

| File | Content |
|---|---|
| [placement.svg](placement.svg) | Component and pad coordinates |
| [wiring.svg](wiring.svg) | All connections |
| [solder-side.svg](solder-side.svg) | Mirrored coordinate view |
| [power.svg](power.svg) | Power |
| [gnd.svg](gnd.svg) | Ground |
| [cdc.svg](cdc.svg) | CDC |
| [can.svg](can.svg) | CAN |
| [kline.svg](kline.svg) | K-Line |
| [audio.svg](audio.svg) | Digital and analog audio |
| [connections.csv](connections.csv) | 144 connection rows, component-side coordinate system |

The coordinate dataset contains 188 endpoints. No coordinate collision between differently named endpoints was detected. This check does not establish correct physical pin mapping, fit, electrical design, or ERC compliance.

The original order remains in [BOM.csv](../../BOM.csv); additional items and unresolved DNP decisions are recorded in the A0 documents. Do not treat the coordinate map as an approved assembly drawing.

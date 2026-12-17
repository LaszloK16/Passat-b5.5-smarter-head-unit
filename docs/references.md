# Reference material

Primary manufacturer documentation takes precedence over forum diagrams or generated illustrations. Links below are starting points, not proof of target vehicle compatibility.

## Manufacturer documentation
- [Texas Instruments SN74AHCT125](https://www.ti.com/product/SN74AHCT125) — 5 V TTL-compatible tri-state buffer.
- [NXP TJA1055](https://www.nxp.com/products/TJA1055T) — fault-tolerant CAN transceiver family, /3 variant.
- [NXP TJA1055 data sheet](https://www.nxp.com/docs/en/data-sheet/TJA1055.pdf).
- [NXP AH0801 application hints](https://www.nxp.com/docs/en/application-note/AH0801.pdf) — logic pull-ups, termination and mode behavior.
- [ST L9637](https://www.st.com/en/automotive-analog-and-power/l9637.html), [data sheet](https://www.st.com/resource/en/datasheet/l9637.pdf).
- [TI PCM5102A](https://www.ti.com/product/PCM5102A) — IC data; actual breakout may differ.
- [Espressif ESP32 documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/) — Classic Bluetooth, TWAI, I2S, UART, OTA.
- [Hestore BOM](../hardware/BOM.csv) — individual module/part links; verify delivered variants.

## Prior implementations to inspect
- [vwcdavr](https://github.com/tomaskovacik/vwcdavr) — AVR CDC implementation.
- [VWCDC](https://github.com/NullString1/VWCDC) — ESP32 CDC candidate.
- [VWCDCESP32V2](https://github.com/ValeraBat/VWCDCESP32V2) — alternative CDC project.
- [VAG CDC Faker](https://schuett.io/2013/09/avr-raspberry-pi-vw-beta-vag-cdc-faker/) — historical reference.
- [ESP32-A2DP](https://github.com/pschatzmann/ESP32-A2DP) — A2DP sink and AVRCP metadata.
- [TLBFISLib](https://github.com/domnulvlad/TLBFISLib) — potential 3LB display interface.
- [FIS-Control documentation](https://fis-control.de/manual.html) — precedent for cluster display extensions.

Before reusing code, inspect licenses, exact versions, target hardware, signal directions and implementation limitations. No third-party code or datasheet PDFs have been copied into this repository.

## Vehicle documentation to acquire
VW SSP 251 (Passat model year 2001), actual vehicle current-flow diagrams for its production date, MCD service connector pinout and instrument cluster documentation. Record exact document/revision/page when verified. The provisional pin table is not a substitute.

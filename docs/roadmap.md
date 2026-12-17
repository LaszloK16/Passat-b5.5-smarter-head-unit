# Roadmap

- [x] Define project scope and architecture.
- [x] Select candidate hardware and record procurement list.
- [x] Record design trade-offs and initial safety/validation requirements.
- [ ] Verify delivered parts, MCD and cluster identifiers, harness population.
- [ ] Produce editable electrical schematic, electrical rules check and component-level practical assembly diagram.
- [ ] Bench power/protection and audio subsystem.
- [ ] Implement/test A2DP sink, AVRCP, I2S audio.
- [ ] Port or implement CDC with timing tests; prove head unit source selection and track control.
- [ ] Build maintenance-only OTA with rollback, local configuration and USB recovery.
- [ ] Identify actual FIS transport. Passive CAN observation if applicable.
- [ ] Test safe FIS radio-text coexistence and display ownership.
- [ ] Validate K-Line hardware and read-only diagnostic sessions.
- [ ] Add optional telemetry, DSP/EQ and home-server integration, subject to resource and safety limits.
- [ ] Vehicle integration, audio/noise/thermal/current tests, enclosure and release documentation.

No firmware is committed yet; no hardware milestone is considered tested. Prioritize audio/CDC before optional bus features.

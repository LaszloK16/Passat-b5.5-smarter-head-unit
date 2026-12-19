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

## Optional companion-app Easter eggs (future backlog)

- [ ] **Tism Mode:** owner-proposed name for the companion app's optional master toggle that reveals and enables the Easter egg feature settings. Default OFF; turning it OFF disables all novelty triggers, sounds, display messages and achievements without affecting ordinary retrofit operation. Individual features remain independently configurable. Safety, privacy and permission gates always apply, regardless of this setting. The label is intentionally irreverent and may be revisited before a public release if desired.

Deliberately playful, community-facing features built on the validated read-only telemetry, audio and display interfaces. All novelty-specific event detection, state machines, settings, rendering, storage and sound selection run exclusively in the companion app. The ESP32 provides timestamped, validity-tagged telemetry and the existing generic communication and safe output interfaces; it does not recognize Easter egg gestures, compute achievements or play feature-specific audio on its own. Without a connected companion app, core retrofit functionality continues normally and Tism Mode does nothing. These are optional, disabled by default, and must not delay the core retrofit milestones. No new vehicle control functions or physical pedal modifications are needed or permitted for this feature set.

- [ ] **Vehicle Screenshot:** recognize a deliberate simultaneous brake-and-accelerator press, once per gesture, only with ignition on, engine stopped, vehicle stationary and verified fresh pedal/speed/RPM readings. If any prerequisite is unavailable or stale, do nothing. Debounce, rate-limit and rearm only after pedal release; handle the event locally within the companion app, never issue a vehicle-control command.
  - Save a rendered vehicle snapshot (available gauges, odometer, timestamp, current display/audio metadata) as a PNG in the phone's gallery, optionally in a dedicated Passat Screenshots album.
  - Optionally save the actual phone screen as a separate image only during an explicitly authorized Android screen-capture session; do not bypass OS permissions or protected content.
  - Provide a distinctive camera shutter sound via the phone or existing audio path and an optional brief screenshot-saved status on the validated display interface. Make success feedback conditional on capture actually succeeding.
- [ ] **Achievements:** opt-in local achievement system based on verified vehicle data (e.g. Just Broken In at 300,000 km, This Car Takes Screenshots, Cold Start Enjoyer below -10 °C, Still Running at the vehicle's 25th anniversary). Do not encourage unsafe driving or unnecessary engine operation.
- [ ] **Engine.exe has stopped working:** optional stall-like event Easter egg. Detect a transition from a previously confirmed running engine to zero RPM with ignition still on, using fresh validated data and a short debounce/ignition-off grace period. Exclude ordinary shutdown, unsuccessful starts, missing/stale telemetry and ambiguous states; suppress novelty audio unless safely stationary and avoid masking factory warnings. Play an original, licensed or user-provided error sound through the available audio path. Detection is heuristic and not a definitive stall diagnosis.
- [ ] **FIS Brick Breaker:** original minimalist paddle-and-brick minigame, with game state, physics and frame generation entirely in the companion app. Candidate controls are volume down/up for left/right, only if verified readable and safely usable without interfering with normal factory controls. Explicit opt-in game mode only with fresh verified stationary, ignition-on and engine-stopped states; immediately exit on engine start, movement, stale telemetry, app disconnect, factory display preemption or user exit. Requires a validated graphical FIS/display transport, sufficient safe update bandwidth and generic display API; K-Line diagnostic access alone does not establish graphics support. Never render game content over factory warnings or send arbitrary vehicle commands. No game-specific code in ESP32 firmware.
- [ ] **Save Game:** locally save the parking location and optional trip summary, with user consent and location permission.
- [ ] **Other playful UI:** optional startup sound, diesel.exe startup message, uptime, Task Manager-style ESP32 diagnostics, patch notes and prestige milestones. Use original, appropriately licensed or user-supplied audio, not bundled proprietary sound assets.
- [ ] **Contextual memes:** optional companion-app rule engine mapping verified telemetry events (e.g. active malfunction indicator, new diagnostic fault, low fuel, mileage milestone) to infrequent monochrome icons or short meme text. Allow user-supplied meme packs, with explicit opt-in, configurable probability/cooldowns and local storage. Do not clear, acknowledge, alter or cover genuine vehicle warnings; use a validated non-warning display region only when safely stationary and immediately relinquish it on factory preemption. The app selects/renders memes; ESP32 handles only generic telemetry and safe display transport. Redistributable built-in assets must have appropriate rights.
- [ ] **Check Wallet:** optional humorous companion-app notification for a verified low-fuel condition; never replace or obscure the original warning.

Keep all Tism Mode processing and history on the companion device; the controller enforces generic safety, output arbitration and rate limits independently of the app. Respect OS permissions, privacy and offline operation. Never interfere with vehicle safety functions, factory warnings or audio/navigation priorities. Restrict novelty display/sound interactions to appropriate stationary conditions; suppress or defer distracting feedback while driving. All features are proposals, dependent on validated interfaces and available data, not current functionality.

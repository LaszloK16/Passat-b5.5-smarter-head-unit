# Candidate vehicle pinout — NOT verified on the target car

Connector numbers below are working hypotheses from the earlier MCD documentation/research. Obtain the actual MCD part number, label, vehicle wiring diagram for production date, connector population, and cluster part number before using any pin. Do not infer pin numbers from wire color or image orientation.

| Connector | Candidate pin | Candidate function |
|---|---|---|
| Blue Mini-ISO C3 | C13 | CDC data to radio |
| Blue Mini-ISO C3 | C14 | CDC commands from radio |
| Blue Mini-ISO C3 | C15 | CDC clock to radio |
| Blue Mini-ISO C3 | C16 | CDC supply (permanent candidate; load rating unknown) |
| Blue Mini-ISO C3 | C17 | CDC control (direction/voltage/enable behavior to measure) |
| Blue Mini-ISO C3 | C18 | Audio reference, not power return |
| Blue Mini-ISO C3 | C19 | Audio L |
| Blue Mini-ISO C3 | C20 | Audio R |
| Green Mini-ISO C2 | C8/C9/C10 | Candidate 3LB clock/data/enable; confirm mapping |
| Red T10 | T10/3, T10/5 | Candidate CAN-L, CAN-H respectively |
| Black ISO A | A3 | Candidate K-Line |
| Black ISO A | A8 | Candidate power ground |

The remaining Mini-ISO and radio wiring must retain its factory connectivity. Steering wheel buttons should reach CDC through the MCD if the installed firmware supports it; no separate tap assumed. The actual diagnostic network at the radio is not yet demonstrated.

## Required identification
- Photograph rear labels and all populated connectors; record MCD and cluster part numbers and production date.
- Confirm supply and ground, voltage at C16/C17 across key/radio states, and allowable load using documentation and non-invasive measurements. Consider separately fused radio supply if CDC supply cannot safely feed the ESP32.
- Confirm CDC direction, voltage, idle states and timing. Do not ground data lines to activate AUX.
- Confirm whether the cluster receives radio data via CAN or 3LB, and whether CAN is ISO 11898-3 fault-tolerant or another physical layer.
- Confirm radio K-Line is actually connected to the diagnostic network. Check that the branch has no inappropriate pull-up or load.

## Harness constraints
Use a removable adapter for Mini-ISO and short twisted CAN pair. Parallel taps on CAN and K-Line only after verifying the wire and connector; do not sever or add a generic 120-ohm termination. Prefer non-damaging reversible connectors; insulation-displacement taps can harm thin wires. Keep audio return separate from power-current paths.

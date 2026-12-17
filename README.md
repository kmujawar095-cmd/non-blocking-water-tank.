# Non-Blocking Automatic Water Tank Filling System

## Project objective
Rewrite a typical blocking Arduino loop so the controller can monitor water level and update a status LED at different rates without pausing the whole program.

## Requirements covered
- No `delay()` in `loop()`.
- Uses `millis()` for non-blocking scheduling.
- Water-level inputs are checked every **100 ms**.
- Status LED toggles every **1000 ms**.
- The pump stops when the tank reaches FULL or source water is unavailable.
- Pump starts when the LOW-level switch activates and stays on while the water rises between LOW and FULL.

## Hardware
- Arduino Uno (or compatible board)
- 3 float switches: LOW level, HIGH/FULL level, and source-water availability
- Relay module suitable for the pump's electrical rating
- Status LED (built-in pin 13 is used)
- Jumper wires and a suitable power supply

## Pin connections
| Function | Arduino pin |
|---|---:|
| Tank LOW float switch | D2 |
| Tank FULL float switch | D3 |
| Source-water available switch | D4 |
| Pump relay input | D8 |
| Status LED | D13 (built-in) |

Each float switch is wired between its input pin and GND. The sketch uses `INPUT_PULLUP`, so an activated/closed switch reads LOW. Confirm that your float switch wiring and orientation match this assumption.

**Electrical safety:** Do not connect a mains-powered pump directly to an Arduino. Use a properly rated, enclosed relay/contactor and suitable protection, installed by a qualified person. Test the logic first with an LED or low-voltage load. Keep water away from exposed electronics.

## Control logic
1. At startup, the pump is OFF.
2. Every 100 ms, the controller reads the three switches.
3. If source water is unavailable, or the FULL switch is active, the pump is turned OFF.
4. If the LOW switch is active and the FULL switch is not active, the pump is turned ON.
5. Between LOW and FULL, the previous pump state is maintained (hysteresis).
6. Every 1000 ms, the status LED changes state.
7. The main loop never waits using `delay()`.

## State diagram

```mermaid
flowchart TD
    A([Start]) --> B[Pump OFF]
    B --> C{Every 100 ms: read switches}
    C --> D{Source available?}
    D -- No --> E[Pump OFF]
    D -- Yes --> F{Tank FULL?}
    F -- Yes --> E
    F -- No --> G{Tank LOW?}
    G -- Yes --> H[Pump ON]
    G -- No --> I[Keep previous pump state]
    E --> C
    H --> C
    I --> C
    C -. Every 1000 ms .-> J[Toggle status LED]
    J -. Return to loop .-> C
```

## Why this is non-blocking
A blocking design commonly uses `delay(1000)`, which stops the processor from checking other tasks during that wait. This project stores the last execution time of each task and compares it with `millis()`. When a task's interval has elapsed, only that task runs. The loop immediately continues checking the other task. The subtraction form `now - lastTime` also works safely across the normal `millis()` rollover.

## How to upload and test
1. Open `src/non_blocking_water_tank.ino` in Arduino IDE.
2. Select **Tools → Board → Arduino Uno** (or your actual board).
3. Select the correct serial/COM port.
4. Upload the sketch.
5. Initially test with the pump disconnected and a safe indicator/load on the relay output.
6. Activate the LOW switch: pump output should turn ON at the next sensor update.
7. Activate the FULL switch: pump output should turn OFF at the next sensor update.
8. Deactivate the source-water switch: pump output should turn OFF.
9. Observe the built-in LED: it should toggle once per second while water control continues.

## Repository structure
```text
non-blocking-water-tank/
├── README.md
└── src/
    └── non_blocking_water_tank.ino
```

## Important configuration
- If your relay is active-LOW, change `RELAY_ACTIVE_HIGH` to `false`.
- If your float switch is wired differently, adjust `SWITCH_ACTIVE` and verify the readings before connecting a pump.
- This is an educational prototype. Add suitable debounce/filtering, overload protection, dry-run protection, enclosure, and independent emergency stop before real deployment.

## Suggested GitHub repository details
**Repository name:** `non-blocking-water-tank`

**Description:** `Arduino water-tank controller using millis() for non-blocking multi-rate tasks.`

**Topics:** `arduino`, `embedded-systems`, `non-blocking`, `millis`, `water-level-controller`, `automation`

## Submission note
This project replaces blocking waits with independent `millis()` timers. Water-level control is scheduled every 100 ms, while the status LED runs every 1000 ms. Because neither task uses `delay()`, the main loop remains responsive and both activities keep their own timing.

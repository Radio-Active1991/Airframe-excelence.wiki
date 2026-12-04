# Logic Processor

Place **FS Logic Processor**, select **Open logic editor**, and enable the box. Gates are on the left, the graph is in the middle, and properties of the selected node are on the right.

## Build and save a graph

1. Click a gate to add it. Select/drag its header to arrange it.
2. Click a source **OUT** (or a named result port for a multi-result gate), then a destination input. A source can feed several inputs.
3. Right-click an input or use **Disconnect** to remove a wire. An unwired input uses its local value.
4. Select Input/Output nodes and choose their axis or device signal. Create custom axes in the aircraft's normal axis editor first.
5. Use middle/right drag to pan and the wheel to zoom. **Reset view** restores the view.
6. **Apply graph**, then save the aircraft. **Close / discard** discards unapplied edits.

Each box permits **15 processing gates**, plus **64 input nodes** and **3 output nodes**. Constant and Delay count as processing. These limits also apply when loading a graph.

## Available operations

| Node family | Behavior |
|---|---|
| Input / Output | Read a signal / write a supported axis or device command |
| Constant / Math | Arithmetic, min/max, abs, negate, power/root, sin/cos, floor/round; trig uses radians |
| Threshold / Compare | Hysteresis switching and numeric comparison |
| AND, OR, XOR, XNOR, NOT, NAND, NOR | Boolean logic; XNOR is true when both boolean states match |
| Select / Clamp / Map | Choose a value, limit it, or map a bounded range |
| PID | Setpoint/measurement control, enable/reset, output limits, filtered derivative and anti-windup |
| Smoothing | Maximum signal change in units/second; configurable initial output |
| Blinker | Repeating 0/1 output with adjustable frequency and duty cycle |
| Equation | Editable four-input formula, functions and simulation-time variables |
| 3D vector math | Vector arithmetic, scalar products, normalization and local GPS displacement |
| GPS route | Local coordinate and distance/bearing/elevation conversion |
| Delay | Previous evaluation's value; explicit feedback break |
| Timer / Toggle / Latch | On-delay, rising-edge toggle and set/reset memory |

Boolean true means above **Boolean threshold**, normally 0.5. Results are 0/1. An unwired PID Enable defaults to 1 and Reset to 0.

## Smoothing: limit how quickly a command changes

Connect the desired value to **Target**, then set **Maximum change: units / second** and **Initial output**. For example, rate **2** changes a 0–1 command from 0 to 1 in **0.5 seconds**. Both rising and falling changes use the same limit, without overshoot.

This is a rate limiter. Its units follow the signal: a throttle command might use 0–1 units, while an RPM target uses RPM/second. It uses the actual evaluation interval, so the selected units/second remain consistent when Update Hz changes. The output still advances in discrete evaluation steps.

- Rate **0** holds the initial output.
- Resetting or disabling/re-enabling the graph restarts at **Initial output**. Recovery after an invalid input also restarts from that value.
- Choose an initial value suitable for the controlled device; reactivation does not resume the previous smoothed output.

Example: Input `Requested nozzle position` → Smoothing (rate 0.5, initial 0) → Output `Nozzle swivel`. Also check the nozzle's own range and movement speed; Smoothing cannot make an actuator respond faster than its physical limits.

## Equation: enter a formula

Connect up to four signals to **A, B, C, D** and enter the formula in the selected node's properties. Unwired ports use their local numeric values.

| Formula | Use |
|---|---|
| `clamp(a + b * 0.5, -1, 1)` | Combine two commands and limit the result |
| `sqrt(a*a + b*b)` | Magnitude of two components |
| `sin(2*pi*t)` | A one-cycle-per-second test signal |
| `a * 0.001` | Convert an input from N to kN |

Use a decimal point and commas between function arguments. Trigonometric angles are in **radians**. Names are case-insensitive.

| Element | Supported syntax |
|---|---|
| Inputs | `a`, `b`, `c`, `d`; aliases `x`, `y`, `z`, `w` |
| Constants | `pi`, `e` |
| Simulation time | `t`: elapsed graph time, starting at zero; `dt`: current evaluation interval in seconds |
| Operators | `+ - * / % ^`, unary `+`/`-`, parentheses |
| Single-argument functions | `abs sqrt sin cos tan asin acos atan exp log ln log10 floor ceil round sign` |
| Two-argument functions | `min(a,b) max(a,b) pow(a,b) atan2(y,x)` |
| Three-argument functions | `clamp(value,min,max) lerp(a,b,t)` |

`log` and `ln` use the natural logarithm. Powers associate right-to-left: `2^3^2` is `2^(3^2)`; `-2^2` is `-(2^2)`. `round` uses midpoint-to-even rounding. Use Compare and Select gates for conditions; Equation does not execute arbitrary scripts. Graph reset/re-enable resets `t`.

Syntax errors appear in the properties panel and prevent **Apply graph**. Division by zero, invalid roots/logarithms and other non-finite arithmetic invalidate that branch and release its affected output. Independent valid outputs can continue. Only referenced formula inputs are dependencies; an unused port does not need a valid external sensor.

Formulas are limited to **512 characters**, **128 compiled instructions** and **32 nested expression levels**. Compilation happens on load/apply; the physics loop evaluates a bounded instruction plan without parsing text or generating code. Constant formulas are calculated once.

Smoothing and Equation each count as **one processing gate**. The 15/64/3 limits are unchanged. Older saved graphs retain their IDs and defaults. A graph using either new gate requires **0.11.11 or newer**. Remember to **Apply graph and save the aircraft** after editing.

## Blinker

Connect a signal to **Enable**. The output starts its high phase when Enable rises above the node's threshold. Disabling it sets the output to 0 and resets the cycle.

- **Frequency Hz** ranges from **0.01 to 100** and defaults to **1**.
- **Duty cycle %** ranges from **0 to 100** and defaults to **50**. It sets the portion of each cycle spent at 1.
- The processor samples through its **Update Hz**. Choose a rate that can sample both phases, particularly for fast blinking or a short duty cycle.

Blinker counts as one of the 15 processing gates. Connect it to a **Flares** output to send one release pulse at the start of each high phase. To stop a burst on a timer, route the timer back to the circuit that enables the blinker. [Radar, RWR and Flare Outputs](Radar-RWR-and-Flare-Outputs)

## Direct flight-control outputs

Output nodes can select **Pitch, Roll, Yaw, Pitch Trim, Roll Trim, Yaw Trim and Throttle**. Attitude/trim values use **-1 to 1**; Throttle uses **0 to 1**. These nodes count toward the same three-output limit. Read-only telemetry remains input-only.

These are scoped overrides while the processor is enabled and its signal is valid. Disabling it, invalidating the affected input or detaching the box releases the output. Raw pilot stick input and saved mixes are preserved; underlying manual trim/throttle changes are retained for release.

Lower part ID wins shared native flight-axis conflicts among Logic, Sequence and Stability Assist. Force hover's selected actuator ownership is separate: avoid driving those same inputs from a graph.

## Read and control propulsion

Choose device signals for turbine thrust/spool/shaft power/bleed data, electric or piston motor RPM/torque/power, bleed-nozzle flow/thrust, rockets/RCS and available propeller/rotor data. Read-only measurements are inputs only. Units appear in the selection: do not feed kN and N into the same PID without conversion.

Supported outputs include existing throttle/vector/collective inputs, bleed-air enable/extraction and nozzle flow, engine fuel/ignition/starter/idle commands, gear index, clutch and supported CVT/Motor Gearbox ratio commands. A shaft-only fan does not gain an invented throttle input; control its actual driving motor.

**Stock Gear index is zero-based:** 0 selects the first existing ratio, 1 the second. The ratio list and final drive are not rewritten.

## Read engine and gas measurements

Use **Input → Choose axis …** and select a signal for the installed device. Available turbine signals include station temperatures and pressures, bleed/bypass measurements and spool/power-turbine RPM. Piston engines expose cylinder and gas temperatures, pressure measurements and engine RPM. Drive, propeller, rotor and fan RPM signals appear when the corresponding part supports them. Some native piston readings retain the game's native units, as stated in their labels. These measurements are read-only.

The gas devices expose **Gas fill %**, **Gas pressure bar abs** and **Gas mass kg**. A lift cell's signed **Lift gas flow** actuator can be controlled separately. See [Airships and Gas Systems](Airships-and-Gas-Systems).

## Local navigation and vectors

Choose **GPS latitude deg**, **GPS longitude deg** and **GPS altitude ASL m** as inputs. Latitude and longitude are signed decimal degrees, and height is metres above sea level. The GPS values are sampled from the simulated aircraft position.

- **3D vector math** supports Add, Subtract, Dot, Cross, Length, Normalize and GPS Displacement. Scalar operations have one result. Vector operations expose three labelled results. GPS Displacement returns local east, north and up components in metres.
- **GPS route** changes between **Coordinates → Route** and **Offset → Coordinates**. The first returns DIST (metres), BRG (degrees) and ELEV (degrees). The second returns LAT, LON and ALT from the supplied origin and offset.
- The checkbox **Use current GPS as A** supplies the current simulated aircraft coordinates for the origin. Otherwise connect coordinates or enter local values. In the vector gate, enabling that checkbox selects GPS Displacement.
- For a horizontal offset set elevation to zero. Bearing is 0 degrees north and 90 degrees east. The local projection is intended for short distances. At invalid coordinates, zero-length normalization or undefined angles, the affected values are invalid.

Connect a specific labelled result port to each downstream input. Multi-result gates count as one processing gate, and the box still supports up to three aircraft output nodes.

## Scheduling and ownership

**Update Hz** defaults to 20; 0 means every physics tick. The editor permits up to 200 Hz, bounded by the game's actual physics rate. Outputs are held between evaluations. A Delay is one evaluation, roughly 50 ms at 20 Hz.

Direct combinational cycles are rejected. Use Delay for feedback. Only graph branches needed by outputs are evaluated. Invalid/missing signals disable the affected output; independent valid branches can continue.

Give each custom output axis one writer. Lower controller part ID wins conflicting shared Logic/Sequence/Stability native outputs. Stability Assist has priority on propulsion inputs it has taken over. Disabling a writer releases continuous input takeover; discrete commands such as gear or ignition can retain their last commanded state.

Example: Input → Map → Output `Nozzle swivel`, then connect that custom axis to the nozzle's normal swivel input. Example: requested RPM and measured motor RPM → PID → native motor control, with appropriate units and output limits.

## Radar and RWR telemetry

The input picker exposes the aircraft's native radar mode and STT lock, plus separate radar detection, lock warning and missile approach warning inputs. Radar and RWR values are read-only. The Flare choices are in the output picker. [Signal meanings and wiring example](Radar-RWR-and-Flare-Outputs)

## Missile selection telemetry

Choose **Next missile core ID** on an **Input** node. It reports the next available missile selected by the native weapon system in the active weapon group. It is a **part ID**, not a zero-based launch counter; **-1** means no valid next missile. It is read-only and cannot select or launch a missile by itself. Use a Compare node if you want to enable a specific branch for a known ID. IDs may change when the aircraft is rebuilt or parts are renumbered.

## Editor visibility

Version 0.11.12 draws connections as curved wires with cached geometry. Unselected nodes have a stronger fill/border, while selection uses a brighter fill and border. These changes affect presentation; saved graph connections, gate limits and evaluation timing are unchanged.

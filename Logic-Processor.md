# Logic Processor

Place **FS Logic Processor**, select **Open logic editor**, and enable the box. Gates are on the left, the graph is in the middle, and properties of the selected node are on the right.

## Build and save a graph

1. Click a gate to add it. Select/drag its header to arrange it.
2. Click a source **OUT**, then a destination input. A source can feed several inputs.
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
| Delay | Previous evaluation's value; explicit feedback break |
| Timer / Toggle / Latch | On-delay, rising-edge toggle and set/reset memory |

Boolean true means above **Boolean threshold**, normally 0.5. Results are 0/1. An unwired PID Enable defaults to 1 and Reset to 0.

## Direct flight-control outputs

Output nodes can select **Pitch, Roll, Yaw, Pitch Trim, Roll Trim, Yaw Trim and Throttle**. Attitude/trim values use **-1 to 1**; Throttle uses **0 to 1**. These nodes count toward the same three-output limit. Read-only telemetry remains input-only.

These are scoped overrides while the processor is enabled and its signal is valid. Disabling it, invalidating the affected input or detaching the box releases the output. Raw pilot stick input and saved mixes are preserved; underlying manual trim/throttle changes are retained for release.

Lower part ID wins shared native flight-axis conflicts among Logic, Sequence and Stability Assist. Force hover's selected actuator ownership is separate: avoid driving those same inputs from a graph.

## Read and control propulsion

Choose device signals for turbine thrust/spool/shaft power/bleed data, electric or piston motor RPM/torque/power, bleed-nozzle flow/thrust, rockets/RCS and available propeller/rotor data. Read-only measurements are inputs only. Units appear in the selection: do not feed kN and N into the same PID without conversion.

Supported outputs include existing throttle/vector/collective inputs, bleed-air enable/extraction and nozzle flow, engine fuel/ignition/starter/idle commands, gear index, clutch and supported CVT/Motor Gearbox ratio commands. A shaft-only fan does not gain an invented throttle input; control its actual driving motor.

**Stock Gear index is zero-based:** 0 selects the first existing ratio, 1 the second. The ratio list and final drive are not rewritten.

## Scheduling and ownership

**Update Hz** defaults to 20; 0 means every physics tick. The editor permits up to 200 Hz, bounded by the game's actual physics rate. Outputs are held between evaluations. A Delay is one evaluation, roughly 50 ms at 20 Hz.

Direct combinational cycles are rejected. Use Delay for feedback. Only graph branches needed by outputs are evaluated. Invalid/missing signals disable the affected output; independent valid branches can continue.

Give each custom output axis one writer. Lower controller part ID wins conflicting shared Logic/Sequence/Stability native outputs. Stability Assist has priority on propulsion inputs it has taken over. Disabling a writer releases continuous input takeover; discrete commands such as gear or ignition can retain their last commanded state.

Example: Input → Map → Output `Nozzle swivel`, then connect that custom axis to the nozzle's normal swivel input. Example: requested RPM and measured motor RPM → PID → native motor control, with appropriate units and output limits.

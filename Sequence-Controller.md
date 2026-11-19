# Sequence Controller

Place **FS Sequence Controller**, select **Open sequence editor**, choose a trigger input and define the **ON** and **OFF** lists. Apply the configuration and save the aircraft.

The trigger uses a threshold and hysteresis. A positive hysteresis avoids rapid ON/OFF changes near the threshold. **Polling interval** controls trigger sampling; 0 samples each physics tick. Sequence delays use the physics clock independently of trigger polling.

Each step writes its target **first**, then waits **Wait s** before the following step. Each list permits up to 128 steps. Immediate changeover or finishing the active sequence determines how a new trigger state interrupts execution.

## Hold or release after completion

The independent **Hold ON outputs after completion** and **Hold OFF outputs after completion** checkboxes both default to enabled for existing aircraft.

- **Checked:** keep reasserting the sequence's last commands.
- **Unchecked:** hold intermediate commands during execution/waits, then release all sequence output ownership after the final wait. The pilot or another controller can change the axes afterwards.

A zero-wait final command still executes once. Release leaves its last value in place; it does not reset the axis, undo an engine switch or restore an earlier gear. Status shows **HOLD** or **RELEASED**. A trigger held high does not repeatedly retrigger a completed sequence.

## Radar and RWR triggers

Select a read-only radar, RWR or missile approach input in the trigger picker. A threshold of **0.5** works for the binary warning and exact-mode choices. [Input values and countermeasure setup](Radar-RWR-and-Flare-Outputs)

## Outputs

- Custom aircraft axes.
- **Flares / All dispensers** or a single launcher. A step at **1** sends one pulse when the step runs. Use a wait before the next pulse step to control spacing. [Flare outputs](Radar-RWR-and-Flare-Outputs)
- Supported stock commands: trims, landing gear, wheel/parking brakes, airbrake, throttle and flap setting.
- Per-turbine commands shown by part ID and engine name:

| Command | Value |
|---|---|
| Bleed Air | 0 off / 1 on |
| Air Starter | 0 off / 1 on |
| Fuel Valve | 0 closed / 1 open |
| Ignition | 0 off / 1 on |
| Idle Throttle | 0…1, e.g. 0.5 for 50% |

Idle Throttle changes the native idle setting, not the normal throttle axis or flight-window limiter. Turbine commands target supported native turbine components, not arbitrary rocket or piston-engine switches.

A later command to the same target replaces the earlier held value. Put explicit return commands in the OFF list. Disabling the controller stops writing; it does not automatically restore earlier discrete engine states.

Mirrored engines are independent targets. Select both explicitly if both should change. After changing/removing an engine, reselect missing targets, apply and save. A sequence uses timed waits; it does not automatically verify a successful engine start or a required spool RPM.

# Troubleshooting

## Installation and UI

| Symptom | First checks |
|---|---|
| No parts or missing models | Install both destinations from [Installation](Installation); DLL goes into game Mods, Parts go into the user mod-parts folder |
| Blank catalog images | Confirm `Texture/icon.png` inside the relevant part folder and restart Flyout |
| Duplicate behavior/errors after updating | Keep only AirframeExcelence.dll; remove the previous FlyoutSystems.dll and obsolete standalone copies |
| No controller response | Enable the box, Apply its editor changes, save, then check activation and flight status |
| Logic Evaluations stays unchanged | Check Enabled, valid graph, physics not paused, assigned input/output and update interval |
| Saved device is missing | Refresh devices and reassign the intended part explicitly; identical left/right devices are not guessed |

## Hover decision path

```mermaid
flowchart TD
    A[Hover problem] --> B{Stable with assist off?}
    B -- No --> C[Fix balance, directions, ground contact and manual mixers]
    B -- Yes --> D{Assistant active?}
    D -- No --> E[Check Enabled, independent activation input and Apply]
    D -- Yes --> F{Actual thrust meets demand?}
    F -- No --> G[Check real air or power supply, limits, mass and nozzle direction]
    F -- Yes --> H{Outputs saturated or unable to reduce thrust?}
    H -- Yes --> I[Check task permissions, power floor and moment authority]
    H -- No --> J[Compare response delays; tune damping before increasing position response]
```

1. **Does the aircraft already misbehave with the assistant off?** Fix the airframe, center of mass, ground contact, nozzle directions and manual mixers first.
2. **Is the assistant active?** Check Master enabled, activation >0.5 or unassigned-input Armed, and independent mode inputs.
3. **Is actual lift below requested lift?** Check mass, supply pressure/flow, engine spool, inlet/bleed permissions, motor power, nozzle orientation and limits.
4. **Can each correction act both ways?** A supply power floor or saturated rear engine can prevent reducing thrust. Check the task permissions and available moment about the center of mass.
5. **Does it oscillate with enough authority?** Reduce position response, increase velocity/rotation damping in small steps, and account for different engine/nozzle response delays. Change one setting per comparison.
6. **Does it drift only after some time?** Inspect actual arriving bleed flow and the supplying engine's state. A design estimate is not a guarantee of sustained supply.

For strong oscillation, pause while the state is still useful for diagnosis. Record actual thrust, requested lift, supply flow, selected mode, output saturation and activation state.

## Transition stops below 100%

Check forward **airspeed**, measured wing support, actual nozzle position/rate and the status message. **AUTHORITY OR AIR LIMITED** means a physical/input limit is active; raising transition speed alone may not solve it. Normal flight-surface authority is blended separately from lift-limited nozzle rotation. Direct legacy forward-flight mode bypasses the new transition.

## Input conflicts

Use one writer for each custom output axis. Stability Assist can reserve propulsion inputs ahead of Logic. Logic/Sequence conflicts use controller part-ID priority. Continuous input takeover can be released; discrete commands such as Ignition or gear selection can keep their last state.

## Gearboxes and engine geometry

Motor Gearbox has no consumer output. Check its two motor connections, clutch convention and ratio. For CVT RPM control, verify whether **Govern input RPM** is checked.

If a piston layout still shows a detached flywheel or case gap, confirm **0.11.9** in the log, reload the aircraft and reselect the custom layout once. Report the layout, cylinder type, row count, bore/stroke, flywheel radius and mirror state.

## A useful bug report

Include the mod and Flyout versions, reproduction steps, expected/actual behavior, exact settings/part type, other loaded mods, a screenshot and the relevant section of `MelonLoader/Latest.log`. Attach an aircraft file if you are comfortable sharing it. Do not include passwords, account tokens or unrelated private logs.

Open an [issue](https://github.com/Radio-Active1991/Airframe-excelence/issues) rather than relying on screenshots without the settings that produced them.

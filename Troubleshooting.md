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

## Collective does not change hover height

Check **Hold altitude**, **Vertical control input**, and **Lift pilot / neutral**. A jet can use Collective input and Throttle output. Force hover already controls the selected devices directly; the output label does not mean propellers were selected.

Set Collective near 50%, re-arm, and allow nozzle preparation plus delay to finish. Test above/below the captured neutral and outside its deadzone. An endpoint captured as neutral leaves no travel in one direction. Version 0.11.10 corrects the assistant's native Collective read.

## Waiting for activation

For **WAITING FOR HOVER NOZZLES**, check hover targets, actual direction, native input range/speed and matching rows for custom swivel outputs. For **ACTIVATION DELAY**, keep the nozzles settled for the chosen duration while simulation runs. Targets and neutral are captured afterwards. Delay 0 preserves immediate engagement.

## An axis stays locked after a sequence

Disable **Hold ON outputs after completion** and/or **Hold OFF outputs after completion** as appropriate. The last command and final wait still complete before ownership is released. Check whether another controller holds the same axis. A transition-completion action writes once; it does not automatically reset its value.

## Transition stops below 100%

Check forward **airspeed**, measured wing support, actual nozzle position/rate and the status message. **AUTHORITY OR AIR LIMITED** means a physical/input limit is active; raising transition speed alone may not solve it. Normal flight-surface authority is blended separately from lift-limited nozzle rotation. Direct legacy forward-flight mode bypasses the new transition.

## Input conflicts

Use one writer for each custom output axis. Stability Assist can reserve propulsion inputs ahead of Logic. Logic/Sequence conflicts use controller part-ID priority. Continuous input takeover can be released; discrete commands such as Ignition or gear selection can keep their last state.

## Gearboxes and engine geometry

Motor Gearbox has no consumer output. Check its two motor connections, clutch convention and ratio. For CVT RPM control, verify whether **Govern input RPM** is checked.

If a piston case disappears after a test drive or remains missing on a newly created engine, confirm **0.11.10** in the startup log and that only one combined DLL is loaded. Restart with the update before checking the layout. Report the layout, cylinder type, row count, bore/stroke, flywheel radius and mirror state.

## A useful bug report

Include the mod and Flyout versions, reproduction steps, expected/actual behavior, exact settings/part type, other loaded mods, a screenshot and the relevant section of `MelonLoader/Latest.log`. Attach an aircraft file if you are comfortable sharing it. Do not include passwords, account tokens or unrelated private logs.

Open an [issue](https://github.com/Radio-Active1991/Airframe-excelence/issues) rather than relying on screenshots without the settings that produced them.

# Troubleshooting

## Missing mechanical controls

A visible part model confirms that Flyout found the part files. The Helper and **Mechanical Parts** provide the controls.

1. Select **FS Spring Bearing** or **FS Spring Damper**. If you see `MECHANICAL PARTS NOT LOADED`, the Helper is running but the joint module did not load.
2. Check `MelonLoader\Latest.log` for `Airframe Excelence 0.11.20` and `Enabled module: Structures`. A line containing `[AE Install]` identifies a skipped file or a version mismatch.
3. Close Flyout. In Manager 2.1.0, update the Helper, **Mechanical Parts** and your other selected components together. For a manual installation, [verify both destinations](Installation#check-the-destination-folders). Copying the part models alone leaves out the DLLs.
4. Restart and check stiffness and damping again. The **Surface Finishes** add-on is optional. For missing shared textures, check `Mods\FlyoutSystems\Textures` in the game folder.

If the controls work but a servo falls off a hinge at flight start, see [the ground test](Joints-and-Servos#linear-servo-on-a-stock-hinge).

## Installation and UI

| Symptom | First checks |
|---|---|
| No parts or missing models | Check selected modules and all folder mappings in [Installation](Installation); keep the Helper and dependencies |
| Blank catalog images | Confirm `Texture/icon.png` inside the relevant part folder and restart Flyout |
| Duplicate behavior/errors after updating | Keep the new Helper and selected module DLLs; remove obsolete monolithic/standalone copies. Use the documented migration for older managed installs. |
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

If a piston case disappears after a test drive or remains missing on a newly created engine, confirm **0.11.11** in the startup log and that only one combined DLL is loaded. Restart with the update before checking the layout. Report the layout, cylinder type, row count, bore/stroke, flywheel radius and mirror state.

## Smoothing output does not move

Check the processor is enabled, simulation is running, the graph was applied/saved, Target is valid and the output is assigned. **Maximum change 0** deliberately holds **Initial output**. Very low rates move slowly in the signal's own units; an RPM target needs a different rate from a 0–1 throttle command. Reset/re-enable and recovery from invalid input restart at Initial output. Also check other axis owners and the device's own rate limits.

## Equation cannot apply or releases an output

Read the syntax message in the selected node's properties. Use decimal points, commas between function arguments and supported names/functions; use Compare/Select for conditions. Check for division by zero, invalid roots/logarithms and overflow in the connected values. Such arithmetic invalidates the affected branch; it does not need to stop unrelated healthy outputs. A referenced missing sensor is invalid, while an unwired port uses its local value. Graphs using Equation/Smoothing require 0.11.11 or newer. See [formula reference](Logic-Processor).

## Suspension is stiff, bouncing or bending

Check the actual moving side, spring enabled state, rest position and available stroke/stops. A stop or bypassing rigid connection can prevent movement. Too much damping can make suspension appear locked; too much stiffness allows little deflection. Increase damping in small steps only when it needs to settle oscillation. Check force/torque saturation if it bottoms out.

Version 0.11.11 corrects asymmetric Spring Bearing stop signs and exposes larger damping ranges. It also offers a real **Mass multiplier**: inspect the masses on both sides if a lightly loaded carrier deflects under a heavy assembly. Increasing it adds vehicle weight and is not a universal cure. Save and relaunch after mass changes. See [Joints and Servos](Joints-and-Servos) for units and a tuning sequence.

## A useful bug report

Include the mod and Flyout versions, reproduction steps, expected/actual behavior, exact settings/part type, other loaded mods, a screenshot and the relevant section of `MelonLoader/Latest.log`. Attach an aircraft file if you are comfortable sharing it. Do not include passwords, account tokens or unrelated private logs.

Open an [issue](https://github.com/Radio-Active1991/Airframe-excelence/issues) rather than relying on screenshots without the settings that produced them.

## Missiles, fuel and magazines

| Symptom | Check |
|---|---|
| Liquid rocket does not start after launch | Core ownership, launch stage, throttle, ignition/fuel valve, matching fuel and an open tank on that missile |
| Rocket still loses speed after burnout | Normal air drag remains; compare engine drag arrows separately from the body/fins and check mounting/exposure |
| High-energy fuel does not improve ring endurance | Missile RCS uses the explicitly set Isp; automatic fuel-energy scaling belongs to the liquid-engine model |
| RCS is inactive or consumes continuously | Start stage, enable/axis toggles, supply, guidance commands, gain and deadzone; inspect delivered flow |
| Next missile core ID reads -1 | No available missile in the selected native weapon group; the value is input-only |
| Box Magazine is empty or not detected | Install part assets, match caliber, connect using normal stock ammo setup, check Fill and the other mod's native magazine support |
| Gun waits before firing | Fire start delay, native Gatling spool-up and trigger continuity; release cancels a pending delay |
| Bleed nozzle has no supply after updating | Custom bleed devices now use air system 0; check the turbine's extraction and routing to that system |

See [Weapons and Magazines](Weapons-and-Magazines) for limits, counter compatibility and firing-position behavior.

## Airship settles below the desired altitude

Check the actual in-flight gas fill, pressure, gas mass, buoyancy and flow in the lift cell info windows. When a cell is already full, increasing the fill command has no further volume available. At greater altitude the ambient air density falls, so the same envelope supports less weight. Check total craft mass including gas stored in pressure tanks, and use the green center-of-buoyancy marker to compare the lift position with the center of mass in the hangar.

For a controlled comparison in Flyout, use a steady craft, set the signed lift gas command to zero once the cells have the desired fill, and watch the height. Gas supply must match the selected gas and be connected to the active craft. See [Airships and Gas Systems](Airships-and-Gas-Systems).

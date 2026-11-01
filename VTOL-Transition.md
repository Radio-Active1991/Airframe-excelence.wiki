# Hover to forward flight

The transition is opt-in. Existing aircraft retain their configured modes until you enable it. Normal aerodynamic controls and adequate wing lift are still required.

## Set up the transition

1. In **Propulsion / tuning**, give the swiveling main engine **Forward thrust authority** and enable **Transition nozzle**. Do not simultaneously use **Hold AV8 swivel** or stock vector/cyclic assistance on the same swivel input.
2. Set the actual **Hover swivel input**, **Cruise swivel input**, and **Swivel input units /s**. A conventionally mounted F-35 nozzle commonly uses 90 → 0 degrees. AV8 uses its native 0–100 input range. Confirm the direction for rotated/sideways mounts.
3. Front lift-only bleed jets normally keep Height/Pitch/Roll tasks without Forward or Transition nozzle. Keep their energy-source links.
4. Under **Forward / transition**, enable **Automatic transition enabled**, choose suitable start/end airspeeds and a target forward speed high enough to reach the end speed.
5. Verify normal Pitch/Roll/Yaw control-surface mixers, apply all tabs, and save.

Example values such as 25 m/s start, 65 m/s end and a 75 m/s target illustrate the relationship only. They are not universal tuning values.

## Forward modes

**Hold pitch angle** tracks the configured pitch reference; the stick adds a limited offset. It does not hold a ground position.

**Hold forward speed** controls forward ground-relative speed. It uses pitch tilt in hover and progressively transfers the task to forward thrust during transition. Height/heading functions remain separately configurable.

## Axis inputs

| Input | Meaning |
|---|---|
| Stabilizer activate | Above 0.5 enables; otherwise releases outputs |
| Stabilizer forward flight | Legacy direct flight mode; bypasses the new automatic transition |
| Stabilizer yaw angle mode | Selects yaw reference-angle behavior |
| Stabilizer forward motion | 0 existing mode, 1 pitch-angle mode, 2 speed mode |
| Stabilizer speed target | -1…1 adds the configured Speed axis range to the editor target |
| Stabilizer transition | Above 0.5 requests transition; otherwise requests the configured return toward hover |

Use independent custom axes. Unassigned new inputs use the editor settings. An unassigned transition input exposes **Transition request** in the flight window. The legacy direct-flight input has priority; leave it off while testing the new transition.

Optionally select a custom Slider axis under **Swivel output**, choose Hover/Cruise output values, and assign that axis to the nozzle's normal swivel input. Use one writer per output axis.

## Lift, trim and completion

Measured wing lift reduces required vertical propulsion; downforce increases it. Airspeed blends normal flight-surface control separately from the lift-limited nozzle rotation. This distinction allows pitch control to transfer even while nozzle rotation is held back by inadequate wing support.

**Automatic pitch trim** is rate/amount limited. Manual trim changes move its reference. Completion also requires end airspeed, sufficient measured wing support, reached nozzle positions and a stable dwell period.

**After transition → Forward flight assist** keeps the configured forward-flight regulation. **Manual handover** releases feedback control and retains the learned trim. The reached nozzle position can remain held until the pilot moves its original input, preventing an unchanged hover input from immediately swiveling it back. Disabling activation releases this hold too.

For **AUTHORITY OR AIR LIMITED** or a transition that stalls, see [Troubleshooting](Troubleshooting).

## One-time completion action

Select **On completion (once)** and set **Completion axis value (once)**. The custom axis is written once per completed transition, including Manual handover, then released. Use it to trigger a sequencer or command covers without locking the axis. A later transition can send another action.

This is a one-time write, not an automatically reset pulse. The value remains until another input/controller changes it. A threshold-triggered sequencer needs its trigger returned below threshold before another ON edge can fire. Use a separate axis from held Lift and Swivel outputs and use the sequencer's release options where needed. **Last completion** reports the result or a conflict.

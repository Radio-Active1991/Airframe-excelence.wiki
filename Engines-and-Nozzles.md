# Engines and nozzles

## Bleed-air jets

The four bleed-thruster parts consume real compressed air. Connect them to a working stock air system and enable bleed extraction on the supplying turbine. **Bleed flow** commands the individual nozzle; it does not generate air.

Check enabled state, flow limit, gain, supply pressure/temperature and actual arriving mass flow in the flight info. Available thrust depends on the supplier's operating state and the shared demand. A higher theoretical nozzle limit cannot compensate for an empty supply.

The AV8-style front nozzle swivels on its native 0–100 input. Mounted orientation matters: sideways bearings and rotated outlets need matching inputs and virtual design directions in the Stability Assist tuning helper.

## Native turbine nozzle choices

Additional nozzles are selected through the stock turbine/nozzle editor. Configure their normal native inputs and check the visible direction before connecting an automatic controller. Avoid two controllers writing the same swivel input.

## Liquid rocket and RCS

**FS Liquid Rocket** offers four visual engine designs. **FS RCS Thruster** is the small reaction-control version. Choose a stock fuel system, an available combustible fuel, fuel valve/ignition and throttle/gimbal inputs.

Chamber pressure, temperature, throat area, exit area and efficiency determine calculated thrust and flow. The engines consume the selected stock fuel and operate without atmospheric oxygen, including vacuum. **Oxidizer is assumed unlimited** in this model; it is not a separate oxidizer-tank simulation. Water does not produce rocket thrust.

**Unlimited Fuel** is honored by rockets and liquid-fuel RCS. A compatible connected/open fuel system is still required, but fuel is not drained while the cheat is active. Switching it off resumes normal consumption.

The editor shows calculated sea-level/vacuum thrust. Real delivered thrust is limited by fuel availability and commands. Fixed metal texture can be disabled for the normal paint groups.

## Procedural piston engines

The stock **Rows** control extends to **12**. The Arrangement menu includes stock Radial/V/Inline, **Boxer (opposed radial cylinders)** and **Radial (aligned rows)**.

Boxer uses opposing horizontal pairs of stock radial cylinders. Aligned radial removes row staggering. Both use compact row spacing and fit the flywheel to the actual rear case plane. Cylinder count, bore/stroke and the native engine solver remain authoritative; there is no separate boxer crankshaft/firing-order simulation.

Save/load, duplication and mirrored parts retain the selected layout. Existing part/resource paths remain compatible with Flyout Systems aircraft.

Version 0.11.10 repairs piston-case mesh loss that could appear during a test drive and persist after returning to the editor, even on newly created engines. Case recovery retains normal stock engine solving.

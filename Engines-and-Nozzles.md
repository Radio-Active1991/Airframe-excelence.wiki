# Engines and nozzles

## Bleed-air jets

The four bleed-thruster parts consume real compressed air. Connect them to stock **air system 0** and enable bleed extraction on the supplying turbine. **Bleed flow** commands the individual nozzle; it does not generate air.

Check enabled state, flow limit, gain, supply pressure/temperature and actual arriving mass flow in the flight info. Available thrust depends on the supplier's operating state and the shared demand. A higher theoretical nozzle limit cannot compensate for an empty supply.

All four custom bleed nozzles and the bleed motor/compressor use **air system 0**. The Air System selector has been removed. Older saved choices are ignored; native axis mixes and unrelated fuel/electrical selectors remain available.

The AV8-style front nozzle swivels on its native 0–100 input. Mounted orientation matters: sideways bearings and rotated outlets need matching inputs and virtual design directions in the Stability Assist tuning helper.

## Native turbine nozzle choices

Version 0.11.18 introduces **19 game nozzle designs** in the base Propulsion module and two optional packs. See the [Nozzle design catalog](Modules-and-Add-ons#nozzle-design-catalog) for their names and dependencies. Additional nozzles are selected through the stock turbine/nozzle editor.

The visual models have individual materials, animated openings and segmented inner display rings. Choose the previously available texture style, the authored design texture or **Custom Material**; the optional Surface Finishes add-on provides additional material choices. The Olympus and RB199 game models feature animated display buckets and stock-style exhaust graphics when the in-game reverser input is active. They remain stylized game artwork, not real engineering models.

![Reverser game artwork](images/reverser-buckets-01118.png)

If a selected addon is absent, its saved design reference remains available for restoration after reinstalling the pack.

## Liquid rocket and RCS

**FS Liquid Rocket** offers four visual engine designs. **FS RCS Thruster** is the small reaction-control version. Choose a stock fuel system, an available combustible fuel, fuel valve/ignition and throttle/gimbal inputs.

Chamber pressure, temperature, throat area, exit area and efficiency determine calculated thrust and flow. The engines consume the selected stock fuel and operate without atmospheric oxygen, including vacuum. **Oxidizer is assumed unlimited** in this model; it is not a separate oxidizer-tank simulation. Water does not produce rocket thrust.

**Unlimited Fuel** is honored by rockets and liquid-fuel RCS. A compatible connected/open fuel system is still required, but fuel is not drained while the cheat is active. Switching it off resumes normal consumption.

The editor shows calculated sea-level/vacuum thrust. Real delivered thrust is limited by fuel availability and commands. Fixed metal texture can be disabled for the normal paint groups.

### Fuel energy and efficiency

Liquid rocket / single-RCS effective exhaust velocity and Isp scale with **sqrt(specific energy / 43 MJ/kg)** for high-energy stock fuels. At a fixed nozzle/chamber operating point, higher effective Isp lowers the fuel mass flow needed for the same thrust. Stock fuel density also affects tank mass. The editor preview uses the selected eligible fuel; Auto follows compatible open-tank priority and does not blend different fuels within one burn step.

The stock Nuclear Propulsion value of 88,000 MJ/kg produces a factor of about **45.24** relative to 43 MJ/kg. This is an effective game-fuel approximation with unlimited oxidizer. It does not simulate a nuclear reactor, separate oxidizer, mixture chemistry or real combined propellant Isp. Chamber-temperature limits remain separate from this effective energy factor.

### Liquid rockets under Missile Cores

Attach the rocket and its fuel tank under the intended **Missile Core**, configure fuel system/type and ignition/fuel valve, then check the native missile stage and guidance settings. Launch binding scopes fuel to that missile; fuel from the carrier or another missile is not a substitute. Native launch/stage/throttle/guidance and the normal force/mass phase remain in use.

Assembled native missile exposure is retained instead of being overwritten by the standalone engine envelope. Rocket drag receives an additional **0.80 multiplier**; this is not a 20% reduction of the entire missile's drag. Fuel exhaustion does not switch to a different drag model.

### AE Missile RCS ring

Place **AE Missile RCS** under the missile's core, at the nose or tail. Its 12 shallow ports generate balanced pitch/yaw/roll couples; moving the ring between nose and tail does not require a front/rear polarity inversion. Whole-part orientation still matters. Short gas effects follow the actual delivered jets.

| Fuel supply | Behavior |
|---|---|
| Internal tank only | Use only the ring's configured reserve/fill |
| Missile tank only | Use compatible open tanks on this missile |
| Missile tank first, then internal | Draw external missile fuel first, then cover the remainder from the ring |

Set start stage, per-nozzle thrust, guidance gain/deadzone and enabled axes. Axis inversion is available for diagnosing guidance polarity. The flight window shows supply, internal reserve, total nozzle force, flow and external/internal consumption. A larger gain cannot compensate for exhausted fuel or insufficient authority.

The ring uses its own explicitly configured **Specific impulse s** for both supplies; it does **not** automatically receive the liquid engine's fuel-energy Isp bonus. Oxidizer is unlimited. Its additional drag multiplier is **0.35**; the older **FS RCS Thruster** is a separate part and does not inherit that multiplier.

## Procedural piston engines

The stock **Rows** control extends to **12**. The Arrangement menu includes stock Radial/V/Inline, **Boxer (opposed radial cylinders)** and **Radial (aligned rows)**.

Boxer uses opposing horizontal pairs of stock radial cylinders. Aligned radial removes row staggering. Both use compact row spacing and fit the flywheel to the actual rear case plane. Cylinder count, bore/stroke and the native engine solver remain authoritative; there is no separate boxer crankshaft/firing-order simulation.

Save/load, duplication and mirrored parts retain the selected layout. Existing part/resource paths remain compatible with Flyout Systems aircraft.

Version 0.11.10 repairs piston-case mesh loss that could appear during a test drive and persist after returning to the editor, even on newly created engines. Case recovery retains normal stock engine solving.

### Cooling and benchmark

For Boxer and aligned radial layouts, version 0.11.17 synchronizes the chosen air/liquid cylinder cooling mode with the native engine solver before a hangar benchmark. The game continues to simulate the normal cooling processes in flight. Check the actual radiator, coolant and engine temperature in the craft. Read-only piston temperature and RPM signals are available to the [Logic Processor](Logic-Processor).

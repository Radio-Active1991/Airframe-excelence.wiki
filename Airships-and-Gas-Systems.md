# Airships and gas systems

Airframe Excelence adds six editable gas parts to Flyout's **FUS** category. The previews show example hull shapes; the actual parts use the game's editable fuselage cross sections and can be reshaped in the hangar.

| Part family | Variants |
|---|---|
| ![Editable lift cell](https://raw.githubusercontent.com/Radio-Active1991/Airframe-excelence/v0.11.17/Parts/AE%20Editable%20Lift%20Cell%2064/Preview.png) | **AE Editable Lift Cell**, **AE Editable Lift Cell 32**, **AE Editable Lift Cell 64** |
| ![Pressure gas tank](https://raw.githubusercontent.com/Radio-Active1991/Airframe-excelence/v0.11.17/Parts/AE%20Pressure%20Gas%20Tank%2064/Preview.png) | **AE Pressure Gas Tank**, **AE Pressure Gas Tank 32**, **AE Pressure Gas Tank 64** |

The variants with no number use 16-point cross sections. The 32- and 64-point versions provide finer control over the shape. Use the native editor to set the hull profile, length, width and height.

## Lift cells

| Setting | Game behavior |
|---|---|
| Gas | Helium or hydrogen |
| Initial fill % | 0–100% at the mod's reference conditions |
| Shell kg/m² | Shell mass per square metre of hull surface |
| Valve rate kg/s | Maximum mass flow at full fill or vent command |
| Lift gas flow | Native signed input, from −1 through +1 |

The enclosed volume and surface area are calculated from the editable hull. In flight, the mod calculates buoyancy from the currently displaced atmospheric volume and Flyout's ambient air density. The gas mass is included in the part's weight. As the air becomes less dense at higher altitudes, a fully inflated cell supports less weight. The model caps the displaced volume at the geometric envelope size.

## Pressure gas tanks

Set the gas, initial fill, shell mass per area and **Rated pressure bar abs**. The pressure setting is the absolute pressure at full rated mass and the reference temperature. Storage tanks carry gas and contribute mass to the craft. Choose the same gas as the cell you want them to supply. The game mod transfers mass from the matching storage tanks on the active craft.

## Fill and vent in flight

Assign an axis to **Lift gas flow** on each cell, or use an output node in the [Logic Processor](Logic-Processor). You can give the different cells separate commands.

| Signed command | Action |
|---:|---|
| +1 | Request filling at the configured rate |
| 0 | Close the valve |
| −1 | Vent at the configured rate |

Intermediate commands scale the requested rate. Filling requires usable gas in a matching pressure tank and room in the envelope. Venting removes gas from the craft. Each flight starts from the initial settings saved in the hangar. For a stable test, set the valve command to zero once the desired fill is reached.

## Green center-of-buoyancy marker

Click the green button to the left of the yellow center-of-mass control at the bottom right of the hangar. The green sphere marks the combined buoyancy center at the configured initial fill. It moves as the lift cells are reshaped, moved or refilled. Turn it off with the same button. The yellow center-of-mass and blue aerodynamic center-of-lift markers remain useful for balancing the aircraft.

## Flight information and logic

Click a lift cell or pressure tank in flight to see fill, gas mass, volume and absolute pressure. Lift cell info also shows buoyancy in kN and signed gas flow in kg/s. The Logic Processor can read the fill, mass and pressure from each gas device. A lift-cell valve appears as a supported device input for output selection.

If the aircraft settles at a particular height with the cells fully inflated, compare their combined enclosed volume, complete craft mass and the ambient conditions. Check the actual in-flight filling state rather than the configured starting percentage alone. See [Troubleshooting](Troubleshooting) and [Performance and Compatibility](Performance-and-Compatibility).

These descriptions refer to the Flyout game simulation.

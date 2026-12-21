# Modules and add-ons

Airframe Excelence 0.11.20 separates its finished game files into independently managed components. Install the Helper first, then the modules and optional add-ons you need. The full install includes 29 placeable parts. The Manager lists **Propulsion** as **Turbines, Bleed, Hydraulics and Stability Assist**.

| Component | Type | Requires | Content |
| --- | --- | --- | --- |
| Helper | Main mod | — | Shared runtime and resources |
| Motors | Module | Helper | Piston engine options |
| Propulsion | Module | Helper | Turbines, bleed, hydraulics, Stability Assist and base nozzles |
| Gearboxes | Module | Helper | CVT and two-motor gearbox |
| Wings | Module | Helper | Wing and flap devices |
| Logic | Module | Helper | Logic Processor and Sequence Controller |
| Guns | Module | Helper | Existing game-only gun and magazine features |
| Blimps | Module | Helper | Lift cells and gas storage |
| Fuel Tanks | Module | Helper | Editable tanks, pump and valve |
| Mechanical Parts (Structures) | Module | Helper | [Spring Bearing, Spring Damper and Linear Servo](Joints-and-Servos) |
| Rockets | Module | Helper | Existing game-only rocket and RCS parts |
| Surface Finishes | Add-on | Helper | Additional surface finishes |
| NATO Nozzle Pack | Add-on | Propulsion | Seven cosmetic nozzle designs |
| Non-NATO Nozzle Pack | Add-on | Propulsion | Nine cosmetic nozzle designs |

The [manual ZIP](Installation#manual-installation) includes all 14 components. Keep the Helper and installed components at the same version. A skipped module is reported under `[AE Install]` in `MelonLoader/Latest.log`.

## Nozzle design catalog

| Propulsion base (3) | NATO pack (7) | Non-NATO pack (9) |
| --- | --- | --- |
| Flower | EJ200 | R13-300 |
| 90° Exhaust | F-15 | R15B-300 |
| T-Bullhorn Exhaust | F-35B | RD-33 |
| | TF30 | Soloviev D-30F6 |
| | Olympus | AL-37FU |
| | RB199 | R-11-300 |
| | F404 | R-79 |
| | | WS-10A |
| | | WS-10G |

Choose a design in Flyout's turbine editor. All 19 choices use the existing turbine part. If a nozzle pack is missing, the turbine temporarily uses a stock nozzle. Reinstalling the pack restores the saved selection.

The preview shows the twelve designs revised in 0.11.19. Flower, EJ200, F-15, F-35B, R13-300, R15B-300 and RD-33 retain their previous models.

![The twelve revised nozzles in Airframe Excelence 0.11.19](images/nozzles-01119.png)

See [Engines and Nozzles](Engines-and-Nozzles), [Installation](Installation) and [Flyout Mod Manager](Flyout-Mod-Manager).

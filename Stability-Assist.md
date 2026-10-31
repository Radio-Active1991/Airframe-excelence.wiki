# Stability Assist

Place **FS Stability Assist** and select **Open Stability Assist editor**. The box uses the aircraft's active flight reference, not the orientation of its own housing.

## Editor and activation

The three tabs are **Propulsion / tuning**, **Assistant settings**, and **Forward / transition**. **Apply controller** applies the tabs together; save the aircraft afterwards. Closing without applying discards pending edits. Axis assignments remain in the normal stock input section.

Keep **Master enabled** on. Assign **Stabilizer activate** to an independent custom switch: above 0.5 enables the assistant; 0.5 or below releases its outputs. Without an assigned activation input, use **Armed** in the flight info window. The start-armed option applies only when activation is unassigned.

Do not use Pitch, Roll, Yaw or the controlled lift output as the activation/mode source. Otherwise the assistant can read its own output back into its enable logic. Use independent custom axes.

## Two ways to control the aircraft

**Existing stock-channel control:** prepare working Pitch/Roll/Yaw and lift mixers first. Select **Vertical control output**, usually Collective for a helicopter or Throttle for a VTOL. The assistant operates those existing channels.

**Force hover:** enable this explicitly under Propulsion / tuning and add each physical propulsion device. The controller uses measured forces and positions around the current center of mass. This is not limited to one layout: VTOLs, quadcopters and hexacopters need their actual devices and directions configured individually.

## Propulsion setup

1. **Add device** for every relevant engine, bleed nozzle, propeller, rotor, ducted fan or tail rotor.
2. Choose **Control input**. A shaft-driven fan can use its separate engine/motor as the control target. A device without its own controllable input can remain **Sensor only**.
3. Enable only the intended Height, Pitch, Roll, Yaw and Forward tasks for each device. Use the actual mounted directions; do not assume every nozzle points down.
4. Mark an engine that supplies the other actuators as **Primary energy source** and connect its dependents to it. Set the supply floor to maintain enough air/power without preventing needed thrust reduction.
5. Configure the available thrust and input limits, then apply and save.

The supported editor targets include native turbines, piston/electric motors, propellers, main rotors, ducted fans, tail rotors and this mod's bleed nozzles. The propulsion editor does not treat every arbitrary mod engine as a supported force-control target. Rocket control is available separately in Logic Processor.

## Tuning helper

**Calculate tuning** uses the editor center of mass, loaded mass and virtual design directions. Check **Loaded mass kg** against the intended fueled aircraft. Enter absolute supply pressure, temperature and ambient pressure. These results are design estimates, not measured compressor output.

For a conventional F-35 VTOL layout, a virtual **Editor design swivel** of 90 degrees represents downward thrust. Use **Design swivel roll** for other bearings/orientations. AV8 nozzles use their own native swivel axis. Confirm the preview direction before applying nozzle suggestions.

**Apply nozzle suggestions** changes the suggested bleed-nozzle gain/flow limits. **Apply controller** separately commits the controller setup. Recalculate after moving devices, changing mass or changing the center of mass. A mathematically balanced layout still needs sufficient real supply.

## Holding and manual control

- Position, altitude and heading holds are individually configurable.
- Yaw can use rate control or return to a reference heading.
- **Reverse pitch input** changes stick direction only. **Reverse pitch output** changes the entire output, including automatic damping; it is a mixer calibration setting.
- **Climb input deadzone %** is centered on the lift input captured on activation. For an activation value of 0.50 and a 5% deadzone, 0.45–0.55 requests no climb/descent. Default is 3%.

Engage near a trimmed hover. Check a short low-demand test before requesting aggressive motion. If oscillation begins, see [Troubleshooting](Troubleshooting); increasing gain without checking resource starvation or response delay usually does not fix the cause.

For forward acceleration and nozzle conversion, continue with [VTOL Transition](VTOL-Transition).

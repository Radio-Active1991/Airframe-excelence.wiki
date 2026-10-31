# Drivetrain

## Bleed and hydraulic motors

**FS Bleed Motor** and **FS Hydraulic Motor** are shaft devices. Select the actual air/hydraulic resource system and configure the normal Power input. Supply pressure, flow and connected load limit their output. The model shaft follows the stock local Z orientation; check the visible connectors when mounting.

## CVT Gearbox

**FS CVT Gearbox** provides a variable ratio with configured limits and rate. Under **Ratio control → Automatic RPM**, **Govern input RPM** selects which shaft is regulated:

- Off: **Target RPM** refers to the output shaft.
- On: **Target RPM** refers to the input shaft.

The existing clutch, reversal and ratio limits still apply. A Logic output taking over the target ratio temporarily has priority over the internal mode.

## Motor Gearbox

This part couples **two motor/generator shafts** through a ratio and clutch. It has **no wheel/propeller/rotor output** and is intentionally absent from their consumer gearbox selectors.

Choose two different shafts as **Motor 1** and **Motor 2**. **Ratio 1 / 2** means RPM of motor 1 divided by RPM of motor 2: ratio 2 relates 6000 RPM to 3000 RPM when locked. Power can flow in either direction. **Opposite rotation** changes the relative sign.

**Clutch capacity Nm** limits transmitted torque at motor 1; insufficient capacity produces slip. Without an axis, **Manual clutch %** is 0 open / 100 closed. With the stock **Motor gearbox clutch** input, the stock convention is reversed: **0 engaged / 1 open**.

New/duplicated couplers start disconnected/open. Reconnect their motors explicitly. The coupler does not create power or operate motor throttles. The flight window reports RPM, ratio, torque and clutch loss; no clutch thermal-damage model is implemented.

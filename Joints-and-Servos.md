# Joints and servos

Find **FS Spring Bearing**, **FS Spring Damper**, and **FS Linear Servo** under **JOINT**.

Attach the housing to a parent part and attach the moving assembly as children of the joint part. Its **local Z** is the bearing/rod axis. Verify the moving side in a small motion test before adding a large assembly.

- **Spring Bearing:** rotary spring/damper behavior and angular limits.
- **Spring Damper:** linear suspension with spring, damping and travel settings.
- **Linear Servo:** powered linear movement through its normal control input, with stroke/force limits.

Use the units printed in the editor. Force fields use kN where labeled; torque fields use kNm where labeled. Increase force or stiffness in relation to the actual attached mass. A saturated actuator cannot reach its target simply because a larger command is requested.

The parts use native physics bodies/joints and normal stock input/paint systems. Save after changing attachment relationships, limits and control assignments.

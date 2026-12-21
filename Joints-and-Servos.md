# Joints and servos

Enable **Mechanical Parts** in Flyout Mod Manager or use the [full manual ZIP](Installation#manual-installation). Find **FS Spring Bearing**, **FS Spring Damper**, and **FS Linear Servo** under **JOINT**.

Attach the housing to a parent part and attach the moving assembly as children of the joint part. Its **local Z** is the bearing/rod axis. Verify the moving side in a small motion test before adding a large assembly. Save after changing attachments, limits or control assignments.

| Part | Main controls |
|---|---|
| Spring Bearing | Rotary spring, rest angle, damping, torque limit and optional angular end stops |
| Spring Damper | Linear spring, rest extension, damping, force limit and stroke |
| Linear Servo | Extension input, target travel speed, stiffness, damping and force limit |

## Linear Servo on a stock Hinge

Version 0.11.20 fixes a case where the whole servo could separate from a stock Hinge at flight start. The servo now checks its own moving body even when Flyout still reports the parent body during startup. The same check applies to both spring parts.

For a quick check, attach the housing to the moving side of a stock Hinge and start a ground test. Leave the controls neutral at first. The housing should remain attached. Move the hinge, then command a short extension. If the housing separates at startup, look for `[AE Joint]` in `MelonLoader/Latest.log`.

If the model looks normal but the sliders are missing in the editor, [check the installation](Troubleshooting#missing-mechanical-controls) before changing any spring or force settings.

## Units and limits

| Quantity | Editor units |
|---|---|
| Bearing stiffness | kNm/deg: restoring torque per degree of displacement |
| Bearing damping | kNms/deg: resisting torque per degree/second of relative rotation |
| Linear stiffness | kN/m |
| Linear damping | kNs/m: resisting force per metre/second |
| Force / torque limit | kN / kNm |

In **0.11.11**, Spring Bearing damping can be set from **0 to 1,000 kNms/deg**, and Spring Damper damping from **0 to 1,000 kNs/m**. These are maximum editable ranges, not recommended starting values. Existing tuning/defaults are retained.

Spring Bearing's angular stops now follow the same displayed sign as its angle and rest target, including mirrored parts. Check travel after upgrading a saved setup with asymmetric minimum/maximum angles: correcting the old mapping changes which physical stop it reaches.

## Real mass multiplier

All three joint parts offer **Mass multiplier**, range **0.1–100**, default **1**. It scales the joint part's real mass and therefore the vehicle's weight; native mass/inertia are recalculated on launch. Part volume still affects mass, and geometry is unchanged. The editor and flight information show the resulting mass.

A very light moving carrier connected to a much heavier body can be difficult for the physics solver under landing loads. A moderate increase in moving-part mass can help, but also adds weight and changes other mass ratios. Compare both the suspension response and the aircraft balance. There is no universal multiplier preset; leave 1 unless your assembly needs a change. Save and relaunch the test after adjusting it.

## Tune suspension under load

1. Confirm the moving side is attached to the joint output and that the desired travel is allowed by its end stops/stroke. Check for another rigid attachment bypassing the joint.
2. Enable the spring, set a suitable rest angle/extension, and choose enough stiffness to support the actual load within the available travel.
3. Check force/torque limits. Saturation can prevent the spring supporting its load; hard end stops remain independent of these drive limits.
4. Add damping gradually to settle oscillation. Excessive damping resists motion and can make working suspension appear almost rigid. Stiffness sets restoring force; damping controls resistance to movement.
5. If the connection bends or wobbles under load, inspect attachment, collisions and the real masses on both sides. Test a small mass change if needed, then recheck the rest position and load response.

Bearing damping can remain active with its torsion spring disabled. A Spring Damper with **Spring enabled** off behaves as a damper-only link and does not provide spring support by itself.

For the Linear Servo, an unassigned Extension input uses **Manual extension %**. With an assigned input, the actuator follows its target within its travel speed and force limits. A larger command cannot overcome a saturated actuator.

These parts use native physics bodies/joints and normal stock input/paint systems. Information text refreshes at 10 Hz in 0.11.11; physical movement and forces continue at the normal simulation rate. See [Troubleshooting](Troubleshooting) and [Performance](Performance-and-Compatibility).

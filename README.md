# S.O.U.S

**Supportive Omnidirectional Utility System:** a low-cost, 3D-printed 5-DOF robotic arm that aims to stir and sauté in an ordinary kitchen, using the pans and utensils you already own, for under £200.

Third-year individual project, MEng Mechatronic Engineering, University of Southampton.

<img src="rig.jpg" alt="Drive test rig: a NEMA 23 motor driving a printed pulley through a belt" width="50%">

## Status

**Work in progress.** One belt-driven joint is built and running on a test rig. The full arm hasn't been built yet.

- [x] Modular 3D-printed mechanical breadboard
- [x] Printed HTD5 pulleys (4:1 and 5:1) and motor bracket
- [x] Power supply, driver and motor tested at variable speed
- [ ] Full arm
- [ ] Closed-loop control with joint encoders
- [ ] Teleoperation, with motion record and playback
- [ ] Iterative learning control (extension)

## Design

| | |
|---|---|
| Joints | Base rotation, shoulder, elbow, wrist pitch, wrist roll |
| Reach | About 0.5 m |
| Target payload | About 0.5 kg, including the tool |
| Main motors | NEMA 23 steppers, kept in the base so the arm stays light |
| Drive | HTD5 belts with printed pulleys |
| Sensing | AS5600 magnetic encoder on each joint |
| Control | ESP32 for the joints, Raspberry Pi for recording and playback |

Targets may change as testing continues.

## What's in here

| Path | Contents |
|---|---|
| `ArmTest12.blend` | Blender project file |
| `KinematicsTest.blend` | Kinematics test |
| `Blender models/` | Motor bracket and pulley mount |
| `Mechanical Breadboard/` | Modular breadboard and its test pieces |
| `Pulleys/` | HTD5 pulleys, bearing and seam tests |
| `Motors/` | NEMA 23 datasheet and models |

Parts were printed in PLA+ on an AnkerMake M5C and sliced in OrcaSlicer. G-code isn't included, so slice the `.3mf`, `.stl` or `.step` files for your own printer.

## Credits

- HTD5 pulleys edited from a [public Onshape model](https://cad.onshape.com/documents/0d1f2bd24007952b3af1f556)
- NEMA 23 motor model from [GrabCAD](https://grabcad.com/library/23hs8430b-nema23-1)

***These files are public and can be found through the links***

Everything else was designed by myself (Dan Abu Reish).

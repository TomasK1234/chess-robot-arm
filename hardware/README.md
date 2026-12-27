# Hardware

Mechanical design for the arm, modelled in Autodesk Fusion 360.

## Status

The master CAD lives in a Fusion project. The Fusion-to-GitHub add-in exports `arm_layout` to [`cad/`](cad/) as F3D, STEP and STL each time the design is pushed. Printable STL files for the individual parts will be added once the design is fixed and the real parts have been measured.

## Fusion files

| File | Purpose | Status |
|---|---|---|
| `arm_layout` | Master design (Hybrid): the skeleton sketch of the board and the two links, the layout parameters, and the printed parts as components inside it | In progress |
| `MTR7_reference` | Reference model of the metal-gear servo used at the shoulder, elbow and Z axis | Done (ruler measurements; hump, spline and tab holes are guesses) |
| `MTR11_reference` | Reference model of the mini servo used in the gripper | Done (ruler measurements; hump, spline and tab holes are guesses) |
| `base_mount` | Plate around the shoulder servo, being reworked into the pedestal | In progress |
| Gripper (component `gripper` inside `arm_layout`) | `gripper_body` (block, servo pocket, hump hole, gear space), `gripper_cover` (slotted bottom cover) and `gripper_jaw` (two bodies: `jaw_upper` rack and neck, `jaw_lower` top bar and finger, joined by two M2 × 12 countersunk screws; used twice). Pinion and rack teeth, cover screw holes and the servo attachment still to do | In progress |
| Links, elbow, Z mechanism | | Not started |

## Printing

Parts are printed on a Bambu Lab A1 (256 x 256 x 256 mm) in PLA Matte or PETG. Every printed part has to fit that volume, so the 291.8 mm links will be split into a beam and bolt-on hubs.

## Conventions

- **Units are millimetres.**
- **Every dimension is a named parameter.** Layout parameters derive from `board_size` (see the table in [design notes](../docs/design-notes.md#1-layout-parameters)). Servo dimensions are parameters too, named `mtr7_*` and `mtr11_*`, so measuring the real parts only means editing a few values.
- **Components have descriptive names**, not `Component1`.
- **The shoulder axis is the origin** of `arm_layout`, with the board in front of it. Heights are measured from the playing surface (z = 0); the baseboard top is `board_thickness` (24 mm) below it.

## Servo parameters

Measured with a ruler in November 2026, about ±0.5 mm. The full table and measuring diagram are in the [design notes](../docs/design-notes.md#measured-servos-ruler-november-2026). In both reference models the origin is on the shaft axis at the top face of the mounting tabs.

| Parameter | MTR7 (shoulder, elbow, Z) | MTR11 (gripper) |
|---|---|---|
| Case length | 39.5 mm | 22.5 mm |
| Case width | 19 mm | 11.5 mm |
| Tab span, tip to tip | 53 mm | 32 mm |
| Overall height | about 45 mm | about 28.5 mm |
| Shaft centre to the nearer case end | 9.5 mm | 6 mm |
| Hump around the shaft | 2.5 mm tall, 13 mm across (guess) | 4 mm tall, 11.5 mm across (guess) |
| Spline diameter | 6 mm (guess) | 4.8 mm (guess) |
| Tab screw holes | not measured | not measured |

## Bearing parameters

3 inch square lazy-susan bearings at the shoulder and elbow: 76.2 mm square, 7.9 mm thick, 31.75 mm centre hole. The hole pattern still has to be checked on the real part.

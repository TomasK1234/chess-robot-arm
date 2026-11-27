# Design notes

Working notes behind the numbers in the [README](../README.md). Everything here is a design estimate until the parts are built and measured. Items that still need verifying are listed under [Open questions](#7-open-questions).

## 1. Layout parameters

The layout lives in one CAD file (`arm_layout`) where every dimension derives from the board size, so choosing a different board only means changing `board_size`. `board_size` is the **playing area** (8 squares), not the outside of the wooden board.

| Parameter | Expression | Value |
|---|---|---|
| `board_size` | `8 * 40.125 mm` (measured) | 321.0 mm |
| `square_size` | `board_size / 8` | 40.125 mm |
| `base_setback` | `board_size / 6` | 53.5 mm |
| `max_extension` | 0.9 (unitless) | 0.9 |
| `far_reach` | `sqrt(((board_size - square_size) / 2)^2 + (base_setback + board_size - square_size / 2)^2)` | 381.2 mm |
| `link1_length` | `far_reach / (2 * max_extension)` | 211.8 mm |
| `link2_length` | `link1_length` | 211.8 mm |
| `king_height` | 77 mm (measured) | 77 mm |
| `lift_height` | `king_height + carry_clearance` | 82 mm |
| `board_border` | 29 mm (measured) | 29 mm |
| `board_thickness` | 24 mm (measured, board unfolded) | 24 mm |

The origin of the layout sketch is the shoulder axis. The playing area is centred left-to-right on it, with its near edge `base_setback` in front of it. All heights are measured from the playing surface (z = 0). The baseboard sits under the chess board, so its top face is drawn on `plane_baseboard_top`, `board_thickness` (24 mm) below the playing surface.

The physical board is 378 mm square (321 mm + 2 × 29 mm border), so its near edge is only `board_edge_clearance = base_setback - board_border` = **24.5 mm** in front of the shoulder axis. Below the playing surface (the bottom 24 mm of the pedestal, beside the wooden board) the front of the pedestal has to stay inside that. Higher up it can overhang the border, as long as it stays inside the shoulder keep-out (section 5).

### Measured chess set (Puecrof, November)

Heights are above the board surface. Diameters of the round pieces were measured by wrapping paper (about ±0.3 mm). The knight is not round, so it was measured straight across with a ruler, front-to-back × side-to-side. The board is 24 mm thick unfolded.

| Piece | Height | Neck height | Neck dia. | Widest above neck | Base dia. |
|---|---|---|---|---|---|
| King | 77 | 42 | 10.5 | 16.9 | 28.65 |
| Queen | | 41 | 12.25 | 18.8 | 27.7 |
| Bishop | | 34 | 9.55 | 17.2 | 23.9 |
| Knight | | 37 | 11 × 9 | 25 × 10 | 22.3 |
| Rook | | 29 | 9.4 | 16.9 | 23.9 |
| Pawn | | 19 | 8.6 | 14.0 | 19.4 |

### Gripper sizing from the measurements

**Design for the knight's 25 mm side.** The arm has no wrist servo, so the jaws always face along link 2, whose direction is `theta1 + theta2`. Across the 64 squares that direction swings through about 126° (from about 4° to 130°). Even a knight that is never turned meets the jaws at a different angle on almost every square, so the open jaws must clear the 25 mm side. Relying on the 10 mm side would need a fourth servo to rotate the gripper.

Clearance check (assumptions: ±2 mm landing error after calibration, 5 mm thick jaw fingers):

- Jaw gap when open: 25 + 2 × 2 = **29 mm**. Outer width across both fingers: 29 + 2 × 5 = 39 mm.
- Worst case is a neighbour on the next square straight across (40.125 mm away), with the widest part of any piece (the 28.65 mm king base): 40.125 − 39 / 2 − 28.65 / 2 ≈ **6.3 mm** clearance. Diagonal neighbours are about 57 mm away.
- The 6.3 mm also has to absorb pieces placed off-centre by people, so it is the margin to watch when the first gripper is tested.

Closing: the smallest neck is the pawn's 8.6 mm (the knight's is 11 × 9 mm), so the jaws must close to **7 to 8 mm or less**. V-shaped jaws also centre the knight's oval neck.

### Measured servos (ruler, November 2026)

Measured with a ruler, about ±0.5 mm. That is enough for layout. Before printing anything that holds a servo, re-measure with calipers or print a small test-fit pocket.

![Where each servo dimension is measured](images/servo_measurements.png)

| Letter | Dimension | MTR11 (gripper) | MTR7 (shoulder, elbow, Z) |
|---|---|---|---|
| A | Case length | 22.5 | 39.5 |
| B | Case width | 11.5 | 19 |
| C | Tab span, tip to tip | 32 | 53 |
| D | Tab thickness | 2 | 2 |
| E | Case base to underside of tabs | 15.5 | 29.5 |
| F | Shaft centre to the nearer case end | 6 | 9.5 |
| G | Top of tabs to the flat top of the case | 4 | 5.5 |
| H | Top of case to the shaft tip | 7 | 7.5 |
| | Overall height (measured separately) | about 28.5 | about 45 |

Still guesses, to be measured: the round hump around each shaft (MTR11: 4 mm tall and 11.5 mm across; MTR7: 2.5 mm tall and 13 mm across), the spline diameters (MTR11 4.8 mm, MTR7 6 mm) and the screw holes in the tabs.

Both reference models (`MTR11_reference`, `MTR7_reference`) now follow these values, with parameters named `mtr11_*` and `mtr7_*`. In both, the origin is on the shaft axis at the top face of the mounting tabs, with +Z towards the shaft tip. `MTR11_reference` was rebuilt from scratch. `MTR7_reference` was reshaped in place, because the `Rigid 1` joint in `arm_layout` is attached to the tip of its shaft. The old MTR7 placeholder was 48.5 mm tall, with the shaft 19.5 mm from the end.

`arm_layout` still uses `mtr7_height` = 45.5 mm for the pedestal height, and the reshaped servo now sits about 4 mm above the pedestal top in the model. Both are settled at the shoulder stage.

### Gripper mechanism and body

![Gripper concept](images/gripper_concept.png)

The MTR11 sits in the top of the body with its shaft pointing down. A pinion on the shaft drives two racks on opposite sides, so the two jaws move together and stay centred.

| Parameter | Value | Note |
|---|---|---|
| `gear_module` | 1 mm | Tooth size |
| `pinion_teeth` | 12 | Pitch radius 6 mm |
| Servo rotation for the full jaw travel | about 105° | Each jaw moves 11 mm (29 mm open to 7 mm closed) |
| Jaw travel per degree | about 0.10 mm per jaw | |
| Jaw force at stall | about 13 N per jaw | From 1.6 kg·cm at the 6 mm pitch radius, shared by two racks |
| `jaw_thickness` | 5 mm (EST) | 3 mm was judged too thin |
| `jaw_width` | 14 mm (EST) | |
| `finger_length` | 38 mm | The king's head must fit under the body |
| `gear_face_width` | 6 mm (EST) | Tooth stress about 9 MPa by the Lewis estimate, against roughly 30 MPa for printed PLA |
| `rack_backing` | 3 mm (EST) | Solid material behind the rack teeth |
| `rack_clearance` | 0.3 mm (EST) | Sliding gap, to tune with a test print |
| `gripper_wall` | 1.6 mm (EST) | Outer wall of the body |

The body height is built up from its layers, so it follows the real servo once the hump is measured:

![Gripper side view with layers](images/gripper_side_layers.png)

| Layer (bottom to top) | Thickness | Height above the grip point |
|---|---|---|
| Fingers | 38 mm | 0 to 38 |
| Cover (`gripper_floor`) | 2.5 mm | 38 to 40.5 |
| Gear space (`gear_cavity_depth` = gear plus a 0.25 mm gap above and below) | 6.5 mm | 40.5 to 47 |
| Servo hump (`mtr11_hump_height`, GUESS) | 4 mm | 47 to 51 |
| Servo case below its tabs (`mtr11_case_above_tabs`) | 4 mm | 51 to 55 |
| Servo above the body (tabs and case) | 17.5 mm | 55 to 72.5 |

So `gripper_body_height` is 17 mm (cover included) and `gripper_stack`, the grip point to the top of the servo, is 72.5 mm.

The gear space is cut into the underside of the body: two rack channels and a round pinion pocket, leaving two guide blocks and a 1.6 mm wall all round.

![Gear space seen from below](images/gear_cavity_cad.png)

| Parameter | Expression | Value |
|---|---|---|
| `gear_cavity_depth` | `gear_face_width + 2 * gear_end_clearance` | 6.5 mm |
| `rack_channel_inner` | `pinion_pitch_radius - gear_module - rack_clearance` | 4.7 mm |
| `rack_channel_width` | `2.25 * gear_module + rack_backing + 2 * rack_clearance` | 5.85 mm |
| `pinion_pocket_dia` | `2 * (pinion_pitch_radius + gear_module) + 4 * rack_clearance` | 15.2 mm |

The servo pocket and hump hole are currently the exact size of the servo. A fit clearance has to be added before printing.

### Gripper decisions (November 2026)

**Jaw shape: straight fingers that grip the head by friction (option A).**

![Jaw options](images/jaw_options.png)

- Straight fingers cannot reach the neck: they stop on the widest part above it (16.9 mm on the king, against a 10.5 mm neck). So the grip is on the head, held by friction on soft rubber pads.
- Rejected: fingertip pads that step inward to reach under the head (option B). The pads would stick in about 4.5 mm, making the gripper 48 mm wide and leaving 1.8 mm beside a neighbouring king's base, less than the 2 mm landing error. It also fails for a knight caught lengthwise (7 mm overhang).
- Option A keeps the 39 mm width and the 6.3 mm clearance, and changes nothing in the CAD. The jaws close onto heads of 10 to 25 mm, so closing to 7 mm leaves spare travel.
- Known side effect: a knight caught at an angle is turned as the jaws close.
- Force check (estimates): a 60 g king (top of the range for a weighted king of this size; not yet weighed), friction 0.5 (published values are 0.7 for hard rubber and 0.95 for soft rubber on dry wood; lacquer is smoother) and a safety factor of 3 need 1.77 N per jaw. Through the 6 mm pinion that is about 0.22 kg·cm, about 13 % of the MTR11's 1.6 kg·cm stall torque.
- The real risk to the servo is being commanded to close past the piece, which holds it at stall. Each piece type gets its own closing position, set just past first contact, and the pads are soft so a small position error gives a small extra force.
- The jaws are separate parts, so they can be reprinted with a different shape if testing shows the grip slipping.

**Body: closed by a screwed-on bottom cover (option 1).**

![Body with a bottom cover](images/body_cover_section.png)

- The gear space is open underneath and closed by a flat cover plate with two slots, held by two M2 countersunk screws. The bottom `gripper_floor` (2.5 mm) of the body becomes the cover.
- Assembly order: servo in from the top, pinion on from below, jaws in, cover on. Both parts print without supports.
- Each jaw is one piece: a rack inside the body, a thin web through its slot in the cover, and the finger below.
- Rejected: a one-piece body with the jaws slid in from the ends (option 2). It needs no screws, but the hidden channels are harder to model and print, and a rack that sticks cannot be eased without reprinting the body.

## 2. Reachability

A two-link arm can reach any point between `|L1 - L2|` and `L1 + L2` from the shoulder. With **equal links** the inner limit is zero, so there is no dead zone around the base and the squares nearest the arm are reachable.

`max_extension` keeps the farthest square at 90% of full stretch. Near full extension the arm is least stiff and the inverse kinematics become numerically unstable, so the arm should never need to work there.

### Inverse kinematics

For a target at distance `r` from the shoulder, direction `phi` (counter-clockwise positive), and equal links of length `L`:

```
cos(theta2) = (r^2 - 2 L^2) / (2 L^2)          theta2 = elbow bend, 0 = straight
theta1      = phi - atan2(L sin(theta2), L + L cos(theta2))
```

Using `theta2 > 0` gives the elbow-right configuration used throughout. Sticking to one configuration avoids the solver switching sides mid-move.

### Results for the 321 mm playing area

| Target | Distance from shoulder | Elbow bend |
|---|---|---|
| Far corner square | 381.2 mm | about 52° |
| Board centre | about 214 mm | about 119° |
| Near corner square | about 159 mm | about 136° |
| Nearest centre squares | about 76 mm | about 159° |

Link 1 (shoulder) needs to swing from about **4° to 130°** measured clockwise from straight ahead, roughly 126° in total. Both joints fit comfortably in a 180° servo.

### Clearance zones (elbow-right configuration)

- The elbow swings up to about 51 mm beyond the edge of the playing area on the elbow side (about 22 mm beyond the wooden border).
- At the near corner on the elbow side, the elbow sits about 137 mm behind the shoulder line.

Both areas of desk need to stay clear.

## 3. Precision

- **Resolution.** The PCA9685 is 12-bit over a 20 ms period, about 4.9 µs per step. Servos of this class typically turn only about 90° over 1000 to 2000 µs and need roughly 500 to 2500 µs for the full 180° (to be confirmed on the real units). That is about 410 steps across 180°, or **about 0.44° per step**: about 3 mm at the gripper at 381 mm reach for the shoulder, and about 1.6 mm for the elbow acting over link 2 (211.8 mm).
- **Backlash.** Metal-gear hobby servos typically have 0.5 to 1° of slop (not yet measured on these units). That is another 3 to 7 mm at full reach.
- **Tolerance.** Squares are 40.1 mm wide, so the gripper has roughly ±16 mm of tolerance to land in the square. Clearance to neighbouring pieces (about 11 mm between king bases) is the tighter limit.

Mitigations:

1. **Record servo counts per square.** Quantisation error is repeatable, so a calibration table that stores the raw counts for every square cancels it. Only repeatability matters.
2. **Approach every square from the same rotational direction.** The gear teeth stay loaded on the same face, which removes most backlash.
3. **Optional gear reduction at the shoulder.** A 2:1 or 3:1 belt or gear stage divides both resolution error and backlash by the ratio, at the cost of speed and range, both of which have spare capacity.

## 4. Loads and bearings

Rough estimates, assuming about 330 g of servos, links, gripper and a held piece beyond the shoulder:

| Joint | Static moment at full stretch |
|---|---|
| Shoulder | about 10 kg·cm |
| Elbow | about 4 kg·cm |

Dynamic torque for a 90° sweep in about 1.5 s comes out near 1.5 kg·cm with a safety factor, comfortably inside the rated torque of the metal-gear servos. The static moment, though, is a sideways load on a hobby servo's output shaft, which is not built for it. Each rotary joint therefore uses a bearing that carries the weight, with the servo only turning it.

**Chosen: 3 inch square lazy-susan bearings** (76.2 mm square, 7.9 mm thick, 31.75 mm bore, 200 lb axial rating). The tipping load is small compared with the rating. The 4 inch size was rejected: its rotating plate sweeps about 72 mm in radius, which leaves no clearance for the gripper at the nearest squares (about 76 mm from the shoulder, with a gripper roughly 39 mm wide). The 3 inch plate sweeps about 54 mm.

Expect some play. The bearings are pressed steel with small gaps in the ball track. Because the arm always leans the same way, the bearing settles into a steady tilt that calibration can absorb. If the arm is still too sloppy at full reach, the upgrade path is a thicker bearing with a larger ball track, or two bearings stacked apart.

## 5. Vertical stack (second pass, parametric)

The stack is now built from the top down in `arm_layout` parameters. Chess set values are now measured; servo, bearing and gripper values marked EST are still estimates. Changing any of them updates every level below.

| Level | Parameter | Expression | Value |
|---|---|---|---|
| Carried piece base | `lift_height` | `king_height + carry_clearance` | 82 mm |
| Underside of link 2 | `link2_bottom` | `lift_height + grip_height_max + gripper_stack + z_clearance` | 201.5 mm |
| Top of link 1 | `link1_top` | `link2_bottom - bearing_thickness` | 193.6 mm |
| Underside of link 1 | `link1_bottom` | `link1_top - link_thickness` | 185.6 mm |
| Top of pedestal plate | `shoulder_plate_top` | `link1_bottom - bearing_thickness` | 177.7 mm |
| Shoulder servo body base | `pedestal_height` | `shoulder_plate_top - top_plate_thickness - mtr7_height` | 126.2 mm |

Inputs: `grip_height_min` 19 mm (pawn neck, measured), `grip_height_max` 42 mm (king neck, measured), `gripper_stack` 72.5 mm (now derived: `finger_length + gripper_body_height + mtr11_tab_height + mtr11_tab_thickness`, the grip point to the top of the gripper servo; it was a 35 mm guess, so every level rose by 37.5 mm when the gripper was laid out), `link_thickness` 8 mm (EST), `top_plate_thickness` 6 mm (EST).

Each piece is gripped at its own height, from a calibration table. The measured neck heights are the design inputs; with straight fingers the contact is on the head just above the neck. The Z axis therefore has to travel from gripping a pawn at the board up to carrying a king: `z_travel = lift_height + grip_height_max - grip_height_min`, now **105 mm**. That is more than the 80 mm in the first pass, which assumed one grip height for every piece. A rack and pinion on a 180° servo needs a pinion pitch radius of about 33 mm for that travel.

The Z guide rods are planned to be fixed to the gripper carriage and slide through bushings in the wrist hub. When lifted, they stick up above link 2, so nothing fixed hangs below link 2 except the gripper.

Checks built into the parameters:

- `elbow_servo_clearance = link1_bottom - mtr7_height - king_height`, currently 63.1 mm. If the elbow servo hangs under link 1, it clears a standing king.
- `link_overall_length = link1_length + 2 * link_end_margin`, currently 291.8 mm. It must stay within `print_max_length` (315 mm, Markforged Mark 2).
- `shoulder_keepout_radius = bearing_size / 2 * sqrt(2)`, currently 53.9 mm. The bearing's corner sweep; structure on the board side stays inside it.
- `board_edge_clearance = base_setback - board_border`, currently 24.5 mm. Shoulder axis to the near edge of the wooden board; the pedestal front must stay inside it below the playing surface (its bottom 24 mm).

The laser-cut baseboard is `baseboard_width` x `baseboard_depth`, currently 519 x 543.5 mm, and is drawn in the `baseboard` sketch. Both now include `board_border`, so the whole wooden board and the capture strips beside it fit on the baseboard. Its top face is `board_thickness` (24 mm) below the playing surface, on `plane_baseboard_top`. The pedestal stands on it, so the shoulder servo body base is `pedestal_height_above_baseboard = pedestal_height + board_thickness` = **150.2 mm** above the baseboard.

## 6. Alternatives considered

| Idea | Outcome |
|---|---|
| Drone using the servo driver | Dropped. Multirotors need brushless motors and ESCs, not servos, and I2C timing is unsuited to flight control. |
| Desk-organising robot | Kept as a possible second project on the same platform. Too open-ended as a first build. |
| XY gantry | Rejected as bulky and ugly on a desk. |
| Articulated (human-style) arm | Rejected. The shoulder holds the whole arm's weight against gravity, and reach errors become height errors. |
| Electromagnet end effector | Rejected for a real set. It suits flat-topped pieces, but standard pieces have uneven tops. |
| FPGA servo controller | Rejected. The PCA9685 already generates PWM in hardware; an FPGA adds a steep learning curve for no benefit with four servos. |
| USB-to-I2C adapter with no microcontroller | Rejected. Every servo step would round-trip over USB, risking jerky motion. |
| USB serial link to the arm | Replaced by WiFi, so only a power cable reaches the arm. |

## 7. Open questions

- [x] Measure the real MTR7 and MTR11 servos (by ruler; see the measured servos table in section 1).
- [ ] Measure the MTR11 hump height (flat top of the case to the top of the round raised part around the shaft) and hump diameter. Then the same on the MTR7, the spline diameters and the tab screw holes.
- [ ] Re-measure both servos with calipers, or print a test-fit pocket, before printing anything that holds a servo. Add a fit clearance to the servo pocket and hump hole.
- [ ] Decide `mtr7_height` and the shoulder mounting. The layout still uses 45.5 mm, and the reshaped servo model sits about 4 mm above the pedestal top.
- [ ] Verify the bearing's hole pattern. One listing quotes a 65 mm circle, and it is not clear whether that applies to both plates. The first parcel was lost in the post; a replacement is awaited.
- [ ] Design the gripper and the Z mechanism, and check how much the upper hardware limits the lift height. The gripper body is in progress; the cover, jaws, pinion and rack teeth are still to do.
- [ ] Carried forward to the Z axis: space the guide bushings about 37 mm apart.
- [ ] Carried forward to the pedestal: design it as a closed tube.
- [ ] Parked: capture strips on both sides of the board, or on the elbow side only.
- [x] Decide the jaw shape: straight fingers gripping the head by friction (option A), and a screwed-on bottom cover for the body (option 1). See the gripper decisions in section 1.
- [ ] Weigh the king on a kitchen scale. The grip force check assumes 60 g.
- [ ] Test the friction grip on every piece type with the first printed gripper, and set a closing position per piece type so the servo is never held at stall.
- [x] Check grip height on the necks of real Staunton pieces across the set (see the measured table in section 1).
- [x] Choose and buy the board and set together. King height drives the whole vertical stack.
- [x] Re-measure the knight neck and head straight across with a ruler (neck 11 × 9 mm, head 25 × 10 mm).
- [x] Confirm that the 24 mm board thickness is with the board unfolded (yes).
- [ ] Check that the bottom 24 mm of the pedestal fits inside the 24.5 mm between the shoulder axis and the board edge, or increase `base_setback`.
- [x] Decide the controller board and the power supply: Raspberry Pi Pico WH and one 5 V 6 A supply (see the [bill of materials](bill-of-materials.md)).
- [ ] Confirm the Featherwing's I2C address with a scan (expected 0x45 from the bridged A0 and A2 jumpers), and check the positions of its 3V, GND, SDA and SCL pins against the silkscreen before wiring.
- [ ] Bench-test one MTR7 for landing accuracy and pulse range (500 to 2500 µs expected). The gripper sizing assumes ±2 mm at the square. Any board that can output a servo pulse will do.
- [ ] Confirm in the 3D model that link 2 clears link 1 and the shoulder structure at the roughly 160° elbow fold.

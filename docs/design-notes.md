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

**MTR11 now uses the TowerPro SG90 datasheet (December 2026)** for the case length (22.7 mm), width (12.2 mm), tab span (32.3 mm) and tab hole spacing (27 mm), because the ruler and datasheet disagree by up to 0.7 mm and a pocket that is too big is easier to fix (tape round the case) than one that is too small (filing next to thin walls). The ruler values above are kept for the record; calipers will settle it.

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
| `rack_backing` | 5.9 mm (derived) | Solid material behind the rack teeth, wide enough to take a jaw screw with 2 mm of plastic all round (see option 3 below) |
| `rack_clearance` | 0.2 mm (tested) | Sliding gap each side, from the test print (0.15 slid freely, 0.1 bound) |
| `gripper_wall` | 1.6 mm (EST) | Outer wall of the body |

The body height is built up from its layers, so it follows the real servo once the hump is measured:

![Gripper side view with layers](images/gripper_side_layers.png)

| Layer (bottom to top) | Thickness | Height above the grip point |
|---|---|---|
| Fingers (`finger_length`) | 38 mm | 0 to 38 |
| Jaw top bars (`jaw_bar_height`, including a 0.25 mm gap under the cover) | 5 mm | 38 to 43 |
| Cover (`gripper_floor`) | 2.5 mm | 43 to 45.5 |
| Gear space (`gear_cavity_depth` = gear plus a 0.25 mm gap above and below) | 6.5 mm | 45.5 to 52 |
| Servo hump (`mtr11_hump_height`, GUESS) | 4 mm | 52 to 56 |
| Servo case below its tabs (`mtr11_case_above_tabs`) | 4 mm | 56 to 60 |
| Servo above the body (tabs and case) | 17.5 mm | 60 to 77.5 |

So `gripper_body_height` is 17 mm (cover included), the cover's underside is at `cover_bottom_height = finger_length + jaw_bar_height` = 43 mm, and `gripper_stack`, the grip point to the top of the servo, is 77.5 mm. The top bars (December 2026) raised everything above them by 5 mm.

The gear space is cut into the underside of the body: two rack channels and a round pinion pocket, leaving two guide blocks and a 1.6 mm wall all round.

![Gear space seen from below](images/gear_cavity_cad.png)

| Parameter | Expression | Value |
|---|---|---|
| `gear_cavity_depth` | `gear_face_width + 2 * gear_end_clearance` | 6.5 mm |
| `rack_channel_inner` | `pinion_pitch_radius - gear_module - rack_clearance` | 4.8 mm |
| `rack_channel_width` | `2.25 * gear_module + rack_backing + 2 * rack_clearance` | 8.55 mm |
| `gripper_body_width` | `2 * (pinion_pitch_radius + 1.25 * gear_module + rack_backing + rack_clearance + gripper_wall)` | 29.9 mm |
| `pinion_pocket_dia` | `2 * (pinion_pitch_radius + gear_module) + 4 * rack_clearance` | 14.8 mm |

The servo pocket and hump hole have a fit gap of `servo_fit_gap` = 0.15 mm each side (see the servo fit section below).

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
- Assembly order: servo in from the top, pinion on from below, the upper jaw pieces (rack and neck) into their channels, cover on, then the lower jaw pieces (top bar and finger) screwed on from below. All parts print without supports.
- Rejected: a one-piece body with the jaws slid in from the ends. It needs no screws, but the hidden channels are harder to model and print, and a rack that sticks cannot be eased without reprinting the body.

**Jaws: top bars, and two pieces screwed together from below (option 3, December 2026).**

![Gripper with the two-piece jaws](images/gripper_option3.png)

- Each jaw is an L shape: a finger, a top bar under the cover, a neck through a slot in the cover, and a rack inside the body. The two top bars are half-width and pass side by side with a 0.5 mm gap (`jaw_bar_gap`). A 3 mm fillet (`jaw_root_fillet`) rounds the inside corner where the finger meets its bar.
- **Problem found:** a one-piece jaw cannot be assembled. It is wider than its slot both above the cover (the rack) and below it (the top bar), and the slots are closed at both ends.
- **Rejected, option 1:** a thin neck joined by glue or cross-screws. A plain plug-in joint would be worked at about 37 MPa (beyond printed PLA), two cross-screws give a safety factor of about 2 at best, and glue cannot be proven without testing.
- **Rejected, option 2:** open-ended slots so the one-piece jaw slides in from the end. It keeps the strongest jaw, but leaves two fragile strips of cover held at one end, lets a jaw walk out of the open end if the servo overshoots, and makes it hard to set the two racks in step blind (one tooth out puts the grip 1.6 mm off-centre and cuts the 2 mm landing margin to 0.4 mm on one side). A one-piece jaw also needs supports, and has to choose between strong fingers and smooth rack teeth (below).
- **Chosen, option 3:** split each jaw where the neck meets the top bar (42.75 mm above the grip point). The upper piece (`jaw_upper`: rack and neck) goes into the body from below before the cover; the lower piece (`jaw_lower`: top bar and finger) is screwed on from below with two M2 × 12 countersunk screws. Both are bodies of the one `gripper_jaw` component, because they always move together.

![One jaw from below, showing the countersunk screw holes](images/jaw_option3_pieces.png)

- **Print orientation:** the upper piece prints upright, so every layer holds the whole tooth shape; the lower piece prints on its side, so the finger's bending runs along the layers.

![Why print direction matters for the rack teeth](images/rack_teeth_print_direction.png)

- **Screw positions** (jaw 1, open): 14.75 mm and 6.65 mm from the gripper centre along the slide, 10.2 mm across (`jaw_screw_line`), so 8.1 mm apart. Each hole has 2 mm of plastic (`screw_wall`) to the neck ends, the neck sides, the rack's outer face and the root of its teeth, and the screw heads clear the finger by 1.2 mm.
- **Screw loads** (servo stalled, 13 N per jaw): the joint carries $13 \times 42.75 \approx 556$ N·mm. The joint pivots about the neck's outer end, so with the screws 2.95 mm and 11.05 mm from it, the further screw is pulled with about $\frac{556 \times 11.05}{2.95^2 + 11.05^2} \approx 47$ N (an earlier estimate of 36 N used guessed positions), plus about 16 N sideways from the finger sitting 10.2 mm off the screw line. In the test print the joined pieces could not be pulled apart by hand. An M2 machine screw cutting its own thread in PLA holds a few hundred newtons when the walls are thick enough, so the limit is splitting the plastic, which the 2 mm walls and the test print address.

| Parameter | Expression | Value |
|---|---|---|
| `m2_pilot_dia` | drawn size for the A1 in PETG, from the test print | 1.9 mm |
| `m2_clearance_dia` | drawn size for the A1 in PETG, from the test print | 2.4 mm |
| `m2_head_dia` | DIN 7991 countersunk head | 3.8 mm |
| `screw_wall` | least plastic round a screw hole | 2 mm |
| `jaw_screw_length` | M2 countersunk, overall length | 12 mm |
| `jaw_screw_inset` | `screw_wall + m2_pilot_dia / 2` | 2.95 mm |
| `jaw_screw_line` | `rack_tip_offset + 2.25 * gear_module + screw_wall + m2_pilot_dia / 2` | 10.2 mm |
| `jaw_neck_thickness` | `m2_pilot_dia + 2 * screw_wall` | 5.9 mm |
| `cover_slot_width` | `jaw_neck_thickness + 2 * rack_clearance` | 6.3 mm |
| `cover_ledge` | `jaw_screw_line - cover_slot_width / 2 - rack_channel_inner` | 2.25 mm |
| `rack_length` | channel length less the travel and a gap at each end | 24.4 mm |
| `jaw_neck_length` | 14 mm (EST) | 14 mm |

- **Body width and neighbours:** the thicker rack makes the body 29.9 mm across the jaws (was 24.3 mm). `gripper_body_margin` now measures the body corner against the widest head (the knight's 25 mm) rather than a base, because the body is always at least 62 mm above the board. It leaves **1.05 mm** after the 2 mm landing error. The queen and knight overall heights have not been measured, so this should be confirmed.
- **Forces on one jaw** (free body diagram, servo stalled): the piece and pinion each push with 13 N, 48.75 mm apart, so the body ceiling and the cover each push back with about $\frac{13 \times 48.75}{24.2} \approx 26$ N at opposite ends of the rack. Friction at those guides means only about 45 to 55 % of the rack force reaches the piece; holding a 60 g king (friction 0.5, safety factor 3) needs about 24 to 30 % of the MTR11's stall torque.

![Forces on one jaw](images/jaw_forces.png)

- **Stresses** at 13 N: finger root about 8.5 MPa (5 mm thick; 3 mm would be 23.5 MPa), top bar about 14 MPa. Printed PLA Matte is about 30 MPa along the layers and 22 MPa across them (Bambu data sheet); PETG about 34 and 23 MPa and tougher. Plan: PETG for the jaws and pinion, PLA Matte for stiff parts.
- Fallback if the grip proves too weak: lay the servo on its side so the racks line up with the fingers (a body redesign).

**Jaw pads (December 2026).**

![Pad pocket in the finger](images/jaw_pad_pocket.png)

- Material: 1 mm self-adhesive neoprene foam (CRH Supplies, ordered). It squashes by about a quarter under light pressure and by about half under firm pressure, so it grips the curved heads and keeps the servo from stalling hard.
- Each finger has a pocket 12 x 8 mm (`pad_pocket_width` x `pad_height`), 0.5 mm deep (`pad_recess_depth`), centred on the grip point, with a 1 mm rim (`pad_rim`) all round so the pad's edges cannot catch and peel. The fingertip was lengthened by 1 mm (to 5 mm below the grip point) to make room for the bottom rim; the lowest fingertip is still 14 mm above the board when gripping a pawn.
- Cut each pad 11 x 7 mm (`pad_cut_width` x `pad_cut_height`), leaving 0.5 mm spare all round for scissor cutting.
- The pad stands 0.5 mm proud (`pad_protrusion`). At a normal grip it squashes about 0.3 mm, so the plastic never touches the piece; at a full stall the plastic may just touch.
- The fingers stay where they were (option A): `jaw_open` is still the 29 mm gap between the fingers, and the pads are `pad_gap_open` = 28 mm apart when open and `pad_gap_closed` = 6 mm when closed. That leaves 1.5 mm landing allowance beside a 25 mm knight head, and keeps the body's 1.05 mm spare beside a neighbouring knight. Moving the fingers out instead would have cut that spare to about 0.65 mm.

**Servo tab ear (December 2026).**

![Gripper body with the ear under the far servo tab](images/gripper_body_ear_iso.png)

- **Problem found:** the MTR11's far mounting-tab hole sits about 19 mm from the shaft (`mtr11_tab_hole_offset`), but the body ended at 19.5 mm, so a pilot hole there would break out of the end. The tab itself sticks out to 21.25 mm.
- **Why the screw cannot just move inward:** the hole is moulded into the servo's tab, so the screw has to go where the hole is. Sliding the whole servo back instead moves the pinion, and the jaws close around the pinion, so the piece would sit off the body's centre. It would need 2.45 mm, which pushes that end of the body 26.6 mm from the piece centre, past the 25.6 mm limit. It is the same as lengthening the body.

![Why the screw cannot move](images/tab_screw_move_idea.png)

- **Rejected:** lengthening the whole body (corners about 27 mm from the piece centre, past the limit), and a single screw plus a printed clip.
- **Chosen: an ear** under the far tab only, full body height, drawn in `body_outline` and made by the same `body_block` extrusion. Full height means it is strongest and prints without supports whichever way up the body goes; a shelf would only have saved about 0.25 g.
- As wide as the servo (`body_ear_width = mtr11_body_width`, first 11.5 mm, now 12.2 mm from the datasheet), so it supports the whole tab and allows for a hole that is not quite centred. Its corner is about 22.7 mm from the piece centre, inside the body's own corners (24.6 mm), so it changes nothing beside neighbouring pieces; `gripper_body_margin` stays 1.05 mm.
- Knock-on effect: the ear uses the middle of the +x end face, so the gripper's mount to the Z carriage has to go on the long sides or the top.
- Checked: all 43 timeline steps healthy, body one solid (409 mm³ larger), no overlaps with the jaws open, half closed or closed, 2 mm of plastic past the pilot hole. Changing `mtr11_tab_hole_spacing` to 28.5 mm moved the ear end to 22.45 mm by itself.

| Parameter | Expression | Value |
|---|---|---|
| `mtr11_tab_hole_spacing` | TowerPro SG90 datasheet (was 27.5 mm); confirm with calipers | 27 mm |
| `mtr11_tab_hole_offset` | `mtr11_body_length / 2 - mtr11_shaft_from_end + mtr11_tab_hole_spacing / 2` | 19 mm |
| `body_ear_reach` | `mtr11_tab_hole_offset + screw_wall + m2_pilot_dia / 2` | 21.95 mm |
| `body_ear_width` | `mtr11_body_width` | 12.2 mm |

**Servo tab screw holes (December 2026).**

![Servo tab pilot holes](images/servo_tab_pilots.png)

- Two M2 pilot holes (`servo_tab_pilot`), 1.9 mm, flat-bottomed, on the centre line at the tab holes: 19 mm (on the ear) and 8.5 mm the other side of the shaft. Sketch `servo_tab_points` places them from `mtr11_tab_hole_offset` and `mtr11_tab_hole_spacing`, so they move when the servo is measured.
- Screws: **M2 × 8 with a flat-underside head** (pan head, or the screws that come with the servo). A countersunk head would wedge into the tab's plain hole and could crack it.
- Depth: the screw passes through the 2 mm tab, so 6 mm goes into the body, plus 0.75 mm spare under the tip: $8 - 2 + 0.75 = 6.75$ mm. The holes stop at z = 53.25 mm.
- Limit: the near hole's edge is 7.55 mm from the shaft and the pinion pocket reaches 7.4 mm, but only below z = 52 mm, so the hole must stop above that. `tab_pilot_clearance` checks it (1.25 mm now; an M2 × 10 would make it −0.75 mm). M2 × 8 is the longest screw that fits.

![Depth of the tab screw holes](images/tab_screw_depth_section.png)

- With the datasheet sizes and the fit gap, both holes are 1.05 mm from the ends of the servo pocket, under the 2 mm rule (about two and a half printed lines). Accepted because the servo case fills the pocket and backs up that wall; the first gripper print will show whether it holds.
- Checked: all 45 timeline steps healthy; the body lost exactly the volume of two 6.75 mm deep holes, so neither breaks into a pocket; 2 mm of plastic past the far hole; the holes follow a change in `mtr11_tab_hole_spacing`.

| Parameter | Expression | Value |
|---|---|---|
| `servo_screw_length` | M2, flat-underside head | 8 mm |
| `servo_screw_pilot_depth` | `servo_screw_length - mtr11_tab_thickness + 0.75 mm` | 6.75 mm |
| `tab_pilot_clearance` | `gripper_body_height - gripper_floor - gear_cavity_depth - servo_screw_pilot_depth` (check, must stay positive) | 1.25 mm |

**Servo fit (December 2026).**

![Servo pocket with the fit gap](images/servo_pocket_fit_top.png)

- `servo_fit_gap` = 0.15 mm each side of the servo pocket and round the hump hole: about 0.1 mm of real gap (snug, but goes in by hand) plus about 0.05 mm because the pocket prints small. Large openings shrank much less than small holes in the test prints (slots 0.04 to 0.09 mm across), and the servo case is bought, so only the pocket shrinks.
- Tighter than the 0.2 mm sliding gap because the servo never moves: a snug pocket takes the twist when the jaws squeeze a piece, rather than leaving it to the two tab screws.
- Pocket now 23.0 x 12.5 mm (x from -6.15 to 16.85 mm, shaft unchanged), hump hole 11.8 mm. The tab holes moved to -8.15 and 18.85 mm and the ear to 21.8 mm with the datasheet sizes. Pocket depth unchanged: deepening it would also push the hump hole into the ceiling the racks slide against; it waits for a caliper measurement.
- No separate servo-pocket test print: the first gripper print (needed anyway to test the jaws and pinion) is the test. If the pocket is loose, wrap tape round the case; if it is tight, reprint the body (about 14 g, roughly an hour).
- Checked: all 45 timeline steps healthy, body one solid, no overlaps with the jaws or cover, both tab holes blind (`tab_pilot_clearance` 1.25 mm), 2 mm past the far hole, `mtr11_envelope_margin` 1.45 mm, `gripper_body_margin` 1.05 mm.

**Cover screws (December 2026).**

![Cover screws from below](images/cover_screws_below.png)

- Two M2 × 10 countersunk screws from below through the cover into the body, on the centre line at x = ±13 mm (`cover_screw_x`). Features: `cover_screw_clearance_holes` (cover) and `cover_screw_pilot` (body), placed by the sketches `cover_screw_points` and `cover_screw_pilots`.
- Cover holes 2.4 mm (`m2_clearance_dia`) with a 90° countersink 4.2 mm across (`cover_countersink_dia = m2_head_dia + 0.4 mm`), so each head sits 0.2 mm inside the cover. The jaws' top bars slide 0.25 mm under the cover and pass over the heads, leaving 0.45 mm.
- Pilots 1.9 mm, flat-bottomed, `cover_screw_pilot_depth = cover_screw_length - gripper_floor + 0.75 mm` = 8.25 mm (7.5 mm of thread). At x = +13 mm the servo pocket floor is above, leaving 2.25 mm (`cover_screw_clearance`, check parameter).
- Plastic round the pilots: 3.85 mm to a rack channel, 4.65 mm to the pinion pocket, 5.55 mm to the body end; 4.4 mm from the countersink to the cover end.
- Assembly: the cover goes on before the lower jaw pieces, which can sit over the heads. To take the cover off, remove the lower jaw pieces first.
- Checked: all 49 timeline steps healthy; the pilots removed exactly their own volume, so they are blind.

**Pinion and rack teeth (December 2026).**

![Pinion meshing with both racks](images/pinion_racks_iso.png)

- **Pinion** (`gripper_pinion`, PETG): 12 teeth, module 1, 20° pressure angle, pitch diameter 12 mm, tips 14 mm (0.4 mm clear of the 14.8 mm pocket), roots 9.5 mm. 6 mm thick at z = 45.75 to 51.75 mm (`pinion_bottom`), 0.25 mm clear of the cover and the cavity roof.
- **Fully parametric teeth:** a tooth flank is an involute, which a sketch cannot draw directly, so each flank is a spline through 5 points placed by dimensions whose expressions compute the involute from `gear_module`, `pinion_teeth`, `gear_pressure_angle` and `pinion_backlash` (`pinion_base_half_angle` holds the involute maths). The spline is within 0.007 mm of the true curve. One tooth is joined to the root disc and patterned `pinion_teeth` times.
- **Backlash** 0.15 mm (`pinion_backlash`): half thins the pinion teeth, half widens the rack gaps.
- **Small-gear check:** with 12 teeth the rack tips can dig into the pinion roots (interference). A simulation of the racks rolling past every 1.5° showed only a 0.004 mm² speck with perfect teeth and none with the backlash, so standard teeth are used (contact ratio about 1.7).
- **Bore:** 4.8 mm (`mtr11_spline_dia`) from the top, 3.5 mm deep (`pinion_bore_depth` = spline engagement 2.75 mm + 0.75 mm), for a press fit on the servo spline; a 2 mm hole continues through to let air out and to push the pinion off with a pin. Untested until the servo is back; the pinion weighs about 0.7 g, so a reprint is trivial.
- **Rack teeth:** 7 gaps per jaw (`rack_gap_count`), pitch $\pi m$ = 3.14 mm, root width `rack_gap_root_width` (0.74 mm), 2.25 mm deep, cut once in `gripper_jaw` so both jaws have them. 2 mm of plastic between the tooth roots and the jaw screw holes.
- **Servo angle:** full travel is $\frac{11}{6}$ rad = 105° of the servo's roughly 180°.
- Checked: all 62 timeline steps healthy. The jaws were moved in 13 steps from open to closed with the pinion turned to match: no overlap with the jaws, body or cover at any step; closest tooth approach 0.057 mm. Changing `pinion_backlash` to 0.3 mm thinned both pinion and rack teeth with no errors.

| Parameter | Expression | Value |
|---|---|---|
| `gear_pressure_angle` | standard | 20° |
| `pinion_backlash` | total play at the pitch line | 0.15 mm |
| `pinion_base_radius` | `pinion_pitch_radius * cos(gear_pressure_angle)` | 5.64 mm |
| `pinion_tip_radius` | `pinion_pitch_radius + gear_module` | 7 mm |
| `pinion_root_radius` | `pinion_pitch_radius - 1.25 * gear_module` | 4.75 mm |
| `pinion_bottom` | `cover_bottom_height + gripper_floor + gear_end_clearance` | 45.75 mm |
| `pinion_bore_depth` | `mtr11_spline_length - gear_end_clearance + 0.75 mm` | 3.5 mm |
| `rack_gap_count` | gaps per rack | 7 |
| `rack_gap_root_width` | `PI * gear_module / 2 + pinion_backlash / 2 - 2 * 1.25 * gear_module * tan(gear_pressure_angle)` | 0.74 mm |

### Test print (December 2026)

![Test print in CAD](images/test_print_cad.png)

A separate Fusion design, `gripper_test_print`, with three small parts printed in the same material as the jaws (PETG). Each copies the real part it tests, including its print orientation. STL files are in `hardware/test-prints/`. The MTR11 pocket is left for a later print, once the servo has been measured with calipers.

| Part | Copies | Printed | What it tests |
|---|---|---|---|
| Screw block, 20 x 5.7 x 9 mm | The upper jaw piece (5.7 mm neck, 2 mm walls) | Standing up | M2 pilot holes, 8 mm deep |
| Bar strip, 20 x 4.75 x 10 mm | The top bar of the lower jaw piece | On its side (holes horizontal) | Countersunk clearance holes; screws onto the block |
| Slot plate, 34.9 x 30 x 2.5 mm | The cover | Flat | Sliding gap: the block slides in each slot |

Dot key (more dots = bigger):

| Part | 1 dot | 2 dots | 3 dots | Parameter it sets |
|---|---|---|---|---|
| Screw block, pilot holes | 1.6 mm | 1.7 mm | 1.8 mm | `m2_pilot_dia` |
| Bar strip, clearance holes | 2.1 mm | 2.2 mm | 2.3 mm | `m2_clearance_dia` |
| Slot plate, slot width | 6.1 mm (0.2 mm gap each side) | 6.3 mm (0.3) | 6.5 mm (0.4) | `rack_clearance` |

How to read it: the pilot hole the screw grips firmly without bulging or cracking; the clearance hole a screw drops through freely; the narrowest slot the block slides through freely without wobbling. Measure the printed holes and slots with calipers as well, to learn how the A1 sizes holes.

**Round 1 results (PETG Matte, December 2026).** Small holes print undersized on the A1. Only the 1.8 mm pilot hole took an M2 screw, and it bulged the block's sides; only the 2.3 mm clearance hole passed a screw. Caliper readings (rough, small holes are hard to measure): clearance holes drawn 2.1 / 2.2 / 2.3 mm measured 1.71 / 2.02 / 2.12 mm; slots drawn 6.1 / 6.3 / 6.5 mm measured 6.06 / 6.21 / 6.43 mm; the block drawn 5.7 mm measured 5.62 mm. Block and slots shrink by about the same, so the real sliding gaps (0.22, 0.30, 0.41 mm) match the drawn ones, and the block slid freely even at 0.2 mm.

**Round 2 dot key** (STL files `test_round2_*.stl`): pilot holes 1.9 / 2.0 / 2.1 mm; clearance holes 2.4 / 2.5 / 2.6 mm; slots 5.9 / 6.0 / 6.1 mm (gaps 0.1 / 0.15 / 0.2 mm each side). The winning sizes become the gripper's `m2_pilot_dia`, `m2_clearance_dia` and `rack_clearance`. These are drawn sizes for this printer: they are larger than the screw on purpose, because the A1 prints small holes about 0.2 mm under size.

**Round 2 results and decision.**

- Slots: 0.15 and 0.2 mm gaps slid through under the block's own weight; 0.1 mm needed a push. Chosen: **`rack_clearance` = 0.2 mm**, because the real jaw is longer and slides in two places (neck in slot, rack in channel).
- Clearance holes: all three passed an M2 screw; 2.6 mm rattled. Chosen: **`m2_clearance_dia` = 2.4 mm**, the smallest that passes freely.
- Pilot holes: screwing the bar strip onto the block (as the real jaw is assembled), 2.1 mm spun loose; 1.9 and 2.0 mm both clamped the parts so they could not be pulled apart, with no bulging. Chosen: **`m2_pilot_dia` = 1.9 mm**, which leaves more plastic for the thread. (In round 1 the walls bulged because the screw was driven into the block alone, and its cone-shaped head wedged into the flat top; with the head in a countersink, nothing bulged.)
- Tightening: in plastic there is no hard stop. Turn until the head sits flush and firms up, then stop; further turning strips the printed thread. Use the small hex key, not a large screwdriver.
- Applied to `arm_layout` (December 2026): every timeline step rebuilt; no overlaps with the jaws open, half closed or closed; every sliding gap 0.2 mm; every screw hole keeps 2 mm of plastic; the body is 29.9 mm across with 1.05 mm spare beside a neighbouring knight's head. The future cover screws (x = ±13 mm) still have 3.85 to 4.65 mm of plastic round them and 10.5 mm of solid body above the cover.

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
| Underside of link 2 | `link2_bottom` | `lift_height + grip_height_max + gripper_stack + z_clearance` | 206.5 mm |
| Top of link 1 | `link1_top` | `link2_bottom - bearing_thickness` | 198.6 mm |
| Underside of link 1 | `link1_bottom` | `link1_top - link_thickness` | 190.6 mm |
| Top of pedestal plate | `shoulder_plate_top` | `link1_bottom - bearing_thickness` | 182.7 mm |
| Shoulder servo body base | `pedestal_height` | `shoulder_plate_top - top_plate_thickness - mtr7_height` | 131.2 mm |

Inputs: `grip_height_min` 19 mm (pawn neck, measured), `grip_height_max` 42 mm (king neck, measured), `gripper_stack` 77.5 mm (now derived: `cover_bottom_height + gripper_body_height + mtr11_tab_height + mtr11_tab_thickness`, the grip point to the top of the gripper servo; it was a 35 mm guess, so every level rose by 37.5 mm when the gripper was laid out, and by another 5 mm when the jaw top bars were added), `link_thickness` 8 mm (EST), `top_plate_thickness` 6 mm (EST).

Each piece is gripped at its own height, from a calibration table. The measured neck heights are the design inputs; with straight fingers the contact is on the head just above the neck. The Z axis therefore has to travel from gripping a pawn at the board up to carrying a king: `z_travel = lift_height + grip_height_max - grip_height_min`, now **105 mm**. That is more than the 80 mm in the first pass, which assumed one grip height for every piece. A rack and pinion on a 180° servo needs a pinion pitch radius of about 33 mm for that travel.

The Z guide rods are planned to be fixed to the gripper carriage and slide through bushings in the wrist hub. When lifted, they stick up above link 2, so nothing fixed hangs below link 2 except the gripper.

Checks built into the parameters:

- `elbow_servo_clearance = link1_bottom - mtr7_height - king_height`, currently 68.1 mm. If the elbow servo hangs under link 1, it clears a standing king.
- `link_overall_length = link1_length + 2 * link_end_margin`, currently 291.8 mm. `print_max_length` is still 315 mm (the lab's Markforged Mark 2). The parts are now printed on a Bambu Lab A1 (256 mm build volume), where a 291.8 mm link does not fit, so the links will be split into a beam and bolt-on end hubs. The check is updated at the link stage.
- `shoulder_keepout_radius = bearing_size / 2 * sqrt(2)`, currently 53.9 mm. The bearing's corner sweep; structure on the board side stays inside it.
- `board_edge_clearance = base_setback - board_border`, currently 24.5 mm. Shoulder axis to the near edge of the wooden board; the pedestal front must stay inside it below the playing surface (its bottom 24 mm).

The baseboard is `baseboard_width` x `baseboard_depth`, currently 519 x 543.5 mm (a shop-cut 9 mm MDF or plywood panel; no laser cutter needed), and is drawn in the `baseboard` sketch. Both now include `board_border`, so the whole wooden board and the capture strips beside it fit on the baseboard. Its top face is `board_thickness` (24 mm) below the playing surface, on `plane_baseboard_top`. The pedestal stands on it, so the shoulder servo body base is `pedestal_height_above_baseboard = pedestal_height + board_thickness` = **155.2 mm** above the baseboard.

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
- [ ] Measure the MTR11 hump height (flat top of the case to the top of the round raised part around the shaft) and hump diameter. Then the same on the MTR7, the spline diameters and the tab screw holes (the MTR11 case and tab sizes now come from the SG90 datasheet; confirm them).
- [ ] Re-measure both servos with calipers. The MTR11 pocket has its fit gap (0.15 mm); the first gripper print is the fit test.
- [ ] Decide `mtr7_height` and the shoulder mounting. The layout still uses 45.5 mm, and the reshaped servo model sits about 4 mm above the pedestal top.
- [ ] Verify the bearing's hole pattern. One listing quotes a 65 mm circle, and it is not clear whether that applies to both plates. The first parcel was lost in the post; a replacement is awaited.
- [ ] Design the gripper and the Z mechanism, and check how much the upper hardware limits the lift height. The gripper body, cover and two-piece jaws (with their screw holes) are modelled. Still to do: the pinion-to-servo attachment (press fit modelled, to test), and the mount to the Z carriage. The pad pockets, the ear under the far servo tab, the two tab pilot holes, the servo fit gap, the cover screws, the pinion and the rack teeth are modelled (December 2026).
- [x] Print test pieces for the sliding gap and the M2 holes (two rounds, December 2026): `rack_clearance` 0.2 mm, `m2_pilot_dia` 1.9 mm, `m2_clearance_dia` 2.4 mm.
- [x] ~~Print a servo-pocket test~~ Dropped: the first gripper print is the servo fit test (tape if loose, reprint the body if tight).
- [ ] Measure the overall heights of the queen and knight. The gripper body has only 1.05 mm spare beside a neighbouring knight's head.
- [ ] Split the links for the 256 mm Bambu A1 bed (beam plus bolt-on end hubs), or decide whether the lab's Markforged printer is still an option.
- [ ] Decide the baseboard at the start of the pedestal stage: a shop-cut 9 mm panel with printed corner stops (preferred) or a desk clamp with no baseboard.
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

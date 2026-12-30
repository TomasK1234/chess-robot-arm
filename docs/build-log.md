# Build log

Newest entries first. Each entry records what was done and what was decided, with the reason.

## December 2026

### Pinion and rack teeth

- **Modelled the pinion:** 12 teeth, module 1, 14 mm across the tips, 6 mm thick, with a 4.8 mm press-fit bore for the servo spline and a 2 mm push-off hole.
- **Made the tooth shape parametric** at Tomas's request: each curved flank is a smooth curve through 5 points whose positions are calculated by expressions, so the teeth redraw when the gear parameters change. The curve is within 0.007 mm of the true involute.
- **Checked a small-gear problem first:** 12-tooth gears can be dug into by the rack tips. A simulation showed no contact once the 0.15 mm backlash is included, so standard teeth are used.
- **Cut the rack teeth:** 7 gaps per jaw, 3.14 mm apart, made once in the shared jaw component.
- Checked: moving the jaws open to closed in 13 steps with the pinion turned to match, nothing overlaps (closest 0.057 mm); a backlash change rebuilds both gears. Full travel turns the servo 105°.

### Cover screws

- **Modelled the two cover screws** (M2 × 10 countersunk, from below, x = ±13 mm): 2.4 mm holes in the cover with a countersink, 1.9 mm pilots 8.25 mm deep in the body. Above the +13 mm pilot sits the servo pocket floor, 2.25 mm away; a check parameter, `cover_screw_clearance`, watches it.
- **Sank the heads 0.2 mm below the cover** (countersink 4.2 mm instead of 3.8 mm), because the jaws' top bars slide only 0.25 mm under the cover and pass right over the heads.
- Checked: all features healthy, pilots blind, every hole has at least 3.85 mm of plastic round it.

### Servo fit

- **Switched the MTR11 sizes to the TowerPro SG90 datasheet** (22.7 x 12.2 mm case, 32.3 mm tab span, 27 mm tab holes). The ruler said 22.5 x 11.5 mm; the width disagrees by 0.7 mm. Using the larger figures means any error leaves the pocket loose, which tape fixes, rather than tight, which needs filing next to thin walls.
- **Added a 0.15 mm fit gap each side** of the servo pocket and hump hole: about 0.1 mm of real gap plus about 0.05 mm for the pocket printing small. Tighter than the jaws' 0.2 mm sliding gap, because the servo never moves and a snug pocket takes the twist when gripping.
- **Dropped the separate servo-pocket test print.** The first gripper print, needed anyway to test the jaws and pinion, doubles as the fit test; a body reprint is about 14 g.
- Checked: everything rebuilt; the tab holes and ear moved with the new sizes; the walls between the tab holes and the pocket are now 1.05 mm, accepted because the servo case backs them up.

### Servo tab screw holes

- **Worked out the depth limit:** the near tab hole sits just outside the pinion pocket, which only starts 8 mm below the top of the body, so the hole must stop above that. With the 2 mm tab and 0.75 mm spare under the tip, M2 × 8 is the longest screw that fits (6.75 mm deep, 1.25 mm of plastic left). A new check parameter, `tab_pilot_clearance`, goes negative if a longer screw is chosen.
- **Modelled both pilot holes** (1.9 mm, flat-bottomed), placed from the tab-hole parameters so they move when the servo is measured. Use flat-underside screws (pan head or the servo's own), not countersunk, so the tab does not crack.
- Checked: all features healthy, neither hole breaks into a pocket, and both follow a change in the hole spacing.
- Set a standard visibility in Fusion: all parts and the MTR7 reference shown, layout sketches shown, construction planes and the sketches inside parts hidden. The STEP and STL exports now include the body.

### Servo tab ear

- **Found a problem:** the MTR11's far tab hole lands about 19 mm from the shaft, but the body ended at 19.5 mm, so the screw would break out of the end.
- **Moving the screw inward does not work,** because the hole is part of the servo's tab. Sliding the whole servo back would move the pinion, and with it the grip point, off the body's centre: the same as lengthening the body, which would put the body corner too close to a neighbouring piece.
- **Added an ear** under that tab only: full body height (strongest, no supports), as wide as the servo (11.5 mm, supports the whole tab), reaching 21.95 mm so 2 mm of plastic surrounds the pilot hole. Its corner stays inside the body's own corners, so the clearance beside neighbouring pieces is unchanged. Driven by the new parameters `mtr11_tab_hole_spacing` (27.5 mm, an online estimate to replace with a caliper measurement), `mtr11_tab_hole_offset`, `body_ear_reach` and `body_ear_width`.
- Checked: all features healthy, no overlaps in any jaw position, and the ear follows a change in the hole spacing.

### Jaw pads

- **Chose and ordered the pad material:** 1 mm self-adhesive neoprene foam from CRH Supplies.
- **Designed the pad pockets:** 12 x 8 mm, 0.5 mm deep, with a 1 mm rim so the pad edges cannot catch. The pad stands 0.5 mm proud, so the plastic never touches a piece in normal use. Pads are cut 11 x 7 mm, leaving room for scissor error. The fingertip grew 1 mm to fit the bottom rim.
- **Kept the fingers in place,** so the pads are 28 mm apart when open (1.5 mm landing allowance beside a knight head) rather than widening the gripper and losing spare beside the neighbouring pieces.
- Checked: all features healthy, no overlaps open, half closed or closed, margins unchanged.

### Test prints: hole sizes and sliding gap

- **Printed two rounds of test pieces** on the A1 in PETG Matte: a screw block copying the upper jaw piece, a bar strip copying the top bar, and a slot plate copying the cover, with dots marking each size.
- **Round 1** showed that small holes print about 0.2 mm under size: only the largest pilot hole (1.8 mm) and clearance hole (2.3 mm) took an M2 screw. The block slid freely through every slot, and caliper readings showed the block and slots shrink by about the same amount, so drawn gaps are real gaps.
- **Round 2** settled it: pilot holes drawn at 1.9 mm clamp the joint with no bulging (2.1 mm spins loose), clearance holes drawn at 2.4 mm pass the screw freely, and a 0.2 mm sliding gap moves freely (0.1 mm binds). An apparent bulging problem in round 1 turned out to be the cone-shaped screw head wedging into the block's flat top, which cannot happen in the real jaw.
- **Applied to `arm_layout`:** `m2_pilot_dia` 1.9 mm, `m2_clearance_dia` 2.4 mm, `rack_clearance` 0.2 mm. The neck grew to 5.9 mm and the body to 29.9 mm; the slots stayed 6.3 mm. Everything rebuilt, nothing overlaps in any jaw position, every hole keeps 2 mm of plastic, and the body still clears a neighbouring knight by 1.05 mm. Rechecking the screw load with the real positions gives about 47 N on the more loaded screw (an earlier estimate said 36 N).

### Gripper jaws: two pieces screwed together, printer and baseboard plans

- **Added the cover and the jaws.** The cover (`gripper_cover`) closes the gear space and has a slot for each jaw. Each jaw (`gripper_jaw`, used twice) is an L shape: a finger, a top bar under the cover, a neck through the slot and a rack inside the body. The top bars are half-width and pass side by side, which raised everything above the fingers by 5 mm: the grip point to the top of the gripper servo is now 77.5 mm, the underside of link 2 is at 206.5 mm and the pedestal is 131.2 mm above the playing surface (155.2 mm above the baseboard).
- **Found that a one-piece jaw cannot be assembled**: it is wider than its slot both above and below the cover. Compared three fixes with free body diagrams and stress estimates. Chose **option 3**: split each jaw where the neck meets the top bar and join the two pieces from below with two M2 × 12 countersunk screws. The upper piece (rack and neck) prints upright for smooth teeth; the lower piece (top bar and finger) prints on its side for a strong finger. Rejected a thin glued or cross-screwed neck (too weak) and open-ended slots (fragile cover strips, jaws can walk out, racks set in step blind, and a one-piece jaw that needs supports).
- **Sized the screw joint from the forces.** The most loaded screw sees about 36 N pulling and 20 N sideways at the servo's stall. Every hole has 2 mm of plastic round it, which set the neck at 5.7 mm and the rack backing at 5.7 mm and widened the body to 29.7 mm. That leaves 1.1 mm beside a neighbouring knight's head, so the queen and knight heights should be measured.
- **Modelled it in place**, driven by new parameters (`m2_pilot_dia`, `m2_clearance_dia`, `m2_head_dia`, `screw_wall`, `jaw_screw_length`, `jaw_screw_inset`, `jaw_screw_line`). Volumes matched the hand calculations, nothing overlaps with the jaws open, half closed or closed, and a trial change of `screw_wall` to 2.5 mm moved the holes and widened the neck, slots and body as intended before being restored.
- **Printer: a Bambu Lab A1 at home** (256 mm build volume), in PLA Matte or PETG; no ABS or ASA. Everything planned fits except the 291.8 mm links, which will become a beam with bolt-on end hubs.
- **Baseboard: no laser cutter needed.** A 9 mm MDF or plywood sheet cut to size in the shop, with printed corner stops for the chess board. Decided at the start of the pedestal stage; it does not change any other part.
- **Ordered an M2/M2.5/M3 countersunk screw kit** (£8.98) for the jaws, the cover and the electronics.
- **Next:** a test print for the servo pocket, hump hole, sliding clearance and M2 hole sizes. The servos and other parts are away for two weeks, so the print is made now and tried when they are back.

## November 2026

### Gripper started: servos measured, body modelled

- **Measured both servo types with a ruler** (about ±0.5 mm): the MTR11 is about 28.5 mm tall and the MTR7 about 45 mm. The full table is in the [design notes](design-notes.md#measured-servos-ruler-november-2026). The hump around each shaft and the tab screw holes are still guesses. Calipers or a test-fit pocket come before printing anything that holds a servo.
- **Rebuilt the servo reference models.** `MTR11_reference` was redrawn from the measurements. `MTR7_reference` was reshaped in place so the joint in `arm_layout` survived; the old placeholder was 48.5 mm tall with the shaft 19.5 mm from the end. Both now have their origin on the shaft axis at the top face of the tabs.
- **Laid out the gripper** as a rack and pinion: a 12-tooth, module 1 pinion (6 mm pitch radius) on the MTR11, driving two opposed racks. The full jaw travel takes about 105° of servo rotation, at about 0.10 mm per jaw per degree and about 13 N per jaw at stall. The fingers are 5 mm thick, because 3 mm looked too thin.
- **The body height is now calculated from its layers** (cover, gears, servo hump, servo case), 17 mm in total, so it follows the real servo once the hump is measured. The grip point to the top of the gripper servo is 72.5 mm, where the first pass guessed 35 mm. Every level above rose by 37.5 mm: the underside of link 2 is at 201.5 mm, and the pedestal is 126.2 mm above the playing surface (150.2 mm above the baseboard).
- **Converted `arm_layout` to a Hybrid design.** As an Assembly design it could only hold parts as separate files, and a separate file cannot read the layout parameters.
- **Modelled the gripper body** as the component `gripper_body`: the block, the servo pocket, the hole for the servo hump and the gear space (two rack channels and a pinion pocket, cut from below). Every dimension is a named parameter. A trial change of the hump height and the rack backing rebuilt correctly and was restored.
- **Decided the jaw shape: straight fingers that grip the head by friction.** Straight fingers cannot reach the neck, because the head above it is wider. Pads stepping inward to reach under the head would make the gripper 48 mm wide and leave only 1.8 mm beside a neighbouring king. Holding a 60 g king with a safety factor of 3 needs about 13 % of the MTR11's stall torque. The real risk is holding the servo at stall, so each piece type gets its own closing position and the pads are soft rubber.
- **Decided how the body closes: a screwed-on bottom cover** with two slots for the jaws, held by two M2 countersunk screws. It prints without supports and leaves the gears visible during assembly.
- **Parts list.** Added M2 and M2.5 screws, soft rubber for the jaw pads, heat-shrink and cable ties, and rubber feet, with reminders for when each is needed and a checklist for the first lab visit. The jumper wires and micro-USB cable are already owned.
- **The bearings were lost in the post.** A replacement was requested from the seller. This only blocks the shoulder and elbow stages.
- **Still open:** the MTR11 hump height and diameter; the cover, jaws, pinion and rack teeth; a fit clearance for the servo pocket; `mtr7_height` and the shoulder mounting; weighing the king.

### Controller changed to a Raspberry Pi Pico, power wiring planned

- The servos (3 MTR7, 2 MTR11), the capacitor and the DC socket arrived. The socket fits the supply's plug. Nothing has been measured yet.
- **The Featherwing cannot stack.** Photos showed that a previous owner fitted all its headers on the top face (a socket strip on the 12-pin side, pins on the 16-pin side), so nothing protrudes underneath. It is also the 8-channel board, not the 16-channel one the notes assumed. Its A0 and A2 address jumpers are bridged, which should make its I2C address 0x45.
- **Changed the controller from the Feather HUZZAH ESP8266 to a Raspberry Pi Pico WH.** With no stacking, a Feather-shaped board has no advantage, and the Pico costs about half as much. It will run MicroPython, because servo positions can be typed in and tried immediately during calibration.
- **Kept the Featherwing.** It distributes servo power, takes the servo plugs directly and produces steady pulses. Its step is 20 ms / 4096, about 4.9 µs (0.44°). Revisit only if a bench test shows the step size limits accuracy.
- **Connection:** four jumper wires between the Pico and the Featherwing (3.3 V, GND, SDA, SCL).
- **Power wiring.** The supply goes into the Featherwing's screw terminal, with the 1000 µF capacitor across it, and from there to the servos. The same terminal feeds the Pico's VSYS pin through a diode, and the Pico's 3V3(OUT) pin powers the Featherwing's logic. The Pico's own diode already stops the supply back-feeding a PC over USB; the added diode stops USB power flowing the other way into the servo rail when the supply is off. With only USB connected the servos are unpowered, which is the safe state for uploading code. This replaces the earlier plan of feeding the Feather's USB pin.
- **Ordering deferred.** The Pico, the jumper wires and the remaining small parts will be ordered together once the design is ready to print, to avoid paying for delivery more than once.

### Design review and baseboard height

- Reviewed the whole design before starting the gripper. The reach maths, the gripper clearance arithmetic and the power budget all checked out.
- **Moved the baseboard below the playing surface.** `board_thickness` had been measured but not used, so the baseboard was drawn at the same height as the squares. It is now on a new plane, `plane_baseboard_top`, 24 mm lower. The new parameter `pedestal_height_above_baseboard = pedestal_height + board_thickness` = 112.7 mm is the height the pedestal really has to be. Tested by setting `board_thickness` to 30 mm: the plane and sketch followed and the timeline stayed healthy. Restored to 24 mm afterwards.
- **Corrected the servo resolution estimate.** The notes assumed 1000 to 2000 µs covers 180°. Servos of this class usually need about 500 to 2500 µs for that, which doubles the number of steps: about 0.44° per step (about 3 mm at full reach), not 0.88°. To be confirmed on the real servos.
- Fixed stale numbers in the design plan and bill of materials (links 211.8 mm between axes and 291.8 mm overall, baseboard 519 x 544 mm, order quantities), and moved a CAD export entry from the hand-written changelog to the add-in's log.
- **Still open from the review:** the real landing accuracy is unknown until a servo is bench-tested (the gripper sizing assumes ±2 mm); the gripper has to be slim or long-fingered to reach a pawn beside a king; whether to use only the elbow-side capture strip; a series diode so the 5 V supply cannot back-feed a PC over USB; and the camera mount (lens about 450 to 650 mm above the board).

### Chess set measured, layout updated

- Measured the Puecrof set: 40.125 mm squares (321 mm playing area), 29 mm border (378 mm overall), 24 mm thick, 77 mm king. Neck heights run from 19 mm (pawn) to 42 mm (king); neck and head diameters are in the [design notes](design-notes.md#measured-chess-set-puecrof-november). The knight was re-measured straight across with a ruler (head 25 × 10 mm, neck 11 × 9 mm), because the paper-wrap method only works for round pieces.
- Updated `arm_layout`: `board_size` 350 → 321 mm, `king_height` 77 mm, grip heights 19 to 42 mm. Set `head_clear_dia` to 25 mm: with no wrist servo the jaw direction swings about 126° across the board, so the gripper must clear the knight's long side; a 29 mm jaw gap still leaves about 6 mm to the nearest neighbour. Links drop to 211.8 mm between axes (291.8 mm overall), Z travel to 105 mm and the underside of link 2 to 164 mm. The timeline rebuilds without errors.
- Added `board_border` and `board_thickness`. The baseboard now includes the border, which previously would have overhung the far edge by 9 mm. New check `board_edge_clearance`: the wooden board edge is only 24.5 mm in front of the shoulder axis, so the pedestal has to fit inside that.

### First parts order

- Ordered the Puecrof 15 inch folding chess set (40 mm squares, 3 inch king). The playing area becomes 320 mm, which keeps each link at about 291 mm overall, inside the Mark 2's 315 mm limit. A 45 mm-square board would have pushed the links past it.
- Ordered three MTR7 servos, two MTR11 servos (one spare for the gripper), two 3 inch lazy-susan bearings, a 1000 µF capacitor and a 2.1 mm DC socket.
- **Changed the power plan to a single 5 V 6 A supply** for both servos and logic. The planned 6 V 5 A supply cost £17.53 plus £24 delivery, a spare 12 V router adapter turned out to use a proprietary plug, and a 12 V supply plus a high-current buck cost about twice as much. Both servo types are rated from 4.8 V; the roughly 10 to 15 % torque loss is acceptable because the bearings carry the arm's weight. A 12 V supply with an XL4015 buck at 6 V is the fallback if the Z axis needs more torque.
- Deferred the Feather HUZZAH ESP8266, servo extension leads (lengths depend on cable routing), webcam, Z guides and grease. Dropped spare MTR7 and bearing.

## October 2026

### Layout, reach analysis and bearings

- Replaced the original articulated-arm plan with a **SCARA layout** after reviewing the alternatives, mainly because gravity no longer loads the main joints and the inverse kinematics become simple.
- Chose a **parallel gripper** with a real Staunton set, rather than a magnet.
- Built `arm_layout` in Fusion 360: a board sketch and a two-link arm skeleton, with every dimension driven by user parameters derived from `board_size`.
- Verified in the sketch that the arm reaches the far corner, the board centre and the nearest squares. The nearest squares need an elbow fold of about 160°, which makes clearance between the links the main thing to check in 3D.
- Worked out a first-pass vertical stack. The shoulder servo needs a pedestal, and the links need to sit high enough to carry a piece over a 76 mm king.
- Found that servo output shafts should not carry the arm's bending load, so **3 inch lazy-susan bearings** will carry the weight at the shoulder and elbow.
- Placed the shoulder servo reference in the layout, shaft on the shoulder axis and facing up.
- Settled the electronics direction: one 6 V supply for the servos, a buck converter for the logic rail, and WiFi so only a power cable reaches the arm.
- Created this repository.

## September 2026

### Scoping and parts

- Considered a drone, a desk-organising robot and a chess robot. Chose the **chess robot** for its bounded scope and clear demo, keeping the desk organiser as a possible second project on the same hardware.
- Dropped the gantry idea in favour of an arm that sits beside the monitor.
- Decided to keep the Adafruit PCA9685 Featherwing rather than move to an FPGA.
- Selected servos: three MTR7 metal-gear servos for the shoulder, elbow and Z axis, and one MTR11 mini servo for the gripper.
- Set up Fusion 360 user parameters and built placeholder models of both servos (`MTR7_reference`, `MTR11_reference`).
- Started `base_mount`, a plate around the shoulder servo.

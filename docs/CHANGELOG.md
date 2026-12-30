# Changelog

All notable changes to this project are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- MTR11 case length, width, tab span and tab hole spacing taken from the TowerPro SG90 datasheet (22.7, 12.2, 32.3, 27 mm) instead of ruler readings; separate servo-pocket test print dropped
- Layout resized to the measured chess set: 321 mm playing area, 77 mm king, measured grip heights (links 211.8 mm between axes)
- Baseboard size now includes the 29 mm board border
- Baseboard drawn 24 mm (`board_thickness`) below the playing surface, on the new plane `plane_baseboard_top`; new parameter `pedestal_height_above_baseboard` (112.7 mm)
- Power plan: one 5 V 6 A supply for servos and logic replaces the 6 V supply and logic buck converter
- Bill of materials updated with ordered parts, prices, chosen chess set (40 mm squares) and deferred items
- Controller changed from the Feather HUZZAH ESP8266 to a Raspberry Pi Pico WH running MicroPython
- Servo driver corrected to the 8-channel Featherwing, wired by four jumper wires rather than stacked (expected I2C address 0x45)
- Logic power now comes from the servo rail through a diode into the Pico's VSYS pin, replacing the feed into the Feather's USB pin
- Bill of materials: stacking headers removed; jumper wires, diode, micro-USB data cable and optional supply switch added
- Servo reference models rebuilt from ruler measurements, with the origin on the shaft axis at the top face of the tabs
- Gripper height now derived from its layers: grip point to servo top 72.5 mm (was a 35 mm guess), so the underside of link 2 is at 201.5 mm and the pedestal at 126.2 mm (150.2 mm above the baseboard)
- `arm_layout` converted from an Assembly design to a Hybrid design so printed parts can live inside it
- Gripper jaws now grip each piece by friction on its head, not on the neck
- Bill of materials: arrived parts marked as owned; M2 and M2.5 screws, soft rubber jaw pads, heat-shrink, cable ties and rubber feet added; reminders and a lab checklist added
- Jaws split into two pieces (rack and neck; top bar and finger) joined from below by two M2 × 12 countersunk screws; neck 5.7 mm, rack backing 5.7 mm, cover slots 6.3 mm, gripper body 29.7 mm across
- Jaw top bars raise the stack by 5 mm: grip point to gripper servo top 77.5 mm, underside of link 2 206.5 mm, pedestal 131.2 mm (155.2 mm above the baseboard)
- `gripper_body_margin` now checks the body corner against the widest head rather than a base
- Parts are printed on a Bambu Lab A1 (256 mm) in PLA Matte or PETG; links to be split into a beam and bolt-on hubs
- Baseboard is a shop-cut 9 mm MDF or plywood panel with printed corner stops instead of a laser-cut sheet
- Bill of materials: M2/M2.5/M3 countersunk screw kit ordered
- Test-print results applied: `m2_pilot_dia` 1.9 mm, `m2_clearance_dia` 2.4 mm, `rack_clearance` 0.2 mm; jaw neck 5.9 mm, gripper body 29.9 mm
- Fingertips 1 mm longer (5 mm below the grip point) to fit a rim under the pad pocket

### Added

- Project scope, goals and architecture overview in the README
- Design notes covering layout parameters, reach maths, precision, loads, bearings and the vertical stack
- Bill of materials with sources and status
- Build log
- Parametric Fusion 360 layout (`arm_layout`) with every dimension derived from `board_size`
- Placeholder CAD models for the MTR7 and MTR11 servos
- Reach verification screenshots (far corner, board centre, nearest squares)
- Folder structure and READMEs for `hardware`, `firmware` and `software`
- MIT licence and `.gitignore`
- Measured dimensions of both servo types, with a measuring diagram
- Gripper layout: rack and pinion with a 12-tooth, module 1 pinion, and the layer stack that sets the body height
- Gripper body component (`gripper_body`): block, servo pocket, hump hole and gear space
- Gripper decisions: straight fingers with friction pads, and a screwed-on bottom cover
- Gripper cover (`gripper_cover`) with two jaw slots, and two-piece jaws (`gripper_jaw`) with countersunk screw holes
- Teaching diagrams for the jaw design (free body diagram, section check, screw head types) in `docs/images`
- Test print design (`gripper_test_print`) and STL files in `hardware/test-prints`: M2 pilot and clearance holes and sliding-gap slots, two rounds
- Jaw pad pockets (12 x 8 x 0.5 mm with a 1 mm rim) and pad parameters; 1 mm neoprene foam pads ordered
- Ear under the far MTR11 mounting tab (full body height, 11.5 mm wide, reaching 21.95 mm) so its screw keeps 2 mm of plastic; parameters `mtr11_tab_hole_spacing`, `mtr11_tab_hole_offset`, `body_ear_reach`, `body_ear_width`
- MTR11 tab pilot holes (M2 × 8, 6.75 mm deep, flat-bottomed) with the check parameter `tab_pilot_clearance`; parameters `servo_screw_length`, `servo_screw_pilot_depth`
- `servo_fit_gap` (0.15 mm each side) on the MTR11 pocket and hump hole
- Cover screws: 2 × M2 × 10 countersunk at x = ±13 mm, heads sunk 0.2 mm below the cover, 8.25 mm pilots in the body, check parameter `cover_screw_clearance`
- Pinion (`gripper_pinion`): 12 teeth, module 1, parametric involute flanks, 0.15 mm backlash, 4.8 mm spline bore and 2 mm push-off hole; rack teeth (7 gaps per jaw)

### Fixed

- Servo resolution estimate: the full 180° needs roughly 500 to 2500 µs, so one step is about 0.44°, not 0.88°
- Stale figures in the design plan and bill of materials (link lengths, baseboard size, order quantities, `board_size`)
- A CAD export entry that had landed in this file moved to the root `CHANGELOG.md`

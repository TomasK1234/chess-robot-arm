# Changelog

All notable changes to this project are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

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

### Fixed

- Servo resolution estimate: the full 180° needs roughly 500 to 2500 µs, so one step is about 0.44°, not 0.88°
- Stale figures in the design plan and bill of materials (link lengths, baseboard size, order quantities, `board_size`)
- A CAD export entry that had landed in this file moved to the root `CHANGELOG.md`

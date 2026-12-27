# Chess Robot Arm

![Status: design phase](https://img.shields.io/badge/status-design%20phase-orange)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

A desk-sized SCARA robot arm that plays physical chess against a person. An overhead camera watches the board, Stockfish chooses a reply, and the arm picks up and moves the piece. The arm is driven by a Raspberry Pi Pico W and an 8-channel PWM servo driver, with a single power cable running to it.

> **Status: design phase.** The arm geometry is worked out and the CAD layout is parametric. Parts are being selected and the mechanical design is under way. Nothing has been built or flashed yet. See [Project status](#project-status).

## Goals

- Play a full game against a person on a real board (321 mm playing area) with standard Staunton pieces
- Reach every square, including the squares closest to the arm's own base
- Run only a power cable to the arm; send commands over WiFi
- Stay documented and reproducible: parametric CAD, a bill of materials, and written design rationale
- Serve as a reusable platform that could later be adapted into a desk-organising arm

## How it works (planned)

```mermaid
flowchart LR
    CAM["USB webcam<br/>overhead view"] --> VIS["Vision<br/>homography + occupancy diff"]
    VIS --> ENG["Game logic<br/>Stockfish via UCI"]
    ENG --> PLAN["Move planner<br/>calibration table / IK"]
    PLAN -- WiFi --> MCU["Raspberry Pi<br/>Pico W"]
    MCU -- I2C --> PWM["PCA9685<br/>8-ch servo driver"]
    PWM --> ARM["SCARA arm<br/>shoulder, elbow, Z, gripper"]
    ARM -. moves pieces .-> BOARD["Chess board"]
    BOARD -. watched by .-> CAM
```

1. **Vision.** A fixed overhead webcam is calibrated to the board with a homography. After each human move, per-square occupancy is compared with the previous state: the move is the square that emptied and the one that filled. No piece recognition is needed. Castling, en passant and promotion are handled as special cases.
2. **Game logic.** [Stockfish](https://stockfishchess.org/) runs on the PC over the UCI protocol and returns the robot's reply.
3. **Motion.** Every square, the capture area and a home position are calibrated once as servo angles. Moves run as interpolated sequences: hover, lower, grip, lift, travel, lower, release, lift, home.
4. **Actuation.** The Pico receives commands over WiFi and drives the PCA9685 servo driver over I2C.

## Design decisions

| Decision | Choice | Why |
|---|---|---|
| Arm type | SCARA: two vertical-axis rotary joints plus a Z axis | Gravity does not load the planar joints, a chess board is a plane, and two-link inverse kinematics has a closed-form solution. Compact enough to sit beside a monitor. A gantry was rejected as bulky; an articulated arm because its shoulder carries the full arm weight. |
| End effector | Parallel gripper with straight fingers and rubber pads, gripping standard Staunton pieces by friction on the head | Works with a real set. A magnet was rejected because standard piece tops are not uniform or flat. |
| Servo driver | Adafruit PCA9685 Featherwing | Generates the servo PWM in hardware (8 channels, 4 used), so the microcontroller is not tied up with timing. An FPGA would be overkill for four servos. |
| Controller | Raspberry Pi Pico WH running MicroPython | Cheap, with WiFi built in, and the interactive prompt makes calibration quick. The Featherwing's headers do not allow stacking, so a Feather-shaped board has no advantage. |
| Joint bearings | 3 inch square lazy-susan bearings at shoulder and elbow | Hobby servo shafts should not carry bending loads. The bearing carries the weight and the servo only rotates it. |
| Power | One 5 V 6 A supply for the servos and the logic, with a 1000 µF capacitor on the servo rail | Cheapest single-supply option; both servo types are rated from 4.8 V and the bearings carry the arm's weight. |
| Comms | WiFi from PC to the Pico W | Only a power cable reaches the arm. |
| Vision | Occupancy diff, not piece classification | Far simpler and more robust. |
| CAD | Parametric Fusion 360, every dimension derived from `board_size` | A different board only means changing one number. |

The reasoning and numbers behind each choice are in [docs/design-notes.md](docs/design-notes.md).

## Key numbers (design targets)

| Parameter | Value |
|---|---|
| Board | 321 mm playing area, 40.125 mm squares (378 mm including border) |
| Base setback from playing area | 53.5 mm |
| Link lengths (L1 = L2) | 211.8 mm |
| Farthest square from shoulder | 381.2 mm (90% of full extension) |
| Nearest square from shoulder | about 76 mm |
| Shoulder travel needed | about 4° to 130° |
| Elbow bend needed | about 52° (far corner) to 160° (nearest squares) |
| Carry lift | 82 mm, to clear a 77 mm king |

These come from the layout sketch and are estimates until the arm is built and measured.

## Reach verification

The arm skeleton was drawn in CAD with both link lengths locked and dragged to the extremes of the board.

| Far corner | Board centre | Nearest squares |
|---|---|---|
| ![Arm reaching the far corner of the board](docs/images/reach-far-corner.png) | ![Arm reaching the centre of the board](docs/images/reach-board-centre.png) | ![Arm folded to reach the nearest squares](docs/images/reach-near-centre.png) |

## Project status

| Area | Status |
|---|---|
| Concept and scope | Done |
| Servo selection | Done |
| Arm geometry and reach analysis | Done |
| Parametric CAD layout | Done |
| Shoulder pedestal and bearing mount | In progress |
| Links, elbow and Z mechanism | Not started |
| Gripper | In progress (body, cover and two-piece jaws modelled; not yet printed) |
| Electronics and wiring | Not started |
| Firmware | Not started |
| Vision | Not started |
| Integration and testing | Not started |

## Roadmap

- [x] Choose project and scope
- [x] Select servos and bearings
- [x] Work out link lengths and reach for the board (first 350 mm, now the measured 321 mm playing area)
- [ ] Model the shoulder pedestal and bearing mount
- [ ] Model links, elbow joint, Z mechanism and gripper
- [ ] Order parts, measure real servo and bearing dimensions, update the CAD parameters
- [ ] Print and assemble the arm
- [ ] Bench-test each joint through its range
- [ ] Calibrate all 64 squares, the capture area and the home position
- [ ] Pick-and-place test without vision
- [ ] Camera calibration and occupancy-based move detection
- [ ] Stockfish integration
- [ ] Full game loop, including castling, en passant, promotion and captures
- [ ] Stretch: gear reduction at the shoulder for finer resolution
- [ ] Stretch: adapt the platform into a desk-organising arm

## Repository layout

```
chess-robot-arm/
├── docs/               Design notes, bill of materials, build log, images
├── hardware/           CAD overview and exported models
│   └── cad/
├── firmware/           Pico firmware (not started)
│   └── src/
├── software/           Vision, game logic and move planner (not started)
├── CHANGELOG.md        Automatic log of CAD exports, written by the Fusion-to-GitHub add-in
├── LICENSE
└── README.md
```

## Documentation

- [Arm design plan](docs/arm-design-plan.md): the staged plan for the mechanical design, with the check that ends each stage
- [Design notes](docs/design-notes.md): layout parameters, reach maths, loads, bearings, vertical stack, open questions
- [Bill of materials](docs/bill-of-materials.md): parts, sources and status
- [Build log](docs/build-log.md): what was done and decided, in order
- [Changelog](docs/CHANGELOG.md): notable project changes, written by hand
- [Hardware](hardware/README.md), [Firmware](firmware/README.md), [Software](software/README.md)

## License

Released under the [MIT License](LICENSE). This covers the code, CAD files and documentation.

## Acknowledgements

- [Stockfish](https://stockfishchess.org/) for the chess engine
- [OpenCV](https://opencv.org/) for the planned vision pipeline
- [Adafruit](https://www.adafruit.com/) for the PCA9685 servo driver hardware and libraries

# Bill of materials

Prices are approximate UK prices including VAT, checked October to November 2026. Status key: **Owned**, **Ordered**, **Selected** (chosen, not yet bought), **Planned** (needed, part not chosen), **Undecided** (options still open), **Deferred** (not needed until a later stage).

| Part | Qty | Used for | Source / notes | Approx. price | Status |
|---|---|---|---|---|---|
| Metal-gear servo, 180°, "Servo and Linkage Kit" MTR7 (MG995 class) | 3 | Shoulder, elbow, Z | Bitsbox | £5.03 each | Owned (arrived November 2026) |
| Mini servo and linkage kit MTR11 (SG90 class) | 2 | Gripper, plus one spare (plastic gears are the most likely to strip while tuning grip) | Bitsbox | £4.26 each | Owned (arrived November 2026) |
| Adafruit PCA9685 8-channel PWM/servo Featherwing | 1 | Servo driver | Hand-me-down. Its headers are fitted on the top face, so it is wired with jumpers and cannot stack. Address jumpers A0 and A2 are bridged, so the expected I2C address is 0x45 (to confirm with a scan) | n/a | Owned |
| Raspberry Pi Pico WH (Pico W with pre-soldered headers) | 1 | WiFi and I2C controller, running MicroPython | The Pi Hut or Rapid Electronics; a Pico 2 WH also works | about £6 to £7 | Selected (order later) |
| Jumper wires (Dupont), female-female and female-male | a few of each | Pico to Featherwing: 3.3 V, GND, SDA and SCL | Own stock | n/a | Owned |
| 1 A diode (1N5817 Schottky preferred; a 1N4001 also works) | 1 | Between the servo rail and the Pico's VSYS pin | Check lab stock first; Bitsbox | £0.23 | Planned (lab stock) |
| Micro-USB data cable | 1 | Programming the Pico | Own stock. Must carry data, not charge only, so test it with the Pico before relying on it | n/a | Owned |
| Inline switch rated 6 A or more | 1 | Emergency stop on the servo supply | Optional; the wall socket switch does the job until then | to be decided | Deferred |
| 5 V 6 A DC supply, 5.5 x 2.1 mm plug, centre positive | 1 | Single supply for the servos and the logic | Amazon UK | about £10 | Owned (arrived November 2026) |
| 2.1 mm PCB DC socket (CN018) | 1 | Supply input | Bitsbox. Fits the supply's plug | £1.33 | Owned (arrived November 2026) |
| 1000 µF 25 V electrolytic capacitor (LC1KU25) | 1 | Bulk smoothing across the servo terminals | Bitsbox | £0.47 | Owned (arrived November 2026) |
| 3 inch square lazy-susan bearing (76.2 mm, 31.75 mm bore) | 2 | Shoulder and elbow | Bearing King (BKL brand). The first parcel was lost by Royal Mail; a replacement was requested in November 2026. Hole pattern still unverified | £3.73 each | Ordered (replacement awaited) |
| Puecrof 15 inch folding chess set (40 mm squares, 3 inch king, 30 mm king base) | 1 | Playing surface and pieces | Amazon UK (B0DY8FTPBJ) | £25.99 | Owned (arrived and measured, November 2026) |
| M3/M4 stainless screw, nut and washer kit | 1 | Assembly | Check lab and own stock first; Taiss 405-piece kit if needed. Check that the lengths reach about 20 mm | £16.87 | Planned (before first prototype) |
| wugongshan 1200-piece M2/M2.5/M3 countersunk screw and nut kit (stainless 304, hex socket, 6 to 16 mm, 40 of each size) | 1 | Gripper: 4 × M2 × 12 countersunk join the two pieces of each jaw, 2 × M2 × 8 or 10 countersunk hold the bottom cover (flush heads are needed where the jaws slide past). Also the Pico (M2) and the Featherwing (M2.5). The gripper walls are too thin for M3 | Amazon UK (B0DD3D67V9). Heads are soft: tighten gently | £8.98 | Ordered (December 2026) |
| M3 heat-set inserts | about 100 | Threads in printed parts | Check lab stock first; YAMXIN 100-piece if needed | £7.99 | Planned (before first prototype) |
| 18 to 20 AWG hook-up wire | short length | Supply wiring | Check lab stock first | about £3 | Planned (if none to hand) |
| Heat-shrink tubing and cable ties | assorted | Insulating the inline diode and supply joints; tidying cables | Probably lab stock. Added November 2026 | n/a | Planned (lab stock) |
| Thin self-adhesive soft rubber or neoprene sheet, about 1 mm (a soft grade, not a hard sheet) | small piece | Jaw pads. Required: the jaws hold each piece by friction on its head, and soft rubber keeps the servo from being forced to stall. Recessed into the fingers | Check lab stock first. Added November 2026 | to be decided | Planned (before the gripper is tested) |
| Servo extension leads | to be decided | Elbow, Z and gripper leads to the base | Lengths set by the cable routing in CAD; buy ready-made or crimp to length. Rough estimate: three leads of 300 to 600 mm (the gripper lead runs about 575 mm plus slack) | about £2 to £2.50 each | Deferred (until the cable routing is designed) |
| USB webcam | 1 | Overhead vision | Any 1080p USB webcam, for example Trust Tanor (Argos). It has a clip mount, so no separate stand is planned; where it clips is decided at the vision stage | £17 to £20 | Deferred (vision stage) |
| Z-axis guide rods and bushings | to be decided | Z axis | Depends on the Z design. Rough estimate: two steel rods, 3 to 6 mm in diameter and 180 to 200 mm long; the diameter is a weight-against-stiffness decision | to be decided | Deferred (until the Z axis is designed) |
| PTFE grease | 1 | Bearings and guides | Optional | £7.49 | Deferred |
| 3D-printed parts (PLA Matte or PETG) | n/a | Gripper, links, hubs, pedestal, test pieces | Bambu Lab A1 at home (256 x 256 x 256 mm). PETG for the jaws and pinion, PLA Matte for stiff parts. Low-fume materials only | filament | In use |
| Fibre-reinforced links (Onyx + continuous carbon fibre) | 2 | Stiffer final link beams | Lab Markforged Mark 2 (320 mm max length) | lab material | Undecided (A1 beams with bolt-on hubs are the default) |
| Baseboard, 9 mm MDF or plywood, 519 x 544 mm | 1 | Holds the arm and locates the chess board (printed corner stops, pedestal foot with short wood screws) | A 607 x 1220 mm sheet from B&Q or Wickes, cut to size in store (B&Q gives 5 free cuts on sheets bought there; check the store offers cutting). No laser cutter needed | about £13 to £20 | Deferred (decide at the start of the pedestal stage) |
| Self-adhesive rubber feet | 4 to 6 | Under the baseboard, to stop it sliding or scratching the desk | Optional. Added November 2026 | to be decided | Deferred (baseboard stage) |

## Reminders

Nothing in this section is ordered yet. Each item is raised again when the project reaches the stage that needs it.

### When to think about each purchase

- **Before the gripper is printed:** the rubber sheet for the jaw pads. (The M2 screw kit is ordered.)
- **Once the Z axis is designed:** the guide rods and bushings (diameter and length come from the design).
- **Once the cable routing is designed:** the servo extension leads (lengths come from the routing).
- **Before the first prototype is assembled:** the M3/M4 screw kit and the M3 heat-set inserts, unless the lab has them.
- **Before the electronics are wired:** the Raspberry Pi Pico WH, the diode, hook-up wire and heat-shrink.
- **Baseboard stage (start of Stage 6):** the 9 mm sheet, cut to size in the shop, and the rubber feet.
- **Vision stage:** the webcam and where it clips.

### First lab visit: what to look for

On the first visit to solder or print, check what the lab stocks, so that only the missing items are bought.

- Screws, nuts and washers: M3 and M4 up to about 20 mm long. (M2 and M2.5 are covered by the ordered kit.)
- M3 heat-set inserts, and a soldering-iron tip for fitting them.
- A 1N5817 diode (a 1N4001 also works).
- 18 to 20 AWG hook-up wire, heat-shrink tubing and cable ties.
- Thin soft rubber or neoprene sheet, about 1 mm, ideally self-adhesive.
- Steel rod, 3 to 6 mm in diameter, and bushings to match.
- Servo extension leads, or a crimp tool and connectors for making them to length.
- Calipers to borrow, for the servo pockets and the bearing hole pattern.
- Whether the Markforged Mark 2 can be used for stiffer link beams (optional).
- PTFE grease and an inline switch rated 6 A or more.

At home: check that each servo bag holds its plastic horns, a horn screw and mounting screws.

## Notes

- **Servo dimensions.** Both servo types were measured with a ruler in November 2026 and the CAD follows those values. The hump around each shaft, the spline diameters and the tab screw holes are still guesses. See [design notes](design-notes.md#measured-servos-ruler-november-2026).
- **Servo clones.** Several marketplace listings sold as SG92R quoted SG90-class torque (1.3 to 1.8 kg·cm). Check the torque figure on any listing before buying, and prefer retailers that publish specifications.
- **Power.** The servos run at 5 V from one 5 V 6 A supply, which also powers the Pico. Both servo types are rated from 4.8 V, so this costs roughly 10 to 15 % torque and speed compared with 6 V, which the SCARA layout can afford because the bearings carry the arm's weight. The supply goes into the Featherwing's screw terminal, with the 1000 µF capacitor across it. The Pico's VSYS pin is fed from that terminal through a diode (a spare servo header's middle pin is the same rail). The diode stops USB power flowing into the servo rail when the supply is off; it drops about 0.3 V (Schottky) or 0.7 V (1N4001), and VSYS accepts 1.8 to 5.5 V. The Pico's 3V3(OUT) pin powers the Featherwing's logic. Never connect 5 V to a 3.3 V pin. If testing shows the Z axis needs more torque, a 12 V supply with an XL4015 buck set to 6 V is the fallback.
- **Rejected power options.** The RobotShop 6 V 5 A supply cost £17.53 plus £24 delivery. The spare Sagemcom 12 V 3 A router adapter uses a proprietary keyed plug rather than a standard barrel.
- **Board size.** The Puecrof squares measure 40.125 mm, so `board_size` is 321 mm. That gives a link overall length of 291.8 mm, which is longer than the A1's 256 mm bed, so the links will be split into a beam and bolt-on hubs.
- **Screws.** Countersunk heads (ISO 10642 / DIN 7991) sit flush in a cone-shaped recess, which the gripper needs where the jaws slide 0.25 mm under the cover. The jaw screws are machine screws that cut their own thread in a hole drawn at 1.9 mm (it prints smaller) with 2 mm of plastic all round; the screws pass through holes drawn at 2.4 mm. Both sizes come from the test prints. Tighten only until the head is flush: printed threads have no hard stop and strip if overtightened.

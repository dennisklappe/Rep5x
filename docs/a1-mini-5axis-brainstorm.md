# Bambu Lab A1 mini to 5 axis: brainstorm

Status: brainstorm, nothing built or bench tested. Dated 2026-11-22.
Facts are marked **(sourced)** when a page backs them, **(unverified)** when they come from memory or inference, and **(unknown)** when nothing was found. Bambu's wiki returned 402/403 to automated fetches, so several hardware facts are unread.

## Update (Dennis: movements must be smooth and simultaneous)

Smooth simultaneous motion requires one motion planner that owns all five axes. Signals, MQTT or fan-edge markers between two controllers always leave a timing error, so they cannot give it. Decision: **go straight to the board swap (phase 2) and drop the sidecar as a goal.** The sidecar sections below stay as the fallback and as a cheap way to test the table mechanics; the table is the same either way. One more option to investigate: keep the Bambu toolhead board and emulate the mainboard protocol on the new board. Nothing is known about that protocol, so treat it as a reverse-engineering side quest, not the plan.

First steps for the swap: measure the A1 mini motors, heater, thermistor and connectors, pick Octopus plus TMC2209, build the table (B/C), add the trunnion kinematic to the Marlin fork, port the Cortex machine type.

## Recommendation

Goal (confirmed by Dennis): a "Frankenstein" A1 mini that does **full continuous 5-axis**, reusing as many A1 parts as possible, not tied to the Rep5x design.

Build it as an **A1 mini with a tilt + rotary table (B/C trunnion) under the bed, the stock toolhead parts kept as they are, and the mainboard swapped for an open one (BTT Octopus class, Marlin)**. Reasons:
- The stock toolhead (hotend, extruder, fans, gantry, rails) stays mechanically untouched. A tilting or yawing head would force a new light head, a Bowden extruder and a long nozzle, which throws away exactly the parts we want to reuse.
- Full 5-axis needs a controller that applies tool-centre-point live. The Bambu firmware is closed and cannot, and a sidecar over MQTT cannot keep rotary axes in sync during a move.
- Bed-side kinematics for a trunnion table are simpler than the Rep5x head formulas and the Rep5x Marlin fork already has the preprocessing and inverse-kinematics plumbing to extend.

Do it in two phases so the risky electronics step comes last and the mechanics are proven first:
1. **Phase 1, stock board + sidecar, indexed 3+2.** Build the table, drive B/C from a small sidecar (ESP32 + TMC2209, FluidNC), pause between chunks over LAN MQTT. Fully reversible, Bambu features intact, proves the table, pivot calibration and Cortex port. Skipped entirely if the bench test in step 1 of the plan fails.
2. **Phase 2, board swap, continuous 5-axis.** Replace the Bambu mainboard and toolhead board with an open board, wire the stock hotend, extruder motor and fans directly, add a trunnion kinematic to the Marlin fork. The table from phase 1 is reused unchanged.

Phase 2 is the real target. Phase 1 is optional, but is the cheap way to find out whether the table works before opening the printer.

What is lost in phase 2: the toolhead board protocol, AMS lite, camera, cutter, the Bambu nozzle load-cell leveling (replace with a probe or manual mesh), Bambu cloud and slicer integration. Stock frame, rails, belts, XY and Z motors, lead screws, heatbed, magnetic plate, power supply, hotend, extruder gears and fans are kept.

## What the A1 mini is (research)

| Topic | Finding |
|---|---|
| Volume, speed | 180x180x180 mm, 10,000 mm/s2 toolhead accel, 500 mm/s (sourced, Bambu spec snippet) |
| Kinematics | Bed slinger, Y moves the bed, linear rails (sourced, iFixit) |
| Toolhead link | One USB-C style cable carries power and serial between mainboard and toolhead board (sourced, Bambu wiki glossary). Toolhead boards are model specific (sourced, Rev1 listing) |
| Toolhead board | Hotend heater, extruder, fan, filament sensor; the extruder driver likely sits there (sourced, Bambu wiki, inferred) |
| Mainboard | MCU, driver ICs, spare pins, motor current, PSU headroom: **(unknown)**. A replacement mainboard must be activated by Bambu support (sourced) |
| Firmware | Closed. No Klipper or Marlin port found. No 5-axis effort found for the A1 or A1 mini |
| Third-party control | Authorization control limits commands in cloud mode and normal LAN mode. Developer Mode (LAN only, firmware 01.05.00.00 or later) turns authorization off and unlocks LAN MQTT (sourced, Bambu wiki, SimplyPrint). Bambu calls it unsupported |
| MQTT | `gcode_line` accepts raw lines and `G28` was reported working in Developer Mode. `gcode_file` was reported not working (sourced, forum). Status includes `layer_num` (sourced); the meaning of `mc_print_line_number` is **(unverified)** |
| Unknown axis letters | Whether the firmware ignores, rejects or halts on `A/B/C` words: **(unknown)**, needs a bench test |

## What exists already

- **Rep5x** (our project): tilt B + continuous yaw C of the whole head, Marlin fork with `G43.4` live kinematics, Octopus + 6 TMC2208, 2 NEMA17 on ~3:1 GT2 belts, MST-005-12A slip ring, remote Bowden extruder. Ender 5 Pro and Ender 3 V3 SE builds. See `build-guide/` and `tools/`.
- **Fractal 5 Pro + Cortex slicer**: purpose built CoreXY, bed on a slip ring (A, continuous) inside a gimbal (B, up to 90 degrees), Klipper. Prints planar slicing planes, pauses to rotate, resumes. Cortex is the slicer our fork derives from.
- **Open5x**: Prusa i3 with tilt + rotary bed, printed parts, Duet. Tilt reported small (about 5 degrees in one 2025 paper, snippet cut off: check).
- **RW2 robot wrist** (Janis Andersons, 2023): the ancestor of the Rep5x head. Known issues: lost build height, B motor overheating on long prints.
- **Klipper**: a 6-axis pull request (#5791) was never merged, no mature tilt-rotate kinematics with tool-centre-point. Not a base for live 5-axis.
- No A1 / A1 mini 5-axis conversion found. Bambu forum threads are speculation. They do note the A1 head has good nozzle clearance once the part fan is removed (**unverified**).

## Options compared

| | A. Sidecar + tilt/rotary bed (recommended) | B. Sidecar + tilt/yaw head | C. Board swap (Octopus + Marlin) + Rep5x head |
|---|---|---|---|
| Keeps Bambu electronics, AMS lite, speed, leveling | Yes | Partly, head must be rebuilt | No |
| Mechanical work | Tilt table + rotary table on the Y carriage | New light head, Bowden, slip ring in the head, cut the stock head apart | New head plus all wiring: 4 steppers, 2 Z motors, heater, thermistors, fans, endstops |
| Axis motion | Indexed 3+2, pause between chunks | Indexed only (sidecar cannot sync) | Continuous 5-axis with `G43.4` |
| Reuses Rep5x | Printed C drive, slip ring holder, homing approach, Cortex G-code shape, viewer and IK tools (with a new machine type) | Head design, but firmware does not apply | Almost everything, firmware builder needs a Bambu preset |
| Build volume cost | About 60 to 70 mm of height, plate about 100 to 120 mm | Large (tilting head sweep, long nozzle) | Same as Rep5x: lost height |
| Main risk | Firmware tolerance of extra mass, heated bed on a rotor, MQTT pause/resume reliability | Head too big, cables, still no live sync | Lose everything Bambu; days of rewiring; closed toolhead protocol is useless |
| Effort | Weeks, mostly mechanical | Weeks, high risk, low payoff | Months |

Note: the target is option A mechanics (table, stock head) combined with option C electronics, with the sidecar as an optional first step. Table columns A and C describe the pure versions.

Rejected: using a spare AMS lite cable or port on the stock mainboard as the signal line to the new bed. The port speaks only the AMS protocol in closed firmware, nothing found shows it can carry custom axis commands (unverified), and there is no way to make the firmware emit them. So on the stock board the only link to the table is the MQTT sidecar (indexed only); continuous 5-axis needs the board swap.

Rejected variants: tilt + rotary bed with a stripped heater-less bed (the firmware likely errors without a bed thermistor, **unverified**); adding drivers "on the current board" (no documented expansion header, closed firmware, so the extra axes cannot be commanded from it).

## Phase 2: Frankenstein board swap (target)

Reused from the A1 mini: frame, linear rails, belts, X/Y motors, Z motor(s) and lead screws, heatbed and plate, power supply, hotend heater, thermistor, nozzle, extruder motor and gears, part fan, hotend fan.

New: open mainboard (BTT Octopus V1.1 or Pro, 8 driver slots, already supported by the Rep5x firmware builder: X, Y, Z (and Z2), E, B, C), TMC2209 drivers, wiring or small adapter boards from the A1 connectors to the board, optional Pi or BTT screen. Bambu mainboard, toolhead board, cutter and AMS parts retire.

Firmware: Marlin from the Rep5x fork. Add a trunnion (table) kinematic next to `PENTA_AXIS_HH`: nozzle position in the part frame goes through the B tilt and C rotation about the pivot, with `G43.4` style on/off, `M668` style move preprocessing and the same segmenting. Klipper is a worse base here (the 6-axis pull request was never merged), though it is simpler to configure. Sensorless homing is available on TMC2209 for X/Y as on the stock printer; B/C use a switch and a Hall or optical sensor.

Slicing: the Cortex fork needs a machine type for the A1 mini trunnion table. For continuous moves it can emit B/C inside print moves instead of only between chunks; the viewer (`tools/gcode-viewer`) and IK (`tools/shared/inverse-kinematics.js`) get a table model.

Unknown and to check before committing to phase 2: A1 mini motor current and winding specs, hotend heater wattage and thermistor type, connector pinouts, number of Z motors, whether the heatbed connector can feed a slip ring, and whether the toolhead mass or heater power suits a generic board (all unread, Bambu wiki blocked).

## Syncing a second player with the A1 (stock board)

Idea: one source G-code, split by the post-processor into two files that play in parallel: the A1 file (X/Y/Z/E plus sync markers) and a sidecar file (B/C moves, each waiting for a marker). Three sync levels, from safe to ambitious:

1. **MQTT, chunk level (indexed 3+2).** Marker is `M400 U1` or a layer change, seen as a pause or `layer_num` over LAN MQTT in Developer Mode. Latency is tens to hundreds of ms, unpredictable, but harmless because the print is paused anyway. This is the baseline.
2. **In-band hardware marker (mid-print triggers, no MQTT).** The A1 file toggles an output the sidecar can read, for example `M106 P1 S255` / `S0` edges on the part fan wire, tapped through an optocoupler on the sidecar (unverified: whether the fan header is reachable on the A1 mini toolhead board and how the firmware queues `M106` relative to motion). Edges arrive in G-code order, so markers can sit every few mm inside a move and the sidecar runs its B/C segment between edges. The fan then needs to be replaced by an external one. Lead time between the marker and the physical move depends on the planner buffer, so it must be measured and compensated; it will vary.
3. **Time-locked dual play.** Both files carry the same planned timeline (the post-processor models the A1 accelerations), started by one marker and re-aligned at every marker from level 2. Position-slaved rotary axes by sniffing the XYZ stepper signals would be tighter but is not realistic on the closed board.

Accuracy limit of levels 2 and 3: a timing error dt on a rotary axis moving at w deg/s with the nozzle r mm from the axis gives a position error of about w x dt x r x pi/180 mm. Example: 10 deg/s, 50 ms, 50 mm gives about 0.44 mm. Fine for slow, coarse conical or non-planar layers, not for fine detail or fast rotation. Also the A1 file must already contain the XYZ path compensated for the table pose over time, which the slicer can do because the plan is known in advance.

Verdict: the sync is possible for indexed printing (level 1) and probably for slow continuous moves (levels 2 and 3), but the accuracy ceiling is set by the closed firmware's timing. Exact full 5-axis needs the board swap (phase 2). Bench tests to add: marker latency over MQTT, fan-edge reachability and lead time versus planner buffer, repeatability over 100 markers.

## How to build the tilting bed

The A1 mini bed rides on the Y carriage (stock mount details unread, to confirm when the bed is off). The tilting bed is a trunnion table that bolts to that carriage in place of the stock bed mount.

- **Frame**: two uprights fixed to the Y carriage, a tilt axis (B) along X between them on two bearings. A U-shaped cradle hangs on that axis and carries the rotary stage (C). Aluminium plate or extrusion for the uprights, printed PETG/ABS parts for the rest.
- **Tilt drive**: either NEMA17 plus 5:1 planetary directly on the axis, or a printed sector gear (a 90 degree arc) with a GT2 belt and a 3:1 or higher reduction, which is stiffer and gives more resolution. A worm drive is self locking but slow and has backlash. Balance the cradle so its centre of mass sits on the tilt axis; then the motor needs little holding torque and no brake.
- **Rotary stage**: thin section bearing, belt driven rotor, stock heatbed and magnetic plate on top, slip ring through the centre (Rep5x C drive is the reference).
- **Pivot height**: ideally the tilt axis lies close to the plate surface so the part barely moves when tilting, which keeps the kinematics simple. The plate underside then swings down by about R x sin(tilt): for a 110 mm plate at 70 degrees that is about 52 mm, so the uprights must lift the axis that high above the carriage. Cost: roughly 60 to 70 mm of usable height and a printable plate of about 100 to 120 mm diameter.
- **Mass**: keep the whole table well under about 1 kg (stock bed mass unknown). Run low Y acceleration in 5-axis mode.
- **Collision**: tilt only to the angle where the plate edge and part clear the stock toolhead; clamp B in firmware and in the viewer.
- **Calibration**: measure the pivot position in machine coordinates with a calibration print, as Rep5x does for LC/LB.
- **Open item**: the first CAD pass needs the stock carriage hole pattern, bed mass and Y rail clearances, measured with the bed removed.

## Concept for the table (phase 1 and 2)

Mechanics (all on the Y carriage, replacing the stock bed mount):
- **B (tilt)**: trunnion cradle with the axis along X. NEMA17 plus a 5:1 planetary gearbox, or a worm drive if backlash matters more than speed. Range 0 to about 70 degrees is enough because C is continuous. Put the pivot above the carriage by at least plate radius x sin(max tilt) plus margin, so the low edge never hits the carriage.
- **C (rotary)**: stock heatbed and magnetic plate on a rotor. NEMA17 with a 3:1 GT2 belt to a printed driven pulley and a thin section bearing (the Rep5x C drive, `C-driven-pulley` and `slip-ring-holder` as a starting point), slip ring in the centre bore. Phase 1 can skip the slip ring and limit C to about plus or minus 270 degrees with a service loop in the heatbed cable.
- **Heatbed**: keep it and its thermistor on the rotor so the firmware sees a normal bed. Slip ring wiring: heater needs several parallel 2 A wires per polarity (the heater current of the A1 mini bed is **unknown**, check before choosing wires), plus two for the thermistor.
- **Homing**: B microswitch and C optical or Hall sensor, as on Rep5x.
- Clearance and collision: the stock toolhead is wide (cutter, fan duct). Measure it, then clamp B so the plate edge cannot reach it. The Rep5x viewer collision method (`tools/gcode-viewer`, `docs/collision-detection.md`) can be extended with an A1 mini head and a tilt table model.

Control in phase 1:
- **Sidecar**: ESP32 board with at least two TMC2209 drivers (MKS TinyBee or similar) running FluidNC (grbl style, extra axes in degrees, G-code over USB or Wi-Fi). Own 24 V supply for the two small motors, do not tap the Bambu supply.
- **Bridge**: a script (Pi Zero 2 W, or the server during development) that connects to the printer's LAN MQTT in Developer Mode, waits for the pause, sends `G0 B.. C..` to FluidNC, waits for `ok` and idle, then sends resume over MQTT. A community Python library for Bambu MQTT may save time (**unverified**).
- **Trigger**: the print file contains `M400 U1` at each chunk boundary (a Bambu "pause for user" code, **unverified on the A1 mini**). Fallbacks to bench test: `M400` plus a layer-change comment and `layer_num`, or a pause code. No custom axis letters are sent to the printer.

Slicing:
- Cortex bakes a per-chunk rotation into X/Y/Z today (the DCM rotation) and emits B/C at chunk boundaries. Bed-side kinematics are the same as the Fractal 5 Pro: the pivot is fixed under the part, so no live tool-centre-point is needed. For the A1 mini a new **machine type** is needed in Cortex: pivot position in Bambu coordinates, B/C sense and zero, bed size, Bambu start/end G-code, and a post step that swaps each `G0 B C` for `M400 U1` plus a marker the bridge reads. The hard coded values in `write_5_axis_gcode()` (bed centre 100, park position, 12 mm clearance, head-tilt collision check) move into that machine config.
- The pivot offset is calibrated by printing a test part, as Rep5x does with `lc-lb-measure`.

## BOM (rough, estimates, excludes the printer)

| Item | Qty | EUR |
|---|---|---|
| ESP32 board with 2 or more drivers (MKS TinyBee or similar) | 1 | 35 |
| TMC2209 drivers if not included | 2 | 10 |
| NEMA17, standard, for C | 1 | 10 |
| NEMA17 with 5:1 planetary gearbox, for B | 1 | 30 |
| MST-005-12A slip ring (as on Rep5x) | 1 | 15 |
| Thin section bearing (61804 class) and 608 bearings | 4 | 15 |
| GT2 belt, 20T pulleys, 6 mm | set | 10 |
| Microswitch and optical or Hall sensor | 2 | 8 |
| 24 V 5 A supply, wire, connectors | 1 | 30 |
| Raspberry Pi Zero 2 W (optional, server works first) | 1 | 20 |
| M3/M4 hardware, aluminium extrusion or plate for the cradle | set | 25 |
| Total | | about 200 |

Printed parts: cradle, trunnion bearing blocks, rotor, driven pulley, slip ring holder, motor mounts, cable chain anchor. Print in PETG or ABS, not PLA, near the heatbed.

## Risks

- **Firmware tolerance (unknown)**: extra mass on Y, vibration compensation tuned for the stock bed, bed leveling and nozzle load-cell probing with a rotor present. Mitigation: bench test first, lower acceleration in the start G-code, run leveling with the rotor at C0 and B0.
- **Developer Mode is unsupported** and disables the cloud. A firmware update could break it. Pin the firmware.
- **MQTT pause/resume reliability and latency (unknown)**: this decides whether the sidecar approach works at all. Test before ordering parts.
- **Soft limits**: tilted parts need coordinates the stock limits may reject, and part height drops. Check what the firmware does with out-of-range moves.
- **Heated rotor wiring**: heater current, wire fatigue, slip ring rating. Start with limited rotation and a service loop.
- **Accuracy**: backlash in B and the belt in C. Plan an encoder (AS5600) later only if needed.
- **Authorization or support**: modding may void support for the mainboard.

## Plan

1. **Bench test (no purchase, about a day)**: enable Developer Mode, send `G1 A10`, `G1 B10` and `M400 U1` through `gcode_line`, run a file with `M400 U1` and measure the MQTT pause event and resume latency, test soft limits and `M204`/`M201`, photograph the mainboard for part numbers, measure toolhead and Y carriage geometry. Go / no-go on option A is decided here.
2. **Prototype the rotary table only (C)** with the sidecar and bridge, print a flat part rotated between chunks to prove the sync.
3. **Add B**, calibrate the pivot, port the Cortex machine type, add the A1 mini head to the viewer.
4. **Phase 2**: board swap and trunnion kinematic in Marlin for continuous 5-axis. The table, slicer machine type and viewer model from steps 2 and 3 carry over.

## Decision needed

Go straight to the board swap (phase 2) and skip the sidecar, or build the table on the stock board first (phase 1) and swap later. Recommended: table first on the stock board, because it is reversible and finds the mechanical problems before the printer is opened up.

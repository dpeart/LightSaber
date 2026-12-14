# Lightsaber Build Plan: Proffie V3.9 chassis for the S.A.B.E.R. system

Status: planning complete, not yet modelled. Last updated 2026-12-10.

## Folder layout

| Folder | What's in it | In git |
|---|---|---|
| `CAD/` | All SolidCraft designs (`.sc`): parts, assemblies and the print layout. Keep them in one folder: assemblies link to the part files by name. | yes |
| `Print/` | Ready-to-print files, already in print position with their custom supports (`Print - ...`). Use these in the slicer. | no (regenerate from the print layout) |
| `Exports/` | Plain exports of single parts (`.stl`, `.step`, `.3mf`), in the model's own orientation, without supports. | no |
| `Reference/` | Proffieboard KiCad files, KR switch drawing, section images. | no |
| `SABER Originals/` | The S.A.B.E.R. files from Thingiverse (Core kit, emitter pack, pommel, original Core STL). | no |

File names below refer to these folders (a `.sc` file is in `CAD/`, a `Print - ...` file in `Print/`, other exports in `Exports/`).

## 1. Goal

Build a neopixel lightsaber around the AliExpress Proffie kit, using the S.A.B.E.R. modular hilt system (by Brisingr42) for the outside. The new part to design is a **printed electronics chassis**: a "1-inch core" that slides into the S.A.B.E.R. Core and shroud. Then any S.A.B.E.R. emitter, shroud or pommel fits without modification.

Use: display and light swinging, **not dueling**. The blade must be held securely.

## 2. Parts on hand (from the kit)

| Part | Notes / measured size |
|---|---|
| Proffieboard **V3.9** (board marked "PB v3.9") | 17.8 x 33.2 x 4 mm (+3.2 mm for USB and SD). Same footprint as the V2.2. Built-in USB charging at 450 mA. |
| Speaker, 4 ohm 3 W | Measured 22 mm across (labelled 23 mm), 7.5 mm thick |
| Pixel 9 LED Plug Pogo (hilt-side blade connector) | Board 18.66 mm diameter, 6.54 mm from back of board to top of pin covers. Ring of 9 LEDs around the pogo pins; JST plug lead |
| Lampholder rings, 25.2 mm and 22 mm | **Not used**: the connector holder is built into the chassis instead. Kept as a backup |
| Tactile switches (x2) | 5.12 x 5.12 x 2.5 mm tall. **Replaced by Omron B3F-1000** (see section 3) |
| Power line (slide) switch | 7.9 x 2.76 x 3.8 mm tall. Low current, see section 6. A larger one is also in the kit |
| Battery spring plates | **Not used**: replaced by a tabbed battery |
| Chassis pin connector | Not needed for a one-piece chassis. Option to split the chassis between board and battery later (adds about 8-10 mm) |
| 16 GB SD card (38 fonts), card reader, data cable, wire | |

Blade: The Custom Saber Shop neopixel blade with pogo pads, **25.36 mm outside diameter** (1").

## 3. Parts to buy

- [ ] 2 x **Molicel P42A 21700 with welded tabs** for the KR chassis (current design), or 2 x **Molicel P28A 18650 with spot-welded tabs** for the B3F chassis (65 mm, unprotected, flat top, 35 A). Source: OnlyBatteries (sold in a minimum of 2). Do not use protected cells or cells with small plugs.
- [x] **USB-C female socket board** with V, D-, D+, G (on hand; 9.8 x 5.8 mm board, 14.6 mm overall). 5.1 kOhm CC resistors confirmed (underside).
- [ ] **100K resistor** to enable the V3.9's low-current power switch (kill switch)
- [ ] **KR Sabers 2-in-1 12 mm duo switch** (lighted version) — current design. Alternative: 2 x Omron B3F-1000 with printed caps (see section 10)
- [ ] M2.5 heat-set insert and screw (chassis lock)
- [ ] M3 heat-set inserts (short, about 3 mm) and nylon-tipped set screws (emitter blade retention)
- [ ] 22 AWG silicone wire (battery and blade power)
- [ ] Kapton tape (insulate battery tabs and joints)

## 4. S.A.B.E.R. dimensions (measured from the STL files)

All parts are 35.56 mm across on the outside.

| Part | Length | Key inside dimensions |
|---|---|---|
| **Core** | 87.4 mm | Bore **26.14 mm** full length. Emitter end: 30.48 mm spigot, about 10 mm long, with 4 notches. Pommel end: 30.48 mm spigot, 46 mm long (goes inside the shroud). |
| Core button holes | | In a pill-shaped recess about 1 mm deep, 16.6 mm wide and 28 mm long. Upper opening: rounded rectangle about 10.3 x 7.0 mm (2.5 mm corners) through the wall, centred **20.6 mm** from the emitter end (originally meant for a USB-C port). Lower opening: round, about 14.7 mm, centred **33.0 mm** from the emitter end (the main button). |
| Core lock hole | | About 2.5-2.7 mm hole opposite the buttons, 24.1 mm from the emitter end. |
| Core wall at buttons | | About 4.7 mm thick |
| **Emitter** (Phoenix, Basic; same base) | 81.3 mm | Base: 30.46 mm socket over the Core spigot, 4 keyed lugs (press fit, not threaded). **Blade bore 25.64 mm, about 70 mm long.** Small side hole. |
| **Shroud** (Basic) | 127 mm | Bore **30.97 mm** for 112 mm (the Core's 46 mm spigot slides in, leaving about **66 mm of 31 mm space** below the Core). Pommel end: 28.43 mm bore for 14 mm with twist-lock slots. |
| **Pommel** (Basic) | 31.75 mm | 27.94 mm spigot with 2 twist-lock tabs. Sound chamber 21.8 mm across, about 25 mm deep. 3 mm end cap with 6 sound holes. |

Assembled hilt: about **260 mm (10.2 in)** without the blade. Visible lengths: emitter 81.3 mm (it covers the Core's top spigot completely), Core band 32.8 mm, shroud 127 mm, pommel 19 mm. The Core's lower spigot is 44.45 mm long.

Space for the chassis (measured from the top of the Core):

- **0 to 87 mm:** 26.14 mm bore, so the chassis is **25.8 mm** across here.
- **87.4 to 157.2 mm:** 30.97 mm bore, so the chassis can widen to about **30.5 mm**. The pommel's spigot top is at 157.2 mm, so the 152 mm chassis has about 5 mm spare.
- The chassis slides in from the pommel end.

## 5. Chassis layout (from the top of the Core)

| Position | Section | Details |
|---|---|---|
| 0-8 mm | **Pixel connector cup** (built in) | 26.0 mm across for this short section. 18.9 mm pocket for the 18.66 mm board. Pin tops level with the top of the Core. Pocket floor about 1 mm deeper for **0.5 mm shim rings** to tune pin pressure (aim for about 1 mm of compression). Oval slot in the floor big enough to pass the JST plug. |
| 8-12 mm | Wire space | Behind the connector |
| 12-49 mm | **Board sled** | Proffie V3.9 on a flat sled. Two B3F-1000 switches on a small plate above it at **20.6 and 33.0 mm**, just under the Core's two openings. **Printed button caps** fill the openings (4.7 mm wall) and press the switches. |
| 24.1 mm | **Chassis lock** | M2.5 heat-set insert opposite the buttons, lined up with the Core's lock hole. Holds depth and rotation so the buttons line up. |
| 50-122 mm | **Battery cradle** | Snap-in half-pipe, 18.9 mm inside, wraps about 200 degrees. Two zip-tie slots as backup. About 3 mm end pockets for folded tabs and solder joints. Wire channel along the bottom carries the far battery lead to the board. |
| 122-144 mm | Free space, about 22 mm | Wiring room |
| beside the lower battery | **Kill switch + USB-C** | In the strip about 4 mm deep between the battery cradle (about 22 mm) and the 31 mm shroud bore. Both face the pommel so you can reach them with the pommel off. |
| 144-153 mm | **Speaker pocket** | 23.4 mm pocket with a 1 mm ledge, set about 3 mm off-centre, firing into the pommel chamber. A thin foam ring on the speaker face stops buzzing. |

Charging: twist off the pommel, plug USB-C into the chassis end, and set the kill switch on. A full charge takes about 6-7 hours at 450 mA.

## 6. Electrical notes

- **USB-C:** wire VBUS, GND, D+ and D- to the V3.9's centre-board USB pads so the one jack both **charges and reprograms** the board.
- **Kill switch:** the kit's slide switch is too small to carry blade current directly (a neopixel blade can draw several amps). Fit the **100K resistor at R1** on the V3.9, which ships unpopulated, to use the board's low-current power switch, then wire the small slide switch to it.
- **Battery:** solder 22 AWG to the **welded tabs only**, never to the cell's metal ends. Cover joints with Kapton.
- The pixel connector's 9 LEDs are addressable and need adding to the Proffie config later.

## 7. Blade retention

- The emitter's 25.64 mm bore over about 70 mm holds the 25.36 mm blade with about 0.14 mm clearance per side before print tolerance. That's good support with little wobble.
- The blade stops on the chassis's pixel connector. Use shims to set pin compression.
- For a stronger grip, either:
  - **Modify an existing emitter:** open the side hole for a short M3 heat-set insert (wall about 5 mm, or 3.7 mm at grooves), and use a nylon-tipped set screw, ideally landing on the blade's solid plug. Or:
  - **Design a custom S.A.B.E.R.-compatible emitter:** same base (30.46 mm socket, 4 lugs), with 2 x M3 inserts 90 degrees apart and an internal O-ring groove near the mouth.
- Print a short **test ring** with bores of 25.5 / 25.6 / 25.7 / 25.8 mm in the actual material and choose the snug slide fit.

## 8. Materials

- **Emitter and chassis:** glass-filled ABS (stiff, resists creep under screw pressure, dimensionally accurate). Needs a hardened or ruby nozzle. Keep walls at 3 mm or more near inserts, and use about 6 perimeters around inserts.
- **Shroud, pommel and cosmetic parts:** ABS, ASA or PETG (tougher, easier to finish).
- Avoid PLA for anything under screw load.

## 9. Open items

- [ ] Order the parts in section 3
- [ ] Choose final emitter, shroud and pommel styles (the chassis fits any S.A.B.E.R. part)
- [ ] Decide on a modified vs. custom emitter for blade retention
- [ ] Check that the blade's pads line up with the Pixel 9 LED pogo board
- [ ] Measure the USB-C breakout once chosen
- [ ] Model the chassis in SolidCraft (parametric: connector depth, shim allowance, battery length and speaker size as settings)

## 10. Chassis model (v1, built 2026-12-10)

Files in this folder: `Proffie Chassis.sc` (SolidCraft, parametric), `.step`, `.stl`, and `.3mf` (both parts laid on their print faces).

Coordinates: Z = 0 at the pommel end, Z = L (152 mm) = top of the Core. +Y = button side.

Bodies:
- **Chassis:** 25.9 mm across for the top 88 mm (inside the Core), 30.4 mm for the bottom 64 mm (inside the shroud). Prints standing on its bottom face.
- **SwitchPlate:** 2 mm plate that sits on ledges over the board bay (y = 6.0-8.0 mm), with a 6.2 mm square seat (0.6 mm deep) and four 1.2 mm leg holes for each B3F-1000, at 20.6 and 33.0 mm from the top. It spans 14.8-38.8 mm from the top. Prints flat. Push the switch legs through, bend them over underneath and solder the wires there; glue the plate in after the board is wired.
- **Button Cap Main** (lower, round 14.2 mm) and **Button Cap Aux** (upper, 9.8 x 6.5 mm, 2.6 mm corners): about 0.25 mm clearance in their openings, tops curved to r 17.25 mm (about 0.5 mm proud of the recess floor, 0.5 mm below the hilt surface), and a curved retaining lip inside the Core (r 12.1-13.0 mm) so they can't fall out. Each cap rests 0.4 mm above its switch button, then the switch clicks after about 0.25 mm more. Install by dropping them into the Core from inside (button side up) before sliding the chassis in. Each has a small flat underside for printing: in the slicer, lay it on that face. Checked against the Core STL slice by slice: no overlap.

Parameters (change in SolidCraft and the features follow): `L`, `D_up`, `D_low`, `step_z`, `pocket_d`, `pocket_depth`, `batt_z0`, `batt_len`, `cradle_d`, `cradle_open` (snap width; 18.4 gives about 0.1 mm per side of snap), `spk_d`, `spk_off` (3.5), `spk_depth`, `btn1`, `btn2`, `lock_z`.

Features (top to bottom): connector cup (18.9 mm, 7.6 mm deep, with 1 mm shim allowance) with JST slot through a 1 mm floor; board bay 18.2 mm wide, floor at y = -3, Z 102-143.4; M2.5 lock-insert hole (3.6 mm, 6 mm deep) on -Y at 24.1 mm from the top; battery cradle 18.9 mm, Z 30-102, opening 18.4 mm; wire groove under the battery into the bay; wire cavity (16 mm) Z 8-30; speaker pocket 22.4 mm, 8 mm deep, offset +3.5 mm; side port pocket on -Y, open to the side and held closed by the shroud wall, for the USB-C socket board and kill switch:
  - Lower pocket, Z 0-8.8, 9.3 mm wide, y -16 to -8.1: the socket shell (8.94 x 3.26 mm) on the inner side, the kill switch (7.9 x 2.76 x 3.8 mm, slider down) on the outer side.
  - Upper pocket, Z 8.8-15.0, 10.2 mm wide, y -16 to -6.5: the 9.8 x 5.8 mm socket board, with about 2.8 mm above its pads for solder and wires. The board is wider than the lower pocket, so it sits on a 0.25 mm ledge each side (stops pull-out when unplugging), and the pocket top stops push-in. Set it in epoxy as well; the ledges locate it, the epoxy takes the load.
  - USB-C socket used: blue 4-pad board (V, D-, D+, G), 14.6 mm long overall. The 5.1 kOhm CC resistors are on the underside (confirmed), so USB-C-to-C chargers will work. The upper pocket is open below the board, so they have clearance.

Assembly: `SABER Assembly.sc` places the Basic emitter, Core, shroud and pommel (from the Core Kit STLs) around the chassis in the same coordinates. Minimum radial clearance between chassis and hilt is 0.12 mm per side (inside the Core). No overlaps.

Proffieboard model: `Proffieboard V3.9.sc` / `.step`, built from the official KiCad board file (proffieboard_kicad_v39_public): 33.02 x 17.78 x 1.6 mm PCB with 0.635 mm corners, main chips, micro USB (top) and microSD socket (bottom) at the same end (the inserted card sticks out about 3.3 mm past the edge), and every top-side solder pad named by its KiCad reference. Chip heights are typical package values, not from the file. **Detailed version:** `Proffieboard V3.9 KiCad.sc` is the board exported from KiCad as STEP (teensysaberv2.step), with the real 3D part models; the assembly now uses it in place of the box version. It shows the SD socket 1.6 mm below the board (not 1.4) and the micro USB 2.75 mm above the board, overhanging the end by 1.3 mm, so the board sits 0.2 mm higher than first placed (PCB bottom at Y = -1.4). The STEP has no microSD card; with a card in, it sticks out about 3 mm past the USB end. In the assembly the board lies in the bay top side up (toward the switch plate), SD socket resting on the bay floor, USB/SD end toward the pommel (Z 108) and LED/button-pad end toward the emitter (Z 141). The pads along the two long edges sit at about X = +/-7.62 mm, under the switch plate, so solder them before gluing the plate in. BATT+, SP+/SP-, BATT- are 21.6-26.7 mm from the USB end; LED and BT1/BT2 pads are at the far end, closest to the blade connector and buttons.

Battery model: P28A-size cell (18.6 x 65.2 mm) with 7 mm nickel tabs, centred in the cradle (Z 33.4-98.6).

Switch models: both B3F-1000s are in the assembly (6 x 6 x 3.4 mm body, 3.5 mm button to 4.3 mm, legs 3.5 mm), with no overlap against the plate, caps, chassis or board.

Not modelled yet: a custom emitter, and shim rings.

## 11. Duo-switch variant (KR Sabers 12 mm 2-in-1 switch) — current assembly

Files: `Proffie Chassis KR.sc` / `.3mf` / `.step` / `.stl`. The B3F-1000 + printed-cap version (`Proffie Chassis.*`) is kept unchanged as an alternative. The same chassis works with either Core:

| Option | Core | Extra prints | Assembly file |
|---|---|---|---|
| A: Core Duo | `SABER Core Duo` (parametric remix, below) | none | `SABER Assembly.sc` |
| B: original Core | original S.A.B.E.R. Core STL (Thingiverse), so it matches every other S.A.B.E.R. hilt part | `KR Original Core Plugs` (KR Sleeve + Aux Blank) | `SABER Assembly Original Core.sc` |
| C: Core Hybrid | `SABER Core Hybrid`: the original Core's look and upper (USB-C / button) opening, with the Core Duo's switch seat | none (Aux Blank optional) | `SABER Assembly Hybrid Core.sc` |
| D: Core Hybrid Single | `SABER Core Hybrid Single`: option C with the upper opening left solid, so the switch is the only hole in the recess | none | `SABER Assembly Hybrid Single.sc` |

**SABER Core Duo** (`SABER Core Duo.sc` / `.3mf` / `.step` / `.stl`): a parametric rebuild of the S.A.B.E.R. Core (option A). Same outside and bayonet as the original (87.38 mm long; 30.48 mm spigots; 35.56 mm body; 26.14 mm bore; 4 L-slots for the emitter lugs; M2.5 lock hole on the opposite side at 24.1 mm from the top), so the emitter, shroud and pommel fit unchanged. Differences: no pill recess and no upper (USB-C) opening, so the button side is a plain tube. One switch hole at 33 mm from the top: a **14.1 mm counterbore** down to 15.07 mm from the centreline (about 2.7 mm deep) that the switch's 13.8 mm flange sits in, then a **12.2 mm through-hole** for the threaded body. The switch head ends about 0.9 mm below the hilt surface, so it's inset and hard to press by accident. Parameters: `btn_z` (33), `cbore_d` (14.1), `seat_r` (15.07), `thru_d` (12.2). Print standing on the pommel end (print face set); the slots and hole need no supports. Checked against the emitter and shroud meshes: no overlap with the emitter lugs or shroud bore. The USB-C charge port stays where it was, at the pommel end of the chassis.

Switch: KR Sabers 2-in-1 12 mm duo switch (lighted "PixelSwitch" version). From the maker's drawing: flange 13.80 mm, threaded body 11.90 mm, 7.98 mm overall; scaled from the drawing, about a 1.8 mm head and 6.2 mm body below the flange. The round PCB (about 10-10.5 mm, two tactile switches and two small RGB LEDs) sits at the bottom. Pads: C = common (to GND), S1 -> BT1 (power), S2 -> BT2 (aux). LED wiring to be confirmed when the switch arrives.

**SABER Core Hybrid** (`SABER Core Hybrid.sc` / `.3mf` / `.step` / `.stl`, option C): the Core Duo with the original Core's outside details put back, so it matches the stock S.A.B.E.R. parts and any add-on made for the upper opening:
- **Pill recess** as the original: floor 16.75 mm from the centreline (about 1 mm deep), about 14.7 mm wide at the floor and 16.8 mm at the surface, sloped side and end walls, Z 111.6-139.1 (lofted between two slot sections at y = 15 and 18, trimmed at the floor radius).
- **Upper opening** as the original: 10.15 x 7.1 mm at its narrowest, 1.2 mm corners, centred 20.6 mm from the top, with 0.65 mm (outside) and 0.9 mm (inside) chamfers. Matches the original within about 0.3 mm at the inner edge; fits the USB-C port or a button add-on made for the stock Core, or the Aux Blank from option B.
- **Lock-screw hole** 3.56 mm, as the original.
- **Main switch hole** from the Core Duo: 14.1 mm counterbore down to the flange seat (15.07 mm from the centreline), 12.2 mm through-hole. No sleeve needed. The switch head sits 0.15 mm above the recess floor and about 0.9 mm below the hilt surface.
- Parameters: `recess_r`, `aux_z`, `aux_w`, `aux_h`, `aux_r`, `lock_d`, plus the Core Duo's `btn_z`, `cbore_d`, `seat_r`, `thru_d`. Bayonet slots unchanged from the Core Duo.
- Checked: shape matches the original Core mesh away from the switch hole; no overlap with the emitter lugs, chassis, switch, board or battery; the Aux Blank fits the upper opening.

**SABER Core Hybrid Single** (`SABER Core Hybrid Single.sc` / `.3mf` / `.step` / `.stl`, option D): the Core Hybrid with the upper opening and its chamfers deleted; everything else (recess, 3.56 mm lock hole, switch seat, bayonet) is the same. Checked against the chassis, switch, board and battery: no overlap.

**KR Original Core Plugs** (`KR Original Core Plugs.sc` / `.3mf` / `.stl`, option B): the original Core's main opening (14.7 mm) is bigger than the switch flange (13.8 mm), and its upper opening was meant for a USB-C port, so two small prints adapt it:
- **KR Sleeve:** 14.0 mm OD, 12.1 mm ID, from the chassis holder top (y = 11) up to the flange seat (15.07 mm from the centreline), 4.07 mm tall. It drops into the main opening from outside, centres the switch and carries the press force (flange -> sleeve -> holder). Prints standing on its bottom face (print face set).
- **Aux Blank:** plugs the upper opening, flush with the pill-recess floor (16.75 mm) outside and with the bore (13.07 mm) inside. 9.9 x 6.8 mm with 1.5 mm corners, so it clears the opening's narrowest section (10.15 x 7.1 mm) by about 0.13-0.15 mm per side. Glue it in (CA) from outside. In the slicer, lay it on its side or print with supports (both faces are curved).
- Parameters: `aux_w`, `aux_h`, `aux_r`, `sleeve_od`, `sleeve_id`, plus the shared `kr_z`, `holder_top`, `seat_r`. Checked against the original Core mesh, chassis and switch: no overlap.
- Assembly order (option B): glue the blank into the upper opening; slide the chassis in and fit the M2.5 lock screw; drop the sleeve into the main opening; then fit the switch as below.

How it mounts:
- **Holder block** built into the chassis under the main opening (33 mm from the top), y = 6-11 mm, with an 11.4 mm bore. The switch's 11.9 mm thread cuts its own grip in the bore, about 2 mm of engagement (that 0.25 mm per side interference is deliberate).
- The switch flange seats at 15.07 mm from the centreline in every option: on the Core Duo's or Core Hybrid's counterbore (A, C, D) or on the KR Sleeve (B). The press force goes flange -> seat -> chassis holder (top at y = 11).
- Switch head top sits at 16.9 mm from the centreline, below the hilt surface (17.78).
- The 12 mm nut isn't needed: it can't sit high enough in the chassis to grip more than about 0.5 mm of thread.
- Switch depth below the flange: about 8-9 mm, so the Proffie board stays where it is (holder bottom at y = 6, board top components at about y = 1.2).

Assembly order: slide the chassis into the Core and fit the M2.5 lock screw (option B: plugs first, see above); feed the switch wires down through the Core hole (or sleeve) and the holder bore; screw the switch in (it twists the wires a few turns, so leave slack or use a 3-pin micro connector). A drop of thread-locker or CA on the thread is optional. To take it apart: unscrew the switch first, then remove the chassis.

### 16 mm duo-switch option

A 16 mm 2-in-1 switch (for example The Saber Armory "DuoSwitch", same kit layout as the KR: body, actuator, retention ring, PCB, shims) as an alternative to the 12 mm. No drawing yet, so the model is the 12 mm KR scaled 16/12 across (same 7.98 mm depth): flange 18.4 mm, threaded body 15.87 mm, head top 16.53 mm, PCB 14.0 mm. Re-measure when it arrives. The 12 mm files are unchanged and stay as options A-D.

| Option | Core | Chassis | Assembly file |
|---|---|---|---|
| A16: Core Duo 16 | `SABER Core Duo 16` (plain tube, no recess) | `Proffie Chassis KR16` | `SABER Assembly Duo 16.sc` |
| D16: Core Hybrid Single 16 | `SABER Core Hybrid Single 16` (pill inset around the switch) | `Proffie Chassis KR16` | `SABER Assembly Hybrid Single 16.sc` |

- **Switch position:** centred on the exposed Core body, 26.7 mm from the top (Z 125.3), about 6 mm nearer the emitter than the 12 mm. That's a small move for the thumb, and it puts the switch in the middle of the inset. The flange spans Z 116.1-134.5: 7 mm clear of the shroud (ends at 109.07) and the emitter (starts at 141.84).
- **Cores:** `btn_z` 26.7, `cbore_d` 18.7 mm (flange seat still at 15.07 mm from the centreline), `thru_d` 15.4 mm, then a **modelled M16 x 1 internal thread** (class 7H, a little loose for printing, with a lead-in chamfer at the seat end) cut into the hole, so the switch screws straight into the Core with no nut. The thread runs through the whole wall: about 2 threads at the centreline, up to 4-5 at the sides. The bore is too narrow above y = 10.3 for the chassis to grip a 16 mm body, and the switch only takes pressing force (pushed inward onto the chassis holder), so the thread just has to keep it from backing out. Check the pitch when the switch arrives (a 16 mm nut from the kit should spin on by hand); if it isn't M16 x 1, edit the `Switch Thread M16x1` feature.
- **Core Hybrid Single 16 inset:** a pill-shaped inset in the style of the original, but sized for the switch only (it no longer runs up to the old USB-C opening) and centred on the switch: 19.5 x 26 mm at the floor (16.75 mm from the centreline, about 1 mm deep), about 23 x 28 mm at the surface (Z 111.4-139.2), with steeper side walls and sloped ends like the original. Lofted between `Inset Floor Section` (y = 13) and `Inset Top Section` (y = 18), trimmed at the floor radius. The old pill-recess and round-inset features are kept in the timeline, suppressed. The flange seat ring is cut off at the sides where the curved floor dips below it, so the flange bears front and back. The 3.56 mm lock hole and bayonet are unchanged.
- **Lock screw (16 mm Cores):** M2.5 socket-head screw (4.41 mm head) through the Core into the chassis insert. The Core's lock hole is a clearance hole (3.56 mm on the Hybrid Single 16, opened to 2.9 mm on the Core Duo 16) with a **4.9 mm counterbore, 2.6 mm deep** (`lock_cb_d`, `lock_cb_depth`), so the head sits flush with the hilt surface. About 2.1 mm of Core wall stays under the head. Use an M2.5 x 6 screw: it reaches about 3.8 mm into the chassis, enough for the insert without touching the bottom of the hole.
- **Chassis KR16 lock insert:** `insert_d` 3.2 mm (was 3.6), sized for the M2.5 heat-set inserts on hand (3.46 mm OD), 4.9 mm deep. Open it to 3.3 if the insert needs too much heat to go in, or close it to 3.1 if it spins.
- **Chassis KR16:** `kr_z` 26.7, `holder_top` 8.6 mm (was 11), `kr_bore` 14.4 mm (was 11.4). The switch's thread and body stay in the Core; only its 14 mm PCB drops into the 14.4 mm bore. The holder is a backstop 0.3 mm below the switch body (a 0.7 mm ledge around the bore), so the flange always seats on the Core first and print tolerances can't stop the switch screwing fully home.
- **Not offered for 16 mm:** option C (the flange would overlap the upper opening) and option B (the original Core's opening is too small). **Shrouds that cover the Core** need their switch window opened to the inset (about 23 x 28 mm, centred 26.7 mm below the Core top), or about 20 mm round for the Core Duo 16. The Basic Shroud ends below the switch and needs no change.
- **Checked:** no overlap between the switch, actuators or chassis and the board (USB, microSD, components), battery, USB-C board or kill switch. The only contact is the intended thread engagement in the Core hole.
- **Assembly order:** slide the chassis in and fit the M2.5 lock screw; feed the switch wires down through the Core hole and the holder bore; screw the switch into the Core until the flange seats (the holder ledge sits 0.3 mm below the body as a backstop). The kit's 16 mm retention nut isn't needed. If the printed thread is tight, run an M16 x 1 tap through it or chase it with the switch; a drop of thread-locker or CA holds it if it works loose.

### FDM print setup (option D16: Core Hybrid Single 16 + Chassis KR16)

`SABER Print Layout Hybrid Single 16.sc` links both parts (they update when the part files change), places them in print orientation and holds custom supports as separate bodies. Exports: `Print - Chassis KR16 with supports.stl`, `Print - Core Hybrid Single 16 with supports.stl` (each part with its own supports, already in print position) and `Print - Hybrid Single 16 plate.3mf` (two objects, chassis and Core, each with its supports as separate parts locked in position, so the slicer keeps them in place and per-part settings can be given to the supports).

- **Chassis KR16:** standing on its pommel end (152 mm tall).
- **Core Hybrid Single 16:** upside down, standing on its emitter end (upper spigot on the bed). This keeps the big ledge support only 10 mm tall.
- **Support gaps:** 0.2 mm (one layer at 0.2 mm) between every support top and the part, and at least 0.3 mm sideways, so they snap off. Supports standing on the part itself (the two hole supports) also have a 0.2 mm gap underneath.

| Support | Part | What it holds up | Shape | Remove |
|---|---|---|---|---|
| Speaker Pocket | Chassis | 22.4 mm speaker-pocket roof (z 8) | 3 rings (0.8 mm walls) + cross ribs, 7.8 mm tall | Pull out from the bottom |
| USB-C Pocket | Chassis | USB-C board pocket roof (z 15) | hollow box with a rib, up through the port slot | Pull out through the port slot |
| Holder Bore | Chassis | top of the 14.4 mm switch-holder bore | 10.4 mm wide block inside the bore | Push out along the bore |
| Bay Roof | Chassis | 18 mm board-bay roof under the connector pocket (z 143.4) | 5 fins (0.8 mm) joined by a base rail, standing on top of the switch holder and flaring out at 45 degrees to 0.2 mm under the roof | Pull out through the open side of the board bay |
| Core Ledge | Core | 2.5 mm ledge where the body meets the upper spigot | ring r 16.0-17.2, 9.96 mm tall | Twist off |
| Switch Hole | Core | top of the threaded M16 hole and 18.7 mm counterbore | 10.4 mm wide block inside the hole, 0.3 mm clear of the thread crests | Push out from inside |

Design changes for printing (the chassis also changed in the assemblies, rechecked: no overlap):
- **Switch holder** now 19 mm long (`holder_len`), so the ledge under the 16 mm switch body goes all the way round.
- **Holder gussets:** 45-degree triangles under the holder plate, so its underside builds without support. They're outside the bore and clear of the board.
- **Cradle top chamfers:** every ledge at the top of the battery cradle (77 mm above the bed, under the board) now slopes at about 50 degrees: the back edge (wedge, which also leaves more room at the board's USB end), the sides (cone) and the top corners of the cradle's open side. No support needed.
- **Ledge chamfers by the switch holder:** the 2 mm ledges at the top of the old plate-ledge cut and under the ends of the holder plate are sloped at about 50 degrees too.

Left to bridging (no supports): the bayonet-slot roofs on the Core (short bridges), small holes (lock screw, lock insert) and the small flat tip where the two holder gussets meet.

Slicer: turn the slicer's own supports off and print the support bodies as normal objects (2 walls, 10-15 % infill is plenty; the ring and box shapes are already thin-walled). Use a brim on the Core (the emitter-end ring is a small footprint for an 87 mm part) and on the chassis (152 mm tall). Suggested material: PETG or ASA, 0.2 mm layers, 3-4 walls on the Core so the switch thread is solid.

### FDM print setup: emitter, shroud and pommel (S.A.B.E.R. Basic)

Second plate, for the Basic emitter, shroud and pommel from the S.A.B.E.R. Core Kit (the ones in the assemblies). Files in `Print/`: `Print - Emitter Shroud Pommel plate.3mf` (three objects, each with its supports as locked parts), plus `Print - Emitter Basic.stl`, `Print - Shroud Basic with supports.stl` and `Print - Pommel Basic with supports.stl`. Preview: `Reference/Emitter Shroud Pommel plate preview.png`. The parts are Brisingr42's meshes unchanged; only the orientation and the support pieces are added. SolidCraft view: `SABER Print Layout Emitter Shroud Pommel.sc` (the three meshes in print position, plus the six supports as editable solid features: a ring cut to an angle range for each).

| Part | Orientation | Supports |
|---|---|---|
| Emitter (81 mm) | blade end down | none. The only overhangs are the two 3.4 mm set-screw holes and the 1.4 mm bayonet lugs inside the socket |
| Shroud (127 mm) | pommel end down | 4 thin arc walls (1.1 mm thick, r 15.7-16.8) under the roofs of the two twist-lock slots: the entry part of each slot stands on the bed, the locking part stands on the slot's lower lip. Pull them inward into the bore to remove |
| Pommel (32 mm) | end cap down | a block under each of the two twist-lock tabs (r 14.3-16.3, about 20 degrees wide), standing on the pommel shoulder |

Why the shroud and pommel get supports: the pommel's tabs fit the shroud's slots line-to-line (tab 6.35 mm tall in a 6.35 mm slot), so a drooped slot roof or tab underside would make the twist-lock bind. All supports leave 0.2 mm under the part they hold up and don't touch it anywhere else (checked). Settings as for the first plate; the README recommends 0.16-0.2 mm layers, 15-25 % infill and 3-4 walls.

**Battery (KR variant): tabbed 21700** (e.g. Molicel P42A, 4200 mAh, high-drain). Cradle 22.1 mm diameter, 77 mm long, from 25 to 102 mm above the chassis bottom; snap opening 21.3 mm (set `cradle_open` to your measured cell diameter minus about 0.3 mm for a gentle snap). The cradle wall inside the S.A.B.E.R. Core is about 1.9 mm. The groove under the battery and the floor passage are gone: the battery negative lead, and the speaker, USB-C and kill-switch wires, run **over the top of the cell** through the cradle's open top (about 2.2 mm of clearance under the Core's inside wall, more in the shroud section) and drop straight into the board bay. Use 20-22 AWG silicone for battery and blade power. Wire cavity below the cradle is now 17 mm (was 22). Run-time estimate vs the P28A 18650: about 1.5x (roughly 110 min continuous blade-on for a single colour at moderate brightness, vs about 70 min for the P28A; about 55 vs 35 min for bright mixed colours). Charging at 450 mA takes about 9-11 hours from empty.

Parameters (Proffie Chassis KR): `kr_z` (33), `holder_top` (11), `holder_bot` (6), `kr_bore` (11.4), `kr_head_top` (16.9), `kr_head_h` (1.83). Re-measure when the switch arrives and update these.

## 12. Attribution

S.A.B.E.R. Core Kit, Emitter Pack I, Basic Shroud and Basic Pommel © 2026 by Joshua Crum (Brisingr / Brisingr42), source ko-fi.com/brisingr42, licensed under CC BY 4.0 (the Thingiverse page's license field says CC BY-SA; check before sharing remixes). Credit S.A.B.E.R. if this chassis or any remixed emitter is shared. **SABER Core Duo**, **SABER Core Hybrid** and **SABER Core Hybrid Single** are remixes of the S.A.B.E.R. Core (rebuilt from its measured dimensions); if shared, credit Joshua Crum / S.A.B.E.R. as the original, link the source and license, and note what changed (Duo: single inset 12 mm switch hole, recess and upper opening removed; Hybrid: main hole reshaped as a seat for the 12 mm switch; Hybrid Single: also upper opening removed; the "16" versions: switch hole for a 16 mm switch, centred on the exposed Core body, and on the Hybrid Single 16 a shorter, wider pill inset around the switch only).

## Sources

- Proffieboard V2.2 dimensions: https://www.electronics123.com/shop/proffieboard-v2-2-open-source-sound-board-12057
- Proffieboard V3.9 guide (450 mA USB charging, centre-board USB pads): https://artekit.eu/doc/guides/proffieboard-v3-9
- V3.9 same size as V2.2: https://crucible.hubbe.net/t/proffieboard-v3/25?page=12
- V3.9 R1 resistor / low-current power switch note: https://artekit.eu/?p=13574
- USB-C jack wired to Proffie V3 pads: https://crucible.hubbe.net/t/usb-c-for-data-and-charging/7084
- Molicel P28A with tabs: https://onlybatteries.com/molicel-p28a-18650-3-6-volt-lithium-ion-battery-2800mah-w-tabs
- S.A.B.E.R. Core Kit: https://www.thingiverse.com/thing:7363279
- S.A.B.E.R. Core: https://www.thingiverse.com/thing:7374665
- S.A.B.E.R. Emitter Pack I: https://www.thingiverse.com/thing:7382771

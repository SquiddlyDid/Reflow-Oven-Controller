# Reflow Oven Controller

A controller and power supply that turn a **SilverCrest 1200 W, 15 litre toaster oven** into a reflow oven for soldering surface-mount circuit boards.

Version 3, 29 December 2026.

![The controller in its case](images/reflow-controller-v3-assembly-views.png)

**[Explore it in 3D](https://squiddlydid.github.io/Reflow-Oven-Controller/3d-view/reflow-controller-v3-3d-view.html)**

> **DANGER: MAINS VOLTAGE.** This project connects to mains electricity inside an oven. Mistakes can kill or start a fire. Do not build it unless you are competent to work on mains equipment. Read [Safety](#safety) first.

> **Work in progress.** The boards and case in this repository have not yet been built or tested. Treat everything here as a design to check, not a proven product.

## Purpose

Reflow soldering needs the board to follow a set temperature curve: a steady warm-up, a soak, a short peak above the solder's melting point, then cooling. A toaster oven has the heat but not the control. Its own thermostat is far too coarse.

This project adds the control. It measures the temperature with one or two K-type thermocouples and switches the oven's heaters through a solid-state relay. A colour display and keys are on the front. The electronics sit in one 3D-printed case that fixes to the front panel of the oven, using the panel's existing openings.

The design is split across two boards, so that mains voltage stays on its own board and in its own compartment.

## Inspiration and credits

The idea came from two published projects. Both are well worth a look:

- **[Reflow Controller](https://github.com/makermoekoe/Reflow-Controller)** by MakerMoe
- **[ReflowMaster](https://github.com/UnexpectedMaker/ReflowMaster)** by Unexpected Maker

The schematics, circuit boards and software for this project are the author's own work. One small detail follows MakerMoe's v2 board: the choice and pad arrangement of the status LED.

This project is not connected with or endorsed by MakerMoe, Unexpected Maker, SilverCrest or Lidl.

## What is here

| Folder | Contents |
|---|---|
| [`3d-view/`](3d-view) | Interactive 3D model of the whole assembly, in one web page |
| [`case/`](case) | STL files for the printed case: base and front cover |
| [`controller/`](controller) | Controller board: KiCad schematic and board, schematic PDF, parts list, symbols, footprints and 3D shapes |
| [`supply/`](supply) | Mains supply board: the same set of files |
| [`images/`](images) | Pictures used on this page |

The software is not included at this stage.

### See it in 3D

**[Open the 3D view](https://squiddlydid.github.io/Reflow-Oven-Controller/3d-view/reflow-controller-v3-3d-view.html)** in your web browser. It is about 3.6 MB, so give it a few seconds to load.

To keep a copy, open [the file](3d-view/reflow-controller-v3-3d-view.html) and click "Download raw file". The copy works without an internet connection.

You can turn and zoom the model, switch each part on and off, make the case see-through, and cut it away from the front. The relay is drawn at its real outside size, with details judged from a photograph. Its plate and a few components are plain blocks. Fixing screws, wires and the oven are not drawn.

## How it works

### Controller board

70 x 90 mm, four layers. Low voltage only (5 V and 3.3 V).

- **Processor:** ESP32-S3-MINI-1 module with Wi-Fi. The board is cut away under its antenna.
- **Temperature:** two K-type thermocouple inputs, each with its own MAX31855K converter.
- **Display:** 2.2 inch, 240 x 320 colour module (ILI9341, type MSP2202), plugged into a socket.
- **Keys:** four beside the display, plus an on/off key. The on/off key is a software standby. It does not isolate the mains.
- **Relay output:** drives the control side of a solid-state relay. The drive runs through the E-STOP terminals, so opening that loop removes it whatever the software is doing.
- **Other outputs:** two 5 V signals (AUX 1 and AUX 2) for a fan board or relay module, a buzzer, and a status LED seen through the cover.
- **Service:** USB-C socket, RESET and BOOT buttons under the cover, and an optional serial header.

![Controller schematic](images/controller-schematic.png)

![Controller copper layers](images/controller-copper-layers.png)

*Left to right: front copper, ground plane, 3.3 V plane, and back copper seen through the board.*

### Supply board

49 x 33 mm, two layers. **Mains voltage is present on this board.**

It turns the mains into 5 V for the controller, using an encapsulated Mean Well IRM-03-5 module with a fuse and a varistor on its input. Heater current does not pass through this board.

The board comes with a break-off panel of plain FR4 (circuit board material without copper). Snap it off and use it as the insulating rear cover of the supply bay.

![Supply schematic](images/supply-schematic.png)

![Supply copper layers](images/supply-copper-layers.png)

*Red is mains, blue is the 5 V side.*

### Case

244 x 75 x 32 mm, in two printed parts. The controller and display are in the upper half. The relay and the supply board are in the lower half, behind a plain face.

| File | Print |
|---|---|
| `case/rc3_base_c.stl` | Base. Print with the back face down |
| `case/rc3_cover_b.stl` | Front cover. PETG is the intended material |

Before printing, check these against your own parts and oven:

- **Fixing holes.** The seven screw holes in the back match one particular oven. Yours may differ, even with the same name on the front.
- **Key height.** The five key holes assume the centre of the plunger is 3.85 mm above the board. The holes accept 2.85 to 4.85 mm.
- **Fitting the controller.** The board goes in tilted by about 16 degrees, key edge first, then slides across and drops flat. Fit the display afterwards.

## Parts

Each board has its own list, which opens in any spreadsheet program:

- [`controller/rc3_controller_BOM.csv`](controller/rc3_controller_BOM.csv)
- [`supply/rc3_supply_BOM.csv`](supply/rc3_supply_BOM.csv)

You also need these parts, which are not on the boards:

| Part | Notes |
|---|---|
| Solid-state relay | SSR-25DA type, 63 x 44 x 24 mm: 3 to 32 V DC control, mains output. The case suits this size. Buy a genuine one from a reputable supplier |
| Aluminium plate for the relay | Sits with the relay in the lower bay |
| Display module | 2.2 inch, 240 x 320, SPI, ILI9341, type MSP2202 (67.2 x 40.1 mm) |
| K-type thermocouple, one or two | Ungrounded (insulated) junction, unless solder jumpers JP1 and JP2 are closed |
| E-STOP switch | Normally closed. If you do not fit one, link the E-STOP terminals or the relay will not switch |
| M3 screws | Use nylon screws for the boards and for the supply cover |
| Two standoffs for the display | M3, for the 11 mm gap between the boards |

**The fuse matters.** F1 must be a 500 mA time-lag fuse rated at **250 V AC**, such as the Littelfuse 392 series. The Littelfuse 395 series fits the same holes but is only rated at 125 V. Do not use it.

## Opening the KiCad projects

The projects need **KiCad 10**. Download the whole repository (green **Code** button, then **Download ZIP**), unzip it, and open:

- `controller/rc3_controller_cutout.kicad_pro`
- `supply/rc3_supply.kicad_pro`

Each project folder has its own symbols (`rc3.kicad_sym`), footprints (`rc3.pretty`) and 3D shapes (`rc3.3dshapes`), so there is nothing else to install. The remaining 3D shapes come from KiCad's own library.

- KiCad's electrical rules check may warn that the symbol library `rc3` was not found. This is about loading the library. It is not a fault in the circuit.
- No Gerber files are included. Run both the design rules check and the electrical rules check yourself, then plot them from KiCad.

## Safety

- Unplug the oven before opening it or removing any cover.
- Feed the supply board from the oven side of the mains switch, so that the switch isolates it.
- Keep the oven's protective earth connected to all exposed metal, including the front panel.
- Use wire rated for mains voltage, for the heater current, and for the temperature inside the oven's shell.
- Keep mains wiring away from the thermocouple and 5 V wiring.
- Look for the oven's own screws near the relay. On the oven used here, two self-tapping screws reach towards the end of the relay, and their tips need filing flat.
- A solid-state relay can fail switched on. Keep an independent way to cut the heaters, such as the oven's own mains switch or an over-temperature cut-out, and never leave the oven running unattended.
- Do not cook food in an oven that has been used for soldering.

You build and use this at your own risk. No warranty is given.

## Status

- [x] Schematics and board layouts drawn
- [x] Case drawn and checked against 3D models of the boards
- [ ] Case printed and test-fitted
- [ ] Boards built and tested
- [ ] Wi-Fi range checked with the controller on the oven
- [ ] Software published

## Licence

[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](LICENSE) (CC BY-NC-SA 4.0).

You may use, share and adapt this work for **non-commercial** purposes, as long as you give credit and share your changes under the same licence. Please credit "SquiddlyDid" and link to this repository. Commercial use is not permitted.

The licence covers this project's own work. It does not cover:

- symbols, footprints and 3D shapes copied or adapted from the KiCad libraries, which remain under [KiCad's library licence](https://www.kicad.org/libraries/license/);
- product names and trade marks, which belong to their owners.

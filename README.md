# L431_RC_Periph

A small CAN node for [ArduPilot](https://ardupilot.org/), built around the STM32L431. It connects an RC receiver to a flight controller over DroneCAN, and can also read two analogue voltages or drive an I2C device such as a compass. It runs ArduPilot's AP_Periph firmware.

**Status:** v0.2.1 is ready to fabricate, but no board has been brought up yet. ERC and DRC report no errors. See the [roadmap](ROADMAP.md) for what is next.

> **Do not build from v0.1.0 or v0.1.1.** Those releases power the CAN transceiver from 3.3 V (it needs 5 V) and give it the wrong footprint. Use [v0.2.1](https://github.com/MadManUAV/L431_RC_Periph/releases/tag/v0.2.1) or later; v0.2.0 only measures batteries up to 2S.

![Board, top, 3/4 view](resources/images/L431_RC_Periph-3D_blender_top.png)

## Hardware

- **MCU:** STM32L431CCU6 (QFN-48, 256 KB flash)
- **Clock:** 8 MHz ECS-2520MV oscillator
- **CAN:** TCAN1057AV transceiver, 5 V supply with 3.3 V logic, 118 ohm split termination always fitted
- **Power:** 5 V from the CAN connector, SPX3819 3.3 V regulator
- **RC / serial:** USART3 on the 6-pin header
- **Two shared pins:** battery voltage and current inputs by default, or I2C by solder jumper
- **LEDs:** blue for power, green for status
- **Programming:** SWD through a Tag-Connect TC2030-NL footprint
- **Board:** 19.5 x 17.5 mm, 4 layers, 1.6 mm

Datasheets for the main parts are in [`resources/datasheets/`](resources/datasheets/).

## Connections

**J1, CAN** (JST-GH 4-pin, standard DroneCAN order)

| Pin | Signal |
|---|---|
| 1 | 5V in |
| 2 | CAN H |
| 3 | CAN L |
| 4 | GND |

**J3, RC** (2.54 mm header, pin 1 has the square pad)

| Pin | Signal | Notes |
|---|---|---|
| 1 | USART3 TX | 3.3 V logic |
| 2 | USART3 RX | RC receiver input |
| 3 | 5V out | Straight from the CAN 5 V, no fuse |
| 4 | GND | |
| 5 | Out1 | Battery voltage input, or I2C SDA |
| 6 | Out2 | Battery current input, or I2C SCL |

**Solder jumpers.** JP1 sets pin 5 and JP2 sets pin 6. Both come bridged 1-2 (battery input). For I2C, cut 1-2 and bridge 2-3 on both; the 5.1k pull-ups are already fitted.

**Battery inputs**

| Input | For | Divides by | Full scale |
|---|---|---|---|
| Out1 | Battery voltage, up to 6S (25.2 V) | 9.5 | 31.4 V |
| Out2 | Current sensor output, never a battery | 3 | 9.9 V |

Set the firmware's battery voltage multiplier to 9.5. Never connect a battery to either pin when its jumper is set to I2C: that pin then goes straight to the MCU.

**Termination.** The CAN termination is always connected, so this board should sit at the end of the bus. For use in the middle of a bus, leave out R13, R14 and C12.

## Firmware

The CAN, USART3, I2C2, status LED and 8 MHz clock pins match ArduPilot's [`MatekL431`](https://github.com/ArduPilot/ardupilot/tree/master/libraries/AP_HAL_ChibiOS/hwdef/MatekL431) pin map, so [`MatekL431-RC`](https://github.com/ArduPilot/ardupilot/tree/master/libraries/AP_HAL_ChibiOS/hwdef/MatekL431-RC) is the natural starting point for the RC input. That match was checked on paper only. It has not been run on this board.

## Repository layout

```
L431_RC_Periph.kicad_pro   # KiCad 9 project
L431_RC_Periph.kicad_sch   # Top-level schematic
AP_Periph.kicad_sch        # MCU sheet
TCAN.kicad_sch             # CAN transceiver sheet
notes.kicad_sch            # Design notes
L431_RC_Periph.kicad_pcb   # Board layout
L431_RC_Periph.kicad_dru   # JLCPCB design rules
localLib.kicad_sym         # Project-local symbols
PCM_kikit.*                # KiKit panel-tab symbol and footprint
mad_lib/                   # Submodule with shared symbols and footprints
resources/                 # Datasheets and images
build-panel.yaml           # Panel config (5x5)
options.yaml               # KiBot options
```

The repo uses a git submodule for `mad_lib`; clone with:

```sh
git clone --recurse-submodules https://github.com/MadManUAV/L431_RC_Periph.git
```

## Build & CI

GitHub Actions in [`.github/workflows/`](.github/workflows/) drive the builds through [Cimos/kibot-config](https://github.com/Cimos/kibot-config):

- `build-datapacks.yaml`: gerbers, drills, BOM, position files, 3D model, renders and panel
- `build-video-action.yaml`: rotating board video
- `build-diff-action.yaml`: visual diff on pull requests
- `design-review.yaml`: ERC and DRC on pushes and pull requests
- `kicad-happy.yml` and `kicad-happy-comment.yml`: automated design checks on pull requests
- `release.yaml`: builds everything and publishes a release for each `v*` tag

Fab files, BOM, 3D model and panel for each version are on the [releases page](https://github.com/MadManUAV/L431_RC_Periph/releases).

## Renders

| | |
|---|---|
| ![Top, 3/4](resources/images/L431_RC_Periph-3D_blender_top.png) | ![Bottom, 3/4](resources/images/L431_RC_Periph-3D_blender_bottom.png) |
| ![Top, straight-on](resources/images/L431_RC_Periph-3D_blender_top_straight.png) | ![Bottom, straight-on](resources/images/L431_RC_Periph-3D_blender_bottom_straight.png) |

![5x5 panel](resources/images/L431_RC_Periph-panel.png)

## License

Released under the [GPL-3.0](LICENSE.md). `PCM_kikit.*` comes from [KiKit](https://github.com/yaqwsx/KiKit) (MIT).

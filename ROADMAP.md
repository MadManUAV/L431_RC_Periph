# Roadmap

| Step | State | Result |
|---|---|---|
| Base design and routing | Done | 4-layer board, 19.5 x 17.5 mm |
| CI builds | Done | Fab files, renders, 3D model and panel for every version |
| Design fixes (v0.2.0) | Done | CAN supply, U3 footprint, BOOT0 and part numbers corrected |
| 6S battery input (v0.2.1) | Done | Out1 reads up to 31.4 V instead of 9.9 V |
| Order boards | Next | Check stock of U3, X1 and FB1 first; LCSC had none in December 2026 |
| Bring-up | Next | See the checklist below |
| Firmware | Next | Start from ArduPilot `MatekL431-RC` |
| Fuse on J3 5 V | Later | A short on the RC header would no longer pull down the CAN supply |
| Switchable CAN termination | Later | Use in the middle of a bus without removing parts |

## Ordering notes

- 4 layers, 1.6 mm. Fab files are on the releases page.
- U3 and U4 have small open vias in their ground pads, covered with solder mask on the back. Their holes sit between the solder paste openings. Plugged vias are the safest choice for production; for a few prototypes, inspect those joints.
- Check part rotation in the fab's assembly preview before paying.

## Bring-up checklist

1. Before power: no short from 5 V or 3.3 V to GND.
2. Power from a current-limited 5 V supply: blue LED on, 3.3 V at J5 pin 1.
3. U3 has 5 V on pin 3 and 3.3 V on pin 5.
4. SWD connects through J5 and the MCU ID reads back.
5. About 118 ohm between CAN H and CAN L with power off.
6. With firmware loaded, the node shows up on the CAN bus.
7. RC input works on J3 pin 2.
8. With 5.0 V applied, the MCU reads about 0.53 V on Out1 and 1.67 V on Out2.
9. I2C works on J3 after moving JP1 and JP2.

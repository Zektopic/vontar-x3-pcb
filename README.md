# Vontar X3 board, six-layer design on the photographed layout

A complete KiCad 10 design, a FreeCAD model and JLCPCB factory files for a board the size and shape of the main board in the Vontar X3 / HK1 Box
TV box: Amlogic S905X3, 4 GB DDR3L, eMMC, gigabit Ethernet, Wi-Fi, HDMI, USB 3.0.

![Render of the board, rear connectors](docs/images/render-connectors.png)

*Pictures of the board in this repository are renders of the 3D model, not photos.*

> **This is our own circuit and our own wiring, not the maker's.** The outline, connectors and part positions come from the photos in
> [ophub/amlogic-s9xxx-armbian issue 1006](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1006). Photos show no inner layers and almost no values, so every
> connection, value and inner layer here was designed from datasheets and published schematics of related boards. Do not use it to repair a real box.
>
> **Nobody has built or simulated it.** It passes KiCad's checks against JLCPCB's limits, which does not prove that it starts up. See [Before you order](#before-you-order).

Looking for only what the photos show, with nothing invented? That is commit
[`dcafcbc`](https://github.com/Zektopic/vontar-x3-pcb/tree/dcafcbccb677d4896d95458817ca7a15d5845d24).

## State of the design

| Check | Result |
| :-- | :-- |
| Schematic (ERC) | 0 errors, 0 warnings |
| Board (DRC, JLCPCB's listed limits) | 0 errors, 0 open links, 309 warnings: 303 about crowded silkscreen (KiCad stops counting one kind at 199, so there are more) and 6 short track or via ends in the memory wiring |
| Schematic against board | no differences |
| Connections | 312, all routed: 208 follow a named source, 72 partly, 32 are our own choice |
| Lines with a length limit | 159, all inside their window |
| Memory pins against the standard ball map | 624 of 624 agree |

Goals that were missed, and what fixing them would take, are in [docs/high-speed.md](docs/high-speed.md).

## Before you order

This is not ready to order as a finished product. As a trial of a few boards it is reasonable, once these points are settled:

1. **Memory strobes.** Each strobe pair serves two four-bit chips, as the photographed chips force. Whether the S905X3 reads that reliably is not documented anywhere we could find. This is the largest risk.
2. **Memory address timing.** The lines reach single chips up to 41 ps early or late. It should work at 1600 MT/s on paper. Start slower.
3. **Pin orders to check against the parts you buy:** RJ45 `J1`, AV jack `J2`, DC jack `J9`, optical socket `J7`, LED display `DS1`, transformer `T1` and the 44-pin Wi-Fi module `U12`. Their footprints were measured from photos.
4. **JLCPCB's review.** The KiCad rules hold JLCPCB's listed figures, and [three points](#where-the-list-and-the-board-differ) remain to ask them about. The board also uses 0.15 mm vias, some of them in pads, so choose filled and capped vias. Ask them before you pay.
5. **Isolation.** The network lines run through the bare pads `J12` between transformer and jack. No surge or safety test was done.
6. **A second pair of eyes** on the supplies and memory, ideally with a signal simulation.

Software is not part of this. The board needs a boot loader with memory settings for this layout and a device tree for the changed display driver.

## What is in here

| Folder | Content |
| :-- | :-- |
| `kicad/` | KiCad 10 project: overview and ten sheets, six-layer board, rules file, symbol and footprint library |
| `gerbers/` | Gerber and drill files for six layers, all in `vontar-x3-pcb-gerbers.zip` |
| `freecad/` | `vontar-x3-pcb.FCStd` (FreeCAD 1.1) and `vontar-x3-pcb.step`, every part a named body. The STEP file leaves out the copper under the solder mask to stay small |
| `docs/schematic.pdf` | The schematic as a PDF |
| `docs/high-speed.md` | Stack-up, impedance, goals and results for every fast group, voltage loss in the supplies |
| `docs/connections.csv` | All 312 connections: source of each, and whether it is ours |
| `docs/changes.csv` | Every part moved, added, changed or left out against the photos, and why |
| `docs/bom.csv` | Parts list with values and part numbers |
| `docs/parts.csv` | All 588 positions with side, place, value and the reason for the value |
| `docs/pick-and-place.csv` | Position file for the 473 fitted parts |

| Top | Bottom |
| :-: | :-: |
| ![Render, top](docs/images/render-top.png) | ![Render, bottom](docs/images/render-bottom.png) |

![Render, memory and processor side](docs/images/render-memory.png)

The renders were made with [SolidCraft](https://github.com/tangency-labs/solidcraft) 0.77 from `freecad/vontar-x3-pcb.FCStd`, with the real tracks and planes under the solder mask.

## Ordering settings for JLCPCB

| Setting | Value |
| :-- | :-- |
| Layers, thickness | 6, stack-up `JLC06161H-3313F`, 1.6 mm |
| Copper | 1 oz outside, 0.5 oz inside |
| Smallest track and gap | 0.10 / 0.09 mm |
| Smallest via | 0.15 mm hole, 0.25 mm pad |
| Vias in pads | filled and capped |
| Impedance control | yes, ±10 % |
| Surface | ENIG |

Limits read on 29 December 2026 on [JLCPCB's capabilities page](https://jlcpcb.com/capabilities/pcb-capabilities).

### Where the list and the board differ

KiCad checks 0.2 mm from via holes to tracks, planes and other vias, 0.28 mm (outside) and 0.3 mm (inside) from plated part holes, 0.45 mm between part holes,
0.1 mm from pads to tracks (0.09 mm at the ball grids) and 0.15 mm between surface pads. It finds nothing below these figures. It cannot check, or JLCPCB does not list, the following:

- **Lines beside themselves.** JLCPCB lists 0.25 mm between tracks of the same line. In 79 short places, mostly length-matching bends of `DDR_A0` and `DDR_A15`, the gap is smaller, usually 0.18 or 0.20 mm.
- **Via hole beside a pad of another line, outer layers.** JLCPCB gives no figure. The rule file uses 0.14 mm, and 377 places are between 0.14 and 0.2 mm, mostly at the ball grids.
- **Narrow pads.** JLCPCB lists 0.25 x 0.25 mm as the smallest surface pad. The 40 pads of the network chip `U11` are 0.22 mm wide, the usual size for its 0.4 mm pitch package.

## Layers

![All six copper layers](docs/images/layers.png)

## Circuit in short

| Block | What it does |
| :-- | :-- |
| Input | 5 V jack, surge diode, 5 V to four step-down regulators SY8113B |
| Supplies | 3.3 V, 1.35 V memory, processor cores 0.69 to 1.05 V and logic 0.69 to 0.89 V set by the processor, 1.8 V twice, 0.67 V memory termination |
| Memory | Eight MT41K1G4RH-125:E, 32 bit wide, one rank, 100 ohm to the termination supply at both ends of every address line |
| Storage | 8-bit eMMC at 1.8 V, 4-bit microSD at 3.3 V. Boot order eMMC, then card, then USB |
| Network | RTL8211F with 2 ns transmit delay set in the chip, TFS5009 transformer, RJ45 |
| Wi-Fi | HS2735F module on 4-bit SDIO and a serial port for Bluetooth |
| Video, audio | HDMI with static protection, composite video and stereo on the AV jack, optical S/PDIF |
| USB | One 3.0 and one 2.0 socket, 5 V switched by the processor, one resettable fuse each |
| Other | TM1650 display driver, infrared receiver, two LEDs, update button, serial header |

## Dimensions

The origin is the board centre, seen from the top with the HDMI side up: x to the right, y down, in millimetres.
In KiCad the board centre sits at (150, 100). In FreeCAD y points up and the board runs from z = 0 to 1.6.

| Item | Value | Basis |
| :-- | :-- | :-- |
| Board size, largest | 111.3 x 74.0 mm | Seen, about ±1 mm |
| Corner radius | 15.1 mm | Seen |
| Side curve | left and right sides bulge 2.7 mm, top and bottom about 1.0 mm | Seen |
| Thickness | 1.6 mm | **Estimated** |
| Layers | 6 | Our choice, asked for. The real count cannot be seen in the photos |
| RJ45 cut-out | x 17.2 to 31.8, from the edge to y = -26.7, inner corner radius 0.8 mm | Seen |
| Mounting holes, 2.6 mm | (-30.99, -24.06), (36.86, -24.01), (40.14, 24.04) | Seen |
| Hole to hole | 67.9 mm across the top, 48.2 mm down the right side | Seen |
| Whole model with connectors | 114.4 x 83.1 x 15.4 mm | Heights **estimated** |

### Scale

No size is printed on the board or stated in the issue, so the scale comes from parts with known sizes. One perspective fit covers the back
photo and two front photos together. It rests on 2.54 mm hole rows (display, serial header), the
9 x 10.5 mm memory chips and the 0.5 mm HDMI pin row.

- The fitted points on the back photo agree to 0.11 mm.
- Front and back photos agree to 0.10 mm for the middle point, and 0.29 mm for nine points in ten.
- Two checks not used for the fit: the USB 3.0 posts came out 12.87 mm apart (usually 13.14) and the HDMI posts
  14.33 mm (usually 14.5). So lengths may be 1 to 2 % short in places. That is where the ±1 mm on the board size comes from.

### Packages and connectors

| Part | Size in the model (mm) | Basis |
| :-- | :-- | :-- |
| S905X3 `U1` | 14 x 14 x 1.03, 393 balls | Datasheet |
| DDR3L `U2` to `U9` | 9 x 10.5 x 1.1, 78 balls, 0.8 pitch | Datasheet |
| eMMC `U10` | 11.5 x 13 x 1.0, 153 balls, 0.5 pitch | Standard package, outline seen |
| RTL8211F `U11` | 5 x 5 x 0.85, 40 pins, 0.4 pitch | Datasheet |
| Wi-Fi module `U12` | 12 x 12 x 1.7, 44 pads | Outline seen, height **estimated** |
| TFS5009 `T1` | 15.9 x 7.2 x 5.0, 24 pins, 1.0 pitch | Seen, height **estimated** |
| Display driver `U13` | 9.9 x 3.9 x 1.55, 16 pins, 1.27 pitch | Standard package |
| HDMI `J3` | 15 x 11 x 6.1 | Outline seen, height **estimated** |
| RJ45 `J1` | 15.9 x 16 x 10.5, sits 4.6 below the board top | Outline seen, heights **estimated** |
| USB 3.0 `J5` | 13.4 x 13.1 x 6.9 | Outline seen, height **estimated** |
| USB 2.0 `J6` | 13.1 x 13.8 x 6.8, turned 55.6° | Outline and angle seen, height **estimated** |
| microSD `J4` | 12.0 x 14.9 x 1.9 | Outline seen, height **estimated** |
| DC jack `J9` | 9 x 11.6 x 10.8 | Outline seen, height **estimated** |
| AV jack `J2` | 6.6 x 12.5 x 5.6 | Outline seen, height **estimated** |
| S/PDIF `J7` | 9.7 x 13.1 x 9.6 | Outline seen, height **estimated** |
| Display `DS1` | 38.5 x 7.4 x 7.2 | Outline seen, height **estimated** |
| Heatsink | 15.6 x 14.4 x 6.0, 8 fins | Outline seen, height and fin shape **estimated** |

## Main parts and markings on the photographed board

| Name in FreeCAD | Ref | Side | Part | Marking read |
| :-- | :-- | :-- | :-- | :-- |
| `SoC_S905X3` | U1 | top | Amlogic S905X3 | Hidden by the heatsink; the board name gives the type |
| `RAM` | U2 to U5 | top | MT41K1G4RH-125:E, 4 Gbit x4 | `D9PQL` with `3LE27 BN70`, `4WE77 BX64`, `4SE77 6742`, `5EE77 0808` |
| `RAM` | U6 to U9 | bottom | same, eight chips make 4 GB | `D9PQL` with `4TE77 6LL6`, `5FE77 RH76`, `4ME77 Y1Y3`, `3PE77 XYJX` |
| `eMMC` | U10 | top | 128 GB eMMC on the photographed box | `JXWL`, `9A912`, `JZ159`, `191230` |
| `WiFi_Module` | U12 | top | HS2735F Wi-Fi and Bluetooth | `HS2735F`, `L16E19`, `98HM` |
| `Ethernet_PHY_RTL8211F` | U11 | top | Realtek RTL8211F | `RTL8211F`, `J9A90P2`, `GJ41` |
| `Ethernet_Magnetics_TFS5009` | T1 | top | Gigabit transformer | `TFS5009`, `1945Z` |
| `Display_Driver_TM1650` | U13 | bottom | LED display driver, a TM1650 in our design | `FD6551`, `AFAVTXAA29` |
| `Power_Chips` | U15 to U21 | both | Regulators | Not readable |
| `Coils` | L1 to L6 | top | 4.7 µH, three 2.2 µH, one unmarked, 3.3 µH | `4R7`, `2R2`, `3R3` |
| `Crystals` | Y1, Y2 | top | 24 MHz, 25 MHz | `X24.00`, `X25.0` |
| `Electrolytic_Capacitors` | CE1, CE2 | top | 100 µF 10 V | `CK 100 10V` |
| `HDMI`, `USB3`, `USB2`, `MicroSD`, `RJ45` | J3, J5, J6, J4, J1 | top | Connectors | |
| `DC_In`, `AV_Jack`, `SPDIF_Optical` | J9, J2, J7 | top | Connectors | |
| `LED_Display`, `IR_Receiver`, `Update_Button` | DS1, U14, SW1 | top | | Board text `IR`, `UP` |
| `UART_Header` | J8 | top | Four empty holes, 2.54 mm pitch | Board text `V R T G` |
| `Mounting_Holes` | H1 to H3, FID1 to FID8 | both | Holes and alignment marks | |

The small parts are bodies of their own too, for example `C12_C_0402`. Their size and place are seen, their values in this design are ours.

Board text: `HK1_S905X3_4BIT_V11`, `2019-11-05`, `NCSD`, `1952`, `A0_`, `HDMI`, `SPDIF`, `UP`, `RJ45`, `USB2.0_update`, `USB3.0`,
`TF_CARD`, `V R T G`, `IR`. Sticker on the back: `5QC2 4+128+2735F C01`.

The reference numbers are this project's own. The real board does not print any.

### Marks on the chips

Makers' logos are left out. The small marks on the memory, eMMC, SoC, Ethernet chip and transformer were drawn for this project
and do not copy any logo. `NCSD` is plain text.

### Serial header `J8`

From left to right, as printed: `V`, `R`, `T`, `G`. R is the box's receive pin, T its transmit pin, and G is ground. The holes are at y = 23.43 and
x = 45.14, 47.68, 50.22 and 52.76. In this design `V` is 3.3 V.
On a real box measure it before you connect an adapter, and leave `V` unconnected.

## Changes against the photos

17 parts moved (one of them by 0.03 mm), 3 added (`C297`, `C298`, `D6`), 63 left out and 30 bare positions now fitted. The display driver is a TM1650 because no public pin list for the FD6551 was found.
The two core regulators swap roles so that each supply reaches the processor without crossing the other. Each change with its reason is in `docs/changes.csv`.

## Sources

- Photos: the issue linked above. They are not copied here.
- S905X3 pins, ball grid and size: Amlogic S905X3 public datasheet, revision 02, as published by Hardkernel.
- RTL8211F pins: Realtek datasheet. Memory pins: DDR3L x4 78-ball standard layout.
- `D9PQL` = MT41K1G4RH-125:E: the maker's marking code.
- Rails, resets, card detect and Wi-Fi enable: Linux device tree `meson-sm1-ac2xx.dtsi`, for boards of this family.
- Circuit: Hardkernel ODROID-C4 schematic rev 1.0 (same chip family), Khadas VIM3 schematic V15, and the datasheets of the parts in `docs/bom.csv`. They are not copied here.
- Memory layout rules: TI application report SPRABI1 and ST application note AN5122.
- `docs/connections.csv` names the source line by line.

## What would improve it most

1. Caliper length, width and thickness of the bare board, and the distances between the three mounting holes.
2. Straight-on photos of both sides in even light, and one with the heatsink off.
3. A signal simulation of the memory lines, or a layout with four eight-bit chips.
4. The exact connectors, so that their footprints can be replaced by the makers' drawings.

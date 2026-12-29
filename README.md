# Vontar X3 board (`HK1_S905X3_4BIT_V11`), rebuilt from photos at 1:1

A KiCad project, a FreeCAD model and factory files for the main board of the Vontar X3 / HK1 Box TV box
(Amlogic S905X3, 4 GB DDR3L, gigabit Ethernet), measured from the photos in
[ophub/amlogic-s9xxx-armbian issue 1006](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1006).

![Model, rear connectors](docs/images/model-rear.png)

> **This is not a board you can order and power up.** Photos show the two outer surfaces and nothing else.
> The part positions, pads, outline, holes and printing are there. Most of the wiring is not:
> 465 links between pins that belong together are still open, about 1,800 pins have no established connection, and the
> two inner layers cannot be seen. The Gerber files are a true export of this KiCad board, so a board made from
> them would fit the case and the parts, but it would not work.

Good uses: case and heatsink design, finding a part or a test point, repair notes, and a starting point for tracing the real circuit.

## What is in here

| Folder | Content |
| :-- | :-- |
| `kicad/` | KiCad 10 project: overview and ten schematic sheets, board, and its own symbol and footprint library in `lib/` |
| `freecad/` | `vontar-x3-pcb.FCStd` (FreeCAD 1.1) and `vontar-x3-pcb.step`, every part a named body |
| `gerbers/` | Gerber layers, drill files, and all of them in `vontar-x3-pcb-gerbers.zip` |
| `docs/schematic.pdf` | The schematic as a PDF |
| `docs/parts.csv` | All 585 part positions: side, x, y, rotation, package, marking, and what each is based on |
| `docs/bom.csv` | Parts list, grouped |
| `docs/connections.csv` | All 107 named connections with the source of each |
| `docs/pick-and-place.csv` | KiCad position file for the 503 fitted parts |

| Top | Bottom |
| :-: | :-: |
| ![Top](docs/images/model-top.png) | ![Bottom](docs/images/model-bottom.png) |

## How to read the labels

- **Seen**: visible in the photos.
- **Datasheet**: from a public datasheet or a published standard, named below.
- **Estimated**: a usual value or a judgement. Check it before you depend on it.

## Dimensions

The origin is the board centre, seen from the top with the HDMI side up: x to the right, y down, in millimetres.
In KiCad the board centre sits at (150, 100). In FreeCAD y points up and the board runs from z = 0 to 1.6.

| Item | Value | Basis |
| :-- | :-- | :-- |
| Board size, largest | 111.3 x 74.0 mm | Seen, about ±1 mm |
| Corner radius | 15.1 mm | Seen |
| Side curve | left and right sides bulge 2.7 mm, top and bottom about 1.0 mm | Seen |
| Thickness | 1.6 mm | **Estimated** |
| Layers | 4 | **Estimated**, usual for this kind of board |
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
| FD6551 `U13` | 9.9 x 3.9 x 1.55, 16 pins, 1.27 pitch | Standard package |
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

## Main parts and markings

| Name in FreeCAD | Ref | Side | Part | Marking read |
| :-- | :-- | :-- | :-- | :-- |
| `SoC_S905X3` | U1 | top | Amlogic S905X3 | Hidden by the heatsink; the board name gives the type |
| `RAM` | U2 to U5 | top | MT41K1G4RH-125:E, 4 Gbit x4 | `D9PQL` with `3LE27 BN70`, `4WE77 BX64`, `4SE77 6742`, `5EE77 0808` |
| `RAM` | U6 to U9 | bottom | same, eight chips make 4 GB | `D9PQL` with `4TE77 6LL6`, `5FE77 RH76`, `4ME77 Y1Y3`, `3PE77 XYJX` |
| `eMMC` | U10 | top | 128 GB eMMC on the photographed box | `JXWL`, `9A912`, `JZ159`, `191230` |
| `WiFi_Module` | U12 | top | HS2735F Wi-Fi and Bluetooth | `HS2735F`, `L16E19`, `98HM` |
| `Ethernet_PHY_RTL8211F` | U11 | top | Realtek RTL8211F | `RTL8211F`, `J9A90P2`, `GJ41` |
| `Ethernet_Magnetics_TFS5009` | T1 | top | Gigabit transformer | `TFS5009`, `1945Z` |
| `Display_Driver_FD6551` | U13 | bottom | LED display driver | `FD6551`, `AFAVTXAA29` |
| `Power_Chips` | U15 to U21 | both | Regulators | Not readable |
| `Coils` | L1 to L6 | top | 4.7 µH, three 2.2 µH, one unmarked, 3.3 µH | `4R7`, `2R2`, `3R3` |
| `Crystals` | Y1, Y2 | top | 24 MHz, 25 MHz | `X24.00`, `X25.0` |
| `Electrolytic_Capacitors` | CE1, CE2 | top | 100 µF 10 V | `CK 100 10V` |
| `HDMI`, `USB3`, `USB2`, `MicroSD`, `RJ45` | J3, J5, J6, J4, J1 | top | Connectors | |
| `DC_In`, `AV_Jack`, `SPDIF_Optical` | J9, J2, J7 | top | Connectors | |
| `LED_Display`, `IR_Receiver`, `Update_Button` | DS1, U14, SW1 | top | | Board text `IR`, `UP` |
| `UART_Header` | J8 | top | Four empty holes, 2.54 mm pitch | Board text `V R T G` |
| `Mounting_Holes` | H1 to H3, FID1 to FID8 | both | Holes and alignment marks | |

There are also 296 capacitors, 134 resistors and 19 resistor arrays, each its own body, for example `C12_C_0402`. Their
size and place are seen. Their values are not, apart from the arrays marked `2R2` and `101` and the `0` links.

Board text: `HK1_S905X3_4BIT_V11`, `2019-11-05`, `NCSD`, `1952`, `A0_`, `HDMI`, `SPDIF`, `UP`, `RJ45`, `USB2.0_update`, `USB3.0`,
`TF_CARD`, `V R T G`, `IR`. Sticker on the back: `5QC2 4+128+2735F C01`.

The reference numbers are this project's own. The real board does not print any.

### Marks on the chips

Makers' logos are left out. The small marks on the memory, eMMC, SoC, Ethernet chip and transformer were drawn for this project
and do not copy any logo. `NCSD` is plain text.

### Serial header `J8`

From left to right, as printed: `V`, `R`, `T`, `G`. R is the box's receive pin, T its transmit pin, and G is ground. The holes are at y = 23.43 and
x = 45.14, 47.68, 50.22 and 52.76. The schematic
puts `V` on the 3.3 V standby supply, which is usual for these boxes but was not measured. Measure it before you connect an adapter, and leave `V` unconnected.

## Schematic: what is known

Each label on the schematic has a source in `docs/connections.csv`. **A cross on a pin means "not established", not "unused".**

| Part of the board | State |
| :-- | :-- |
| HDMI | Complete from the SoC to the connector for the four fast pairs: traces seen, pins from the datasheet |
| SoC and Ethernet chip | RGMII bus named at both ends through the series parts |
| SoC and Wi-Fi module | SDIO bus and power enable named; module pins follow the usual 44-pin layout |
| eMMC and microSD | Data, clock and command named |
| DDR3L | Address, command and clock lines named, one rank assumed. Data lines left open: photos cannot show which chip has which bits |
| Supplies | Rails named at the SoC. Regulator types and pin use not established |
| Audio, S/PDIF, USB, display, IR | Parts and positions only, for the most part |

## Board layers

| Top copper and printing | Bottom copper and printing |
| :-: | :-: |
| ![Bare board, top](docs/images/board-top.png) | ![Bare board, bottom](docs/images/board-bottom.png) |

| Layer | Content | Basis |
| :-- | :-- | :-- |
| Top and bottom | Pads, the visible track bundles, 64 visible vias, ground fill | Seen. Tracks with an unclear end carry no net name |
| Inner 1 | Ground plane | **Estimated** |
| Inner 2 | Empty on purpose | Cannot be seen |

KiCad's checks on these files: the schematic has no errors or warnings, and the board and schematic match. The board has no rule errors, the 465 open links described above, and
446 warnings, from track ends that leave view (178) and silkscreen crowding (268), which the real board has too.

## Sources

- Photos: the issue linked above. They are not copied here.
- S905X3 pins, ball grid and size: Amlogic S905X3 public datasheet, revision 02, as published by Hardkernel.
- RTL8211F pins: Realtek datasheet. Memory pins: DDR3L x4 78-ball standard layout.
- `D9PQL` = MT41K1G4RH-125:E: the maker's marking code.
- Rails, resets, card detect and Wi-Fi enable: Linux device tree `meson-sm1-ac2xx.dtsi`, for boards of this family.

## What would improve it most

The photographed box has 128 GB of storage. Other versions can carry other memory, Wi-Fi modules and codes. With a real board in hand, these help most:

1. Caliper length, width and thickness of the bare board, and the distances between the three mounting holes.
2. Straight-on photos of both sides in even light, and one with the heatsink off.
3. Close-ups of the small power chips `U15` to `U21`, and of the eMMC marking.
4. A meter check, with the power off, from the coils `L1` to `L4` to the large capacitors, to settle the supplies.

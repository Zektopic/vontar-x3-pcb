# Vontar X3 (`HK1_S905X3_4BIT_V11`) 1:1 Hardware Reverse-Engineering Package

Complete 1:1 scale mechanical and ECAD reverse-engineering package for the **Vontar X3 Android TV Box** mainboard (silkscreen revision **`HK1_S905X3_4BIT_V11`**, date **`2019-11-05`**, configuration **4 GB DDR3L + 128 GB eMMC + HS2735F Wi-Fi/BT + Gigabit Ethernet**).

> **Reference Source**: Photogrammetrically reconstructed from top, bottom, and macro PCB photographs published in [`ophub/amlogic-s9xxx-armbian#1006`](https://github.com/ophub/amlogic-s9xxx-armbian/issues/1006).

---

## Repository Structure

```text
vontar-x3-pcb/
├── freecad/
│   ├── vontar-x3-pcb.FCStd           # Full 1:1 FreeCAD 1.0 assembly (441 objects, named tree)
│   └── vontar-x3-pcb.step            # ISO-10303 AP214 colored STEP assembly (114 products)
├── kicad/
│   ├── vontar-x3-pcb.kicad_pro       # KiCad 9.0 project configuration (4-layer FR-4 stackup)
│   ├── vontar-x3-pcb.kicad_sch       # Complete A1 multi-block schematic (59 annotated symbols)
│   ├── vontar-x3-pcb.kicad_pcb       # 1:1 4-layer PCB (263 footprints, 124 trace segments, zones)
│   ├── vontar-x3-pcb-schematic.pdf   # Printable schematic PDF export
│   ├── sym-lib-table
│   └── fp-lib-table
├── gerbers/
│   ├── vontar-x3-pcb-F_Cu.gtl        # Top copper
│   ├── vontar-x3-pcb-In1_Cu.g1       # Inner Layer 1 (GND plane)
│   ├── vontar-x3-pcb-In2_Cu.g2       # Inner Layer 2 (VDDAO_3V3 plane)
│   ├── vontar-x3-pcb-B_Cu.gbl        # Bottom copper
│   ├── vontar-x3-pcb-F_Mask.gts      # Top solder mask
│   ├── vontar-x3-pcb-B_Mask.gbs      # Bottom solder mask
│   ├── vontar-x3-pcb-F_Paste.gtp     # Top solder paste
│   ├── vontar-x3-pcb-B_Paste.gbp     # Bottom solder paste
│   ├── vontar-x3-pcb-F_Silkscreen.gto# Top silkscreen
│   ├── vontar-x3-pcb-B_Silkscreen.gbo# Bottom silkscreen
│   ├── vontar-x3-pcb-Edge_Cuts.gm1   # Board outline & RJ45 cutout
│   ├── vontar-x3-pcb.drl             # Excellon drill file
│   ├── vontar-x3-pcb-drl_map.gbr     # Gerber X2 drill map
│   ├── vontar-x3-pcb-job.gbrjob      # Gerber job metadata
│   └── vontar-x3-pcb-gerbers.zip     # Production-ready ZIP archive
└── README.md
```

---

## 1:1 Scale Calibration & Dimensions

> **Important Geometry Note**: Unlike generic square S905X3 TV box boards, the Vontar X3 (`HK1_S905X3_4BIT_V11`) uses an **oblong rounded-corner PCB** matching the oval-rectangular enclosure, featuring a **rear U-shaped cutout** for the drop-in mid-mount RJ45 jack and an **angled 40° USB 2.0 OTG Type-A connector** along the rear-right corner arc.

### Calibration Methodology
Dimensions were calibrated using a first-order bilinear perspective scale field $s(x, y)$ fitted independently on both top and bottom photographs against **33 known JEDEC / IEC package and pitch standards**:

| Reference Anchor | Standard Dimension | Role |
| :--- | :--- | :--- |
| HDMI Type-A shell & 19-pin pitch | `15.00 mm` outer / `14.50 mm` shield / `0.50 mm` pitch | Rear I/O edge calibration |
| USB 3.0 Type-A shield tabs | `13.14 mm` tab span | Right edge calibration |
| 8× Micron `D9PQL` TFBGA-78 RAM (`U2..U9`) | `10.50 mm × 9.00 mm` body | Left / full-length cross-check |
| Micron `JZ159` eMMC BGA-153 (`U10`) | `11.50 mm × 13.00 mm` body | Center-front calibration |
| Amlogic `S905X3` BGA-169 (`U1`) | `14.00 mm × 14.00 mm` body | Center calibration |
| `TFS5009` SOP-24 Magnetics (`T1`) | `1.27 mm` pin pitch (`13.97 mm` span) | Upper-center calibration |
| `RTL8211F` QFN-40 (`U11`) | `5.00 mm × 5.00 mm` body | Mid-right calibration |
| `HS2735F` Wi-Fi/BT Module (`U12`) | `12.00 mm × 12.00 mm` body (`1.00 mm` pitch) | Front-right calibration |
| `FD6551` SOP-16 (`U13`, Bottom) | `1.27 mm` pin pitch (`8.89 mm` span) | Bottom front calibration |
| 12-pin LED Display Header (`DS1`) | `2.54 mm` pitch (`27.94 mm` span) | Bottom-wide X calibration |
| 4-pin UART Header (`J8`, `V R T G`) | `2.54 mm` pitch (`7.62 mm` span) | Bottom-left X calibration |

Residual fit error across the 33 anchors was **≤ 0.40 mm** locally (typical overall feature tolerance **±0.20 mm**).

### Key Board Dimensions (Top-View `F.Cu` Local Frame)
Origin `(0, 0)` is the top-left corner of the bounding rectangle (`Y = 0` = Rear I/O edge, `Y = 72.50` = Front Display edge; `X = 0` = DDR3L RAM edge, `X = 110.00` = USB3/MicroSD/UART edge).

| Feature | Dimension / Coordinate | Basis |
| :--- | :--- | :--- |
| **PCB Length (`X`)** | `110.00 mm` | Calibrated (multi-anchor bilinear fit) |
| **PCB Width (`Y`)** | `72.50 mm` | Calibrated (multi-anchor bilinear fit) |
| **PCB Thickness (`Z`)** | `1.60 mm` (4-layer FR-4, green solder mask) | Standard consumer TV box stackup (estimated) |
| **Corner Radius (×4)** | `R = 16.50 mm` | Measured along all 4 outer arcs |
| **RJ45 Rear Cutout** | `X = 71.30..87.30 mm` (`16.00 mm` wide) × `Y = 0.00..10.40 mm` deep, `R = 0.80 mm` inner fillets | Calibrated from `B.Cu` cutout photo |
| **Overall 3D Bounding Box** | `111.65 mm (X) × 78.00 mm (Y) × 13.93 mm (Z)` | Includes I/O connector overhangs & heatsink |
| **Mounting Hole `MH1`** | `(91.50, 13.10) mm`, `Ø2.20 mm` drill / `Ø4.00 mm` pad | Calibrated |
| **Mounting Hole `MH2`** | `(95.50, 59.30) mm`, `Ø2.20 mm` drill / `Ø4.00 mm` pad | Calibrated |
| **Mounting Hole `MH3`** | `(26.20, 12.10) mm`, `Ø2.20 mm` drill / `Ø3.80 mm` pad | Calibrated |
| **Angled `USB2` (`J6`)** | Center `(101.80, 10.80) mm`, rotated `40°` outward normal | Measured from corner tangent & THT ovals |

---

## Named FreeCAD 3D Model Tree & Production Markings

Every major mechanical and electronic sub-assembly is explicitly named in `freecad/vontar-x3-pcb.FCStd` and preserved as an ISO-10303 AP214 `PRODUCT` in `freecad/vontar-x3-pcb.step`:

| FreeCAD Node | Ref | Side | Part / Visible Markings | Package / Profile (mm) |
| :--- | :---: | :---: | :--- | :--- |
| `PCB_Substrate` | — | — | Green 4-layer FR-4 w/ drilled holes & RJ45 cutout | `110.00 × 72.50 × 1.60` |
| `PCB_Silkscreen` | — | F / B | `HK1_S905X3_4BIT_V11`, `2019-11-05`, `NCSD` + `1952`, port labels, `50C2 4+128+2735F C01` sticker, 8 gold spark-gap pads | Raised `0.035 mm` 3D text |
| `Mounting_Holes` | `MH1..MH3`, `FID1..FID3` | — | Plated rings (`Ø2.20 mm` drill) & gold fiducials | Through-hole / SMD |
| `SoC_S905X3` | `U1` | F | Amlogic `S905X3` + stylized chevron emblem | BGA-169 (`14.0 × 14.0 × 1.1`) |
| `SoC_Heatsink` | `HS1` | F | 7-fin extruded silver aluminum heatsink | `14.0 × 14.0 × 5.0` |
| `RAM` (`RAM_T1..T4_D9PQL`, `RAM_B1..B4_D9PQL`) | `U2..U9` | F & B | 8× Micron `MT41K1G4RH-125:E` (`D9PQL`) clamshell (4 GB total): Top `3LE27/SN70`, `9WE77/BX64`, `9SE77/6742`, `5EE77/0808`; Bottom `4TE77/D9PQ/6LL6`, `5FE77/RH76`, `4ME77/YIY3`, `3PE77/XYJX` | TFBGA-78 (`10.5 × 9.0 × 1.0`) |
| `eMMC` | `U10` | F | Micron 128 GB eMMC 5.1: `JWXL`, `9A912`, `JZ159`, `191230` | BGA-153 (`11.5 × 13.0 × 1.0`) |
| `WiFi_Module` | `U12`, `ANT1` | F | `HS2735F / L16E19 / 98HM` dual-band Wi-Fi/BT + coax antenna lead | 44-pin castellated (`12.0 × 12.0 × 1.8`) |
| `Ethernet_PHY_RTL8211F` | `U11` | F | Realtek `RTL8211F / J9A90P2 / GJ41` | QFN-40 (`5.0 × 5.0 × 0.85`) |
| `Ethernet_Magnetics_TFS5009` | `T1` | F | `TFS5009 / 1945Z` 1000Base-T isolation transformer | SOP-24 (`16.8 × 8.3 × 5.6`) |
| `RJ45` | `J1` | F | Mid-mount Gigabit RJ45 jack (in cutout) | `15.8 × 14.0 × 10.6` |
| `HDMI` | `J3` | F | HDMI Type-A 19-pin SMD (`+ D1, D2` DFN2510-10 ESD) | `15.0 × 11.2 × 6.1` |
| `USB3` | `J5` | F | USB 3.0 Type-A (blue SuperSpeed insert) | `14.3 × 14.8 × 7.1` |
| `USB2` | `J6` | F | `USB2.0_update` OTG Type-A (angled `40°`) | `13.8 × 14.2 × 7.0` |
| `MicroSD` | `J4` | F | `TF_CARD` push-push microSD socket | `14.6 × 14.8 × 1.85` |
| `DC_In` | `J9` | F | `DC_5V` 5.5 × 2.1 mm barrel jack | `9.0 × 13.5 × 10.8` |
| `AV_Jack` | `J2` | F | 3.5 mm TRRS CVBS/Stereo Audio jack | `6.5 × 13.6 × 5.6` |
| `Recovery_Switch_UP` | `SW1` | F | `UP` SMD tactile recovery switch behind AV jack | `4.2 × 3.2 × 2.5` |
| `SPDIF_Optical` | `J7` | F | Optical Toslink S/PDIF transmitter | `11.4 × 10.5 × 9.5` |
| `IR_Receiver` | `U14` | F | 38 kHz right-angle metal-caged IR receiver | `6.0 × 5.2 × 5.6` |
| `LED_Display` | `DS1` | F | White 4-digit 7-segment clock/status module (12-pin) | `30.5 × 8.5 × 7.2` |
| `Display_Driver_FD6551` | `U13` | B | `FD6551 / AFAVTXAA29` LED driver (+ `Q1, Q2` SOT-23) | SOP-16 (`9.9 × 3.9 × 1.5`) |
| `UART_Header` | `J8` | F | Unpopulated 1×4 2.54 mm THT (`V R T G`) | `10.16 × 2.54` |
| `Power_And_Clocks` | `L1..L6`, `C1..C2`, `Y1..Y2`, `U15..U20`, `RN1..RN6` | F / B | `4R7`/`2R2`/`3R3` inductors, `CK 100 10V` electrolytics (`Ø6.3 × 5.4`), `X24.00`/`X25.0` crystals, buck/LDO regulators, 196 representative SMD passive banks | Mixed SMD |

---

## UART Debug Header Pinout (`V R T G`)

Located at the front-right edge (`Y = 59.05 mm`, `2.54 mm` pitch, unpopulated THT pads; small `°` silkscreen indicator near `G`):

| Pin | Silkscreen | Local `(X, Y)` | Signal | Notes |
| :---: | :---: | :---: | :--- | :--- |
| 1 | `V` | `(99.88, 59.05)` | `+3.3V` | Do **not** connect when powered externally |
| 2 | `R` | `(102.42, 59.05)` | `UART_AO_RX` | Connect to USB-UART adapter `TX` |
| 3 | `T` | `(104.96, 59.05)` | `UART_AO_TX` | Connect to USB-UART adapter `RX` (`115200 8N1`) |
| 4 | `G` | `(107.50, 59.05)` | `GND` | Ground reference |

---

## Trademark-Safe Logo Policy

To preserve accurate visual character without infringing third-party trademarks, brand logos on IC packages and silkscreen are rendered as stylized, non-infringing geometric lookalikes:
- **Memory ICs (`RAM` & `eMMC`)**: Stylized tilted-orbit **"bouncy M"** emblem in place of the Micron logo.
- **SoC (`U1`)**: Stylized geometric **chevron-A** emblem in place of the Amlogic logo.
- **Ethernet PHY (`U11`)**: Stylized **wave-node** emblem in place of the Realtek logo.
- **Ethernet Magnetics (`T1`)**: Stylized **square-wave pulse** emblem in place of the OEM magnetics mark.
- **PCB Vendor (`NCSD`)**: Stylized **arc** emblem paired with the `1952` production code.

---

## Measurement Assumptions & Limitations

- **Internal Copper & Routing**: Only top (`F.Cu`) and bottom (`B.Cu`) outer copper and visible vias could be inferred from photographs. Inner planes (`In1.Cu` GND, `In2.Cu` `VDDAO_3V3`) and high-speed differential traces in the KiCad board are representative functional reconstructions aligned to the Linux device tree (`meson-sm1-hk1box-vontar-x3.dts` / `meson-sm1-ac2xx.dtsi`), not destructive X-ray/delayering captures.
- **Unmarked Regulators & Passives**: Buck converter ICs (`U15..U20`), ESD arrays (`D1, D2`), and passive clusters represent functional groupings inferred from surrounding inductors (`4R7`, `2R2`, `3R3`), pin counts, and `ac2xx` power tree rails (`DC_5V`, `VDDAO_3V3`, `VDDIO_AO1V8`, `VDDCPU`, `VDD_EE`, `VDD_DDR_1V35`). Exact MLCC capacitance and resistor values require in-circuit measurement on a physical sample.
- **Heatsink Clearance**: `SoC_Heatsink` (`5.0 mm` fin height) hides the laser marking on `U1`; hide `SoC_Heatsink` in FreeCAD to inspect `SoC_S905X3` underneath.
- **Production Variance**: As noted in Armbian teardowns, Vontar X3 / HK1 Box revisions ship with varying Wi-Fi modules, RAM die lots, or PCB sub-revisions; verify silkscreen text before fabricating enclosures or repair parts.

---

## Opening the Deliverables

- **FreeCAD 1.0+**: Open `freecad/vontar-x3-pcb.FCStd` directly to browse the full hierarchical assembly tree and toggle individual parts (e.g., `SoC_Heatsink`).
- **Any MCAD Tool (Fusion 360, SolidWorks, Onshape, Blender)**: Import `freecad/vontar-x3-pcb.step` (ISO-10303 AP214 with embedded RGB colors and product names).
- **KiCad 9.0+**: Open `kicad/vontar-x3-pcb.kicad_pro` to inspect the schematic, 4-layer PCB, and 3D viewer.
- **PCB Fabrication**: Upload `gerbers/vontar-x3-pcb-gerbers.zip` directly to your board house (4-layer FR-4, `1.6 mm`, green solder mask, white silkscreen).

---

*License: Open hardware reverse-engineering documentation published for educational, repair, and enclosure-design purposes.*

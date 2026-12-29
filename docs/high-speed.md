# Fast lines and supplies: goals and results

Everything here is **calculated from the finished board file**. Nothing was simulated with a field solver and nothing was built or measured.
Delay uses 5.95 ps/mm on the outer layers and 6.92 ps/mm on the inner layers, and 7 ps/mm through vias.
Delay inside the chip packages is not published for the S905X3, so it is left out.

KiCad checks lengths in millimetres, not delay. `kicad/vontar-x3-pcb.kicad_dru` therefore holds the finished length of each of the 159 lines
plus or minus 0.25 mm. A later edit that breaks the matching shows up as an error.

## Stack-up and track widths

JLCPCB `JLC06161H-3313F`, 1.55 mm, 1 oz outside and 0.5 oz inside, read on 29 December 2026.

| Layer | Use | Copper (mm) | Below it |
| :-- | :-- | :-- | :-- |
| L1 | parts, fast lines, ground | 0.035 | prepreg 3313, 0.0994 |
| L2 | ground, unbroken apart from via holes | 0.0152 | core 0.15 |
| L3 | lines, memory supply, ground | 0.0152 | prepreg, core, prepreg: 0.92 |
| L4 | supplies, memory address lines | 0.0152 | core 0.15 |
| L5 | ground, unbroken apart from via holes | 0.0152 | prepreg 3313, 0.0994 |
| L6 | parts, fast lines, ground | 0.035 | |

| Lines | Layer | Width / gap (mm) | Calculated impedance |
| :-- | :-- | :-- | :-- |
| Single lines, memory data | L1, L6 | 0.15 | about 50 ohm |
| Memory address, command | L3, L4 | 0.13 | about 60 ohm |
| Memory clock | L3 | 0.13 / 0.24 | about 101 ohm |
| Memory strobes, HDMI, Ethernet to the transformer | L1, L6 | 0.12 / 0.20 | about 100 ohm |
| USB 3.0 and USB 2.0 | L3 | 0.15 / 0.20 | about 93 ohm (goal 90) |
| Ethernet from the transformer to the jack | L1 | 0.15 / 0.15 | above 100 ohm for about 7 mm: no plane may run under the isolated side |

Order with controlled impedance (JLCPCB holds ±10 %).

## Matching

| Group | Goal | Result | Met |
| :-- | :-- | :-- | :-- |
| RGMII TX | within 10 ps | 0.9 ps apart, 294 to 295 ps | yes |
| RGMII RX | within 10 ps | 0.9 ps apart, 297 to 298 ps | yes |
| microSD | within 20 ps | 0.6 ps apart, 508 to 508 ps | yes |
| Wi-Fi SDIO | within 20 ps | 0.5 ps apart, 357 to 357 ps | yes |
| eMMC | within 100 ps (HS200 trains its sampling point) | 66.6 ps apart, 52 to 118 ps | yes |
| HDMI, inside a pair | within 2 ps | 0.6 ps | yes |
| HDMI, between pairs | within 50 ps | 21 ps | yes |
| USB3 TX | within 2 ps | 0.5 ps | yes |
| USB3 RX | within 2 ps | 0.4 ps | yes |
| USB3 D | within 2 ps | 0.1 ps | yes |
| USB2 D | within 2 ps | 0.6 ps | yes |
| Ethernet, chip to transformer | within 5 ps | 0.9 ps worst pair | yes |
| Ethernet, transformer to jack | within 5 ps | three pairs 0.9 ps, one pair 21 ps | **no**: contacts 3 and 6 of the jack lie apart |
| Memory data to its strobe | within 5 ps | 1.1 ps worst line | yes |
| Memory data mask to its strobe | within 15 ps | 11 ps worst (each mask line feeds two chips) | yes |
| Memory strobe, inside a pair | within 5 ps | 2.4 ps | yes |
| Memory address to clock, average over the eight chips | within 10 ps | 4.5 ps | yes |
| Memory address to clock, at each chip | within 10 ps (TI asks for about 0.5 mm, ST for 1 mm) | up to 41 ps (CKE at U8) | **no**, see below |

### What the memory result means

The eight chips sit in four top and bottom pairs, as on the photographed board. The address lines run down between the four pairs and split half way
(a T shape), so each line arrives a little early at some chips and a little late at others. At 1600 MT/s the clock period is 1250 ps and an
address has half of it, 625 ps, before the clock edge. A 41 ps error takes about 7 % of that. It should work at 1600, but this is a calculation without crosstalk, ringing or
package delay. The usual fix is a chain layout (fly-by) from chip to chip. That needs the memory chips in another place, so the board would no longer match the photos.

**The larger risk is the strobes.** The S905X3 has one strobe pair for each eight data lines, and these memory chips are four bits wide, so a top chip and the
bottom chip behind it share one strobe pair. The photos show eight four-bit chips, so the real box must do this too, but both chips drive the shared strobe during a read.
It depends on the two chips switching at nearly the same moment. No public document from Amlogic or Micron covers this. Four eight-bit chips would remove the risk.

## Supplies

Voltage lost in the copper, from a 0.1 mm resistor grid of the finished tracks, planes and vias at 20 °C. The currents are our assumptions for heavy use.

| Supply | Current | Largest loss | Busiest via |
| :-- | :-- | :-- | :-- |
| Processor cores, 0.69 to 1.05 V | 4.0 A | 38.4 mV | 0.51 A |
| Processor logic, 0.69 to 0.89 V | 2.5 A | 14.4 mV | 0.62 A |
| Memory, 1.35 V | 2.1 A | 6.3 mV | 0.28 A |
| Memory termination, 0.67 V | 0.5 A | 6.0 mV | 0.5 A |
| 5 V input | 4.6 A | 27.4 mV | 1.0 A |
| 5 V for USB | 1.4 A | 31.7 mV | 0.5 A |
| 3.3 V | 1.65 A | 11.4 mV | 0.6 A |
| 1.8 V | 0.3 A | 7.4 mV | 0.3 A |
| eMMC 1.8 V | 0.2 A | 1.3 mV | 0.2 A |

The processor supply loses 38 mV at 4 A, about 4 % of 0.95 V, because the regulator sits 17 mm away, as on the photographed board. The software voltage table for the cores should be
raised by about 30 mV, or the regulator should sense the voltage at the processor.

Power-up order: the logic supply first, then 3.3 V a little later, then 1.8 V and the memory supply from the 3.3 V, then the cores when the processor asks for them. Reset is released by the supervisor `Q4`.

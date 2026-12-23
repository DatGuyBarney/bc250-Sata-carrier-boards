# BC250 SATA Adapter - Pinouts of Everything

All pinouts in one place. Pictures: `images/pinout_*.png`. Pin numbers of the SATA connector are in Fig 1 below.

## 1. Where the wires go on the BC250

| Cap | Pad 2 position (X, Y mm in the board file) | Pad 1 Y (mm) | Pad 2 net | Signal | SATA pin |
|---|---|---|---|---|---|
| M2SC49 | 40.35, 120.28 | 119.29 | SW_SATA_GPP_RXN3 | RX- | 5 |
| M2SC48 | 39.44, 120.28 | 119.29 | SW_SATA_GPP_RXP3 | RX+ | 6 |
| M2SC42 | 38.50, 120.28 | 119.29 | GND (pad 1 = +3.3V_RUN) | GND | 1, 4, 7 |
| M2SC47 | 37.58, 120.28 | 119.29 | SW_SATA_GPP_TXP3 | TX+ | 2 |
| M2SC46 | 36.62, 120.28 | 119.29 | SW_SATA_GPP_TXN3 | TX- | 3 |
| M2SC26 | 35.36, 120.20 | 119.21 | GND (pad 1 = +3.3V_RUN) | GND | 1, 4, 7 |
| U3C13 | pad 1: 27.42, 102.15 | | +5V_DUAL | 5V | P7-P9 |
| U3C13 | pad 2: 27.42, 98.81 | | GND | GND | GND pins |

The x and y are from a 3d board file provided in the discord. 

- **Pad 2 is the outer pad** (away from the M2U2 mux). Pad 1 of each data cap goes to the mux. Always solder to pad 2.

- Photos: `fig02_tap_caps_named.png` (caps) and `fig04_u3c13_power_photo.png` (U3C13).

![Tap points](images/fig02_tap_caps_named.png)

## 2. SATA connector J2 (22 pins, all boards)

Pin 1 is at the west (left) end seen from the top of the board; the opening faces the bottom edge.

![SATA pinout](images/pinout_1_sata_j2.png)

| Pin | Function | Connected to |
|---|---|---|
| 1 | GND | ground |
| 2 | A+ (TX+) | M2SC47 |
| 3 | A- (TX-) | M2SC46 |
| 4 | GND | ground |
| 5 | B- (RX-) | M2SC49 |
| 6 | B+ (RX+) | M2SC48 |
| 7 | GND | ground |
| P1-P3 | 3.3 V | not connected |
| P4-P6 | GND | ground |
| P7-P9 | 5 V | 5V (through F1) |
| P10 | GND | ground |
| P11 | spin-up control | not connected |
| P12 | GND | ground |
| P13-P15 | 12 V | 12V pad / J1 pin 8 |

## 3. Wire-pad board (01): wire pads, west to east

![Wire pads](images/pinout_5_wire_pads.png)

| Pad | Goes to |
|---|---|
| GND | M2SC42 pad 2 |
| TX+ | M2SC47 pad 2 |
| TX- | M2SC46 pad 2 |
| RX- | M2SC49 pad 2 |
| RX+ | M2SC48 pad 2 |
| GND | M2SC26 pad 2 |
| GND | U3C13 pad 2 |
| 5V | U3C13 pad 1 |
| 12V | 12 V point (section 7) |

## 4. PCIe-connector board (02): header J1 on the board

![PCIe header](images/pinout_2_pcie_header.png)

| J1 pin | Position on the board (top view) | Signal |
|---|---|---|
| 1 | north row, east end | RX+ |
| 2 | north row | RX- |
| 3 | north row | TX+ |
| 4 | north row, west end | TX- |
| 5 | south row, east end | 5V |
| 6 | south row | GND |
| 7 | south row | GND |
| 8 | south row, west end | 12V (was a ground) |

The plug comes in from the top (north) edge. This is **not** a PC power-supply pinout. A PSU cable has 12 V on pins 1-3: do not plug this board into one.

## 5. PCIe cable soldered to the BC250 (02)

![Cable to BC250](images/pinout_3_pcie_cable_to_bc250.png)

| Plug pin | Signal | BC250 point |
|---|---|---|
| 1 | RX+ | M2SC48 pad 2 |
| 2 | RX- | M2SC49 pad 2 |
| 3 | TX+ | M2SC47 pad 2 |
| 4 | TX- | M2SC46 pad 2 |
| 5 | 5V | U3C13 pad 1 |
| 6 | GND | M2SC42 pad 2 |
| 7 | GND | U3C13 pad 2 |
| 8 | 12V | 12 V point (section 7) |

## 6. Ribbon: J3 and flex fingers (03 and 04), west to east

![Ribbon](images/pinout_4_ribbon_j3.png)

| J3 pin / finger | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Signal | RX- | RX+ | GND | TX+ | TX- | GND | 5V | 5V | GND |
| BC250 | M2SC49 | M2SC48 | M2SC42 | M2SC47 | M2SC46 | M2SC26 | U3C13 p1 | U3C13 p1 | U3C13 p2 |

12 V: not on the ribbon. The MK2 board has a "+12V" solder pad (2.4 x 2.4 mm, top side, east edge).

## 7. Where to get 12 V (not near the tap area)

| Point | Net | Notes |
|---|---|---|
| BC250 12 V power input connectors (J1000 pins 1, 3, 5; J2000 pins 2, 3, 4; J2001 pins 1, 2, 3) | +12VA | The main 12 V input. Best choice for a drive. A spliced wire from the same PSU lead is also fine. |
| CPU_FAN1 pin 2 (fan header; board-file position 290.3, 12.1 mm) | +12V | Easy to reach, but far from the tap area, and built for a fan, so use it for light loads. |

Drive current for reference: a 2.5 inch SSD uses almost no 12 V; a 3.5 inch hard drive needs up to about 2 A at spin-up.



# BC250 SATA Adapter

This project started in the bc250 unofficial discord. Thank you to lean.png on discord for making a thread and posting all the pinout info for the caps. You the goat bruh. 

Add a SATA port to a BC-250 by tapping its third SATA lane. This repo has four hardware variants (For now) with Gerbers, pinouts, and assembly notes for each. I hope yall enjoy!

**assembly instructions not done yet, expect broken links**

## Pick a Version
Choose whatever you want to use

| Version | What it is | Best for | Size |
|---|---|---|---|
| [01 Wire-pad board](#01-wire-pad-board) | 1-layer board, SATA connector plus solder pads | Simplest: hand-soldered wires from the BC250 to the pads | 41.4 x 20.5 mm |
| [02 PCIe-connector board (MK1)](#02-pcie-connector-board-mk1) | 2-layer board with a PCIe 8-pin header | Removable pigtail cable between the BC250 and the board | 41.4 x 29.0 mm |
| [03 Ribbon carrier board (MK2)](#03-ribbon-carrier-board-mk2) + [04 Flex ribbon](#04-flex-ribbon-rev-c) | 2-layer board with a 9-pin ZIF ribbon connector, plus the flex ribbon that goes with it | Cleanest install: the ribbon bends round the M.2 slot to the back of the board | 41.4 x 24.0 mm, ribbon about 31.3 x 78 mm |

## Where the wires go duhhh
All versions take the same signals from the same places. The tap caps sit between the SoC and the M2U2 mux chip, so soldering to the **outer pad (pad 2)** connects to the SoC side of each lane.

| BC250 cap | Pad | Signal | SATA pin |
|---|---|---|---|
| M2SC49 | pad 2 (outer) | RX- (SW_SATA_GPP_RXN3) | 5 (B-) |
| M2SC48 | pad 2 (outer) | RX+ | 6 (B+) |
| M2SC47 | pad 2 (outer) | TX+ | 2 (A+) |
| M2SC46 | pad 2 (outer) | TX- | 3 (A-) |
| M2SC42 | pad 2 (outer) | GND | 1, 4, 7 |
| M2SC26 | pad 2 (outer) | GND (optional extra) | 1, 4, 7 |
| U3C13 | pad 1 | 5 V (5V_DUAL) | 5 V pins |
| U3C13 | pad 2 | GND | GND |

M2SC42 and M2SC26 have +3.3V_RUN on pad 1; they are used only as ground points. The caps are 0402 (about 1.0 x 0.5 mm).

![Tap location](BC250-SATA-Adapter/docs/images/fig01_tap_location.png)


![Tap caps named](BC250-SATA-Adapter/docs/images/fig02_tap_caps_named.png)


![U3C13 power cap](BC250-SATA-Adapter/docs/images/fig04_u3c13_power_photo.png)

## SATA connector pinout (all boards)
Connector J2 is a Molex 0470184002 (22-pin right-angle SMT). Pin 1 is at the west end seen from the top of the board; the opening faces the bottom edge.

![SATA J2 pinout](BC250-SATA-Adapter/docs/images/pinout_1_sata_j2.png)

| Pin | Function | Connected to |
|---|---|---|
| 1, 4, 7 | GND | ground |
| 2 | A+ (TX+) | M2SC47 |
| 3 | A- (TX-) | M2SC46 |
| 5 | B- (RX-) | M2SC49 |
| 6 | B+ (RX+) | M2SC48 |
| P1-P3 | 3.3 V | not connected |
| P4-P6, P10, P12 | GND | ground |
| P7-P9 | 5 V | 5V through F1 |
| P11 | spin-up control | not connected |
| P13-P15 | 12 V | 12V pad / MK1 header pin 8 |

The RX and TX pairs cross over on the PCB, so the wires and the ribbon never have to cross.

## Power: 5 V and 12v
- **5 V** comes from U3C13 (5V_DUAL rail). Each board has a 1.5 A PTC fuse (F1), a 22 uF capacitor (C1) and a 100 nF capacitor (C2) on the 5 V line.
- **12 V** feeds SATA pins P13-P15. Every board has an input for it (wire pad, header pin 8, or a 2.4 x 2.4 mm pad). There is no 12 V point near the tap caps; you run a wire from one of the points below. Confirm with a multimeter first!!!

  | Point | Net |
  |---|---|
  | BC250 12 V power input connectors (J1000 pins 1, 3, 5; J2000 pins 2, 3, 4; J2001 pins 1, 2, 3) | +12VA |
  | CPU_FAN1 pin 2 (fan header, far east of the board; light loads only) | +12V |

  A 2.5 inch SSD uses almost no 12 V. A 3.5 inch hard drive needs up to about 2 A at spin-up. I have not tested with a 3.5in or bigger drive. I do not know if the amperage will be ok on the board, but fuck it we ball. 


---

## 01 Wire-pad board
![Wire-pad board](BC250-SATA-Adapter/docs/images/wire_board_labeled.png)

**This is is:** a 1-layer, 41.4 x 20.5 mm board with the SATA connector (J2), the 5 V fuse and capacitors, and a row of wire pads. 12 V has its own round wire pad.
This is the easiest board to use, and it is not difficult to set up. 

**Files:** [`boards/01-Wire-Pad-Board`](boards/01-Wire-Pad-Board) ([Gerbers](boards/01-Wire-Pad-Board/gerbers), [assembly guide](BC250-SATA-Adapter/docs/01-Wire-Pad-Board-ASSEMBLY.md))

### Pinout: wire pads, west to east
![Wire pads](BC250-SATA-Adapter/docs/images/pinout_5_wire_pads.png)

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
| 12V | 12 V point (see [Power](BC250-SATA-Adapter/docs/images/bc250microfit12v2.jpg) and [Power](BC250-SATA-Adapter/docs/images/Bc250microfit12.jpg)) |

### BOM (per board)
| Ref | Qty | Description | Part number | Package | Notes |
|---|---|---|---|---|---|
| J2 | 1 | SATA 22-pin receptacle, right-angle SMT | Molex 0470184002 (47018-4002) | SMT, 1.27 mm pitch, 40.4 mm wide | Digi-Key WM6293CT-ND (cut tape). |
| F1 | 1 | Fuse / jumper in the 5 V path | Bourns MF-NSMF150-2 (PTC, 6 V, 1.5 A hold) | 1206 | Or fit a 0 ohm 1206 jumper. Alternates: Bourns MF-NSML150/6-2, Littelfuse NANOSMDC150F-2. |
| C1 | 1 | Bulk capacitor 22 uF 16 V X5R | Samsung CL21A226MOQNNNE | 0805 | Also CL21A226KOQNNNE (+/-10%). |
| C2 | 1 | Decoupling capacitor 100 nF 16 V X7R | Samsung CL05B104KO5NNNC | 0402 |  |
 Details in the [assembly guide](BC250-SATA-Adapter/docs/01-Wire-Pad-Board-ASSEMBLY.md).

<details><summary>Board order spec</summary>

| Item | Value |
|---|---|
| Layers / thickness | 1 layer, 1.6 mm FR4 |
| Size | 41.4 x 20.5 mm (rounded corners) |
| Copper / finish | 1 oz, ENIG or HASL. Smallest feature: 0.3 mm traces, 0.3 mm clearance |
| Holes | All non-plated (NPTH): wire holes 0.9 mm (signal/GND) and 1.1 mm (5V and 12V), SATA locator 1.6 mm x2, retention 0.95 mm x4 |
| Stencil | Top paste file included (F_Paste) for J2, F1, C1, C2 |
| Gerber files | gerbers/ folder: F_Cu, F_Mask, F_Paste, F_Silkscreen, Edge_Cuts, NPTH.drl |

</details>

---

## 02 PCIe-connector board (MK1)
![MK1 top](BC250-SATA-Adapter/docs/images/mk1_board_top_labeled.png)


![MK1 bottom](BC250-SATA-Adapter/docs/images/mk1_board_bottom_labeled.png)

**This is:** "BC250 PCISATA MK1". A 2-layer, 41.4 x 29.0 mm board with the SATA connector (J2) on top and a right-angle PCIe 8-pin header (J1) on the bottom. Two M3 mounting holes.
This is what I am using. It just makes sense to me. I can unplug and replug, and I didnt have to worry about bending or breaking a ribbon cable. 

**Files:** [`boards/02-PCIe-Connector-Board-MK1`](boards/02-PCIe-Connector-Board-MK1) ([Gerbers](boards/02-PCIe-Connector-Board-MK1/gerbers), [assembly guide](BC250-SATA-Adapter/docs/02-PCIe-Connector-Board-MK1-ASSEMBLY.md))

> **Warning:** this is **not** a PC power-supply pinout. A PSU cable has 12 V on pins 1-3. Do not plug this board into a PSU cable.

### Pinout: J1 PCIe 8-pin header on the board
![J1 header](BC250-SATA-Adapter/docs/images/pinout_2_pcie_header.png)

| J1 pin | Position (board top view) | Signal |
|---|---|---|
| 1 | north row, east end | RX+ |
| 2 | north row | RX- |
| 3 | north row | TX+ |
| 4 | north row, west end | TX- |
| 5 | south row, east end | 5V |
| 6 | south row | GND |
| 7 | south row | GND |
| 8 | south row, west end | 12V |

The plug comes in from the top (north) edge. Follow the silkscreen names on the board and check continuity with a meter: the plug numbering was worked out from the board geometry and a pinout diagram, not from a part drawing, so it could be off slightly, but its aight ig. 

### Pinout: pigtail cable soldered to the BC250
![Pigtail to BC250](BC250-SATA-Adapter/docs/images/pinout_3_pcie_cable_to_bc250.png)

| Plug pin | Signal | BC250 point |
|---|---|---|
| 1 | RX+ | M2SC48 pad 2 |
| 2 | RX- | M2SC49 pad 2 |
| 3 | TX+ | M2SC47 pad 2 |
| 4 | TX- | M2SC46 pad 2 |
| 5 | 5V | U3C13 pad 1 |
| 6 | GND | M2SC42 pad 2 |
| 7 | GND | U3C13 pad 2 |
| 8 | 12V | 12 V point (see [Power](#power-5-v-12-v-33-v)) |

M2SC26 is an optional extra ground: jumper it to M2SC42.

### BOM (per board)
| Ref | Qty | Description | Part number | Package | Notes |
|---|---|---|---|---|---|
| J2 | 1 | SATA 22-pin receptacle, right-angle SMT | Molex 0470184002 (47018-4002) | SMT, 1.27 mm pitch, 40.4 mm wide | Digi-Key WM6293CT-ND (cut tape).
| J1 | 1 | PCIe 8-pin male header, 90 degree (2x4, 4.2 mm pitch) | Generic 90-degree 8-pin PCIe male header (see Fig 8) | Through-hole, 1.8 mm holes, rows 5.5 mm apart | Closest Molex: Mini-Fit Jr 39-30-1080 (5569-08A2). It has a snap-in peg and the board has no peg holes, so use the generic part. |
| F1 | 1 | Fuse / jumper in the 5 V path | Bourns MF-NSMF150-2 (PTC, 6 V, 1.5 A hold) | 1206 | Or fit a 0 ohm 1206 jumper. Alternates: Bourns MF-NSML150/6-2, Littelfuse NANOSMDC150F-2. |
| C1 | 1 | Bulk capacitor 22 uF 16 V X5R | Samsung CL21A226MOQNNNE | 0805 | Also CL21A226KOQNNNE (+/-10%). |
| C2 | 1 | Decoupling capacitor 100 nF 16 V X7R | Samsung CL05B104KO5NNNC | 0402 |  |

Plug-side parts for the pigtail (PCIe 8-pin housing, crimp pins, wire) are covered in the [assembly guide](BC250-SATA-Adapter/docs/02-PCIe-Connector-Board-MK1-ASSEMBLY.md).

<details><summary>Board order spec</summary>

| Item | Value |
|---|---|
| Layers / thickness | 2 layers, 1.6 mm FR4 |
| Size | 41.4 x 29.0 mm (rounded corners) |
| Copper / finish | 1 oz, ENIG or HASL |
| Holes | PTH: J1 header 1.8 mm, vias 0.3 mm. NPTH: 2 M3 mounting holes 3.2 mm, SATA locator 1.6 mm x2, retention 0.95 mm x4 |
| Stencil | Top paste file included |
| Gerber files | gerbers/ folder: F_Cu, B_Cu, F_Mask, B_Mask, F_Paste, F/B_Silkscreen, Edge_Cuts, PTH.drl, NPTH.drl |

</details>

---

## 03 Ribbon carrier board (MK2)

**I have not ordered any ribbons due to cost, so I have not been able to test the ribbons or ribbon carrier board**

![MK2 top](BC250-SATA-Adapter/docs/images/mk2_board_top_labeled.png)


![MK2 bottom](BC250-SATA-Adapter/docs/images/mk2_board_bottom_labeled.png)

**This is:** "BC250 PCISATA MK2". A 2-layer, 41.4 x 24.0 mm board with the SATA connector (J2) on top and a 9-pin, 1.00 mm ZIF ribbon connector (J3) on the bottom. It has a 2.4 x 2.4 mm "+12V" solder pad on the top side, east edge.
This is the carrier for the [flex ribbon](#04-flex-ribbon-rev-c). The ribbon brings the tapped data lines, 5 V and ground to J3 and the board passes them on to the SATA connector.

**Files:** [`boards/03-Ribbon-Carrier-Board-MK2`](boards/03-Ribbon-Carrier-Board-MK2) ([Gerbers](boards/03-Ribbon-Carrier-Board-MK2/gerbers), [assembly guide](BC250-SATA-Adapter/docs/03-Ribbon-Carrier-Board-MK2-ASSEMBLY.md))

### Pinout: J3 ribbon connector, west to east (board top view)
![J3 pinout](BC250-SATA-Adapter/docs/images/pinout_4_ribbon_j3.png)

| J3 pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Signal | RX- | RX+ | GND | TX+ | TX- | GND | 5V | 5V | GND |
| BC250 | M2SC49 | M2SC48 | M2SC42 | M2SC47 | M2SC46 | M2SC26 | U3C13 p1 | U3C13 p1 | U3C13 p2 |

12 V is not on the ribbon. Solder a wire from a 12 V point to the "+12V" pad on the board.

### BOM (per board)
| Ref | Qty | Description | Part number | Package | Notes |
|---|---|---|---|---|---|
| J2 | 1 | SATA 22-pin receptacle, right-angle SMT | Molex 0470184002 (47018-4002) | SMT, 1.27 mm pitch, 40.4 mm wide | Digi-Key WM6293CT-ND (cut tape).
| J3 | 1 | FFC/FPC connector, 9 position, 1.00 mm pitch, bottom contact, flip lock | Molex 2005280090 (200528-0090) | SMT right-angle, 1.90 mm mated height, for 0.30 mm flex | Digi-Key 900-2005280090CT-ND |
| F1 | 1 | Fuse / jumper in the 5 V path | Bourns MF-NSMF150-2 (PTC, 6 V, 1.5 A hold) | 1206 | Or fit a 0 ohm 1206 jumper. Alternates: Bourns MF-NSML150/6-2, Littelfuse NANOSMDC150F-2. |
| C1 | 1 | Bulk capacitor 22 uF 16 V X5R | Samsung CL21A226MOQNNNE | 0805 | Also CL21A226KOQNNNE (+/-10%). |
| C2 | 1 | Decoupling capacitor 100 nF 16 V X7R | Samsung CL05B104KO5NNNC | 0402 |  |

<details><summary>Board order spec</summary>

| Item | Value |
|---|---|
| Layers / thickness | 2 layers, 1.6 mm FR4 |
| Size | 41.4 x 24.0 mm (rounded corners) |
| Copper / finish | 1 oz, ENIG (recommended for the 0.4 mm connector pads) or HASL |
| Holes | PTH: vias 0.3 mm. NPTH: 2 M3 mounting holes 3.2 mm, SATA locator 1.6 mm x2, retention 0.95 mm x4 |
| Stencil | Top AND bottom paste files included (J3 is on the bottom) |
| Extra | +12V pad: 2.4 x 2.4 mm SMD pad on the top side, east edge |
| Gerber files | gerbers/ folder: F_Cu, B_Cu, F/B_Mask, F/B_Paste, F/B_Silkscreen, Edge_Cuts, PTH.drl, NPTH.drl |

</details>

---

## 04 Flex ribbon (REV C)
![Flex overview](BC250-SATA-Adapter/docs/images/flex_overview_labeled.png)


![Flex tap end](BC250-SATA-Adapter/docs/images/flex_tap_end_labeled.png)


![Flex fingers](BC250-SATA-Adapter/docs/images/flex_fingers_labeled.png)

**This is:** a 9-conductor, 2-layer flexible PCB (about 31.3 x 78 mm). One end has solder pads for the BC250 tap caps and the power cap; the other end has gold fingers for J3 on the MK2 board.

**What it do:** connects the BC250 tap points to the MK2 board. It follows a route that goes round the M.2 slot and bends to the back of the BC250. The shape follows a route drawn on a BC250 photo. I drew it using the pen on my s24 ultra at work and was too lazy to make a better one, sorry!

![Ribbon route](BC250-SATA-Adapter/docs/images/fig06_ribbon_route_photo.png)

**Files:** [`boards/04-Flex-Ribbon-REV-C`](boards/04-Flex-Ribbon-REV-C) ([Gerbers](boards/04-Flex-Ribbon-REV-C/gerbers), [assembly guide](BC250-SATA-Adapter/docs/04-Flex-Ribbon-REV-C-ASSEMBLY.md))

### Pinout: finger end to BC250 (west to east, same order as J3)
| Finger | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Signal | RX- | RX+ | GND | TX+ | TX- | GND | 5V | 5V | GND |
| BC250 solder pad | M2SC49 | M2SC48 | M2SC42 | M2SC47 | M2SC46 | M2SC26 | U3C13 p1 | U3C13 p1 | U3C13 p2 |

![Ribbon pinout](BC250-SATA-Adapter/docs/images/pinout_4_ribbon_j3.png)


Order spec (PCBWay-style flex form):

| Item | Value |
|---|---|
| Type | Flexible PCB (polyimide), 2 layers |
| Size | 31.3 x 78.0 mm bounding box (irregular outline - use the Edge_Cuts file) |
| Quantity | 5 |
| Flex thickness | Order the 2-layer 50 um dielectric option if offered (about 0.19 mm). Confirm the available thickness with the fab - the 100 ohm impedance estimate assumes a 50 um core |
| Copper | 0.5 oz (18 um) finished copper |
| Coverlay | Yellow coverlay; openings per the F/B Coverlay files (pads and the finger window) |
| Surface finish | ENIG (the fingers are gold-plated contacts) |
| Stiffener | BOTTOM-side polyimide stiffener under the fingers, about 11 x 9.5 mm (B_Stiffener file). Target thickness of the finger area: 0.30 mm +/-0.05 mm. About 0.15 mm PI on a 0.19 mm flex - confirm with the fab calculator |
| Min track / space | 0.075 mm / 0.10 mm (0.06 mm minimum option is enough) |
| Min hole | 0.25 mm plated (vias, pad holes), 3.4 mm unplated (screw clearance) |
| E-test | 100% |
| Note for the fab | Stiffener: bottom-side PI, area per the B_Stiffener Gerber (finger end, about 11 x 9.5 mm). Fingers are on the top layer. Finished thickness at the fingers must be 0.30 mm +/-0.05 mm. |

**I have not ordered any ribbons due to cost, so I have not been able to test the ribbons or ribbon carrier board**


## Check that the SATA drive is working

After wiring the adapter, plug in a SATA SSD, boot Linux and run this in a terminal:

```
sudo dmesg | grep -i "SATA Link"
```

![SATA link check](BC250-SATA-Adapter/docs/images/Examplecheckcommand.png)

A working adapter prints a line like this:

```
ata1: SATA link up 6.0 Gbps (SStatus 133 SControl 300)
```

- **`SATA link up 6.0 Gbps`**: the BC250 found the drive and the link trained at full SATA III speed.
- **`SStatus 133`**: a device is present, the link is established at 6 Gbps (generation 3), and it is active.
- **No output**: no drive was detected. Check the drive's power, the wires to the tap caps (outer pad, pad 2), the RX and TX wires not being swapped, and that no SATA drive is in the M.2 slot at the same time.
> **Note:** The tapped lane may be the same SATA lane the M.2 slot uses. A SATA-mode M.2 SSD in the slot at the same time as a drive on this adapter is untested and may not work. NVMe drives and PCIe cards (such as ASM1166 SATA cards) use PCIe lanes and are not affected.
- **A lower speed (1.5 or 3.0 Gbps)**: the link works but came up at a lower speed. Shorten or re-solder the data wires and check the grounds. It could also just be a slower sata ssd. 

To confirm the drive itself is visible, run:

```
lsblk -d -o NAME,TRAN,MODEL,SIZE
```

The adapter's drive shows `sata` in the `TRAN` column.

The second command in the picture checks the NVMe drive in the M.2 slot, not the SATA drive:

```
sudo lspci -d ::0108 -vv | grep -E "LnkCap:|LnkSta:"
```

PCI class `0108` is an NVMe controller. In the example, the drive can do PCIe 16 GT/s x4 (`LnkCap`), but the slot runs it at 5 GT/s x2 (`LnkSta`), marked "downgraded". That is the slot's limit and is normal on the BC250. It shows an NVMe drive and the SATA adapter working at the same time.


---

## Tips over all
- Use a fine iron tip and flux. Solder to the **outer** pad of each tap cap, with short heat. The caps are tiny.
- Keep data wires short, and keep each pair (RX+/RX-, TX+/TX-) the same length.
- Before first power-up, check with a meter that 5 V is not shorted to GND at the SATA connector and that the 5 V wire goes to U3C13 pad 1.
- Test with a 2.5 inch SSD first. A 3.5 inch drive needs 12 V and a large spin-up current; the 5V_DUAL current limit is not known and F1 holds only 1.5 A.
- Make sure your ssd is formatted afterward. Saw someone do the whole thing correctly and their ssd wouldnt show up in dolphin because it was not formatted. 

## Known limitations
- No fab DRC, KiCad import or signal-integrity simulation has been run. The flex differential impedance (about 100 ohm) is a hand estimate.
- J2 and J3 footprints were built from the connector STEP model and the KiCad library, not the Molex drawings, which I couldnt find a good one. 
- BC250 cap pad sizes are assumed 0402 sizes; tap positions and the flex route came from an angled photo/step file from discord and could be off by about 1 mm. Due to expense, I have not ordered the boards. I printed off the board on a piece of paper and made sure it lined up, but havent done any actual checks with the ribbon. its too expensive for me to make at the moment. 
- The PCIe header pin numbering follows a pinout diagram and board geometry; verify with continuity.
- Gerber and drill files load in a viewer library, but the ribbon and carrier board for it have not been checked irl yet. 
- On a good note, the first two boards have been checked and they do work. 
- Sata m.2s and sata to nvme adapters that don't convert sata to the nvme protocol or use a seperate sata controller like the asm1166, may not work. I do not have any of these so I cannot test it. If it uses the sata protocol, it may not be compatible with this board is the short story. If anyone can test this and report the results, let me know. I can't currently go buy tons of adapters and ssds to check compatibility. 
- The explanation for the line above is that the mux can run both sata and nvme, but not both at once. There is only one of each controller on the board to my knowledge. If anyone can confirm or deny for sure, it would help me a lot! 



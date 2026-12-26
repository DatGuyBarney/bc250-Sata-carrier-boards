# 02 - PCIe-Connector Board (BC250 PCISATA MK1)

**This is** a 2-layer board with the 22-pin SATA connector (J2) on top and a right-angle PCIe 8-pin male header (J1) on the bottom. The header carries the four data lines, 5 V, 12 V and ground to a short pigtail cable. The 5 V line has the fuse F1 and capacitors C1 and C2. Two M3 holes in the top corners mount it.

**This is what it do** a removable connection. You build a short cable with a PCIe 8-pin female plug on one end and wires on the other end, soldered to the BC250. The board plugs onto the cable and a SATA drive plugs into J2.

![Top](../../docs/images/mk1_board_top_labeled.png)
![Bottom](../../docs/images/mk1_board_bottom_labeled.png)

## WARNING - this is not a power-supply pinout
A normal PSU PCIe 8-pin cable has 12 V on pins 1-3 and the data lines here are on those same pins. Here 12 V is only on pin 8. **Never plug this board into a PSU cable.** Use only a cable you wire yourself, and mark it so it cannot be mixed up.

**This may sound stupid, but this is what I am using**

## J1 pin map (and the wires of the pigtail)
| J1 pin | Signal | Wire goes to on the BC250 | SATA pin |
|---|---|---|---|
| 1 | RX+ | M2SC48 pad 2 | 6 |
| 2 | RX- | M2SC49 pad 2 | 5 |
| 3 | TX+ | M2SC47 pad 2 | 2 |
| 4 | TX- | M2SC46 pad 2 | 3 |
| 5 | 5V | U3C13 pad 1 | P7-P9 via F1 |
| 6 | GND | M2SC42 pad 2 | GND pins |
| 7 | GND | U3C13 pad 2 | GND pins |
| 8 | 12V | a 12 V point (see [PINOUTS](../../docs/PINOUTS.md)) | P13-P15 |

M2SC26 (the far ground cap) is optional: tie it to M2SC42 with a short jumper if you want a second ground.

![Header and plug pinout](../../docs/images/pinout_2_pcie_header.png)
![Cable to BC250](../../docs/images/pinout_3_pcie_cable_to_bc250.png)

The RX and TX pairs cross over on the board, so the wires on the cable stay uncrossed.

## You also need (not on the board)
- A PCIe 8-pin female plug with wires (for example a cut-off PSU cable end whose pins you re-wire with a pin-release tool, or a Mini-Fit Jr 8-pin housing with terminals), and 28-30 AWG wire to the BC250 about 60-100 mm long.
- Flux, thin solder, fine tip iron, Kapton tape, multimeter, two M3 screws with standoffs.

## Assembly
1. **Top side SMD parts:** J2 (SATA connector, pegs in the 1.6 mm holes, see [SATA connector picture](../../docs/images/fig07_j2_sata_connector.png)), F1 (1206 fuse or 0 ohm), C1 (22 uF 0805), C2 (100 nF 0402).
2. **Bottom side header J1:** the header goes on the bottom side with its opening towards the top edge (the edge with the mounting holes). Push the pins through from the bottom and solder them from the top. Make sure that it sits flat (see [header picture](../../docs/images/fig08_j1_pcie_header.png)).
3. **Build the cable.** On the plug end, put each wire on the pin in the table above (8 wires; the 12 V wire should be 22-24 AWG). Mark pin 1 on the plug. Cut the BC250 end to length; keep the TX pair and the RX pair each the same length.
4. **Solder the cable to the BC250** (see [tap caps](../../docs/images/fig02_tap_caps_named.png) and [U3C13](../../docs/images/fig04_u3c13_power_photo.png)): ground wires, data wires, 5 V last. Solder to the **outer** pad of the 0402 caps. Strain-relieve the wires with Kapton tape.
5. **Check with a meter (power off):** 5 V to GND and 12 V to GND not shorted at J1 (pins 5, 8 and 6); each wire has continuity from the plug pin to its BC250 pad.
6. **Mount** the board with two M3 screws on standoffs (holes are at 3.2 mm from the top corners, 35 mm apart).
7. **Power test without a drive** (about 5 V on the SATA 5 V pins and 12 V on the 12 V pins), then plug in a drive.

## Tips
- Plug numbering differs between suppliers. Trust the signal names on the board silkscreen and check every wire with a continuity test before first power-up.
- Label the cable "BC250 SATA - NOT PSU".
- 12 V comes in on header pin 8 (it replaces one of the three grounds).
- The 12 V wire does not go to the tap area; it needs a 12 V point (see [PINOUTS](../../docs/PINOUTS.md)).

![PCIe header](../../docs/images/fig08_j1_pcie_header.png)
![SATA connector](../../docs/images/fig07_j2_sata_connector.png)

## Outside references
- [iFixit: How to solder and desolder connections](https://www.ifixit.com/Guide/How+To+Solder+and+Desolder+Connections/750) - general technique, step by step with photos
- [DigiKey: Soldering surface-mount parts with common tools](https://www.digikey.com/es/maker/tutorials/2023/how-to-solder-surface-mount-components-using-common-tools) - tinning the pad, placing the part, tweezers and flux
- [Progressive Automations: installing and removing Molex Mini-Fit Jr. connectors](https://www.progressiveautomations.com/blogs/how-to/how-to-install-and-remove-molex-connectors) - crimping the terminals, loading the housing, releasing a pin

> These pages are third-party references for the general technique and show other connectors. 

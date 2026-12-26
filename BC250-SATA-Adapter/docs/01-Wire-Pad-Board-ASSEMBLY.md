# 01 - Wire-Pad Board

**This is** a small 1-layer board with the 22-pin SATA connector (J2) and nine solder pads for wires. Four of the pads are the data lines, three are grounds, one is 5 V (through the fuse F1) and one is 12 V. Ground is a copper pour. There is no ribbon and no cable connector.

**This is what it do** the simplest way to get SATA out of the BC250. You hand-solder short wires from the BC250 tap caps to the pads, then plug a SATA drive straight into J2.

![Labeled board](../../docs/images/wire_board_labeled.png)


## Pad map
| Pad | Wire goes to | Notes |
|---|---|---|
| TX+ | M2SC47 pad 2 | drive pin 2 (A+) |
| TX- | M2SC46 pad 2 | drive pin 3 (A-) |
| RX- | M2SC49 pad 2 | drive pin 5 (B-) |
| RX+ | M2SC48 pad 2 | drive pin 6 (B+) |
| GND (x3) | M2SC42 pad 2, M2SC26 pad 2, U3C13 pad 2 | all three are joined by the ground pour |
| 5V | U3C13 pad 1 | goes through F1 to the SATA 5 V pins |
| 12V | a 12 V point (see [PINOUTS](../../docs/PINOUTS.md)) | goes straight to the SATA 12 V pins P13-P15 |

## You also need (not on the board)
8 wires, 28-30 AWG (thin silicone or Kynar wire works well), about 40-80 mm each, plus one thicker wire (22-24 AWG) for 12 V; flux, thin solder (0.4-0.5 mm), a fine tip iron, Kapton tape, a multimeter.

## Assembly
1. **Check the board.** Look for shorts between neighbouring pads. The ground pour is on the top side.
2. **Solder the SMD parts** (solder paste and hot air or reflow, or careful hand soldering): F1 (1206, or a 0 ohm jumper), C1 (22 uF 0805), C2 (100 nF 0402). C2 is the small one above the 5 V trace.
3. **Solder J2** (SATA connector, top side, opening towards the bottom edge). Put the two plastic pegs into the 1.6 mm holes first (see [SATA connector picture](../../docs/images/fig07_j2_sata_connector.png)), then tack one end pin, check that the connector sits flat, then solder the rest. Do not bend the tails.
4. **Fit the wires to the board.** Push each wire through its hole from the top and solder it on the top pad. Cut the wires to length first, and make the TX pair equal in length and the RX pair equal in length. Give each wire some strain relief with a dab of Kapton tape or hot glue.
5. **Prepare the BC250 pads** (see [tap caps](../../docs/images/fig02_tap_caps_named.png) and [U3C13](../../docs/images/fig04_u3c13_power_photo.png)). Clean with isopropyl alcohol, add flux, and tin each pad lightly. Solder to the **outer** pad of each 0402 cap.
6. **Solder the wires to the BC250** in this order: ground wires, data wires, 5 V last. Keep each joint under a few seconds.
7. **12 V wire:** solder a 22-24 AWG wire to the 12V pad and connect it to your 12 V point (see [PINOUTS](../../docs/PINOUTS.md)). Do this last.
8. **Check with the meter (power off):** 5 V pad to GND and 12 V pad to GND should not be shorts; each wire should beep from its board pad to its BC250 pad.
9. **Power test without a drive.** Measure about 5 V between the SATA connector's 5 V pins and GND, and about 12 V on the 12 V pins.
10. **Plug in a drive** (start with a 2.5 inch SSD) and check that it appears.

## Tips
- Mounting: the board has no screw holes. Fix it with double-sided foam tape or Kapton tape to somewhere safe, not on top of BC250 parts.
- A bridged cap pad is the usual failure. If a drive does not show up, look for solder touching the neighbouring pad of the cap.
- Do not use thick wires on the 0402 pads: the pad can lift. Support the wire so it does not pull on the pad.
- 3.3 V is not connected on this board. So do not use any devices that require 3.3v.
- Use solder mask to secure all wires or kapton tape, once it is confirmed working. Run a sata extender cable like this one [Sata extender](https://www.amazon.com/dp/B0CNMXK2JD?lv=shuf&channelId=500&plpRedirect=mhFallback) and mount ssd to back or board or on your case.

![Pinout](../../docs/images/pinout_5_wire_pads.png)
![SATA pinout](../../docs/images/pinout_1_sata_j2.png)

![SATA connector](../../docs/images/fig07_j2_sata_connector.png)

## Outside references
- [iFixit: How to solder and desolder connections](https://www.ifixit.com/Guide/How+To+Solder+and+Desolder+Connections/750) - general technique, step by step with photos
- [DigiKey: Soldering surface-mount parts with common tools](https://www.digikey.com/es/maker/tutorials/2023/how-to-solder-surface-mount-components-using-common-tools) - tinning the pad, placing the part, tweezers and flux

> These pages are third-party references for the general technique and show other connectors.

# 03 - Ribbon Carrier Board (BC250 PCISATA MK2)

**This is** a 2-layer board with the 22-pin SATA connector (J2) on top and a 9-pin, 1.00 mm ribbon connector (J3, Molex 2005280090, ZIF) on the bottom. It has a 12 V solder pad on the top side for the SATA 12 V pins, and the fuse F1 and capacitors C1 and C2 on the 5 V line. The data lines cross over on the board so that the ribbon itself needs no crossings.

**This is what it do** the carrier for the flex ribbon in folder 04. The ribbon brings the tapped data lines, 5 V and ground to J3, and the board delivers them to the SATA connector.


## J3 pin map (west to east, as seen from the top)
| J3 pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Signal | RX- | RX+ | GND | TX+ | TX- | GND | 5V | 5V | GND |

## You also need (not on the board)
- The flex ribbon from folder 04.
- One wire (about 18-20 AWG) for 12 V to the pad, plus flux, solder paste or thin solder, small soldering iron, Kapton tape, multimeter, two M3 screws with standoffs.

## Assembly
1. **Top side SMD parts:** J2 pegs in the 1.6 mm holes first, F1 (1206 fuse or 0 ohm), C1 (22 uF 0805), C2 (100 nF 0402).
2. **J3, bottom side:** use paste (bottom stencil file included) and small soldering iron. The contacts are 0.4 mm wide on a 1.0 mm pitch, so check for bridges with a magnifier. Solder the two mounting tabs of J3 for strength. Leave the lock lever open (up) when you handle it.
3. **12 V wire:** solder a wire to the "+12V" pad on the top side (east edge). The other end goes to a 12 V point. The pad feeds only the three 12 V pins of the SATA connector.
4. **Mount** the board with two M3 screws on standoffs (holes are 3.2 mm from the top corners).
5. **Flex ribbon:** solder it to the BC250 as described in folder 04, then slide the fingers into J3 and close the lock.
6. **Check (power off):** 5 V not shorted to GND at the SATA connector; 12 V pad not shorted to 5 V.
7. **Power test without a drive** (about 5 V on the SATA 5 V pins and 12 V on the 12 V pins), then plug in a drive.

## Tips
- J3 is an upside-down (bottom side) connector. The fingers of the flex face the board when inserted, and the stiffener on the back faces away from the board.
- Do the J3 soldering first and test it for bridges before you attach the ribbon to the BC250.
- 3.3 V (SATA pins 1-3) is not connected.


## Outside references
- [iFixit: How to solder and desolder connections](https://www.ifixit.com/Guide/How+To+Solder+and+Desolder+Connections/750) - general technique, step by step with photos
- [DigiKey: Soldering surface-mount parts with common tools](https://www.digikey.com/es/maker/tutorials/2023/how-to-solder-surface-mount-components-using-common-tools) - tinning the pad, placing the part, tweezers and flux
- [iFixit: ZIF ribbon cable connectors](https://documents.cdn.ifixit.com/pdf/ifixit/guide_25629_en.pdf) - how a flip-lock ZIF connector opens and closes
- [Hirose FH12 operating instructions, bottom-contact type](https://www.omo-ic.com/pdf/670740/fh12-8s-1sh-hirose/P4-P6.html) - lift the lever, insert the flex with the contact surface facing down, square to the connector

> These pages are third-party references for the general technique and show other connectors.

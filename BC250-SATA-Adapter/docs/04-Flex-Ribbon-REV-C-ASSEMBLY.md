# 04 - Flex Ribbon (REV C)

**This is!:** a 2-layer, 9-conductor flex ribbon (about 31.3 x 78 mm overall). One end has a pad window that fits over the six tap caps and a small arm for the 5 V and GND pads of U3C13. The other end is 9 gold fingers (1.0 mm pitch) that plug into J3 on the MK2 board. Layer 1 carries the traces, layer 2 is a ground plane under the data lines. There are no crossings on the ribbon.

**This is what it do:** to carry the SATA lane, 5 V and ground from the BC250 to the MK2 carrier board. The shape follows the route marked on the BC250 photo: up the left side of the cap row, along the top over the M3 hole and off the board edge (clear of the M.2 slot), then back to the carrier board. A separate arm goes to the U3C13 power cap.

![Overview](../../docs/images/flex_overview_labeled.png)


## Finger map (finger 1 is on the left when the 5v arm is on the right)
| Finger | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Signal | RX- | RX+ | GND | TX+ | TX- | GND | 5V | 5V | GND |

![Fingers](../../docs/images/flex_fingers_labeled.png)
![Ribbon pinout](../../docs/images/pinout_4_ribbon_j3.png)

## Tap map
| Cap on the BC250 | Which pad | Signal | Goes to SATA pin |
|---|---|---|---|
| M2SC49 | pad 2 (outer) | RX- | 5 (B-) |
| M2SC48 | pad 2 (outer) | RX+ | 6 (B+) |
| M2SC47 | pad 2 (outer) | TX+ | 2 (A+) |
| M2SC46 | pad 2 (outer) | TX- | 3 (A-) |
| M2SC42 | pad 2 (outer) | GND | 1, 4, 7 |
| M2SC26 | pad 2 (outer) | GND | 1, 4, 7 |
| U3C13 | pad 1 | 5 V (5V_DUAL rail) | 5 V pins |
| U3C13 | pad 2 | GND | GND |

![Tap end](../../docs/images/flex_tap_end_labeled.png)

## Ordering
- 2-layer polyimide flex, 0.5 oz copper, yellow coverlay, ENIG.
- **Stiffener: bottom side, polyimide, under the fingers** (B_Stiffener file). The finger area must end up 0.30 mm thick (+/-0.05 mm) to fit J3. About 0.15 mm PI stiffener on a 0.19 mm flex; check with the fab's calculator. If the fab offers 0.30 mm total only on 4 layers, order 2 layers and add the stiffener.
- Tell the fab: "Stiffener: bottom-side PI under the fingers per the B_Stiffener Gerber; fingers are on the top layer; finished thickness at the fingers 0.30 mm +/-0.05 mm."
- The full order spec is in the main README, section "04 Flex ribbon (REV C)".

## You also need (not on the flex)
The MK2 carrier board (folder 03) with J3 fitted. For assembly: flux, solder paste or thin solder, fine tip iron or hot air, isopropyl alcohol, Kapton tape, a multimeter, and a paper print of the outline.

## Assembly
1. **Dry fit first.** Print `Edge_Cuts` at 100 % on paper, cut it out and lay it on the BC250 (see [route photo](../../docs/images/fig06_ribbon_route_photo.png)). The tap window must sit over the six caps, the 3.4 mm hole must line up with the M3 hole, and the arm must reach U3C13. (I personally have not tested it. I only printed out a piece of paper and lined it up. I do not know if it is correct so I would do this first to check and make sure its the correct size)
2. **Clean** the six caps and the two U3C13 pads with isopropyl alcohol and add flux.
3. **Tap caps.** Hold the flex with Kapton tape so that the window is centred on the six caps (grey in the picture above). The gold pads on the outer (south) side of each cap are the connected pads and go on pad 2 of the cap. The pads on the inner side (towards the M2U2 mux) are floating anchors that only hold the flex down; solder them to pad 1 for strength. Each pad has a hole, so you can touch the pad with the iron and see the solder flow through. Do the two ground caps first, then the data caps.
4. **Check** under magnification that there is no solder between the neighbouring pads, and that there is continuity from each finger to its cap.
5. **Power arm.** Solder the pad marked **5V** to U3C13 pad 1 (5V_DUAL) and the pad marked **GND** to U3C13 pad 2 (see [U3C13 photo](../../docs/images/fig04_u3c13_power_photo.png)). Check 5 V to GND for no short.
6. **Route the ribbon** over the M3 hole and off the board edge. Fold it with a gentle bend (radius 2 mm or more) away from the pads, and never bend the finger end. The stiffened area stays flat.
7. **Plug into J3:** open the lock lever, slide the fingers in until they stop, with the gold fingers facing the board, then close the lever. Check that the fingers are straight in the connector.
8. **Power test** with no drive attached (see the MK2 guide, folder 03).

## Tips
- Add a light dab of Kapton tape over the tap area, not glue, so the ribbon can be removed. I wouldnt do solder mask either, if the ribbon ever has to come off, you're screwed
- Do not pull on the ribbon when the drive is plugged in; fix the tail to the case with tape.
- If a lane is not detected, check pad 2 versus pad 1 on the data caps first: pad 1 goes to the mux, not the SoC.

![Route photo](../../docs/images/fig06_ribbon_route_photo.png)
![Tap location](../../docs/images/fig01_tap_location.png)

## Outside references
- [iFixit: How to solder and desolder connections](https://www.ifixit.com/Guide/How+To+Solder+and+Desolder+Connections/750) - general technique, step by step with photos
- [DigiKey: Soldering surface-mount parts with common tools](https://www.digikey.com/es/maker/tutorials/2023/how-to-solder-surface-mount-components-using-common-tools) - tinning the pad, placing the part, tweezers and flux
- [iFixit: ZIF ribbon cable connectors](https://documents.cdn.ifixit.com/pdf/ifixit/guide_25629_en.pdf) - how a flip-lock ZIF connector opens and closes
- [Hirose FH12 operating instructions, bottom-contact type](https://www.omo-ic.com/pdf/670740/fh12-8s-1sh-hirose/P4-P6.html) - lift the lever, insert the flex with the contact surface facing down, square to the connector

> These pages are third-party references for the general technique and show other connectors.

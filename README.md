# Arduino Pro Micro USB-C KiCad Library

This folder contains a KiCad symbol and footprint for the USB-C Arduino Pro Micro clone shown in the provided photo.
Because this board can be manufactured by many suppliers, the size and pins displacement varies a lot. Follow a reference picture in the images folder.

![Alt text](images/arduino_micro_pro.png)

## Files

- `Arduino_Pro_Micro_USB_C.kicad_sym` - KiCad symbol library.
- `Arduino_Pro_Micro_USB_C.pretty/Arduino_Pro_Micro_USB_C_36.8x17.7mm.kicad_mod` - KiCad footprint.

## Footprint Assumptions

- Board body: `36.80 mm x 17.70 mm`, from the seller image.
- Header pitch: `2.54 mm`.
- Header row spacing: `15.24 mm`.
- Header columns are shifted toward the USB-opposite end of the module, matching the photo.
- First header column center: `-10.79 mm` from footprint origin.
- Last header column center: `17.15 mm` from footprint origin, about `1.25 mm` from the right board edge.
- Hole drill: `1.00 mm`.
- Pad diameter: `1.70 mm`.
- Pin labels, viewed from the top with USB-C on the left:

Top row, left to right:

`RAW, GND, RST, VCC, A3, A2, A1, A0, 15, 14, 16, 10`

Bottom row, left to right:

`TX0, RX1, GND, GND, 2, 3, 4, 5, 6, 7, 8, 9`

The three ground pads use unique KiCad pad numbers: `GND1`, `GND2`, and `GND3`.

## Import In KiCad

1. Open KiCad.
2. Go to `Preferences -> Manage Symbol Libraries`.
3. Add `Arduino_Pro_Micro_USB_C.kicad_sym` as a project or global symbol library.
4. Go to `Preferences -> Manage Footprint Libraries`.
5. Add the folder `Arduino_Pro_Micro_USB_C.pretty` as a project or global footprint library.
6. If KiCad asks for a nickname, use `Arduino_Pro_Micro_USB_C`.

## Before Ordering A PCB

Print the PCB layout at 1:1 scale and place the real Pro Micro module on top of it. Clones sometimes move holes or USB connectors slightly even when the board looks identical online.

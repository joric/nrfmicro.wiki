These boards do not need a hot air station and may be done entirely with a soldering iron.

### USB connector

USB connector solders just fine with a drag-soldering technique. Spread a small amount of flux paste over the pins and slowly drag the solder tip with a small amount of solder over them left to right. You don't even really need to drag, just touch them up a little, do not apply pressure to the USB-C pins, they are super-flimsy.

### Bluetooth module

Inner module pads are through-hole for hand soldering. Pre-tin and flux all the pads both on the module and the PCB. Use solder wick to remove excess solder and level the module. After soldering the outer pads, add solder to the inner pads from the other side. If there's no connection, scrape the pad with a thin wire through the hole and add more solder and flux if needed.

### Testing

You need to flash the bootloader first, see [[Bootloader]] article. Then use this firmware file to check continuity:

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code, double reset and copy to the internal USB drive)

Use any spare through-hole LED for testing. Connect LED+ to VCC pin and test all the Pro Micro GPIO pins consequently via 1K resistor. If it doesn't blink, it's mostly bad soldering on the underside pads. To fix underside pads, scrape them with a thin wire via the hole on the other side, add more flux, add more solder and heat them well to fill the gaps.

### Solder Jumpers

Revisions 0.03 to 1.1 use 16 solder jumpers to keep the antenna side up. This is used to maximize drop-in compatibility (many split keyboards use upside down mounted Pro Micros) especially if hotswap headers are already pre-soldered.

* regular Pro Micro - solder jumpers on the antenna side (bluetooth module side)
* flipped Pro Micro - solder jumpers on the on/off switch side (keeps antenna side up) 

Top 4 rows of pins can be flipped by those jumpers, bottom 8 rows of pins could be just remapped, see [custom_board.h](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/board/custom_board.h) (build with `CFLAGS +=-DFLIPPED_NRFMICRO`).

Newer revisions don't have those jumpers and supposed to be installed antenna side down.

Pin legends match pins only on the side where you have those solder jumpers soldered.

### External Crystal

See the [[Crystal]] article.

### Unshielding the module

Even with the midmount USB-C, shielding adds about 1.15 mm overall, that's quite a lot ([picture](https://i.imgur.com/RJkMWJZ.jpg)). Shelding is soldered in four points and it's pretty tricky to desolder. The best way to do it is to stick tweezers into a corner of the shield and use them as a tension wrench, heat all the solder joints one by one and remove the shielding.

### Height comparison table

Board| Height| Comment
---|--:|---
nRFMicro 1.0 | 6.35 mm | height is limited by double-sided SMT and topmount USB-C
Proton-C | 4.80 mm | limited by topmount USB-C
nRFMicro 1.2 | 4.50 mm | midmount USB-C, limited by shielding
Pro Micro | 3.75 mm | limited by topmount Micro USB
nRFMicro 1.3 | 3.45 mm | no shielding, limited by ceramic antenna and 1.6 mm PCB
nice!nano | 3.20 mm | limited by midmount USB-C for 1.6 mm PCBs
nRFMicro 1.4 | 3.15 mm | no shielding, 0.8 mm PCB, limited by midmount USB-C for 0.8 mm PCBs



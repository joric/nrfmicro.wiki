These boards do not need a hot air station and may be done entirely with a soldering iron.

### USB connector

Put some kapton tape over MicroUSB pads before soldering top-mount USB-C (revisions 0.01 to 1.1). It works fine without that (there's a small gap) but it's better to make sure that they are insulated.

USB connectors solder just fine with drag-soldering. Spread a small amount of flux paste over the pins and slowly drag the solder tip with a small amount of solder over them left to right (you don't even really need to drag, just touch them up a little, do not apply pressure, pins are very flimsy).
Remove solder bridges if any. Solder the connector mounts the usual way.

### Bluetooth module

E73 modules are a little bit too wide ([picture](https://i.imgur.com/0ePD3N0.jpg)) to fit between two PLC headers when the board is flipped, so you might want to file the sides a little bit (~0.1mm) before soldering if you're using PLC headers (millmax are fine).

All inner pads are through-hole (0.4 mm) to support hand-soldering. Pre-tin and flux all the inner pads both on the module and the PCB. Use solder wick to remove excess solder and level the module. After soldering the outer pads, reheat and add solder to the inner pads from the other side. If there's no connection, scrape the pads with a thin wire through the holes and add more solder if needed.

### Testing

For testing you will need to flash the bootloader first, see [[Bootloader]] article. Then use this firmware file to check continuity:

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code, copy to the internal USB drive)

Use any spare through-hole LED for testing. Connect LED+ to VCC pin and test all the Pro Micro GPIO pins consequently via 1K resistor. If it doesn't blink, it's mostly bad soldering on the underside pads. To fix underside pads, scrape them with a thin wire via the hole on the other side, add more flux, add more solder and heat them well to fill the gaps.

### Solder Jumpers

Revisions 0.03 to 1.1 use 16 solder jumpers to keep the antenna side up. This is useful to maximize drop-in compatibility (many split keyboards use upside down mounted Pro Micros) especially if hotswap headers are already pre-soldered.

* regular Pro Micro - solder jumpers on the antenna side (bluetooth module side)
* flipped Pro Micro - solder jumpers on the on/off switch side (keeps antenna side up) 

Top 4 rows of pins can be flipped by those jumpers, bottom 8 rows of pins could be just remapped, see [custom_board.h](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/board/custom_board.h) (build with `CFLAGS +=-DFLIPPED_NRFMICRO`).

Newer revisions don't have those jumpers and supposed to be installed antenna side down.

### Unshielding the module

Without the shielding the board is about 3.45 mm, almost flush with the midmount USB connector, thinner than the standard 3.75 mm Pro Micro. Shielding adds another 1.15 mm up to 4.6 mm, that's quite a lot (double-sided nRFMicro 1.1 with the top mount USB-C connector is even taller, about 6.35 mm total). 

Shelding is soldered in four points and it's pretty tricky to remove. The best way to do it is to stick tweezers into a corner of the shield and use them as a tension wrench while heating all the solder joints one by one and removing the shielding.

![](https://i.imgur.com/RJkMWJZ.jpg)


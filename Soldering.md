This board does not need a hot air station, and can be done entirely with a soldering iron.

## Misc

The soldering scheme for all the board is the same as for 1.0. Previous versions moved to [[Archive]].

* The charging (4.7K) resistor sets Li-Po charging current (1000/Rprog, so 1000/4.7 ~= 212 mA). Replaced with 10K so it could charge 100 mA batteries at 1C rate (Icharge = 1000V/Rprog). You can use 5.1K for large batteries (1000/5.1K ~= 196 mA).

* E73 modules are a little bit too [large](https://i.imgur.com/0ePD3N0.jpg) to fit between two hotswap headers when the board is flipped, so you might want to file the sides a little bit (~0.1mm) before soldering.

* Pre-tin and flux inner pads. Use solder wick to level the module. After soldering the outer pads, heat inner pads from the other side. If there's no contact scrape them with a thin wire through the holes and add more solder, if needed.

* Put some tape over MicroUSB pads before soldering the USB-C connector. It works fine without that (there's a small gap) but it's better to make sure that they are insulated.

* Version 1.0 needs bridging 0.26 to analog pin (0.04/AIN2) to read the actual battery voltage (version 1.1 already has this bridge).

### Solder Jumpers

Many split keyboards use upside down mounted Pro Micros. You can use solder jumpers to keep the antenna side up. top 4 rows of pins can be flipped by those jumpers, bottom 8 rows of pins could be just remapped, see [custom_board.h](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/board/custom_board.h) (build with `CFLAGS +=-DFLIPPED_NRFMICRO`).

* regular Pro Micro - solder jumpers on the antenna side (bluetooth module side)
* flipped Pro Micro - solder jumpers on the on/off switch side (keeps antenna side up) 

### Unshielding the module

Without the shielding the board is about 3.45 mm, almost flush with the midmount USB connector, thinner than the standard 3.75 mm Pro Micro. Shielding adds another 1.15 mm up to 4.6 mm, that's quite a lot (double-sided nRFMicro 1.1 with the top mount USB-C connector is even taller, about 6.35 mm total). 

Shelding is soldered in four points and it's pretty tricky to remove. The best way to do it is to stick tweezers into a corner of the shield and use them as a tension wrench while heating all the solder joints one by one and removing the shielding.

![](https://i.imgur.com/RJkMWJZ.jpg)

### Reversibility issues

When the board is flipped upside down, reception issues aside, E73 modules are still a little bit too large to fit between two pin headers. I moved side holes 0.1mm apart in 1.2 but it could still not fit. 3.5mm headers I'm using are actually pretty slim, other headers are even worse.

![](https://i.imgur.com/0ePD3N0.jpg)

You might need to file the sides of the E73 module a little bit (it needs to be done before soldering).

Video:

[![](http://img.youtube.com/vi/ckfX9zsFPag/hqdefault.jpg)](https://youtu.be/ckfX9zsFPag)

### Issues

Aside from super-tight tolerances in 1.2 that need a fine soldering tip and soldering external 3.3V for flashing the bootloader, I somehow managed to fry the nRF52840 while testing the board (VCC is now shorted to GND). I blame High Voltage mode (maybe accidently shorted 5V to something). Large caps seem okay. Some of the smaller capacitors are shorted, not sure if it's caps or MCU, checking 0201 caps could be problematic because they're just so small. Second board worked okay though. Related issue:

* https://devzone.nordicsemi.com/f/nordic-q-a/8520/nrf51822-showing-short-in-power-after-it-is-first-powered-on-a-custom-board

### Testing

You will need to flash the bootloader first, see [[Bootloader]] article. Then use this firmware file to check continuity:

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code, copy to the USB drive)

Use any spare through-hole LED for testing. Connect LED+ to VCC pin and test all the Pro Micro GPIO pins consequently via 1K resistor. If it doesn't blink, it's mostly bad soldering on the underside pads. To fix underside pads, scrape them with a thin wire via the hole on the other side, add more flux, add more solder and heat them well to fill the gaps.

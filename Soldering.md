These boards do not need a hot air station and can be done entirely with a soldering iron.

## USB connector

USB connector solders just fine with a drag-soldering technique. Spread a small amount of flux paste over the pins and slowly drag the solder tip with a small amount of solder over them. You don't even really need to drag, just touch them up a little, do not apply pressure to the USB-C pins, they are super-flimsy.

## Bluetooth module

Inner pads were made through-hole for hand soldering. Pre-tin and flux all the pads both on the module and the PCB. Use solder wick to remove excess solder and level the module. After soldering the outer pads, add solder to the inner pads from the other side. If there's no connection, scrape the pad with a thin wire through the hole and add more solder and flux if needed.

## Testing

You need to flash the bootloader first, see [[Bootloader]] article. Then use this firmware file to check continuity:

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code, double reset and copy to the internal USB drive)

Use any spare through-hole LED for testing. Connect LED+ to VCC pin and test all the Pro Micro GPIO pins consequently via 1K resistor. If it doesn't blink, it's mostly bad soldering on the underside pads. To fix underside pads, scrape them with a thin wire via the hole on the other side, add more flux, add more solder and heat them well to fill the gaps.

## External Crystal

See the [[Crystal]] article.

## Unshielding the module

Even with the midmount USB-C, shielding adds about 1.15 mm overall, that's quite a lot ([picture](https://i.imgur.com/RJkMWJZ.jpg)). Shelding is soldered in four points and it's pretty tricky to desolder. The best way to do it is to stick tweezers into a corner of the shield and use them as a tension wrench, heat all the solder joints one by one and remove the shielding. See [[Home]] for height comparison.


## Solder Jumpers (older revisions)

Revisions 0.03 to 1.1 use 16 solder jumpers to keep the antenna side up. This is used to maximize drop-in compatibility (many split keyboards use upside down mounted Pro Micros) especially if hotswap headers are already pre-soldered.

* regular Pro Micro - solder jumpers on the antenna side (bluetooth module side)
* flipped Pro Micro - solder jumpers on the on/off switch side (keeps antenna side up) 

Top 4 rows of pins can be flipped by those jumpers, bottom 8 rows of pins could be just remapped, see [custom_board.h](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/board/custom_board.h) (build with `CFLAGS +=-DFLIPPED_NRFMICRO`).

Newer revisions don't have those jumpers and supposed to be installed antenna side down.

Pin legends match pins only on the side where you have those solder jumpers soldered.

## Part codes

This table helps to check part codes and make sure you didn't get a cheaper substitute (e.g. LD3985 instead of AP2112K).

Part | Code | Package | Description | Comment
---|:-:|---|---|---
1N5819 | S4 | SOD-323 | Schottky diode | 20V, 350 mA
BAT60B | SL | SOD-323 | Schottky diode | 10V, 3A
AO3406 | A69T | SOT-23-3 | N-MOSFET | 30V, 4.1A
AO3407 | A79T | SOT-23-3 | P-MOSFET | 30V, 4.1A
TP4054 | LTH7 | SOT-23-5 | Charger IC | up to 800 mA charging current
MCP73831 | KD25 | SOT-23-5 | Charger IC | up to 500 mA charging current
MCP73811 | KSB7 | SOT-23-5 | Charger IC | 85 or 450 mA charging current (digital prog.)
AP2112K | G3P | SOT-23-5 | LDO Regulator | 3.3V 600 mA max, quiescent current 55 uA
LD3985 | 4A2D  | SOT-23-5 | LDO Regulator | 3.3V 150 mA max, quiescent current 70 uA
XC6220 | H633P | SOT-23-5 | LDO Regulator | 3.3V 1A max, quiescent current 8 uA



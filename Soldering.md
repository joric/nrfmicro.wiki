These boards can be done entirely with a soldering iron and do not need a hot air station (though it's preferable to have it).

## USB connector

USB connector solders just fine with a drag-soldering technique. Spread a small amount of flux paste over the pins and slowly drag the solder tip with a small amount of solder over them. You don't even really need to drag, just touch them up a little, it's better to not apply lateral force to the USB-C pins, they are super flimsy.

## Bluetooth module

Inner pads were made through-hole for hand soldering. Pre-tin and flux all the pads both on the module and the PCB. Use solder wick to remove excess solder and level the module. After soldering the outer pads, add solder to the inner pads from the other side. If there's no connection, scrape the pad with a thin wire through the hole and add more solder and flux if needed.

## Other components

See the [[Crystal]] article and the [[Components]] article.

## Unshielding the module

Bluetooth module shielding is taller than everything else on the board, including top mount USB-C. With the midmount USB-C, shielding adds about 1.15 mm overall, that's quite a lot ([picture](https://i.imgur.com/RJkMWJZ.jpg)), see [[Home]] for height comparison. I usually stick tweezers into one of the corners and use them as a tension wrench, then heat shielding with a hot air gun and remove it from the board.

## Testing

Firstly, connect USB-C and check the battery charger using pads at the very top without connecting the battery. B- (square pad) and B+ (round pad) should give about 4.2-4.3V. Red LED is either always on in later versions or blinks (depends of the power switch position in 1.1). Blue LED is usually off (it's controlled from firmware).

Then, test GPIO. It's possible to test underside pins with a multimeter in a diode mode, you put red probe on any ground pad, and black probe goes to the pad you want to test. Multimeter shows 0.6-0.9V if the pad is connected firmly to gpio, 0 indicates bad soldering, 0.01 is ground or shorted to ground. Note you test connection in reverse, so red probe goes to ground. If anything, check the USB connector is soldered properly.

You can also use this firmware file to test GPIO (you need to flash the bootloader first, see [[Bootloader]] article):

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code, double reset and copy to the internal USB drive)

Use any spare through-hole LED for testing. Connect LED+ to VCC pin and test all the Pro Micro GPIO pins consequently via 1K resistor. If it doesn't blink, it's mostly bad soldering on the underside pads. To fix underside pads, scrape them with a thin wire via the hole on the other side, add more flux, add more solder and heat them well to fill the gaps.

## Stencil

If you use heat gun and soldering paste you can order a stencil (JLCPCB charges additional $7) or try etching your own stencil (see https://youtu.be/JWUJtmgh55M for details). You can download .svg files for the handmade stencil in the [releases](https://github.com/joric/nrfmicro/releases) section. JLCPCB and other fabs just take F.Paste layer from the gerber files and don't need .svg files.

## Videos

Soldering the module with a soldering iron:

[![](http://img.youtube.com/vi/hTTLyR1nII0/hqdefault.jpg)](https://youtu.be/hTTLyR1nII0)

Soldering the module with a stencil:

[![](http://img.youtube.com/vi/HHN1oMOVxyI/hqdefault.jpg)](https://youtu.be/HHN1oMOVxyI)


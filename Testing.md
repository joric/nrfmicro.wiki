## Testing power circuit

Connect USB-C and check the battery charger using pads at the very top without connecting the battery. B- (square pad) and B+ (round pad) should be about 4.2V. Red LED (if present) is usually on (or flashing). Blue LED is usually off (it's controlled from firmware). Make sure USB connector is soldered properly. You can also check voltage on the VCC pin, it should give 3.3V.

Note that in revisions older than 1.4 charger may not be enabled in firmware, red LED could blink (also depends on the power switch position in 1.1). Older revisions also don't have pull-down resistor on the output MOSFET so VCC output usually rapidly discharges to zero if not enabled in firmware.

## Testing GPIO with a multimeter

You can test inner pads with a multimeter in a diode mode. Disconnect the power source, put red (!) probe on any ground pad, and black probe goes to the pad you want to test. Multimeter shows 0.6-0.9V drop voltage if the pad is connected firmly to GPIO, 0 indicates bad soldering, 0.01 is ground or shorted to ground. This is the fastest and the best way to check continuity.

## Testing GPIO using test firmware

You can use this firmware file to test GPIO (you need to flash the bootloader first, see [[Bootloader]] article):

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code, double reset and copy to the internal USB drive)

Use any spare through-hole LED for testing. Connect LED+ to VCC pin and test all the Pro Micro GPIO pins consequently via 1K resistor. If it doesn't blink, it's mostly bad soldering on the underside pads. To fix underside pads, scrape them with a thin wire via the hole on the other side, add more flux, add more solder and heat them well to fill the gaps.
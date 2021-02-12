## Testing power circuit

Connect USB-C and check the battery charger using pads at the very top, B- (square pad) and B+ (round pad) without connecting the battery, there should be about 4.2V. Red LED (if present) is usually on or flashing. Blue LED is usually off (it's controlled by the user firmware). You can also check voltage between GND and VCC pin there should be 3.3V.

Note that in revision 1.3 charging voltage and output voltage should be explicitly enabled in firmware, so voltages may be off. The only way to check 1.3 voltages is to upload firmware that sets POWER_PIN and PROG_PIN to ground (see [[Pinout]] article).

## Testing GPIO pins

### Multimeter

You can test inner pads with a multimeter in a diode mode. Disconnect the power source, put red (!) probe on any ground pad, and black probe goes to the pad you want to test. Multimeter shows 0.6-0.9V drop voltage if the pad is connected firmly to GPIO, 0 indicates bad soldering, 0.01 is ground or shorted to ground. This is the fastest and the best way to check continuity.

![](https://i.imgur.com/2U43p7I.jpg)

### Test firmware

You can use this firmware file to test GPIO (you need to flash the bootloader first, see [[Bootloader]] article):

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code, double reset and copy to the internal USB drive)

Use any spare through-hole LED for testing. Connect LED+ to VCC pin and test all the Pro Micro GPIO pins consequently via 1K resistor. If it doesn't blink, it's mostly bad soldering on the underside pads. To fix underside pads, use fine soldering tip (such as T12-ILS) to reach inner pads via holes on the back side, add more flux, add more solder and heat them well to fill the gaps.
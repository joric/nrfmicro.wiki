## nRFMicro pinout

This pinout works from 0.01 to 1.3. You can also copy values from [custom_board.h](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/board/custom_board.h) (see [jorne_ble.c](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/jorne_ble.c) macros implementation). 

nRFMicro | ProMicro | Left | Right | ProMicro | nRFMicro
:----:|:----:|:----:|:----:|:----:|:----:
P0.6  |D3    |PIN1  |PIN24 |RAW   |RAW
P0.8  |D2    |PIN2  |PIN23 |GND   |GND
GND   |GND   |PIN3  |PIN22 |RST   |P0.18
GND   |GND   |PIN4  |PIN21 |VCC   |VCC
P0.15 |D1    |PIN5  |PIN20 |F4    |P0.30
P0.17 |D0    |PIN6  |PIN19 |F5    |P0.31
P0.20 |D4    |PIN7  |PIN18 |F6    |P0.29
P0.13 |C6    |PIN8  |PIN17 |F7    |P0.2
P0.24 |D7    |PIN9  |PIN16 |B1    |P1.13
P0.9  |E6    |PIN10 |PIN15 |B3    |P0.3
P0.10 |B4    |PIN11 |PIN14 |B2    |P0.28
P1.6  |B5    |PIN12 |PIN13 |B6    |P1.11

### nRFMicro service pins

* P0.18 - RESET
* P1.10 - BLUE_LED
* P1.09 - POWER_PIN (external power output control, since 1.0)
* P0.26 - SWITCH_PIN (battery on/off state, from 0.03 to 1.1)
* P0.04 - BATTERY_PIN (analog battery voltage, since 1.1)
* P0.07 - STAT_PIN (digital charger control, 1.2 only)
* P0.05 - PROG_PIN (charging current control, 1.2-1.3 only)

### nRFMicro unassigned (free) pins

These pins are available on the back side via through hole pads:

* P1.04
* P1.02
* P1.00
* P0.22
* P0.12
* P0.26 (free since 1.2)
* P0.07 (free since 1.3)

These pins are available on the top side of the module:

* P0.00 (XL1)
* P0.01 (XL2)
* P0.05 (free since 1.4)

So there are 10 free pins (including top side). Revision 1.4 may use XL1 and XL2 with the crystal (you can desolder it).

### External Crystal

The 32.768 kHz external crystal (xtal) could improve battery life (just a tad, [about 0.008 mA](https://devzone.nordicsemi.com/f/nordic-q-a/19/what-s-the-benefit-of-having-an-external-32-khz-crystal)) and help running precompiled 3-rd party firmware. You can solder it directly to the module as shown [here](https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061#158061) or [here](https://i.imgur.com/pX2y39k.jpg) (just two pins - XL1/XL2, no capacitors, and no grounding needed). You can switch to the external crystal by setting source to `NRF_CLOCK_LF_SRC_XTAL` in `custom_board.h` (default QMK firmware does not use it). There are also [smaller crystals](https://www.aliexpress.com/item/33012635917.html) in 1610 package, similar to 0603 (1610 is 1.6 x 1.0mm, 0603 is 1.55 x 0.85 mm). They also can be soldered directly to the module.

### Pin 0.12

The underside unused pin P0.12 (apparently) cannot be used for I2C which has pull-down resistors. This pin is used by (PCA10056) bootloader. Doing so results in continuous looping of dfu bootloader mode. You might need to choose the appropriate bootloader that doesn't use this pin as a DFU or FRST button (or maybe just don't use pull-down resistors):

* https://github.com/adafruit/Adafruit_nRF52_Bootloader#how-to-use

![](https://i.imgur.com/3Yoh5ml.jpg)

### E73-2G4M08S1C Pinout

![E73-2G4M08S1C Pinout](https://i.imgur.com/E21XkfW.jpg)

![E73-2G4M08S1C Size](https://camo.githubusercontent.com/6debec873725a8dafb4ef04175977062d888e819/68747470733a2f2f692e696d6775722e636f6d2f7350336f5149362e706e67)

![E73-2G4M08S1C Photo](https://i.imgur.com/GCmDOfN.png)

## E73-2G4M08S1C Schematic

![](https://i.imgur.com/RRqmXEO.jpg)

## References

* http://www.ebyte.com/en/downpdf.aspx?id=445 (E73-2G4M08S1C schematic and notes)


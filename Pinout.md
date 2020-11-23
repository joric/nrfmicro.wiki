## nRFMicro pinout

This pinout works for all boards. You can also copy values from [custom_board.h](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/board/custom_board.h) (see [jorne_ble.c](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/jorne_ble.c) macros implementation). 

nRFMicro | ProMicro | Left | Right | ProMicro | nRFMicro
:----:|:----:|:----:|:----:|:----:|:----:
P0.06  |D3    |PIN1  |PIN24 |RAW   |RAW
P0.08  |D2    |PIN2  |PIN23 |GND   |GND
GND   |GND   |PIN3  |PIN22 |RST   |P0.18
GND   |GND   |PIN4  |PIN21 |VCC   |VCC
P0.15 |D1    |PIN5  |PIN20 |F4    |P0.30
P0.17 |D0    |PIN6  |PIN19 |F5    |P0.31
P0.20 |D4    |PIN7  |PIN18 |F6    |P0.29
P0.13 |C6    |PIN8  |PIN17 |F7    |P0.02
P0.24 |D7    |PIN9  |PIN16 |B1    |P1.13
P0.09  |E6    |PIN10 |PIN15 |B3    |P0.03
P0.10 |B4    |PIN11 |PIN14 |B2    |P0.28
P1.06  |B5    |PIN12 |PIN13 |B6    |P1.11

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

So there are 10 free pins (including top side). Revision 1.4 may use XL1 and XL2 with the [[Crystal]] (you can desolder it).

### Pin 0.12

The underside unused pin P0.12 (apparently) cannot be used for I2C which has pull-down resistors. This pin is used by (PCA10056) bootloader. Doing so results in continuous looping of dfu bootloader mode. You might need to choose the appropriate bootloader that doesn't use this pin as a DFU button (or maybe just don't use pull-down resistors):

* https://github.com/adafruit/Adafruit_nRF52_Bootloader#how-to-use

### Low-drive pins

They are actually "standard drive, low frequency pins". They can be found here (page 576):

* https://infocenter.nordicsemi.com/pdf/nRF52840_PS_v1.1.pdf

You're not supposed to use low drive pins for I2C protocol and RGB control.

Normal (high frequency) pins are:

* P0.00, P0.01, P0.26, P0.27, P0.04, P0.05, P0.06, P0.07, P0.08, P1.08, P1.09, P0.11, P0.12, P0.14, P0.16, P0.18, P0.19, P0.21, P0.23, P0.25, P0.13, P0.15, P0.17, P0.20, P0.22, P0.24, P1.00

Low drive (low frequency) pins are:

* P0.31, P0.29, P0.02, P1.15, P1.13, P1.10, P0.30, P0.28, P0.03, P1.14, P1.12, P1.11, P0.10, P0.09, P1.07, P1.06, P1.05, P1.04, P1.03, P1.02, P1.01

### E73-2G4M08S1C Pinout

![E73-2G4M08S1C Pinout](https://i.imgur.com/E21XkfW.jpg)

![E73-2G4M08S1C Size](https://camo.githubusercontent.com/6debec873725a8dafb4ef04175977062d888e819/68747470733a2f2f692e696d6775722e636f6d2f7350336f5149362e706e67)

![E73-2G4M08S1C Photo](https://i.imgur.com/GCmDOfN.png)

## E73-2G4M08S1C Schematic

![](https://i.imgur.com/RRqmXEO.jpg)

## Pictures

![](https://i.imgur.com/3Yoh5ml.jpg)


## References

* http://www.ebyte.com/en/downpdf.aspx?id=445 (E73-2G4M08S1C schematic and notes)


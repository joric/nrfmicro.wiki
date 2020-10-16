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
* P0.07 - STAT (digital charger control, 1.2 only)
* P0.05 - PROG (charging current control, since 1.2)

### nRFMicro unassigned (free) pins

These pins are available on the back side via through hole pads:

* P1.04
* P1.02
* P1.00
* P0.22
* P0.12
* P0.26 (free since 1.2)
* P0.07 (free since 1.3)
* P0.05 (free since 1.4)

These pins are available on the top side of the module:

* P0.00 (XL1)
* P0.01 (XL2)

So there are 9 free pins in 1.3 (including the top side).

Revision 1.4 has another free pin (PROG, 0.05) but occupies XL1 and XL2 with the crystal (you may ditch it though in favor of pins).

The underside pin P0.12 (apparently) cannot be used for I2C which has pull-down resistors. This pin is used by (PCA10056) bootloader. Doing so results in continuous looping of dfu bootloader mode. You might need to choose the appropriate bootloader that doesn't use this pin as a DFU or FRST button (or maybe just don't use pull-down resistors):

* https://github.com/adafruit/Adafruit_nRF52_Bootloader#how-to-use

Note you can't traceroute [[nice!nano|Alternatives#nicenano]] pinout because e73 module lacks 0.11, 1.15 (side pins), and 1.01, 1.07 (back pins).

There are 7 free pins on the underside. You can also solder to some pins on the top of the module (at least XL1/XL2 are free). So 9 free pins overall, maybe more if you reuse some pins (there's no lack of free pins on this board).

![](https://i.imgur.com/3Yoh5ml.jpg)

### E73-2G4M08S1C Pinout

![E73-2G4M08S1C Pinout](https://i.imgur.com/E21XkfW.jpg)

![E73-2G4M08S1C Size](https://camo.githubusercontent.com/6debec873725a8dafb4ef04175977062d888e819/68747470733a2f2f692e696d6775722e636f6d2f7350336f5149362e706e67)

![E73-2G4M08S1C Photo](https://i.imgur.com/GCmDOfN.png)

## E73-2G4M08S1C Schematic

![](https://i.imgur.com/RRqmXEO.jpg)

### E73-2G4M08S1C Notes 

(From the datasheet here: http://www.ebyte.com/en/downpdf.aspx?id=445)

* It is recommended to use a DC stabilized power supply. The power supply ripple factor is as small as possible and
the module needs to be reliably grounded.
* Please pay attention to the correct connection of the positive and negative poles of the power supply, reverse
connection may cause permanent damage to the module. 
* Please check the power supply to ensure that between the recommended supply voltage, if exceeding the maximum, the module will be permanently damaged;
* Please check the stability of the power supply. Voltage can not fluctuate greatly and frequently;
* When designing the power supply circuit for the module, it is often recommended to reserve more than 30% of the
margin, so the whole machine is beneficial for long-term stable operation;
* The module should be as far away as possible from the power supply, transformers, high-frequency wiring and other
parts with large electromagnetic interference;
* Bottom Layer High-frequency digital routing, high-frequency analog routing, and power routing must be avoided
under the module. If it is necessary to pass through the module, assume that the module is soldered to the Top Layer, and the copper is spread on the Top Layer of the module contact part(well grounded), it must be close to the digital
part of the module and routed in the Bottom Layer;
* Assuming the module is soldered or placed over the Top Layer, it is wrong to randomly route over the Bottom Layer
or other layers, which will affect the module's spurs and receiving sensitivity to varying degrees;
* It is assumed that there are devices with large electromagnetic interference around the module that will greatly
affect the performance. It is recommended to keep them away from the module according to the strength of the
interference. If necessary, appropriate isolation and shielding can be done;
* Assume that there are traces with large electromagnetic interference (high-frequency digital, high-frequency analog, power traces) around the module that will greatly affect the performance of the module. It is recommended to stay
away from the module according to the strength of the interference.If necessary, appropriate isolation and shielding
can be done;
* If the communication line uses a 5V level, a 1k-5.1k resistor must be connected in series (not recommended, there is
still a risk of damage);
* Try to stay away from some physical layers such as TTL protocol at 2.4GHz, for example: USB3.0;
* The mounting structure of antenna has a great influence on the performance of the module. It is necessary to ensure
that the antenna is exposed, preferably vertically upward. When the module is mounted inside the case, use a good
antenna extension cable to extend the antenna to the outside;
* The antenna must not be installed inside the metal case, which will cause the transmission distance to be greatly
weakened.
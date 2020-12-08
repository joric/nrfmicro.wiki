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
* P0.07 - STAT_PIN (status pin, 1.2 only)
* P0.05 - PROG_PIN (charger pin, 1.2-1.3 only)

### nRFMicro unassigned (free) pins

These pins are available on the back side via through hole pads:

* P1.04
* P1.02
* P1.00
* P0.22
* P0.12
* P0.26 (free since 1.2)
* P0.07 (free since 1.3)

These pins are on the top side of the module:

* P0.00 (XL1)
* P0.01 (XL2)
* P0.05 (free since 1.4)

So there are 10 free pins (including top side). Revision 1.4 may use P0.00 and P0.01 with the [[Crystal]] (you can desolder it).

![](https://i.imgur.com/yMsEpR5.jpg)


The underside unused pin P0.12 (apparently) cannot be used for I2C which has pull-down resistors. This pin is used by (PCA10056) bootloader. Doing so results in continuous looping of dfu bootloader mode. You might need to choose the appropriate bootloader that doesn't use this pin as a DFU button (or maybe just don't use pull-down resistors).

0.12 is FRST and 0.11 is DFU in pca10056 bootloader:
```
#define BUTTON_DFU      BUTTON_1
#define BUTTON_FRESET   BUTTON_2
#define BUTTON_1            11
#define BUTTON_2            12
```
It can be used for OTA updates but I haven't tried that.

`DFU = LOW and FRST = LOW: Enter bootloader with OTA, to upgrade with a mobile application such as Nordic nrfConnect/Toolbox`

* https://github.com/adafruit/Adafruit_nRF52_Bootloader

### Low-drive pins

You're not supposed to use low drive pins for I2C protocol and RGB data.

They are actually "standard drive, low frequency" pins. They can be found in the nRF52840 Product Specification (page 576):

* https://infocenter.nordicsemi.com/pdf/nRF52840_PS_v1.1.pdf

Normal (high frequency) pins are:

* P0.00, P0.01, P0.26, P0.27, P0.04, P0.05, P0.06, P0.07, P0.08, P1.08, P1.09, P0.11, P0.12, P0.14, P0.16, P0.18, P0.19, P0.21, P0.23, P0.25, P0.13, P0.15, P0.17, P0.20, P0.22, P0.24, P1.00

Low drive (low frequency) pins are:

* P0.31, P0.29, P0.02, P1.15, P1.13, P1.10, P0.30, P0.28, P0.03, P1.14, P1.12, P1.11, P0.10, P0.09, P1.07, P1.06, P1.05, P1.04, P1.03, P1.02, P1.01

### nRF52840 pin assignments

(Pins AIN0-AIN7 may be used as analog input.)

Pin|Name|Function|Description|Recommended usage
--|--|--|--|--
A8|P0.31 (AIN7)|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|AIN7|Analog input|Analog input||
A10|P0.29 (AIN5)|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|AIN5|Analog input|Analog input||
A12|P0.02 (AIN0)|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|AIN0|Analog input|Analog input||
A14|P1.15|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|
A16|P1.13|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|
A18|Dec 02|Power|1.3 V regulator supply decoupling||
A20|P1.10|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|
A22|VDD|Power|Power supply||
A23|XC2|Analog input|Connection for 32 MHz crystal||
B1|VDD|Power|Power supply||
B3|DCC|Power|DC/DC converter output||
B5|Dec 04|Power|1.3 V regulator supply decoupling||
B7|VSS|Power|Ground||
B9|P0.30 (AIN6)|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|AIN6|Analog input|Analog input||
B11|P0.28 (AIN4)|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|AIN4|Analog input|Analog input||
B13|P0.03 (AIN1)|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|AIN1|Analog input|Analog input||
B15|P1.14|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|
B17|P1.12|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|
B19|P1.11|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|
B24|XC1|Analog input|Connection for 32 MHz crystal||
C1|Dec 01|Power|1.1 V regulator supply decoupling||
D2|P0.00 (XL1)|Digital I/O|General purpose I/O||XL1|Analog input|Connection for 32.768 kHz crystal||
D23|Dec 03|Power|Power supply, decoupling||
E24|Dec 06|Power|1.3 V regulator supply decoupling||
F2|P0.01 (XL2)|Digital I/O|General purpose I/O||XL2|Analog input|Connection for 32.768 kHz crystal||
F23|VSS_PA|Power|Ground (radio supply)||
G1|P0.26|Digital I/O|General purpose I/O||
H2|P0.27|Digital I/O|General purpose I/O||
H23|ANT|RF|Antenna connection|See Reference circuitry on page 583|
J1|P0.04 (AIN2)|Digital I/O|General purpose I/O||AIN2|Analog input|Analog input||
J24|P0.10 (NFC2)|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|NFC2|NFC input|NFC antenna connection||
K2|P0.05 (AIN3)|Digital I/O|General purpose I/O||AIN3|Analog input|Analog input||
L1|P0.06|Digital I/O|General purpose I/O||
L24|P0.09 (NFC1)|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|NFC1|NFC input|NFC antenna connection||
M2|P0.07|Digital I/O|General purpose I/O||
N1|P0.08|Digital I/O|General purpose I/O||
N24|Dec 05|Power|1.3 V regulator supply decoupling||
P2|P1.08|Digital I/O|General purpose I/O||
P23|P1.07|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|
R1|P1.09|Digital I/O|General purpose I/O||
R24|P1.06|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|
T2|P0.11|Digital I/O|General purpose I/O||
T23|P1.05|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|
U1|P0.12|Digital I/O|General purpose I/O||
U24|P1.04|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|
V23|P1.03|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|
W1|VDD|Power|Power supply||
W24|P1.02|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|
Y2|VDDH|Power|High voltage power supply||
Y23|P1.01|Digital I/O|General purpose I/O|Standard drive, low frequency I/O only|
AA24|SWDCLK|Debug|Serial wire debug clock input||
AB2|DCCH|Power|DC/DC converter output||
AC5|DECUSB|Power|3.3 V regulator supply decoupling||
AC9|P0.14|Digital I/O|General purpose I/O||
AC11|P0.16|Digital I/O|General purpose I/O||
AC13|P0.18 nRESET|Digital I/O|General purpose I/O|QSPI/CSN|
AC15|P0.19|Digital I/O|General purpose I/O|QSPI/SCK|
AC17|P0.21|Digital I/O|General purpose I/O|QSPI|
AC19|P0.23|Digital I/O|General purpose I/O|QSPI|
AC21|P0.25|Digital I/O|General purpose I/O||
AC24|SWDIO|Debug|Serial wire debug I/O||
AD2|VBUS|Power|5 V input for USB 3.3 V regulator||
AD4|D-|Digital I/O|USB D-|USB|
AD6|D+|Digital I/O|USB D+|USB|
AD8|P0.13|Digital I/O|General purpose I/O||
AD10|P0.15|Digital I/O|General purpose I/O||
AD12|P0.17|Digital I/O|General purpose I/O||
AD14|VDD|Power|Power supply||
AD16|P0.20|Digital I/O|General purpose I/O||
AD18|P0.22 (AD20)|Digital I/O|General purpose I/O|QSPI|AD20|P0.24|Digital I/O|General purpose I/O|
AD22|P1.00|Digital I/O|General purpose I/O|QSPI|
AD23|VDD|Power||Power supply|

* https://github.com/adafruit/Adafruit_nRF52_Bootloader#how-to-use


### E73-2G4M08S1C Pinout

![E73-2G4M08S1C Pinout](https://i.imgur.com/E21XkfW.jpg)

![E73-2G4M08S1C Size](https://camo.githubusercontent.com/6debec873725a8dafb4ef04175977062d888e819/68747470733a2f2f692e696d6775722e636f6d2f7350336f5149362e706e67)

![E73-2G4M08S1C Photo](https://i.imgur.com/GCmDOfN.png)

## E73-2G4M08S1C Schematic

![](https://i.imgur.com/RRqmXEO.jpg)

## References

* https://infocenter.nordicsemi.com/pdf/nRF52840_PS_v1.1.pdf (nRF52840 Product Specification)
* http://www.ebyte.com/en/downpdf.aspx?id=445 (E73-2G4M08S1C schematic and notes)



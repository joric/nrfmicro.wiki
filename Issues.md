### Lags

Stock QMK nrf52 is pretty laggy. Use these settings from [let's split BLE config.h](https://github.com/sekigon-gonnoc/qmk_firmware/blob/nrf52/keyboards/lets_split_ble/config.h) to make it better.

```
#define BLE_NUS_MIN_INTERVAL 30 // default 60
#define BLE_NUS_MAX_INTERVAL 60 // default 75
#define BLE_HID_MAX_INTERVAL 80 // default 90
#define BLE_HID_SLAVE_LATENCY 10 // default 4
```
It's all usually the smaller the faster, and bigger values save the battery life (e.g. use smaller `BLE_HID_SLAVE_LATENCY` if master-slave link lags). More info here https://github.com/sekigon-gonnoc/BLE-Micro-Pro (in Japanese). Also this guy talks about lags on QMK nrf52 (in Japanese): https://log.brdr.jp/post/395. Also follow this reddit thread: https://redd.it/brcxha. 

### Pairing

#### Slave to Master
Hardware shortcut that resets bonds on the slave keyboard could be hard to find. Check out the code, it's usually first 3 keys on the row0.

#### Master to the computer
Note that in the old version to reconnect master to the computer you had to restart advertising without whitelist yet again, it did not connect automatically (now there is a define that fixes that, `ENABLE_STARTUP_ADV_NOLIST`).

### nrf52832-related issues (NOT nRFMicro, rather BLueMicro)

Bootloader I used for nRF52832 is `feather_nrf52832_bootloader-0.2.6_s132_6.1.1.hex`.

If there's no radio, try flashing `app_valid_setting_apply_nRF52832.hex`:
```
:020000040007F3
:10F000000100000000000000FE000000FFFFFFFF05
:00000001FF
```

### Battery leak

It's been recently discovered that battery could leak from LEDs (apparently there's still current when LEDs are off).
All RGB Keyboards are affected (Corne, Helidox, etc.). According to specs, ws2812 LEDs draw 1mA of current when off:

* https://cdn-shop.adafruit.com/product-files/1138/SK6812+LED+datasheet+.pdf
* https://www.pjrc.com/how-much-current-do-ws2812-neopixel-leds-really-use/

Possible solutions would be desoldering ALL LEDs OR cutting VCC line on the Corne/Helidox boards (and maybe adding a switch).

#### Desolder ALL the LEDs

You need to desolder ALL of them because they're all wired to the power bus in parallel.

#### Add a power switching circuit to the nRFMicro

It's been considered (hhkb-ble branch with an extra mosfet, etc.) but it's still not very power effective because it would also turn on all the LEDs.

#### Add a power switching circuit to the LEDs

It could be problematic but possible to cut through the VCC line for the LEDs on the keyboard and to add a digital switch.

Circuitjs simulation for the power switch: http://tinyurl.com/y4zxoq2r

![](https://i.imgur.com/UdTRv5C.jpg)

1. Single N-MOSFET (Si2036) disconnects GND, there's no room for the second GND net. FAIL.
2. Single P-MOSFET (AO3047) disconnects VCC at logical 1, interferes with deep sleep. FAIL.
3. The solution is **high-side switch with active-high enable pin**, as in two mosfets and a resistor.

Possible 2-FET solution (LVCC is LED VCC line, digital POWER_PIN turns LVCC on with the logical 1):

![](https://i.imgur.com/fe5iJWG.jpg)

Possible single SOT-23 package solution: [G5243A](https://www.aliexpress.com/item/32906275427.html) ([Vanxy store](https://vanxy888.aliexpress.com/store/1911309), recommended).

![](http://images.vfl.ru/ii/1513688180/e318d121/19850638_m.png)

Wire POWER_PIN to EN, GND to GND, VCC to IN, LVCC to OUT. Capacitors are not necessary.

* G5243A substitutes (high-side switch with active-high enable pin): AP2821, RT9724.
* Other possible substitutes (different pinout):
RT9711
NCP380
FP6861
RT9706
AAT4612
AAT4250
AAT4610
AAT4618
NCT3521U
MIC5214
RT9702
PI5PD2051B, 41B
PI5PD2061, 65
R5524N
LN9701
AOZ1310
YF9001
SiP4610
AAT4614
R5523N
SC1301A/B.

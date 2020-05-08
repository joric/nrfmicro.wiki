### Versions

Mind that there are also [minimal](https://github.com/joric/nrfmicro/tree/minimal) and [devel](https://github.com/joric/nrfmicro/tree/devel) branches that are yet untested.

#### 1.0

* https://oshpark.com/shared_projects/qKXfBu0d
* Added power mosfet
* Added battery pins
* Bridge pin 0.26 to pin 0.04/AIN2 using a piece of wire to read the battery voltage from the analog pin (affected versions 0.03 and 1.0, fixed in the upcoming 1.1.)

#### 0.03

* https://pcbs.io/share/rEVPb
* https://github.com/joric/nrfmicro/releases/download/0.03/nrfmicro-0.03-gerbers-oshpark.zip
* https://github.com/joric/nrfmicro/releases/download/0.03/nrfmicro-0.03-gerbers-pcbs-io.zip
* Fully reversible design with solder jumpers, doesn't matter which side is up
* Hardware Bluetooth/USB modes switch support with a dedicated mode pin
* Convenient status LEDs placement (on the front edge of the board)
* Keepout area for the better antenna reception

#### 0.02

* Full Type-C support including both PD and QC cables (also supports optional MicroUSB)
* 0.85mm drill holes to provide [spring-loaded pin headers](https://yushakobo.jp/shop/a01mc-00/) support

#### 0.01

* https://oshpark.com/shared_projects/Oe5Xs77v
* Hardware USB support with E73-2G4M08S1C (nRF52840), both Micro-USB and USB-C
* Small size MCP73831 (SOT23) and AP2112K-3.3-based LiPo charger and power circuit
* Optional Crystal (2-pin, 32.768khz) and battery ON/OFF switch (MSK-12C02)


## Soldering

### Version 0.03

* PCBs are published on PCBS.io: https://pcbs.io/share/rEVPb ($3.77 for 4 pcs with shipping, total)

![](https://i.imgur.com/rv2ljz0.jpg)

### Shipping log for 0.01

Item | Pcs | Total | Paid | Shipped | Received | Days
:--|--:|--:|:-:|:-:|:-:|:-:
[2G4M08S1C Modules](https://www.aliexpress.com/item//32944356249.html) | 2 | $14.78 | 2019-02-18 | 2019-02-19 | 2019-03-06 | 16
[OSHPark PCBs 0.01](https://oshpark.com) | 3 | $4.70 | 2019-02-23 | 2019-03-06 | 2019-03-23 | 28


### Shipping log for 0.03

Item | Pcs | Total | Paid | Shipped | Received | Days
:--|--:|--:|:-:|:-:|:-:|:-:
[SMDs from Vanxy](https://vanxy888.aliexpress.com/store/1911309) | 1 | $11.38 | 2019-04-23 | 2019-04-27 | 2019-05-06 | 13
[PCBS.io PCBs 0.03](https://pcbs.io/share/rEVPb) | 4 | $3.77 | 2019-04-23 | 2019-05-02 | 2019-05-14 | 21
[2G4M08S1C Modules](https://www.aliexpress.com/item//32944356249.html) | 2 | $14.78 | 2019-04-23 | 2019-05-05 | 2019-05-17 | 24

## RGB Issues

* LEDs only light up with USB plugged in

See https://github.com/sekigon-gonnoc/qmk_firmware/issues/28

Figures out it was an explicit condition in ws2812 driver:
```patch
diff --git a/drivers/nrf52/ws2812.c b/drivers/nrf52/ws2812.c
index 048f020ff..57b5f8ec5 100644
--- a/drivers/nrf52/ws2812.c
+++ b/drivers/nrf52/ws2812.c
@@ -38,10 +38,7 @@ void pwm_handler(nrfx_pwm_evt_type_t event_type) {
 }
 
 void ws2812_setleds(LED_TYPE *ledarray, uint16_t number_of_leds) {
-  if (nrfx_power_usbstatus_get() == NRFX_POWER_USB_STATE_CONNECTED ||
-      nrfx_power_usbstatus_get() == NRFX_POWER_USB_STATE_READY) {
-    ws2812_setleds_pin(ledarray, number_of_leds, RGB_DI_PIN);
-  }
+  ws2812_setleds_pin(ledarray, number_of_leds, RGB_DI_PIN);
 }
 
 void ws2812_setleds_pin (LED_TYPE *ledarray, uint16_t number_of_leds,uint8_t pinmask){
```

There are still numerous EEPROM problems in the Sekigon's QMK version ([nrf52 fork](https://github.com/sekigon-gonnoc/qmk_firmware/)). First of all, `quantum/rgblight.c` doesn't support eeprom other than AVR and even with patched `rgblight.c` eeprom doesn't get written and doesn't restore saved state after reset. Maybe wrong chip or wrong bootloader, I'm investigating. Anyway, `rgblight.c` still needs those `#ifdef __AVR__` removed to even start interacting with eeprom.

**Everything RGB-related fixed by me, 8 May 2020**


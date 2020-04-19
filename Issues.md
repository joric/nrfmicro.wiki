### Battery leak via battery voltage measuring circuit

Currently I'm worried about the battery leak through the 10K/13K (external pull up/internal pull-down) pair. That'd give us about 4.2 V / 26 K = 0.16 mA, however it can be controlled from firmware (internal pull down can be turned off). Also the battery can be disconnected through the physical on/off switch.

There are two other versions of the battery voltage measuring circuit pointed out here:

* https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/measuring-lithium-battery-voltage-with-nrf52

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-04-DZ-943/5086.schemeit_2D00_project-_2800_7_2900_.png)

(Leakage current 4.2 V / 2.8 MΩ = 1.5 uA)

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-04-DZ-943/0172.schemeit_2D00_project-_2800_8_2900_.png)

(Leakage current 4.2V / (10MOhm + 4MOhm) = 300nA)

Mind that they require an extra resistor and possibly a capacitor, and the PCB space is very limited.

### Battery leak on RGB keyboards

It's been discovered that battery could leak from LEDs (apparently there's still current when LEDs are off).
All RGB Keyboards are affected (Corne, Helidox, etc.). According to specs, all sk6812 or ws2812 LEDs draw 1mA of current when off (see "Static power consumption" in the pdf):

* https://cdn-shop.adafruit.com/product-files/1138/SK6812+LED+datasheet+.pdf
* https://www.pjrc.com/how-much-current-do-ws2812-neopixel-leds-really-use/

Possible solutions would be desoldering ALL LEDs OR cutting VCC line on the Corne/Helidox boards (and maybe adding a software-controllable switch).

#### Global power mosfet

I've added a global power mosfet that turns off external GND (since 1.0). The schematic (taken from Hasu Alt controller) is somewhat flawed, it leaks current if the pin is not in the Hi-Z state. You can significantly reduce battery leak with 100K or even 1M resistor, I'm leaning towards 1M.

```
<Joric> hasuTMK, can you please elaborate about power control from Alt controller?
apparently when power pin is GND it leaks about 0.5 mA straight to the ground. or not?
how to make it battery friendly?
<Joric> people say 100K or even 1M will do, mosfet doesn't need much current
<Joric> i'm just wondering what were you thinking
<hasuTMK> It is just for sake of my assembly process. I also think you can use those values.
```

We can replace R = 10K with R = 1M (gate charge q = 3nС max, at Vgs = 4.5V). After that we get only 3.3uA leakage current (I = 3.3V/1M) with ~ 900uS mosfet opening time (t = q/I = 3nC/3.3uA).

![](https://i.imgur.com/iUnn78r.jpg)

Power saving should be fine, because you can keep LEDs turned off indefinitely and the matrix still works (it's connected to its own GND bus through the MCU). Also nRF52 GPIO state is [retained in deep sleep mode](https://devzone.nordicsemi.com/f/nordic-q-a/19942/gpio-state-during-deepest-sleep-mode) so it's possible to keep the LOW state on the power pin even during a deep sleep.

#### Keyboard mods (new keyboards with old controllers)

You can also try adding power switching circuit to the keyboard. It could be problematic but possible to cut through the VCC line for the LEDs on the keyboard and to add a digital switch. You can cut off the OLED screen as well.

Circuitjs simulation for the power switch: https://tinyurl.com/t9ayker

[![](https://i.imgur.com/eMkYgma.jpg)](https://tinyurl.com/t9ayker)

The "[Hasu scheme](https://github.com/tmk/HHKB_controller/blob/master/schematic/HHKB_controller_revG.pdf)" sets power pin (PORTD) to low to disable switchboard, "input with pull-up" is related to the matrix output (PORTB). See [hhkb_avr.h](https://github.com/tmk/tmk_keyboard/blob/master/keyboard/hhkb/hhkb_avr.h#L51). So we just set mosfet pin to High for ON and set it Low for OFF.

```cpp
static inline void KEY_POWER_OFF(void) {
    /* input with pull-up consumes less than without it when pin is open. */
    DDRB = 0x00; PORTB = 0xFF;          // change pins input with pull-up
    DDRD |= (1<<4); PORTD &= ~(1<<4);   // MOS FET switch off
}
```

So the options are:

1. Single N-MOSFET (Si2036) disconnects GND, usually there's no room for the second GND net.
2. Single P-MOSFET (AO3047) disconnects VCC at 1, interferes with deep sleep on some MCUs
3. Two mosfets and a resitor, as in high-side switch with active-high enable pin.

Possible 2 mosfet solution (LVCC is LED VCC line, digital POWER_PIN turns LVCC on with the logical 1):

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

### Reception

Stock QMK nrf52 is pretty laggy. Use these settings from [let's split BLE config.h](https://github.com/sekigon-gonnoc/qmk_firmware/blob/nrf52/keyboards/lets_split_ble/config.h) to make it better.

```
#define BLE_NUS_MIN_INTERVAL 30 // default 60
#define BLE_NUS_MAX_INTERVAL 60 // default 75
#define BLE_HID_MAX_INTERVAL 80 // default 90
#define BLE_HID_SLAVE_LATENCY 10 // default 4
```
It's all usually the smaller the faster, and bigger values save the battery life (e.g. use smaller `BLE_HID_SLAVE_LATENCY` if master-slave link lags). More info here https://github.com/sekigon-gonnoc/BLE-Micro-Pro (in Japanese). Also this guy talks about lags on QMK nrf52 (in Japanese): https://log.brdr.jp/post/395. Also follow this reddit thread: https://redd.it/brcxha. 

### Bluetooth pairing

One could experience problems with Bluetooth pairing between the halves or to the computer.

#### Slave to Master
Hardware shortcut that resets bonds on the slave keyboard could be hard to find. Check out the code, it's usually first 3 keys on the row0 (hold while powering on).

#### Master to computer
Note that in the old version to reconnect master to the computer you had to restart advertising without whitelist yet again, it did not connect automatically (new define `ENABLE_STARTUP_ADV_NOLIST` fixes that issue). You also need to reset the bonds beforehand (it's easier on master, usually defined in the keymap).





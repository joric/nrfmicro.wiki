I'm using 301230 (301230 means 3.0 x 12 x 30 mm) Li-Po batteries, they sit flush and fit snugly between two hotswap headers (read the [[Socketing]] article about the hotswap headers).

* https://www.aliexpress.com/item/32831998939.html 301230 batteries, 80(110?) mAh, $8.81 for 10 pcs

Use RAW and GND or B+ and B- pins for the battery (those pairs of pins are internally connected so they are essentially the same). Avoid reverse polarity (charger ICs usually fry first)!

Note that a few keyboards have RAW and VCC pins connected together (namely [Helix](https://github.com/MakotoKurauchi/helix) and [Gherkin](http://www.40percent.club/2016/11/gherkin.html)). You may just not solder RAW pin to the keyboard as a workaround.

## Video

* https://youtu.be/CsANtp6a3YU?t=166

[![](https://i.imgur.com/ZJabnat.jpg)](https://youtu.be/CsANtp6a3YU?t=166)

## Capacity

Latest batches come without 110 mAh printing. I'm not sure if they are 110 mAh or 80 mAh (probably the latter, they are pretty small, but all the 301230 batteries, even declared as 110 mAh look precisely the same). New batch vs old batch, [same seller](https://www.aliexpress.com/item/32831998939.html):

![](https://i.imgur.com/EnNckLC.jpg)

## Charging

Charging current is set by the PROG pull-down resistor, `Icharge = 1000V/Rprog`. Safe charging current in mA roughly equals battery capacity in mAh ([1C rate](https://www.large.net/news/8du43qb.html)) and default batteries are about 100 mAh so default soldered PROG resistor is 10K. 

If you want 2500 mAh battery, mind that charging it at 100 mA would take 25 hours. Charging current is also limited by the USB port (USB 2.0 is 500 mA) and the charger (TP4054/MCP73831 both rated for about 500 mA), so the best you can do is replace 10K resistor with a 2K resistor for 500 mAh so the least it would take is about 5 hours.

Software control (with the PROG resistor wired to the GPIO pin) adds more options with 13K internal pull-down:

* 10K resistor (100 mAh default) with 13K pull-down option: 1000/(10+13) ~= 43 mA (for LIR2032 coin cell batteries)
* 2K resistor (500 mAh default) with 13K pull-down option: 1000/(2+13) ~= 67 mA (for small Li-Po batteries)


```cpp
nrf_gpio_cfg_input(PROG_PIN, NRF_GPIO_PIN_NOPULL); // charger disabled (PROG pin set to float)
nrf_gpio_cfg_output(PROG_PIN); nrf_gpio_pin_write(PROG_PIN, 0); // just the onboard resistor
nrf_gpio_cfg_input(PROG_PIN, NRF_GPIO_PIN_PULLDOWN); // onboard resistor and 13K internal pulldown
```

![](https://i.imgur.com/BFLW5bb.jpg)

## Non-chargeable batteries

You also could use non-chargeable batteries (setting PROG pin to float is the official way of disabling the charger). Thus, newer nRFMicro revisions can disable the charger in software (except 1.4), older versions need desoldering the PROG resistor.

Also see [[QMK]] article about charger configuration.

## Misc

### Measuring battery voltage while charging

It's possible to monitor battery voltage accurately while charging. You'd need to disable the charger to see the lipo's actual value.

_you will need to occasionally stop the charge current to read the battery voltage at open load. This will help you correctly find the actual State Of Charge (SOC)_

* https://electronics.stackexchange.com/questions/428217/how-to-measure-the-battery-voltage-while-charging

Currently there's no place on the board for another SOT23 mosfet to cut power off the charger.  Possible solution could be using MCP73811, which has enable pin (CE) and also can digitally switch between 85 mA and 450 mA, that could be useful for handling different batteries (recommended charging current is at most 1x capacity, e.g. 100 mA for 100 mAh battery).

Simple chargers such as TP4054 can be disabled by setting PROG ping to float (this is official documented way of disabling those chargers).

**WARNING: MCP73811 is not MCP73831 compatible, the pinout is different, they work differently!**

* http://ww1.microchip.com/downloads/en/DeviceDoc/22036b.pdf (MCP73811 datasheet)
* http://ww1.microchip.com/downloads/en/DeviceDoc/20001984g.pdf (MCP73831 datasheet)

![](https://i.imgur.com/iWEuzSE.png)

If you're wondering what's MCP73812 it has CE pin but doesn't have digital power selector, it's Rprog-controlled.

### MCP73811

* 3.1 Charge Enable Input (CE)
A logic High enables battery charging. A logic Low
disables battery charging. The charge enable input is
compatible with 1.8V logic.

* 3.5 Current Regulation Set (PROG)
For the MCP73811, the current regulation set input
(PROG) functions as a digital input selection. A logic
Low selects a 85 mA charge current; a logic High
selects a 450 mA charge current.

Sadly MCP73811 are kind of rare and expensive, the cheapest I could find cost $0.50 a piece:

* https://www.aliexpress.com/item/32977687533.html (MCP73811T-420IOT, $10 for 20 pcs)

### Other chargers

* There's a whole bunch of SOT-23-5 chargers it seems ([TP4054, TP4055, TP4065](https://www.aliexpress.com/item/4001017358928.html)), all SOT-23-5 all MCP73831 clones. Using MCP73831 at the time probably was a bad decision, it's just that Adafruit feather uses it. It's worth to go with TP4054 next time. The cheapest substitute with the english datasheet is LN2054Y42AMR.

* For the future builds, note that disabling a charger that uses a pre-defined current set with a PROG resistor (such as TP4054 and MCP73831) is super easy, you don't need MCP73811 with EN pin. Just cut the line after the resistor and put a pin there. Set it to 0 to enable, set it to input (default high-z state) to disable. It's the official documented way to disable a charger.

![](https://i.imgur.com/jSSHjzq.png)

* It's probably even better when the charger is disabled by default, people using non-chargeable batteries all the time, getting a Li-Po is somewhat more complicated.

* You could try to get rid of the battery measuring voltage divider altogether (minus 2 resistors) and use internal input [VDDHDIV5](https://devzone.nordicsemi.com/f/nordic-q-a/46513/how-to-measure-battery-voltage-4-2v-3-0v-without-external-resistors-on-nrf52840) of SAADC (still needs 10 uH inductor for the high voltage mode). Sadly, without the divider you can't measure the battery when the USB is on.

* It's probably worth considering using a smarter charger, like STC3100 with a built in battery gauge (current in/current out over time), but it's controlled via I2C, so that might be too complicated and it's pretty expensive overall: STC3100 costs $1-$1.5 while SOT-23-5 TP4054 or TP4055 cost like $0.05. Current gives way more accurate measurement in terms of battery capacity though, voltage is superflat almost the entire discharge time.

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-discussions-components-files/4/e3e3e3e3.png)

### Battery voltage measuring circuit

Currently I'm worried about the battery leak through the 10K/13K on nRMicro 1.x (external pull up/internal pull-down) pair. That'd give us about 4.2 V / 26 K = 0.16 mA, however it can be controlled from firmware (internal pull down can be turned off). Also the battery can be disconnected through the physical on/off switch.

There are two other versions of the battery voltage measuring circuit pointed out here:

* https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/measuring-lithium-battery-voltage-with-nrf52

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-04-DZ-943/5086.schemeit_2D00_project-_2800_7_2900_.png)

(Leakage current 4.2 V / 2.8 MΩ = 1.5 uA)

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-04-DZ-943/0172.schemeit_2D00_project-_2800_8_2900_.png)

(Leakage current 4.2V / (10MOhm + 4MOhm) = 300nA)

You can also try using a pfet controlled by a mcu pin with a capacitor in series, that way there's no leakage, apart from the iq from the pfet (via @gms):

![](https://i.imgur.com/hNSugwp.png)

This article is about adding RGB backlighting to wireless keyboards (RGB LEDs consume up to 1 mA each when off).

Note that nRFMicro doesn't have the battery leak issue anymore (software controlled EXT_GND since 1.0, EXT_VCC since 1.2).

## Battery leak issue on RGB keyboards

It's been discovered that battery could leak from LEDs (apparently there's still current when LEDs are off).
All RGB Keyboards are affected (Corne, Helidox, etc.). According to specs, all sk6812 or ws2812 LEDs draw 1mA of current when off.

* https://cdn-shop.adafruit.com/product-files/1138/SK6812+LED+datasheet+.pdf (see "Static power consumption")
* https://www.pjrc.com/how-much-current-do-ws2812-neopixel-leds-really-use/

Possible solutions would be desoldering ALL LEDs or cutting VCC line on the Corne/Helidox boards or/and adding a software-controllable
switch to the power bus. The only source of power on the keyboard is the keyboard controller so if we disconnect VCC or GND pins internally,
we completely prevent the battery leak.

### P-MOSFET-based switch (disabling external VCC)

You could try disabling external VCC bus with a P-MOSFET. The 2M pull-up resistor keeps the switch open if the control pin is floating, there's a tradeoff between battery leak (I = 3.3V/2M = ~1.65 uA) and mosfet opening time (t = 3nC/3.3V*2M = ~1800uS).

You can keep LEDs turned off indefinitely and the keyboard matrix still works (it's connected to its own bus through the MCU). The GPIO state is [retained in deep sleep mode](https://devzone.nordicsemi.com/f/nordic-q-a/19942/gpio-state-during-deepest-sleep-mode) so it's possible to keep the High state on the power pin even during a deep sleep, thus preserving the battery. All the latest editions of nRFMicro use this method.

It works in reverse: High - Off, Normally On (low is also On). High level on the POWER_PIN cuts off EXT_VCC output.

![](https://i.imgur.com/x4iiw9G.jpg)

### N-MOSFET-based switch (disabling external GND)

nRFMicro boards prior to 1.2 were cutting off external GND (not VCC). The schematic (taken from Hasu Alt controller) is somewhat flawed, it leaks current if the pin is not in the Hi-Z state (set the pin to input to save power). You can significantly reduce battery leak with 100K, 1M or even 2M resistor.

```
<Joric> hasuTMK, can you please elaborate about power control from Alt controller?
apparently when power pin is GND it leaks about 0.5 mA straight to the ground. or not?
how to make it battery friendly?
<Joric> people say 100K or even 1M will do, mosfet doesn't need much current
<Joric> i'm just wondering what were you thinking
<hasuTMK> It is just for sake of my assembly process. I also think you can use those values.
```

You can replace R = 10K with R = 1M (gate charge q = 3nС max, at Vgs = 4.5V). After that we get only 3.3uA leakage current (I = 3.3V/1M) with ~ 900uS mosfet opening time (t = q/I = 3nC/3.3uA).

![](https://i.imgur.com/iUnn78r.jpg)


### LDO-based switch (EN pin)

Another possible solution is to use a single 3.3V or 5V LDO (Low Dropout Regulator) to control VCC output. There's EN pin on the regulator that enables output voltage at a logical High, so you get both regulated output and a trigger without pull-up resistors. You can use AP2112K-3.3-TRG1 in SOT-23-5 package, they cost just $6 for 100 pcs, or 6 cents a piece:

* https://www.aliexpress.com/item/32527338845.html (AP2112K-3.3-TRG1, $6 for 100 pcs)

The problem is to use it you would need a second LDO (or use an internal LDO if any) to power MCU separately.

### Other methods

You can also try adding power switching circuit to the keyboard. It could be problematic but possible to cut through the VCC line for the LEDs on the keyboard and to add a digital switch. You can cut off the OLED screen as well.

Circuitjs simulation for the power switch: https://tinyurl.com/t9ayker

[![](https://i.imgur.com/eMkYgma.jpg)](https://tinyurl.com/t9ayker)

The "Hasu scheme" (see [HHKB_controller_revG.pdf](https://github.com/tmk/HHKB_controller/blob/master/schematic/HHKB_controller_revG.pdf)) sets power pin (PORTD) to low to disable switchboard ("input with pull-up" is not related to the power switch, it's another circuit, matrix output, PORTB). See [hhkb_avr.h](https://github.com/tmk/tmk_keyboard/blob/master/keyboard/hhkb/hhkb_avr.h#L51). For the power switch we just set mosfet pin to High for ON and set it Low for OFF.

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
3. Two mosfets and a resitor to model high-side switch with active-high enable pin.
4. Solid state relay (also high-side switch with active-high enable pin).
5. Voltage regulator and the EN pin (also high-side switch with active-high enable pin).

Possible 2 mosfet solution (LVCC is LED VCC line, digital POWER_PIN turns LVCC on with the logical 1):

![](https://i.imgur.com/fe5iJWG.jpg)

Possible solid state relay solution in SOT-23-5: [G5243A](https://www.aliexpress.com/item/32906275427.html) ([Vanxy store](https://vanxy888.aliexpress.com/store/1911309)).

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

Possible LDO solution in SOT-23-5: AP2112K-3.3-TRG1, XC6220B331MR-G, generally all the LDO regulators with the EN pin.


## Diode overheating issue

Schottky diode on the USB input (1N5819 in SOD-323 package) rated 350 mA, full LED matrix that can draw up to 900 mA (60 LEDs at 15 mA) so it can lead to overheating of the diode. Most SOD-323 diodes seem to have 350 mA continiuous forward current. There are rare power diodes such as 0.5 mA B0540WS-7 or 3A BAT60B. Note that SOD-323F package is sligthly better for SMD soldering (flatter).

* https://www.aliexpress.com/item/1005001498312983.html BAT60B (SOD-323), rated current is 3A



## Battery Life

### QMK
Author of https://github.com/sekigon-gonnoc/BLE-Micro-Pro commented on battery life on twitter:

* https://twitter.com/_gonnoc/status/1108306431579553794

_It higly depends on configuration and connection parameters which determine delay. With default parameters in master-slave configuration, current is 300uA while typing, <100uA in stanby (keyboard is connecting but you don't type), and <1uA in deep-sleep mode (no connection)._

So at 0.2mA average it discharges a 110 mAh battery in about 110/0.2 = 550 hours (22 days). With 2500 mAh battery that would be about 2500/0.2 = 12500 hours (520 days, 1.4 years).

### Bluemicro

Check out this video by [jpconstantineau](https://github.com/jpconstantineau) (he got 1.2-1.6 mA average while typing): https://youtu.be/bMEYIw4oQrw

_When powered up, the keyboard uses an average current between 1.2 mA and 1.6 mA. The current varies depending on whether the keyboard is connected to a computer, broadcasts BLE and also depends on keys being pressed or not._

_The high current peaks you see on the trace are when the radio of the nrf52 is broadcasting.  What has the most impact on current between the peaks is whether the processor in the nrf52 goes in low power mode until the next timer interrupt.  If the processor never goes in low power mode, the average current of 1.2-1.5 mA can go as high as 7.5mA!_

### Summary

I don't think QMK is really better than [[Bluemicro]] firmware in terms of battery life, 0.3 mA peak current looks unrealistic, I'd say it's rather somewhere in the 1.5 mA range.

Both QMK and Bluemicro work for about 2 weeks on a 110 mAh 301230 battery which averages to about 110/(14*24) ~= 0.3 mA of constant current (2500 mAh battery could last for about a year).

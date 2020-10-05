### PCBs

PCB gerbers for version 1.1 are now published on PCBS.io. I tried OSHPark's "After Dark" option (clear mask, black substrate) but the black mask on PCBS.io seems more practical. You may download or order it here:

* https://pcbs.io/share/46enW ($3.77 for 4 pcs, free international shipping from Miami FL, preferred)
* https://oshpark.com/shared_projects/4ov7EnoB (better quality, $4.70 for 3 pcs with shipping)

### Bill of materials

You can use either Aliexpress or [LCSC](https://lcsc.com/) (the latter was shipping [JLCPCB](https://jlcpcb.com/) boards in the same box). Mind that LCSC doesn't usually have [E73-2G4M08S1C](https://www.aliexpress.com/wholesale?catId=0&SearchText=E73%202G4M08S1C) modules and [MSK-12C02](https://www.aliexpress.com/wholesale?catId=0&SearchText=MSK%2012C02) switches in stock. Latest LCSC-compatible BOM: [nrfmicro_0_03_BOM.xlsx](https://github.com/joric/nrfmicro/releases/download/0.03/nrfmicro_0_03_BOM.xlsx).

I'd really recommend [Vanxy](https://vanxy888.aliexpress.com/store/1911309) Aliexpress store instead of LCSC. Small components for 10 boards cost about $10, and for extra $2 you can ship them all in a single package with a trackable shipping.

Name | LCSC PN | Qty | Package | Value | Description | Aliexpress
---|---|:-:|---|---|---|---
U1   |C331405|1|SMD|2G4M08S1C|E73 nRF52840|[$3-$5 / 1](https://www.aliexpress.com/wholesale?catId=0&SearchText=E73%202G4M08S1C)
J2   |C165948|1|SMD|MC-372| USB-C 16-pin     |[$0.19 / 1](https://www.aliexpress.com/item//32840308311.html)
R1,R3|C14675 |2|0603|100K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R2,R8,R9   |C98220 |3|0603|10K | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R4,R5|C105580|2|0603|5.1K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R6,R7|C22548 |2|0603|1K | SMD Resistor         |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
D3   |C84263 |1|0603|Red | SMD LED             |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html)
D2   |C84266 |1|0603|Blue | SMD LED            |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html)
C1-C3|C1691  |3|0603|10uF | SMD Capacitor      |[$1.69 / 100](https://www.aliexpress.com/item//32810080463.html)
Q1   |C351408|1|SOT-23-3 | AO3407 | P-MOSFET   |[$0.95 / 50](https://www.aliexpress.com/item//32491247912.html)
D1   |C82544 |1|SOD-123 |1N5819| Schottky Diode|[$0.84 / 100](https://www.aliexpress.com/item//32849879904.html)
U3   |C51118 |1|SOT-23-5|AP2112K-3.3|VCC Regulator|[$0.81 / 10](https://www.aliexpress.com/item//32884059737.html)
U4   |C14879 |1|SOT-23-5|MCP73831|Li-Po Charger |[$1.02 / 10](https://www.aliexpress.com/item//32714249253.html)
Y1   |C13712 |1|TH 2*6mm| 32.768KHz | Crystal (opt.)|[$0.87 / 10](https://www.aliexpress.com/item//32833684573.html)
J1   |C40943 |1|5P |5P 4 legs|MicroUSB (opt.)|[$0.46 / 10](https://www.aliexpress.com/item//32868434389.html)
SW1  |C16168 |1|SMD | MSK-12C02 | SPDT Switch   |[$1.31 / 10](https://www.aliexpress.com/item//32856542440.html)
Q2   |C88051|1|SOT-23-3 | AO3406 | N-MOSFET   |[$0.95 / 50](https://www.aliexpress.com/item/33020379198.html)

* Blue LED comes with Red LED (5 colors 20 pcs each, you also get other colors)
* The 32.768 kHz external crystal is optional (QMK firmware does not use it), also see [1610 ones](https://www.aliexpress.com/item/33012635917.html)
* MicroUSB is an option to replace USB-C (you can solder either of those)

### Soldering

This board does not need a hot air station, and can be done entirely with a soldering iron.

The soldering scheme for 1.1 is the same as for 1.0. Previous versions moved to [[Archive]].

![](https://i.imgur.com/yiNclo1.jpg)


* The 4.7K resistor sets Li-Po charging current (1000/Rprog, so 1000/4.7 ~= 212 mA). Replaced with 10K so it could charge 100 mA batteries at 1C rate (Icharge = 1000V/Rprog). You can use 5.1K for large batteries (1000/5.1K ~= 196 mA).

* E73 modules are a little bit too [large](https://i.imgur.com/0ePD3N0.jpg) to fit between two hotswap headers when the board is flipped, so you might want to file the sides a little bit (~0.1mm) before soldering.

* Pre-tin and flux inner pads. Use solder wick to level the module. After soldering the outer pads, heat inner pads from the other side. If there's no contact scrape them with a thin wire through the holes and add more solder, if needed.

* Put some tape over MicroUSB pads before soldering the USB-C connector. It works fine without that (there's a small gap) but it's better to make sure that they are insulated.

* Version 1.0 needs bridging 0.26 to analog pin (0.04/AIN2) to read the actual battery voltage (version 1.1 already has this bridge).


### Solder Jumpers

Many split keyboards use upside down mounted Pro Micros. You can use solder jumpers to keep the antenna side up. top 4 rows of pins can be flipped by those jumpers, bottom 8 rows of pins could be just remapped, see [custom_board.h](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/board/custom_board.h) (build with `CFLAGS +=-DFLIPPED_NRFMICRO`).

* regular Pro Micro - solder jumpers on the antenna side (bluetooth module side)
* flipped Pro Micro - solder jumpers on the on/off switch side (keeps antenna side up) 

### Indicator LEDs

Onboard Red LED should blink if battery is not connected or the power switch is off, it's normal (it's wired directly to the charger). Onboard Blue LED is internally connected to the unused pin (P1.10) and controlled from firmware.


### External Crystal

The 32.768 kHz external crystal (xtal) could improve battery life (just a tad, [about 0.008 mA](https://devzone.nordicsemi.com/f/nordic-q-a/19/what-s-the-benefit-of-having-an-external-32-khz-crystal)) and help running precompiled 3-rd party firmware. You can solder it directly to the module as shown [here](https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061#158061) or [here](https://i.imgur.com/pX2y39k.jpg) (just two pins - XL1/XL2, no capacitors, and no grounding needed). You can switch to the external crystal by setting source to `NRF_CLOCK_LF_SRC_XTAL` in `custom_board.h` (default QMK firmware does not use it). There are also [smaller crystals](https://www.aliexpress.com/item/33012635917.html) in 1610 package, similar to 0603 (1610 is 1.6 x 1.0mm, 0603 is 1.55 x 0.85 mm). They also can be soldered directly to the module.

### Issues

* Double reset doesn't work

There's an issue with Reset because GND is off by default, use tweezers on B- and RST instead of GND and RST to reset the module (double reset to open the USB drive). Software solution would be checking if usb is USB plugged in and enabling the power automatically (fixed in latest firmware). You can also send "dfu" to the serial port. Affected revisions are 1.0 and 1.1.

### Videos

Soldering and flashing nRFMicro 0.03 (https://youtu.be/hTTLyR1nII0):

[![](http://img.youtube.com/vi/hTTLyR1nII0/hqdefault.jpg)](https://youtu.be/hTTLyR1nII0)

Making wireless Jorne Classic 2.1 with nRFMicro 1.1:

[![](http://img.youtube.com/vi/CsANtp6a3YU/hqdefault.jpg)](https://youtu.be/CsANtp6a3YU)

* https://youtu.be/ZUOJoJSWu-E video from [jpconstantineau](https://www.reddit.com/user/jpconstantineau) about E73 soldering
* https://youtu.be/3ojTlSJr4NA another video from [jpconstantineau](https://www.reddit.com/user/jpconstantineau)
* https://youtu.be/7bNX6ZIGcIc assembling nRFMicro 1.1
* https://youtu.be/CsANtp6a3YU assembling a wireless keyboard

Youtube search:  https://www.youtube.com/results?search_query=nrfmicro

### TRRS cable messes up the Switch pin on nRFMicro 1.1

nRFMicro powered directly from VCC pin (from TRRS) affects switch pin status.
I have no idea why. Something to do with the software pulldown on 0.26 or the ADC PWM on 0.04, I guess.
Kind of a serious issue, because switch pin is responsible for switching between USB/BT modes. Possible solution would be reading analog ADC data from pin 0.04 (check if it's more than 1V).

![](https://i.imgur.com/nXk1p7F.png)

The way it works now is there's always a wireless connection between the slave and the master even if the master is in USB mode and both batteries are off. I just can't determine if battery is off because switch pin (aka battery presence pin) on the slave half is always 1. I'll fix that in the upcoming 1.2.

Regarding TRRS vs TRS - not sure if 3-wire cable transport actually works now, the firmware seems to have 4-wire I2C-transport only, no serial duplex (I don't have an I2C-compatible keyboard at the moment). But it's a VCC-only issue so transport doesn't really matter.

### Video
[![](http://img.youtube.com/vi/RLjTftCp_GA/maxresdefault.jpg)](https://youtu.be/RLjTftCp_GA)

### Measuring battery voltage while charging

It's currently impossible to monitor battery voltage while charging, you will always get the charging voltage (4.2V) and the battery would always appear 100% charged when the USB is plugged in. You'd need to disable the charger to see the lipo's actual value.

_you will need to occasionally stop the charge current to read the battery voltage at open load. This will help you correctly find the actual State Of Charge (SOC)_

* https://electronics.stackexchange.com/questions/428217/how-to-measure-the-battery-voltage-while-charging

Currently there's no place on the board for another SOT23 mosfet to cut power off the charger.  Possible solution could be using MCP73811, which has enable pin (CE) and also can digitally switch between 85 mA and 450 mA, that could be useful for handling different batteries (recommended charging current is at most 1x capacity, e.g. 100 mA for 100 mAh battery).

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

### Battery leak via battery voltage measuring circuit

Currently I'm worried about the battery leak through the 10K/13K (external pull up/internal pull-down) pair. That'd give us about 4.2 V / 26 K = 0.16 mA, however it can be controlled from firmware (internal pull down can be turned off). Also the battery can be disconnected through the physical on/off switch.

There are two other versions of the battery voltage measuring circuit pointed out here:

* https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/measuring-lithium-battery-voltage-with-nrf52

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-04-DZ-943/5086.schemeit_2D00_project-_2800_7_2900_.png)

(Leakage current 4.2 V / 2.8 MΩ = 1.5 uA)

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-04-DZ-943/0172.schemeit_2D00_project-_2800_8_2900_.png)

(Leakage current 4.2V / (10MOhm + 4MOhm) = 300nA)

You can also try using a pfet controlled by a mcu pin with a capacitor in series, that way there's no leakage, apart from the iq from the pfet (via @gms):

![](https://i.imgur.com/hNSugwp.png)

### Battery leak on RGB keyboards

**Starting from 1.0 nRFMicro doesn't have this issue anymore (software controlled EXT_GND).**

It's been discovered that battery could leak from LEDs (apparently there's still current when LEDs are off).
All RGB Keyboards are affected (Corne, Helidox, etc.). According to specs, all sk6812 or ws2812 LEDs draw 1mA of current when off (see "Static power consumption" in the pdf):

* https://cdn-shop.adafruit.com/product-files/1138/SK6812+LED+datasheet+.pdf
* https://www.pjrc.com/how-much-current-do-ws2812-neopixel-leds-really-use/

Possible solutions would be desoldering ALL LEDs OR cutting VCC line on the Corne/Helidox boards (and maybe adding a software-controllable switch).

### Disabling external GND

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

### Disabling external VCC

You could also try disabling VCC instead of GND (not both). Possible solution with a P-Mosfet and a logical 1 for disabling external VCC (instead of logical 0 for disabling external GND, which seems less convenient). nRF52840 retains logical levels in a deep sleep mode so that should work just fine (2M resistor should be fine, it only affects mosfet opening time, t = 3nC/3.3V*2M = ~1800uS):

![](https://i.imgur.com/x4iiw9G.jpg)

### Keyboard mods (new keyboards with old controllers)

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
3. Two mosfets and a resitor, as in high-side switch with active-high enable pin.

Possible 2 mosfet solution (LVCC is LED VCC line, digital POWER_PIN turns LVCC on with the logical 1):

![](https://i.imgur.com/fe5iJWG.jpg)

Possible single SOT-23 package solution: [G5243A](https://www.aliexpress.com/item/32906275427.html) ([Vanxy store](https://vanxy888.aliexpress.com/store/1911309)).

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

**You can also just use a voltage regulator such as AP2112K, there's EN pin.**

Another possible solution (the best, IMO, and the cheapest one) is just using a 3.3V regulator for the output. So you get 3.3V regulated output AND a trigger (there's EN pin on the regulator) and the problem is solved! I'm using AP2112K-3.3-TRG1, they cost just $6 for 100 pcs, or 6 cents a piece:

* https://www.aliexpress.com/item/32527338845.html (AP2112K-3.3-TRG1, $6 for 100 pcs)

## nRFMicro 1.1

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

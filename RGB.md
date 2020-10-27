This article is about battery leaking issue on RGB keyboards (RGB LEDs consume up to 1 mA when off).

Note that nRFMicro doesn't have this issue anymore (software controlled EXT_GND since 1.0, EXT_VCC since 1.2).

### Battery leak on RGB keyboards

It's been discovered that battery could leak from LEDs (apparently there's still current when LEDs are off).
All RGB Keyboards are affected (Corne, Helidox, etc.). According to specs, all sk6812 or ws2812 LEDs draw 1mA of current when off.

* https://cdn-shop.adafruit.com/product-files/1138/SK6812+LED+datasheet+.pdf (see "Static power consumption")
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

### Disabling external VCC

You could also try disabling VCC instead of GND (not both). Possible solution with a P-Mosfet and a logical 1 for disabling external VCC (instead of logical 0 for disabling external GND, which seems less convenient). nRF52840 retains logical levels in a deep sleep mode so that should work just fine (2M resistor should be fine, it only affects mosfet opening time, t = 3nC/3.3V*2M = ~1800uS). This circuit works in reverse: High - Off, Normally On (low is also On). 

![](https://i.imgur.com/x4iiw9G.jpg)

Note that you can keep LEDs turned off indefinitely and the matrix still works (it's connected to its own GND bus through the MCU). The GPIO state is [retained in deep sleep mode](https://devzone.nordicsemi.com/f/nordic-q-a/19942/gpio-state-during-deepest-sleep-mode) so it's possible to keep the High state on the power pin even during a deep sleep.

### Using voltage regulator as a switch

Another possible solution (the best, IMO, and the cheapest one) is just using a 3.3V regulator for the output. So you get 3.3V regulated output AND a trigger (there's EN pin on the regulator) and the problem is solved! I'm using AP2112K-3.3-TRG1, they cost just $6 for 100 pcs, or 6 cents a piece:

* https://www.aliexpress.com/item/32527338845.html (AP2112K-3.3-TRG1, $6 for 100 pcs)

### Keyboard mods (new keyboards with old controllers)

You can also try adding power switching circuit to the keyboard. It could be problematic but possible to cut through the VCC line for the LEDs on the keyboard and to add a digital switch. You can cut off the OLED screen as well.
I'm using 301230 (3.0x12x30mm) Li-Po batteries, they sit flush and fit snugly between two hotswap headers.

* https://www.aliexpress.com/item/32831998939.html 301230, 80(110?) mAh, $8.81 for 10 pcs

Battery uses B+ and B- (or RAW and GND) pins, check for 4.2V charging voltage after flashing. 
Avoid reverse polarity (charger ICs usually fry first). Mind that newer versions can disable the charger in software, older versions need desoldering the PROG resistor. See [[Software]] article about charger configuration.


## Video

* https://youtu.be/CsANtp6a3YU?t=166

[![](https://i.imgur.com/ZJabnat.jpg)](https://youtu.be/CsANtp6a3YU?t=166)

## Socketing

* http://www.40percent.club/2018/03/sockets.html (article about sockets)
* http://www.40percent.club/p/socketing-pro-micro.html (another article)

### Headers

* https://www.aliexpress.com/item/32980406694.html (4.5mm sockets I'm currently using for the latest versions)
* https://www.aliexpress.com/item/32888288845.html (3.5mm sockets, too low-profile for the 3.0mm battery)

### Pins

* https://www.aliexpress.com/item/4000062206610.html still cheaper than millmax, good pins https://i.imgur.com/I1IknvY.jpg
* https://www.aliexpress.com/item/32826904328.html good 0.5-0.6 mm H62 wire (most "gold" ones are lacquered)
* https://www.aliexpress.com/item/32976271890.html 0.5mm phosphor bronze wire, best one but super-expensive

### Misc

There are also Japanese spring pin headers. Shipping a small packet from [zenmarket.jp](https://zenmarket.jp) costed 560 JPY ~ $5.22). They are 2.5mm tall and support 0.85 mm holes max, barely work with black Pro Micros, don't work with blue Pro Micros at all, but work very well with nRFMicro (and nice!nano as well).

* https://yushakobo.jp/shop/a01mc-00 (yushakobo store, usually in stock)
* https://talpkeyboard.stores.jp/items/5e056626d790db16e2889233 (no taxes here so they turn cheaper, recommended!)
* https://keycapsss.com/keyboard-parts/parts/91/spring-loaded-pin-headers-12-pin-2pcs-conthrough (Germany)

## Capacity

Latest batches come without 110 mAh printing. I'm not sure if they are 110 mAh or 80 mAh (probably the latter, they are pretty small, but all the 301230 batteries, even declared as 110 mAh look precisely the same). New batch vs old batch, [same seller](https://www.aliexpress.com/item/32831998939.html):

![](https://i.imgur.com/EnNckLC.jpg)

## Charging

Charging current is set by the PROG pull-down resistor, `Icharge = 1000V/Rprog`. Safe charging current in mA roughly equals battery capacity in mAh ([1C rate](https://www.large.net/news/8du43qb.html)) and default batteries are 100 mAh so default soldered PROG resistor is 10K. 


If you want 2500 mAh battery, mind that charging it at 100 mA would take 25 hours. Charging current is also limited by the USB port (USB 2.0 is 500 mA) and the charger (TP4054/MCP73831 both rated for about 500 mA), so the best you can do is replace 10K resistor with a 2K resistor for 500 mAh so the least it would take is about 5 hours.

Software control (with the PROG resistor wired to the GPIO pin) adds more options with 13K internal pull-down:

* 10K resistor: 100 mAh default battery, 1000/(10+13) ~= 43 mA option (for 40 mAh LIR2032 batteries)
* 2K resistor: 500 mAh default battery, 1000/(2+13) ~= 67 mA option (for 85-110mA batteries)

You also could use non-chargeable batteries (setting PROG pin to float is the official way of disabling the charger).

```cpp
nrf_gpio_cfg_input(PROG_PIN, NRF_GPIO_PIN_NOPULL); // charger disabled (PROG pin set to float)
nrf_gpio_cfg_output(PROG_PIN); nrf_gpio_pin_write(PROG_PIN, 0); // just the onboard resistor
nrf_gpio_cfg_input(PROG_PIN, NRF_GPIO_PIN_PULLDOWN); // onboard resistor and 13K internal pulldown
```

![](https://i.imgur.com/BFLW5bb.jpg)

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

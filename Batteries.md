Battery uses B+ and B- (or RAW and GND) pins, check for 4.2V charging voltage after flashing. If you're using non-chargeable batteries such as CR2032, mind that newer versions can disable the charger in software, older versions need desoldering the PROG resistor. See [[Software#charger-pin]] about charger configuration. Avoid reverse polarity! 1N5819 or MCP73831 fry first.

I'm using 301230 (3.0x12x30mm) Li-Po batteries, they sit flush and fit snugly between two hotswap headers.

* https://www.aliexpress.com/item/32831998939.html 301230, 80(110?) mAh, $8.81 for 10 pcs

## Headers

* https://www.aliexpress.com/item/32888288845.html (3.5mm sockets, a little bit too low-profile for the 3.0mm battery)
* https://www.aliexpress.com/item/32980406694.html (4.5mm sockets I'm using for the non-reversible versions)
* https://www.aliexpress.com/item/32757090678.html (0.6mm wire for the 4.5mm sockets, cheaper than mill-max pins)

## Video

[![](https://i.imgur.com/ZJabnat.jpg)](https://youtu.be/CsANtp6a3YU?t=166)


## 80 mAh vs 110 mAh controversy

Latest batches come without 110 mAh printing. I'm not sure if they are 110 mAh or 80 mAh (probably the latter, they are pretty small, but all the 301230 batteries, even declared as 110 mAh look precisely the same). New batch vs old batch, [same seller](https://www.aliexpress.com/item/32831998939.html):

![](https://i.imgur.com/EnNckLC.jpg)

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

I don't think QMK is really better than [[Bluemicro]] firmware in terms of battery life, 0.3 mA peak current looks unrealistic, I'd say it's rather somewhere in the 1.5 mA range on data send.

According to tests both QMK and Bluemicro work for about 2 weeks on a 110 mAh 301230 battery which averages to about 110/14*24 ~= 0.3 mA of constant current (2500 mAh battery could last for about a year).

## Charging

If you decided to use larger batteries such as 2500 mAh mind that charger current is limited by the PROG resistor which is currently 10K by default. At 100 mA current It may take up to 25 hours to charge a 2500 mAh battery. Mind that charging current is limited by the USB port (USB 2.0 is 500 mA peak current) and the charger (MCP73831 is rated for 500 mA as well).

Icharge = 1000V/Rprog, so the best you can do considering 500 mA peak current is use 2K resistor for large batteries (5 hours for 2500 mAh battery).

Software control can add 13K pulldown resistor so you could switch between 500 mA and 1000/(2+13) ~= 66 mA current in firwmare if you use fixed 2K resistor instead of 10K default (10K can provide switching between 100 mA and 1000/(10+13) ~= 43 mA current, for smaller LIR2032 batteries).

* https://www.large.net/news/8du43qb.html

_Most LiPo batteries available required to be charged rather slowly as compared to other batteries. For instance, a LiPo battery of the 3000mAh capacity should be charged at no more than 3 amps. Similar to the C-rating of a battery helps to determine what the safe continuous discharge of the battery it, there is C-rating for charging too, as mentioned earlier. Most LiPo batteries have a charge rate - 1C. This equation works in a similar fashion as the previous discharge rating, where 1000 mAh = 1 A._

_Thus, for a battery with 3000 mAh capacity, you should charge at 3 A. For a battery with 5000 mAh, you should charge at 5 A and so on.  In short, the safest charge rate for most LiPo batteries available in the market is 1C or 1 X battery capacity in amps._

![](https://i.imgur.com/COH40To.png)
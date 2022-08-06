## Non-chargeable batteries

Regular batteries are not that bad. They have larger capacity than the chargeable batteries of the same size (CR2032 is 250 mAh while LIR2032 is just 45 mAh, AA batteries are typically 2500 mAh, same as large Li-Po), they have no deep discharge or thermal runaway issue, they also have much smaller leak and they last much longer than a fully charged Li-Po.

To use them, set PROG pin to float (disconnected), it's the official way of disabling the TP4054/MCP73831 charger. Some nRFMicro revisions can disable the charger in software (1.3), other versions (1.4) need desoldering the PROG resistor (10K).

You can also use chargeable AA Ni-Mh batteries (i.e. Panasonic Eneloop) and a separate wall charger, but they self-discharge in about a month. See https://en.wikipedia.org/wiki/Self-discharge _Li-ion absorb the least amount of self-discharge (around 2% to 3% discharge per month) than lead-acid at 4% to 6%, while nickel-based batteries are more seriously affected by the phenomenon (NiCad, 15% to 20%; NiMH, 30%). Primary batteries, which aren't designed for recharging between manufacturing and use, have much lower self-discharge rates, with shelf lives of 2 to 3 years for zinc–carbon batteries, 5 years for alkaline._ 

## Chargeable batteries

Note that nRFMicro charger only supports Li-Po/Li-Ion batteries. Other batteries such as Ni-Mh, Ni-Cd, Li-Fe-Po, etc. use totally different charging strategy, current and voltage, I don't use them and nRFMicro charger doesn't support them.

### 301230

I'm using 301230 (301230 means 3.0 x 12 x 30 mm) Li-Po batteries, they sit flush and fit snugly between two 4.5mm tall machine pin sockets (read the [[Sockets]] article about the hotswap headers).

* https://www.aliexpress.com/item/32831998939.html 301230 batteries, 80(110?) mAh, $8.81 for 10 pcs (confirmed to work)
* https://www.aliexpress.com/item/4000336487717.html (got these ones, took about 2 months, good seller)

Use RAW and GND or B+ and B- pins for the battery (those pairs of pins are internally connected so they are essentially the same). Avoid reverse polarity (charger ICs usually fry first)!

Note that a few keyboards have RAW and VCC pins connected together (namely [Helix](https://github.com/MakotoKurauchi/helix) and [Gherkin](http://www.40percent.club/2016/11/gherkin.html)), and will kill the controller (RAW pin is for the charger only). You may just not solder RAW pin to the keyboard as a workaround.

* https://youtu.be/CsANtp6a3YU?t=166 (sockets are 3.5mm PBS, see [[Sockets]])

[![](https://i.imgur.com/ZJabnat.jpg)](https://youtu.be/CsANtp6a3YU?t=166)

Latest batches come blank without printing but with 80 mAh sticker on the bag. I'm not sure if they are 110 mAh or 80 mAh (probably the latter, they are pretty small, but all the 301230 batteries, even declared as 110 mAh look precisely the same). New batch vs old batch, [same seller](https://www.aliexpress.com/item/32831998939.html):

![301230](https://user-images.githubusercontent.com/852547/136074757-dc7befac-e79b-49ec-b36c-2e28cc2efb6d.jpg)

### 18650

If you're planning to use 18650 batteries, mind that nRFMicro/nicenano/bluemicro/whatever don't have discharge protection (Li-Po packs have it, but most 18650s don't).

You can control it it firmware though, and discharge rate in BLE is pretty low. You can also try using 3-rd party charger boards with discharge protection like 03962A and solder the to the USB power lines but that wouldn't be easy to solder and route.

* https://www.aliexpress.com/wholesale?SearchText=03962A (search for 03962A chargers on Aliexpress)

There are 18650s with discharge protection but they are a little bit larger and more expensive. You will also need to replace PROG resistor on the nRFMicro from 10K to 2K to boost charging current to 500 mA (100 mA just takes 5 times longer to charge, e.g. 100 mA charger takes 35 hours to charge the 3500 mAh battery, 500 mA charger takes 7 hours). Those batteries are about 5 mm longer and have a side wire (may be hidden).

* https://www.aliexpress.com/item/32807032859.html (NCR18650B batteries with discharge protection)

[![](http://img.youtube.com/vi/_G9t4btUbak/hqdefault.jpg)](https://youtu.be/_G9t4btUbak)

### LIR2032

Those coin cells don't have over-discharge protection either, this is the main concern with the coin cell batteries. Mind that nominal capacity is just 40 mAh, while regular non-chargeable CR2032 cells offer 250 mAh. Max charging current is 35 mA, so you need to replace the PROG resistor to 33K (1000/33 ~ 30 mA) for safety.

* LIR2032 battery backpack: https://store.jpconstantineau.com/#/item/LIR2032 (holders are Keystone 1058)

The battery pack is open-source, see https://github.com/jpconstantineau/NRF52-Board/tree/master/BatteryPack it doesn't add much to the charger except the battery holder and the ON/OFF switch but it still might be handy. It also adds the physical reset button.

![lir2032](https://user-images.githubusercontent.com/852547/136074046-940e47d6-83c0-4f02-a26a-fc3992da75ee.jpg)

### Cellphone Batteries

You can use Li-Po/Li-Ion batteries from the old phones, they have about the same chemistry as Li-Po packs and the same protection circuit. Just solder to + and - terminals, ignore the third one (it's usually 1-wire interface for the battery info). You can't use NiMh/NiCd batteries because they are not compatible with the Li-Po charger. All newer batteries (e.g. starting from Nokia BL 5C/6C) should work.

![batt_360](https://user-images.githubusercontent.com/852547/152047244-4202fd5a-62ec-4ff0-a800-4b436b6cea6a.jpg)

## Charging

This section went to the [[Components]] article. You may also learn about reverse polarity protection and battery connectors there.

## Battery Life

### QMK
Author of https://github.com/sekigon-gonnoc/BLE-Micro-Pro commented on battery life on twitter:

* https://twitter.com/_gonnoc/status/1108306431579553794

_It highly depends on configuration and connection parameters which determine delay. With default parameters in master-slave configuration, current is 300uA while typing, <100uA in standby (keyboard is connecting but you don't type), and <1uA in deep-sleep mode (no connection)._

So at 0.2mA average it discharges a 110 mAh battery in about 110/0.2 = 550 hours (22 days). With 2500 mAh battery that would be about 2500/0.2 = 12500 hours (520 days, 1.4 years).

### Bluemicro

Check out this video by [jpconstantineau](https://github.com/jpconstantineau) (he got 1.2-1.6 mA average while typing): https://youtu.be/bMEYIw4oQrw

_When powered up, the keyboard uses an average current between 1.2 mA and 1.6 mA. The current varies depending on whether the keyboard is connected to a computer, broadcasts BLE and also depends on keys being pressed or not._

_The high current peaks you see on the trace are when the radio of the nrf52 is broadcasting.  What has the most impact on current between the peaks is whether the processor in the nrf52 goes in low power mode until the next timer interrupt.  If the processor never goes in low power mode, the average current of 1.2-1.5 mA can go as high as 7.5mA!_

### ZMK

Check out this patch to ZMK docs that adds power profiler:

* https://github.com/zmkfirmware/zmk/pull/312 (patch)

You can play with battery capacity and parameters:

* https://zmk.dev/power-profiler/ (online demo)

![](https://i.imgur.com/MTWjcXn.png)

Also see Online Power Profiler for BLE:

* https://devzone.nordicsemi.com/nordic/power/w/opp/2/online-power-profiler-for-ble

![image](https://user-images.githubusercontent.com/852547/147382745-c5a919c1-4a31-4cdc-9a2f-93f631d642c6.png)

### Summary

I don't think QMK is really better than [[Bluemicro]] firmware in terms of battery life, 0.3 mA peak current looks unrealistic, I'd say it's rather somewhere in the 1.5 mA range.

Both QMK and Bluemicro work for about 2 weeks on a 110 mAh 301230 battery which averages to about 110/(14*24) ~= 0.3 mA of constant current (2500 mAh battery could last for about a year).


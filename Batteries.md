## Non-chargeable batteries

Non-chargeable batteries are cheap and convenient, they have larger capacity than the chargeable batteries of the same size (CR2032 is 250 mAh while LIR2032 is just 45 mAh, AA batteries are typically 2500 mAh, same as large Li-Po), they have no deep discharge or thermal runaway issue, they also have much smaller leak and they last much longer than a fully charged Li-Po.

To use them, desolder the PROG resistor (10K) to set PROG pin to float (disconnected), it's the official way of disabling the TP4054/MCP73831 charger. Some nRFMicro revisions (1.3) can disable the charger in software.

## Chargeable batteries

You can use chargeable AA Ni-Mh batteries (i.e. [Panasonic Eneloop](https://geekhack.org/index.php?topic=81269.msg2187482#msg2187482)) and a separate wall charger, but they self-discharge in about 1-2 months. See https://en.wikipedia.org/wiki/Self-discharge (conventional Ni-Mh leak at least 30% a month).

Built-in nRFMicro charger only supports Li-Po/Li-Ion batteries. Other batteries such as Ni-Mh, Ni-Cd, Li-Fe-Po, etc. use totally different charging strategy, current and voltage, I don't use them and nRFMicro charger doesn't support them.

Li-Po/Li-Ion batteries sell charged to about 60% (~ 3.75 V per cell) for safer shipping and slower aging. Storing at 70% (~ 3.85–3.90 V) is acceptable but wears the battery faster due to higher voltage stress. They leak about 2-5% a year.

Despite popular belief, a controller can't fix a degraded cell. It physically cannot reach 4.2V on charging - it stalls at 4-4.15V and never reaches 100%. There's no step-up regulator and firmware doesn't add voltage. And after you stop charging, it rapidly discharges to cutoff.

### 301230

I'm using 301230 (301230 means 3.0 x 12 x 30 mm) Li-Po batteries, they sit flush and fit snugly between two 4.5mm tall machine pin sockets (read the [[Sockets]] article about the hotswap headers).

* https://www.aliexpress.com/item/32831998939.html 301230 batteries, 80(110?) mAh, $8.81 for 10 pcs (confirmed to work)
* https://www.aliexpress.com/item/4000336487717.html (got these ones, took about 2 months, good seller)
* https://aliexpress.com/wholesale?SearchText=301230 (Aliexpress search, in case if links don't work)

Use RAW / GND or B+ / B- pairs of pins for the battery (those pairs of pins are internally connected so they are essentially the same). Avoid reverse polarity (charger ICs usually fry first)!

Note that a few keyboards have RAW and VCC pins connected together (namely [Helix](https://github.com/MakotoKurauchi/helix) and [Gherkin](http://www.40percent.club/2016/11/gherkin.html)), and will kill the controller (RAW pin is for the charger only). You may just not solder RAW pin to the keyboard as a workaround.

Latest batches come blank without printing but with 80 mAh sticker on the bag. I'm not sure if they are 110 mAh or 80 mAh (probably the latter, they are pretty small, but all the 301230 batteries, even declared as 110 mAh look precisely the same). New batch vs old batch, [same seller](https://www.aliexpress.com/item/32831998939.html):

![301230](https://user-images.githubusercontent.com/852547/136074757-dc7befac-e79b-49ec-b36c-2e28cc2efb6d.jpg)
<br>_301230 batteries (3.0 x 12 x 30 mm), fit under the socketed Pro Micro (see the [[Sockets]] article about the sockets)._

### 18650

If you're planning to use 18650 batteries (18x65mm), mind that nRFMicro/nicenano/bluemicro/whatever don't have discharge protection (Li-Po packs have it, but most 18650s don't). Typical capacity is 2500-3500 mAh.

There are 18650s with discharge protection but they are a little bit larger and more expensive. You may also want to replace PROG resistor on the nRFMicro from 10K to 2K to boost charging current to 500 mA (100 mA just takes 5 times longer to charge, e.g. 100 mA charger takes 35 hours to charge the 3500 mAh battery, 500 mA charger takes 7 hours). Those batteries are about 5 mm longer and have a side wire (may be hidden).

* https://www.aliexpress.com/item/32807032859.html (NCR18650B batteries with discharge protection)

[![](http://img.youtube.com/vi/_G9t4btUbak/hqdefault.jpg)](https://youtu.be/_G9t4btUbak)

You can control discharge in firmware though, and discharge rate in BLE is pretty low. You can also try using 3-rd party charger boards with discharge protection like 03962A and solder the to the USB power lines but that wouldn't be easy to solder and route. See https://www.aliexpress.com/wholesale?SearchText=03962A (search for 03962A chargers on Aliexpress)

### 14500

Li-Po cells with the same size as AA-batteries (14x50mm). may be useful for replacing controllers on keyboards that have AA compartment. Search for 14500 3.7V Li-Po cells in the online stores. May also lack overdischarge protection, check for the "PROTECTED" keyword before buying. Typical capacity is 800-1500 mAh (internal volume is 0.5x of 18650).

### LIR2032

Those coin cells don't have overdischarge protection either, this is the main concern with the coin cell batteries. Mind that nominal capacity is just 40 mAh, while regular non-chargeable CR2032 cells offer 250 mAh. Max charging current is 35 mA, so you need to replace the PROG resistor to 33K (1000/33 ~ 30 mA) for safety.

* LIR2032 battery backpack: https://store.jpconstantineau.com/#/item/LIR2032 (holders are Keystone 1058)

The battery pack is open-source, see https://github.com/jpconstantineau/NRF52-Board/tree/master/BatteryPack it doesn't add much to the charger except the battery holder and the ON/OFF switch but it still might be handy. It also adds the physical reset button.

![lir2032](https://user-images.githubusercontent.com/852547/136074046-940e47d6-83c0-4f02-a26a-fc3992da75ee.jpg)

### Cellphone Batteries

You can use Li-Po/Li-Ion batteries from the old phones, they have about the same chemistry as Li-Po packs and the same protection circuit. Just solder to + and - terminals, ignore the third one (either a thermistor or a 1-wire interface for the battery info). You can't use NiMh/NiCd batteries because they are not compatible with the Li-Po charger. All newer batteries (e.g. starting from Nokia BL 5C/6C) should work. 3-rd wire (usually thermistor) can be emulated via 10k resistor to ground (~25C).

![batt_360](https://user-images.githubusercontent.com/852547/152047244-4202fd5a-62ec-4ff0-a800-4b436b6cea6a.jpg)

## Connectors

Batteries typically use 2.0 mm (JST-PH) connectors. JST means "Japan Solderless Terminal". Last 2 letters mean pitch in mm.

* JST SH: 1.00 mm
* JST GH: 1.25 mm
* JST ZH: 1.50 mm
* JST PH: 2.00 mm
* JST XH: 2.50 mm

You can also use breadboard-compatible Dupont connectors, SN-01BM supports both 2.5 and 2.0 mm (1.5 and 1.0 mm too).

JST 2.0 mm (PH) | Dupont 2.5 mm
---|---
![photo_2025-09-12_22-43-45](https://github.com/user-attachments/assets/6e114cd4-09da-444b-a805-8d466faa969f)|![photo_2025-09-12_22-44-05](https://github.com/user-attachments/assets/6de954d8-376b-4d1d-bd34-9d1d8ab895ee)

I personally recommend SN-01BM crimper (PH2.0/XH2.54). For any crimper, you’ll also need a stripper (e.g., 8PK‑3162).

SN-01BM (Crimper) | 8PK-3162 (Stripper)
---|---
![photo_2025-09-12_22-44-27](https://github.com/user-attachments/assets/e730f6d4-f579-4f10-baf8-e17c2baa1e9a)|![GlJrBFN](https://github.com/user-attachments/assets/0e2b6e27-7042-4d1f-9aeb-e598e2c0dece)

The official JST tool is Engineer PA-09 ($50). I do NOT recommend IWS-2820M crimpers ($12), they are not precise enough.

Engineer PA-09 | IWS-2820M 
---|---
![G7MJ3dB](https://github.com/user-attachments/assets/41a258ac-c565-4127-8772-3b9ea09480fb) | ![IWS-2412M-IWS-2820M-Crimping-Tools-for-JAM-Molex-Tyco-JST-Terminal-and-Connector-Multi-function](https://github.com/user-attachments/assets/5637732c-51dd-4a89-b863-c1ebf31bacb9)

* See http://forum.easyelectronics.ru/viewtopic.php?f=12&t=27407 (TL;DR: use SN-01BM)

## Charging

Safe charging current in mA should not exceed battery capacity in mAh (1C rate). E.g. a 100 mAh battery is supposed to be charged at 100 mA current for 1 hour. Using higher current heats up the battery, shortening its life or causing damage.

Both Li-Ion and Li-Po batteries use the same basic charging method, CC-CV (Constant Current - Constant Voltage).

* Constant Current (CC) phase: apply a constant current (e.g. 0.5C–1C) until the battery voltage reaches its max limit (typically 4.2V per cell).
* Constant Voltage (CV) phase: hold voltage at 4.2V while the current gradually drops.

Charging ends when current between a battery and a charger drops below a certain threshold (typically about 0.1C).

The charger integrated circuit manages all the charging process. Chargers have overcharge protection by nature, but overdischarge protection is typically not included, as it is commonly built into the Li-Po battery.

Unprotected Li-Ion cells (18650s, coin cells) don't have overdischarge protection. If they go lower than 2.5V, it causes permanent damage to the cell. Even worse, if you don't realize you severely overdischarged a cell and try to recharge it, there's a significant chance of thermal runaway (explosion). They need a special charger with overdischarge protection, e.g. 03962A.

### nRFMicro Charger

nRFMicro uses TP4054 (or MCP73831/2) charger IC and shows battery voltage on AIN2 pin (P0.04) via voltage divider (typically 800k/2M). Note that on charge complete the STAT pin on MCP73831 goes HIGH where as on MCP73832 it becomes High-Z (high impedance, i.e. it becomes disconnected). The TP4054 behaves like the MCP73831, not the MCP73832, with respect to the STAT pin behavior.

Charging current is set by the PROG pull-down resistor, `Icharge = 1000V/Rprog`. Considering 1C charging rate and 100 mAh default batteries, charging current is 100 mA and PROG resistor is 10K.

If you want 2500 mAh battery, mind that charging it at 100 mA would take 25 hours. Charging current is also limited by the USB port (USB 2.0 is 500 mA) and the charger (TP4054/MCP73831 both rated for about 500 mA), so the best you can do is replace 10K resistor with a 2K resistor for 500 mAh. Charging still takes at least 5 hours (2500 mA / 500 mA).

Software control in nRFMicro 1.3 (PROG resistor wired to the GPIO pin) adds more options with 13K internal pull-down:

* 10K resistor (100 mAh default) with 13K pull-down option: 1000/(10+13) ~= 43 mA (for LIR2032 coin cell batteries)
* 2K resistor (500 mAh default) with 13K pull-down option: 1000/(2+13) ~= 67 mA (for small Li-Po batteries)


```cpp
nrf_gpio_cfg_input(PROG_PIN, NRF_GPIO_PIN_NOPULL); // charger disabled (PROG pin set to float)
nrf_gpio_cfg_output(PROG_PIN); nrf_gpio_pin_write(PROG_PIN, 0); // just the onboard resistor (100 mA)
nrf_gpio_cfg_input(PROG_PIN, NRF_GPIO_PIN_PULLDOWN); // onboard resistor and 13K internal pulldown (43 mA)
```

![](https://i.imgur.com/BFLW5bb.jpg)
<br>_nRFMicro 1.3 charger schematics (PROG pin is P0.05)_

### Nice!nano Charger

* Nice!nano V1 uses LN2054Y42AMR charger IC, battery voltage divider and AIN2 pin.
* Nice!nano V2 uses BQ24072 charger IC, internal LDO for the core, and no battery divider (ZMK measures voltage internally on the VDDH pin). BQ24072 is not 5V the whole time, it's battery voltage +0.2V so it raises as battery charges.

**Upd.** It's been noted that [V2 schematic](https://nicekeyboards.com/docs/nice-nano/pinout-schematic) shows BQ24075 that always outputs 5V. But most nicenanos use BQ4072: "the majority of nice!nano v2s use the bq24072, which means that the voltage while charging is 0.2V higher than the battery" ([@Nicell](https://discord.com/channels/719497620560543766/763848253996793856/1049770989258539098)), "it's been 24072 since the second batch" ([@Nicell](https://discord.com/channels/719497620560543766/1157825408130101349/1368310352852422786)).

![image](https://github.com/user-attachments/assets/483793a3-ad2a-4b74-a4e4-b338de77e82e)
<br>_Latest Nice!nanos use BQ4072, it does allow monitoring battery voltage while charging, while BQ4075 does not._

### Supermini Charger

[Supermini](https://github.com/joric/nrfmicro/wiki/Alternatives#supermini-nrf52840) boards use TP4054 charger IC but the source selector switches VDDH to 5V when USB is on so there's no way to measure battery voltage while it's charging. It also reportedly can trigger more than 5V on QC/PD so beware ([proof needed](https://t.me/klavaorgwork/756296)).

**Upd.** There IS voltage divider on the Supermini that connects to P0.04 but it seems unpopulated on all the boards (even on the TENSTAR red ones). Resistors are NC on the schematics. ([Discord](https://discord.com/channels/719497620560543766/1157825408130101349/1311735893484114022)). Also see [#80](https://github.com/joric/nrfmicro/issues/80).


Voltage Selector | Divider (Schematics) | Divider (Picture)
---|---|---
![image](https://github.com/user-attachments/assets/018c2d5e-6156-45f7-845e-4eb772e7bf93)|![image](https://github.com/user-attachments/assets/80b1d87f-3a76-4701-a801-2e292677f6ea)|![image](https://github.com/user-attachments/assets/f890679c-40cc-4f92-aa42-ec800d8b5bb8)

### 03962A Charger

Neither TP4054 nor BQ24072 (introduced in nicenano V2) provide overdischarge protection. BQ24072 [provides short-circuit protection](https://e2e.ti.com/support/power-management-group/power-management/f/power-management-forum/742371/bq24072-battery-over-discharge-shutdown) but not the overdischarge protection. The 03962A schematic provides both overcharge and overdischarge protection with DW01A, R3 is RProg (charging current):

![tp4056-breakout-boad-schematic-enh](https://user-images.githubusercontent.com/852547/189865480-0ff53129-cd67-48dd-98f5-ea3e2d454dc9.jpg)

* Overdischarge protection IC is DW01A: https://www.best-microcontroller-projects.com/dw01a.html

You can use 03962A charger for LIR2032s (35 mA max charging current) either, but you must to replace R3 = RProg. TP4056 current is calculated differently from TP4054, it's `Icharge = 1200V/Rprog`, so closest R is 34K at 35 mA (you can buy 33K).

* http://www.dothediy.com/2018/08/dual-lir2032-charger.html

![charger](https://user-images.githubusercontent.com/852547/136074068-6f8b8e7f-edb2-44a1-bdb8-11167ddd5a0f.jpg)

Using default R3 = 1.2K (1000 mA) or 10K (120 mA) for coin cell LIR2032 batteries (rated at 35 mA max) is not safe.

You can use that as an external charger for 18650s batteries. You would have to disable the built-in nRFMicro charger by desoldering the PROG resistor, solder USB 5V+/GND to +/- and solder OUT+/OUT- to B+/B- pins of the nRFMicro.

### Fast Chargers

It's very rare in DIY electronics, and nRFMicro doesn't support it either. There are IC's such as bq2054 (it is 5V):

* https://www.ti.com/lit/ds/symlink/bq2054.pdf

There is fast charger on aliexpress, IP2312-based, supports up to 3A from USB-C. It also uses 5V input (not QC/PD):

* https://aliexpress.com/item/1005004376020851.html

![charger](https://user-images.githubusercontent.com/852547/185157664-96e407dc-e345-4f34-8626-1d55673e8b90.jpg)


### Other chargers

* There's also MCP73812, it has CE pin but doesn't have digital power selector (charging current is Rprog-controlled). 
* There's a whole bunch of SOT-23-5 chargers it seems ([TP4054, TP4055, TP4065](https://www.aliexpress.com/item/4001017358928.html)), all SOT-23-5 all MCP73831 clones. Using expensive MCP73831 at the time probably was a bad decision, it's just that Adafruit feather uses it. It's worth to go with TP4054 next time. The cheapest substitute with the english datasheet is LN2054Y42AMR.
* You could try to get rid of the battery measuring voltage divider altogether (minus 2 resistors) and use internal input [VDDHDIV5](https://devzone.nordicsemi.com/f/nordic-q-a/46513/how-to-measure-battery-voltage-4-2v-3-0v-without-external-resistors-on-nrf52840) of SAADC (still needs 10 uH inductor for the high voltage mode). Sadly, without the divider you can't measure the battery when the USB is on because power selector switches to USB.
* Nicenano V2 and Mikoto use BQ24075 in VQFN-16 package.

### Measuring battery capacity

You can measure either battery voltage with voltage divider or both battery current and voltage (also temperature) with fuel gauges.

Note that nRFMicro 1.1 uses 10K/13K divider (external pull up/internal pull-down). That'd give us about 4.2 V / 26 K = 0.16 mA leak (that's quite a lot), however it can be controlled from firmware (internal pull down can be turned off). Also the battery can be disconnected through the physical on/off switch. nRFMicro 1.2 introduces 800K/2M battery divider so the leak is almost non-existent (1.5 uA, or 0.0015 mA).

On Nice!nano V2 and its clones you just read internal voltage, there is no battery divider and AIN2 (P0.04) is not connected to anything. See https://zmk.dev/docs/config/battery

#### Voltage divider

There are two versions of the battery voltage measuring circuit pointed out here:

* https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/measuring-lithium-battery-voltage-with-nrf52

To reduce the leakage current through the voltage divider to the minimum, we want the total resistance to be as high as possible. Therefore, we choose R1 to be 800 KΩ. This is the maximum source resistance we can have if we use an acquisition time of 40 us, see here https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.nrf52832.ps.v1.1%2Fsaadc.html

We also want R2 to be large. R2 should be chosen such that the input voltage does not exceed Vdd when the battery is full (4.2 V). In this example Vdd is 3.3 V, so we choose R2 to be 2 MΩ which will give 3 V at AIN when battery is 4.2 V. With a gain of 1/5 we can use the internal reference at 0.6 V.

The leakage current with this configuration will be:

4.2 V / 2.8 MΩ = 1.5 uA
If you are using lower Vdd, R2 will have to be smaller and the leakage current will increase.

#### Usable ADC resolution

If we assume that the voltage range of the Lithium battery is 2.7 V - 4.2 V, i.e. 2.7 V when empty and 4.2 V when fully charged, then the voltage range on the ADC AIN input pin is:

* Maximum voltage: 4.2 V * (2 M/(0.8 M+2 M)) = 3 V
* Minimum voltage: 2.7 V * (2 M/(0.8 M+2 M)) = 1.93 V
* ADC value at 4.2 V – 12 bit setup: 3 V * (1/5) / 0.6 V * 4095 = 4095
* ADC value at 2.7 V - 12 bit setup: 1.93 V * (1/5) / 0.6 V * 4095 = 2634
* Usable ADC resolution - 12 bit setup: 4095 - 2634 = 1461

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-04-DZ-943/5086.schemeit_2D00_project-_2800_7_2900_.png)

(Leakage current 4.2 V / 2.8 MΩ = 1.5 uA)

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-04-DZ-943/0172.schemeit_2D00_project-_2800_8_2900_.png)

R1=4M, R2=10M, Cext=10nF, Csample=2.5pf, leakage current 4.2V / (10MOhm + 4MOhm) = 300nA

You can also try using a pfet controlled by a mcu pin with a capacitor in series, that way there's no leakage, apart from the iq from the pfet (via @gms):

![](https://i.imgur.com/hNSugwp.png)

#### Fuel gauge

* There are things like [STC3100](https://www.st.com/resource/en/datasheet/stc3100.pdf) with a built in battery gauge (current in/current out over time), but it's controlled via I2C, so that might be too complicated and it's pretty expensive overall: STC3100 costs $1-$1.5. Current gives way more accurate measurement in terms of battery capacity though, voltage is [superflat](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-discussions-components-files/4/e3e3e3e3.png) almost the entire discharge time:

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-discussions-components-files/4/e3e3e3e3.png)

* There are also other dedicated ICs, like [MAX17055](https://datasheets.maximintegrated.com/en/ds/MAX17055.pdf) (The MAX17055 is a low 7μA operating current fuel gauge which implements Maxim ModelGauge™ m5 EZ algorithm. The MAX17055 provides precision measurements of current, voltage, and temperature). It costs $2 on lcsc.

* There is also [LC709203](https://www.onsemi.com/pub/Collateral/LC709203F-D.PDF) used in [[BluePhage|ALternatives]] by [@southpawengineer](https://southpawdesign.net/), this is the only one supported by Circuitpyhon, so recommended. Example wiring (note those fuel gauges do NOT include battery charging ICs):

![LC709203 wiring](https://i.imgur.com/E0r67xy.png)

Note that the nRF52 chips have a temperature sensor embedded. ZMK doesn't use it in the keyboard software but it would be relatively easy to add. Perhaps a bit more difficult than just adding a library for the DHT temp sensor:

* https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.nrf52832.ps.v1.1%2Ftemp.html

### Discharge rates

More realistic charge for RC batteries (from http://learningrc.com/lipo-battery):

![](https://i.imgur.com/Qd6xtjB.png)

### Disabling the charger

It's possible to monitor battery voltage accurately while charging. You'd need to disable the charger to see the lipo's actual voltage.

_you will need to occasionally stop the charge current to read the battery voltage at open load. This will help you correctly find the actual State Of Charge (SOC)_

* https://electronics.stackexchange.com/questions/428217/how-to-measure-the-battery-voltage-while-charging

Without disabling the charger you get somewhat average voltage between 4.2V and the actual battery voltage so you have to account for it.

Chargers such as MCP73831 or TP4054 can be disabled by setting PROG pin to float (this is official documented way of disabling those chargers). Disabling a charger in software is super easy. Just cut the line after the PROG resistor and put a digital pin there. Set it to 0 to enable, set it to float (input with no-pull or default high-z state) to disable.

![](https://i.imgur.com/jSSHjzq.png)

It's probably even better when the charger is disabled by default, people using non-chargeable batteries all the time, getting a Li-Po is somewhat more complicated.

Another possible solution could be using MCP73811, which has enable pin (CE) and also can digitally switch between 85 mA and 450 mA, that could be useful for handling different batteries (recommended charging current is at most 1x capacity, e.g. 100 mA for 100 mAh battery).

**WARNING: MCP73811 is not MCP73831 compatible, the pinout is different, they work differently!**

* http://ww1.microchip.com/downloads/en/DeviceDoc/22036b.pdf (MCP73811 datasheet)
* http://ww1.microchip.com/downloads/en/DeviceDoc/20001984g.pdf (MCP73831 datasheet)

![](https://i.imgur.com/iWEuzSE.png)

**MCP73811**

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

## Reverse polarity protection

You may accidentally connect the battery in reverse. Neither nRFMicro nor Nice!nano 1.0/2.0 have reverse polarity protection (BQ24073 doesn't have it either). Connecting a battery in reverse leads to an instant death of a charger IC (typically MCP73831). 

Same goes for the majority of DIY boards, e.g. Hasu and YDKB controllers. This is a very common mistake, considering battery connectors do not really have a standard. There is no rule for a proper connector orientation. Even in China, batteries from Taobao aren't always the same.

* https://community.particle.io/t/why-isnt-battery-polarity-always-the-same-in-jst-pins/44474/2

Hasu polarity is used by Particle, Sparkfun and Adafruit. YDKB polarity is used by Aliexpress sellers and Varmilo VB87M. Luckily you can change the order of the wires in the connector without recrimping or resoldering (there are plastic latches).

These boards use 2-pin JST-PH (2.0 mm pitch) battery connectors and 13-pin JST-ZH (1.5 mm pitch) switchboard connectors.

![hasu vs ydkb](https://user-images.githubusercontent.com/852547/179790170-3947d0ea-fd24-43c5-a18c-31812596e01d.jpg)

My battery, 785251 2600 mAh http://www.ebay.com/itm/261625368941 (7.8x52x51mm).
Max height is about 8mm, max length is about 80 mm perhaps, max width is 45-50 mm (there's a piece of controller PCB).
10 mm batteries (103450) fit with YDKB controller, but 18650s are too large. 

![my-hhkb](https://user-images.githubusercontent.com/852547/200575780-62a085df-0c75-4758-ab7a-495cc00d1672.jpg)

Chinese kits use 684080 2800 mAh batteries, but they are pretty rare. https://admin.jlc-code.com/pages/review/index?context=bo&traceCode=3mdzyaatx8wy

![008](https://github.com/user-attachments/assets/19d6f43a-c229-497d-8f93-93953c86b63d)

To protect the board you can use a single N-FET after the battery (a-la [Mitosis hardware](https://github.com/reversebias/mitosis-hardware)):

![image](https://user-images.githubusercontent.com/852547/179790825-701b8c39-39ea-4877-ab1c-0155aa24d784.png)

You could also use a P-FET and a Schottky diode as here ([discord](https://discord.com/channels/675924128108118016/698923975002292245/999027997782843442)):

* https://components101.com/articles/design-guide-pmos-mosfet-for-reverse-voltage-polarity-protection

before|after
---|---
![image](https://user-images.githubusercontent.com/852547/179869522-8f9bfd8e-1f45-4768-afd5-1ca4735e0399.png)|![image](https://user-images.githubusercontent.com/852547/179869526-d7cf5ffd-99be-4649-8384-e96a30734e30.png)


Given enough space, you could even have autodetected or arbitrary polarity:

![image](https://user-images.githubusercontent.com/852547/179790955-e7baad5f-1f1b-483d-a080-874428efa543.png)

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


See [Releases](https://github.com/joric/nrfmicro/releases) section for details about specific revision.

**Contents**

- [Versions](#versions)
  * [1.3](#13)
    + [Capacitors](#capacitors)
  * [1.2](#12)
    + [Schematic](#schematic)
    + [High Voltage mode in 1.2](#high-voltage-mode-in-12)
    + [Power Switch](#power-switch)
    + [Unregulated output](#unregulated-output)
    + [Charger](#charger)
      - [MCP73811 issues](#mcp73811-issues)
      - [Other chargers](#other-chargers)
    + [Voltage drop from EXT_VCC source](#voltage-drop-from-ext-vcc-source)
    + [Reversibility issues](#reversibility-issues)
    + [Soldering issues](#soldering-issues)
    + [Unshielding the module](#unshielding-the-module)
  * [1.1](#11)
    + [TRRS cable messes up the Switch pin on nRFMicro 1.1](#trrs-cable-messes-up-the-switch-pin-on-nrfmicro-11)
      - [Video](#video)
    + [Measuring battery voltage while charging](#measuring-battery-voltage-while-charging)
      - [MCP73811](#mcp73811)
        * [3.1 Charge Enable Input (CE)](#31-charge-enable-input--ce-)
      - [3.5 Current Regulation Set (PROG)](#35-current-regulation-set--prog-)
    + [Battery leak via battery voltage measuring circuit](#battery-leak-via-battery-voltage-measuring-circuit)
    + [Battery leak on RGB keyboards](#battery-leak-on-rgb-keyboards)
      - [Disabling external GND](#disabling-external-gnd)
      - [Disabling external VCC](#disabling-external-vcc)
      - [Keyboard mods (new keyboards with old controllers)](#keyboard-mods--new-keyboards-with-old-controllers-)
- [Bluetooth pairing](#bluetooth-pairing)
  * [Slave to Master](#slave-to-master)
  * [Master to computer](#master-to-computer)
- [Misc](#misc)
  * [PCBS.io plot options](#pcbsio-plot-options)
- [TODO](#todo)
  * [Long term future plans (no TBD)](#long-term-future-plans--no-tbd-)
- [High voltage mode](#high-voltage-mode)
  * [Related topics](#related-topics)
  * [Reference layouts](#reference-layouts)
  * [Internal regulator issues](#internal-regulator-issues)
  * [Charging current for MCP73831 vs limiting resisor](#charging-current-for-mcp73831-vs-limiting-resisor)

## Versions

See https://github.com/joric/nrfmicro/releases section for version descriptions.

### 1.3

This section is about the [upcoming 1.3 revision](https://github.com/joric/nrfmicro/releases/tag/1.3).

I like how 1.3 turns out. really clean and short traces, 0.2 tolerance everywhere, all the features I wanted. Large cheap components. Software controllable charger. Will test in a few weeks.

* No more high voltage mode (caused a lot of problems)
* Regulated 3.3V output for the VCC pin

#### Capacitors

There are no capacitors on the 1.3 board. E73 modules already has a few large 4.7uF inside the module, one is on the VDD pin. So all the regulated stuff on the output is covered with a large 4.7 uF cap.

As for USB input for TP4054 (MCP73831) the reason for the input capacitor is to ensure that the chip is stable and doesn't oscillate. Those issues are commmon with bad switched mode PSUs but USB should be perfectly stable. Also the battery works as a capacitor, doesn't really need one.

### 1.2

This section is about [nRFMicro 1.2 Pre-Release](https://github.com/joric/nrfmicro/releases/tag/1.2) (this is the only board with the High Voltage mode).

#### Schematic

![](https://i.imgur.com/ANtTj1o.jpg)

#### High Voltage mode in 1.2

This board uses high voltage mode (it is a Nordic term meaning we're using 5V directly from USB, without an external voltage regulator, there's an internal one in the MCU, usually set to 1.8V). There's no regulator on the board, meaning VCC output is unregulated 3-5V from the battery/USB selector. I can't use internal regulator for VCC output because it's only 25 mA and it won't fly with RGB LEDs.

Due to the low 1.8V core voltage we can't use regular onboard LED, voltage drop is too high. Blue LEDs don't work, green LEDs are super-dim, the best brightness you get with the red onboard LED.

* https://www.circuitbread.com/ee-faq/the-forward-voltages-of-different-leds
* https://www.petervis.com/electronics/led/led-resistor-calculator.html

![](https://lednique.com/wp/wp-content/uploads/2016/09/IV-curves-all-colours.png)

#### Power Switch

Power MOSFET can't close 5V output at 1.8V core (-3.2V base). Works with 3.3V core/3.8V battery.

* Revision 1.1 with EXT_GND doesn't have this problem at all.
* Revision 1.2 is affected, partial fix with a 3.3V core voltage
* Revision 1.3 with 3.3V core and 3.3V input/output should be fine.

Tried setting 3.3V core voltage. Status LED is now much brighter, mosfet still doesn't close from USB.

```c
  if (NRF_UICR->REGOUT0 != UICR_REGOUT0_VOUT_3V3) {
    NRF_NVMC->CONFIG = NVMC_CONFIG_WEN_Wen << NVMC_CONFIG_WEN_Pos;
    NRF_UICR->REGOUT0 = UICR_REGOUT0_VOUT_3V3;
    NRF_NVMC->CONFIG = NVMC_CONFIG_WEN_Ren << NVMC_CONFIG_WEN_Pos;
  }
```

It only closes at about 3.8V on the battery and 3.3V core voltage. Video:

[![](http://img.youtube.com/vi/_Vfgp7auMtI/maxresdefault.jpg)](https://youtu.be/_Vfgp7auMtI)

#### Unregulated output

* Some keyboards (e.g. HHKB Pro 2, see [hhkb_ble](https://github.com/joric/qmk/wiki/hhkb_ble)) want regulated 3.3V for the peripherals to work reliably. That would need an LDO voltage regulator on the board. The advantage of LDO is that there's EN pin so you could get rid of the power mosfet, the disadvantage is that LDO doesn't work in reverse so you would need to add another schottky diode for the TRRS input.

* Mind that LDO can't boost voltage up, it only pushes voltage down. So you can't get 5V from a 3.7V Li-Po battery without a step-up or boost converter. Those things usually include a coil inductor that's way too large for the Pro Micro-sized board and not very energy efficient.

#### Charger

Charger can be briefly switched off to read and display the Li-Po's actual value while charging. 

Current 1.2 schematic uses MCP73811 charger by default - it has a separate EN pin and its PROG pin sets the charging current, 0 - 85 mA, 1 - 450 mA. You can also use MCP73831, which is disabled by setting PROG input to float (high-z) and 13K software pull-down on PROG sets ~77 mA current.

##### MCP73811 issues

MCP78311 charger (marked KSB7) doesn't work as expected (see [jorne_ble.c](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/jorne_ble.c#L87)). Logical 1 on the PROG pin doesn't enable 450 mA charging current, but sets output to 0V, logical 0 sets output to 4.2V (tested without the battery). STAT pin (EN pin) doesn't seem to affect anything at all. Looks like it works similar to MCP3831 or TP4056 chargers (maybe part mismatch), so shorting PROG to ground might be bad (internal pulldown works fine, but I'm not sure about the charging current).

##### Other chargers

* There's a whole bunch of SOT-23-5 chargers it seems ([TP4054, TP4055, TP4065](https://www.aliexpress.com/item/4001017358928.html)), all SOT-23-5 all MCP73831 clones. Using MCP73831 at the time probably was a bad decision, it's just that Adafruit feather uses it. It's worth to go with TP4054 next time. The cheapest substitute with the english datasheet is LN2054Y42AMR.

* For the future builds, note that disabling a charger that uses a pre-defined current set with a PROG resistor (such as TP4054 and MCP73831) is super easy, you don't need MCP73811 with EN pin. Just cut the line after the resistor and put a pin there. Set it to 0 to enable, set it to input (default high-z state) to disable. It's the official documented way to disable a charger.

![](https://i.imgur.com/jSSHjzq.png)

* It's probably even better when the charger is disabled by default, people using non-chargeable batteries all the time, getting a Li-Po is somewhat more complicated.

* You could try to get rid of the battery measuring voltage divider altogether (minus 2 resistors) and use internal input [VDDHDIV5](https://devzone.nordicsemi.com/f/nordic-q-a/46513/how-to-measure-battery-voltage-4-2v-3-0v-without-external-resistors-on-nrf52840) of SAADC (still needs 10 uH inductor for the high voltage mode). Sadly, without the divider you can't measure the battery when the USB is on.

* It's probably worth considering using a smarter charger, like STC3100 with a built in battery gauge (current in/current out over time), but it's controlled via I2C, so that might be too complicated and it's pretty expensive overall: STC3100 costs $1-$1.5 while SOT-23-5 TP4054 or TP4055 cost like $0.05. Current gives way more accurate measurement in terms of battery capacity though, voltage is superflat almost the entire discharge time.

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-discussions-components-files/4/e3e3e3e3.png)

#### Voltage drop from EXT_VCC source

I'm using body diode of the P-MOSFET to power the keyboard from TRRS. Voltage drop is about the same 0.7-1V as on regular diodes (it is also fairly slow). Dedicated 1N5819 would be 0.6V max.

* Simulation: http://tinyurl.com/y8qwgr9a

[![](https://i.imgur.com/XKAoMSX.png)](http://tinyurl.com/y8qwgr9a)

Note that P-FET needs active pin high to disable EXT_VCC (opposite to N-FET and EXT_GND). MCU retains GPIO states in off mode, so it should be fine. Will also try internal pull-up/pull-down modes.

#### Reversibility issues

When the board is flipped upside down, reception issues aside, E73 modules are still a little bit too large to fit between two pin headers. I moved side holes 0.1mm apart in 1.2 but it could still not fit. 3.5mm headers I'm using are actually pretty slim, other headers are even worse.

![](https://i.imgur.com/0ePD3N0.jpg)

You might need to file the sides of the E73 module a little bit (it needs to be done before soldering).

Video:

[![](http://img.youtube.com/vi/ckfX9zsFPag/maxresdefault.jpg)](https://youtu.be/ckfX9zsFPag)

#### Soldering issues

Aside from super-tight tolerances that need a fine soldering tip and soldering external 3.3V for flashing the bootloader, I somehow managed to fry the nRF52840 while testing the board (VCC is now shorted to GND). I blame High Voltage mode (maybe accidently shorted 5V to something). Large caps seem okay. Some of the smaller capacitors are shorted, not sure if it's caps or MCU, checking 0201 caps could be problematic because they're just so small. Second board worked okay though. Related issue:

* https://devzone.nordicsemi.com/f/nordic-q-a/8520/nrf51822-showing-short-in-power-after-it-is-first-powered-on-a-custom-board

#### Unshielding the module

1.2+ revisions are supposed to be unshielded. Shelding is soldered in 4 places and pretty hard to remove. You can try sticking tweezers into a corner and slightly pry the case open on one side so you could use tweezers as a tension wrench, then heat all the solder joints one by one and remove the shielding.

Without the shielding the MCU is about flush with the midmount USB connector (3.2 mm). Ceramic antenna is a little bit higher (3.5 mm). Shielding adds up to 4.5 mm total, that's quite a lot.

![](https://i.imgur.com/RJkMWJZ.jpg)


### 1.1

#### TRRS cable messes up the Switch pin on nRFMicro 1.1

nRFMicro powered directly from VCC pin (from TRRS) affects switch pin status.
I have no idea why. Something to do with the software pulldown on 0.26 or the ADC PWM on 0.04, I guess.
Kind of a serious issue, because switch pin is responsible for switching between USB/BT modes. Possible solution would be reading analog ADC data from pin 0.04 (check if it's more than 1V).

![](https://i.imgur.com/nXk1p7F.png)

The way it works now is there's always a wireless connection between the slave and the master even if the master is in USB mode and both batteries are off. I just can't determine if battery is off because switch pin (aka battery presence pin) on the slave half is always 1. I'll fix that in the upcoming 1.2.

Regarding TRRS vs TRS - not sure if 3-wire cable transport actually works now, the firmware seems to have 4-wire I2C-transport only, no serial duplex (I don't have an I2C-compatible keyboard at the moment). But it's a VCC-only issue so transport doesn't really matter.

##### Video
[![](http://img.youtube.com/vi/RLjTftCp_GA/maxresdefault.jpg)](https://youtu.be/RLjTftCp_GA)

#### Measuring battery voltage while charging

It's currently impossible to monitor battery voltage while charging, you will always get the charging voltage (4.2V) and the battery would always appear 100% charged when the USB is plugged in. You'd need to disable the charger to see the lipo's actual value.

_you will need to occasionally stop the charge current to read the battery voltage at open load. This will help you correctly find the actual State Of Charge (SOC)_

* https://electronics.stackexchange.com/questions/428217/how-to-measure-the-battery-voltage-while-charging

Currently there's no place on the board for another SOT23 mosfet to cut power off the charger.  Possible solution could be using MCP73811, which has enable pin (CE) and also can digitally switch between 85 mA and 450 mA, that could be useful for handling different batteries (recommended charging current is at most 1x capacity, e.g. 100 mA for 100 mAh battery).

**WARNING: MCP73811 is not MCP73831 compatible, the pinout is different, they work differently!**

* http://ww1.microchip.com/downloads/en/DeviceDoc/22036b.pdf (MCP73811 datasheet)
* http://ww1.microchip.com/downloads/en/DeviceDoc/20001984g.pdf (MCP73831 datasheet)

![](https://i.imgur.com/iWEuzSE.png)

If you're wondering what's MCP73812 it has CE pin but doesn't have digital power selector, it's Rprog-controlled.

##### MCP73811
###### 3.1 Charge Enable Input (CE)
A logic High enables battery charging. A logic Low
disables battery charging. The charge enable input is
compatible with 1.8V logic.
##### 3.5 Current Regulation Set (PROG)
For the MCP73811, the current regulation set input
(PROG) functions as a digital input selection. A logic
Low selects a 85 mA charge current; a logic High
selects a 450 mA charge current.

Sadly MCP73811 are kind of rare and expensive, the cheapest I could find cost $0.50 a piece:

* https://www.aliexpress.com/item/32977687533.html (MCP73811T-420IOT, $10 for 20 pcs)

#### Battery leak via battery voltage measuring circuit

Currently I'm worried about the battery leak through the 10K/13K (external pull up/internal pull-down) pair. That'd give us about 4.2 V / 26 K = 0.16 mA, however it can be controlled from firmware (internal pull down can be turned off). Also the battery can be disconnected through the physical on/off switch.

There are two other versions of the battery voltage measuring circuit pointed out here:

* https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/measuring-lithium-battery-voltage-with-nrf52

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-04-DZ-943/5086.schemeit_2D00_project-_2800_7_2900_.png)

(Leakage current 4.2 V / 2.8 MΩ = 1.5 uA)

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-04-DZ-943/0172.schemeit_2D00_project-_2800_8_2900_.png)

(Leakage current 4.2V / (10MOhm + 4MOhm) = 300nA)

You can also try using a pfet controlled by a mcu pin with a capacitor in series, that way there's no leakage, apart from the iq from the pfet (via @gms):

![](https://i.imgur.com/hNSugwp.png)

#### Battery leak on RGB keyboards

**Starting from 1.0 nRFMicro doesn't have this issue anymore (software controlled EXT_GND).**

It's been discovered that battery could leak from LEDs (apparently there's still current when LEDs are off).
All RGB Keyboards are affected (Corne, Helidox, etc.). According to specs, all sk6812 or ws2812 LEDs draw 1mA of current when off (see "Static power consumption" in the pdf):

* https://cdn-shop.adafruit.com/product-files/1138/SK6812+LED+datasheet+.pdf
* https://www.pjrc.com/how-much-current-do-ws2812-neopixel-leds-really-use/

Possible solutions would be desoldering ALL LEDs OR cutting VCC line on the Corne/Helidox boards (and maybe adding a software-controllable switch).

##### Disabling external GND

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

##### Disabling external VCC

You could also try disabling VCC instead of GND (not both). Possible solution with a P-Mosfet and a logical 1 for disabling external VCC (instead of logical 0 for disabling external GND, which seems less convenient). nRF52840 retains logical levels in a deep sleep mode so that should work just fine (2M resistor should be fine, it only affects mosfet opening time, t = 3nC/3.3V*2M = ~1800uS):

![](https://i.imgur.com/x4iiw9G.jpg)

##### Keyboard mods (new keyboards with old controllers)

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

**You can also just use a voltage regulator such as AP2112K, there's EN pin.**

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

Another possible solution (the best, IMO, and the cheapest one) is just using a 3.3V regulator for the output. So you get 3.3V regulated output AND a trigger (there's EN pin on the regulator) and the problem is solved! I'm using AP2112K-3.3-TRG1, they cost just $6 for 100 pcs, or 6 cents a piece:

* https://www.aliexpress.com/item/32527338845.html (AP2112K-3.3-TRG1, $6 for 100 pcs)


## Bluetooth pairing

One could experience problems with Bluetooth pairing between the halves or to the computer.

### Slave to Master
Hardware shortcut that resets bonds on the slave keyboard could be hard to find. Check out the code, it's usually first 3 keys on the row0 (hold while powering on).

### Master to computer
Note that in the old version to reconnect master to the computer you had to restart advertising without whitelist yet again, it did not connect automatically (new define `ENABLE_STARTUP_ADV_NOLIST` fixes that issue). You also need to reset the bonds beforehand (it's easier on master, usually defined in the keymap).


## Misc

### PCBS.io plot options

**ONLY if you need to modify and reexport the board!** Manually replace all oval pads with 4-5 round pads (PCBS.io needs round holes on the drill layer), and use the following plot settings:

* disable "Edge.Cuts" layer, enable "Margin" layer (make sure it matches Edge.Cuts)
* enable "Exclude PCB Edge layer from other layers", "Use Protel filename extensions"
* (drill file) enable "PTH and NPTH in a single file"

**Note: PCBS.io doesn't support plated oval slots, use series of round drills instead.**

As of 2020-02-27 PCBS.io supports edge cuts but I'm still not getting proper oval slots, they must be properly pre-drilled.

## TODO

* Move battery signal from 0.26 to analog pins (0.02-0.05 or 0.28-0.31) to actually read voltage (you can probably bridge 0.26 to the analog pin 0.04/AIN2 on the backside). See details [here](https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/measuring-lithium-battery-voltage-with-nrf52).

### Long term future plans (no TBD)

* Use [Goldfish](https://github.com/Dr-Derivative/Goldfish)-style Type-C midmount for the next generation, e.g. from [Aliexpress, $1.15 for 10 pcs](https://www.aliexpress.com/item/32998900371.html) (USB-C is way taller than everything else on the board, even the shielded module).
* Add power control mosfet to disconnect power-hungry switchboards such as HHKB Pro 2
* PCBA setup, see [[PCBA]] article
* High voltage supply option for nRF52840 (needs an inductor between VCC and DCCH and enabled DCDCEN0 register to activate the internal DC/DC converter, default is DCDCEN1).
* Maybe remap pins the way it would not need to solder underside pins at all? There would be 18 GPIOs on the outer edge if we reuse XL1/XL2 and P0.18 (RESET) pins (see [[Pinout]]). Reusing RESET might be impossible though.

## High voltage mode

It's not implemented yet neither in 0.03 nor in the upcoming 1.0 but it's possible to get rid of external voltage regulator altogether and use internal regulator built in nRF52840.

* Normal voltage mode - Powers the device through the VDD pin
* High voltage mode - Powers the device through the VDDH pin

### Related topics

* https://devzone.nordicsemi.com/f/nordic-q-a/19527/shall-i-leave-the-lc-filter-attached-to-dcch-pin-alone - 
The nRF52840 has two voltage regulators, one for high voltage (2.5-5.5V) and one for low voltage (1.7-3.6V). These two regulators have two operation modes: LDO or DCDC. With the DCDC mode you need to add an external inductor (between DCCH and VDD). If your input voltage is lower than 3.6V you can skip regulator 0 and connect VDDH and VDD together (see figure 2). The reference layouts will also show you the different configurations. We strongly recommend that you follow the reference layout as much as possible.

*  https://devzone.nordicsemi.com/f/nordic-q-a/35178/dc-dc-converter-on-nrf52840 - 
The only requirement is that you also populate a 10µH and a 15nH inductor between DCC and DEC4 pins (single 10µH for REG0 DC/DC). See the DC/DC option in the reference layout. Once populated the DC/DC converter is then enabled either by writing to NRF_POWER->DCDCEN if you are not using our Softdevice, or by calling sd_power_dcdc_mode_set() if you are using the Softdevice. Once enabled, the power management unit will lautomatically configure the power system for operation mode that is most efficient for the current load and active components.

### Reference layouts

* http://infocenter.nordicsemi.com/pdf/nRF52840-QIAA_Ref_Layout_v0.5.zip

### Internal regulator issues

The internal regulator power is up to 25 mA. If you use it as VCC for RGB keyboards (up to 500mA) it will probably burn. One could just pass through the lipo to the keyboard LEDs and OLED screens. 4.2-3.0V should be good.

* https://devzone.nordicsemi.com/f/nordic-q-a/44051/nrf52840-internal-regulated-power-supply

### Charging current for MCP73831 vs limiting resisor

The 4.7K resistor sets Li-Po current (Icharge = 1000V/Rprog, use 10K for 100 mAh batteries).

![](https://i.imgur.com/COH40To.png)

You have to match charging current with the battery current, smaller batteries need smaller current, the general rule is to use the nominal battery current per hour (or less), e.g. 100 mA for 100 mAh batteries.

Most LiPo batteries have a charge rate - 1C. Thus, for a battery with 3000 mAh capacity, you should charge at 3 A. For a battery with 5000 mAh, you should charge at 5 A and so on.  In short, the safest charge rate for most LiPo batteries available in the market is 1C or 1 X battery capacity in amps.

Mind that 28 LEDs on Corne at 40 mA each draw 28*40 mA = 1120 mA of current so wiring them directly to the charger doesn't make much sense.

This article is about [nRFMicro 1.2](https://github.com/joric/nrfmicro/releases/tag/1.2) (this is the only board that uses internal nRF5x voltage regulator and unregulated output).

Downloads:

* https://github.com/joric/nrfmicro/releases/tag/1.2

### Partlist update for 1.2

* [Midmount USB-C connector for 1.6 mm PCBs](https://www.aliexpress.com/item/32998900371.html)
* [10 uH inductor (0603 package)](https://www.aliexpress.com/item/32954292248.html)
* [MCP73811](https://www.aliexpress.com/item/32977687533.html) (should also work with an old MCP73821, with software PROG pulldown for 100 mA)
* [Schottky 1N5819 diode is now SOD-323](https://www.aliexpress.com/item/32849879904.html) (smaller)
* [820K and 2M resistors (0603 packages)](https://www.aliexpress.com/item/32847135098.html) for the battery voltage measuring circuit

![](https://camo.githubusercontent.com/ae36ecea435a864daee34be44c385d545a2e4400/68747470733a2f2f692e696d6775722e636f6d2f4c6e41757077342e6a7067)

![](https://i.imgur.com/3ejd8QC.jpg)

### Schematic

![](https://i.imgur.com/ANtTj1o.jpg)

### High Voltage mode in 1.2

This board uses high voltage mode (it is a Nordic term meaning we're using 5V directly from USB, without an external voltage regulator, there's an internal one in the MCU, usually set to 1.8V). There's no regulator on the board, meaning VCC output is unregulated 3-5V from the battery/USB selector. I can't use internal regulator for VCC output because it's only 25 mA and it won't fly with RGB LEDs.

* Normal voltage mode - Powers the device through the VDD pin
* High voltage mode - Powers the device through the VDDH pin and 10 uH inductor

### Related topics

* https://devzone.nordicsemi.com/f/nordic-q-a/19527/shall-i-leave-the-lc-filter-attached-to-dcch-pin-alone - 
The nRF52840 has two voltage regulators, one for high voltage (2.5-5.5V) and one for low voltage (1.7-3.6V). These two regulators have two operation modes: LDO or DCDC. With the DCDC mode you need to add an external inductor (between DCCH and VDD). If your input voltage is lower than 3.6V you can skip regulator 0 and connect VDDH and VDD together (see figure 2). The reference layouts will also show you the different configurations. We strongly recommend that you follow the reference layout as much as possible.

*  https://devzone.nordicsemi.com/f/nordic-q-a/35178/dc-dc-converter-on-nrf52840 - 
The only requirement is that you also populate a 10µH and a 15nH inductor between DCC and DEC4 pins (single 10µH for REG0 DC/DC). See the DC/DC option in the reference layout. Once populated the DC/DC converter is then enabled either by writing to NRF_POWER->DCDCEN if you are not using our Softdevice, or by calling sd_power_dcdc_mode_set() if you are using the Softdevice. Once enabled, the power management unit will lautomatically configure the power system for operation mode that is most efficient for the current load and active components.

### Reference layouts

* http://infocenter.nordicsemi.com/pdf/nRF52840-QIAA_Ref_Layout_v0.5.zip

### Onboard LED issues

Due to the low 1.8V core voltage we can't use regular onboard LED, voltage drop is too high. Blue LEDs don't work, green LEDs are super-dim, the best brightness you get with the red onboard LED.

![](https://lednique.com/wp/wp-content/uploads/2016/09/IV-curves-all-colours.png)

* https://www.circuitbread.com/ee-faq/the-forward-voltages-of-different-leds
* https://www.petervis.com/electronics/led/led-resistor-calculator.html

**Upd. 0603 blue LED consumes 0.694 mA via 1K resistor with 3.3V core voltage, green LED consumes 0.910 mA.**

### Internal regulator issues

The internal regulator power is up to 25 mA. If you use it as VCC for RGB keyboards (up to 500mA) it will probably burn. One could just pass through the lipo to the keyboard LEDs and OLED screens. 3-5V range should be fine.

* https://devzone.nordicsemi.com/f/nordic-q-a/44051/nrf52840-internal-regulated-power-supply

### Power Switch issues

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

### Unregulated output issues

* Some keyboards (e.g. HHKB Pro 2, see [hhkb_ble](https://github.com/joric/qmk/wiki/hhkb_ble)) want regulated 3.3V for the peripherals to work reliably. That would need an LDO voltage regulator on the board. The advantage of LDO is that there's EN pin so you could get rid of the power mosfet, the disadvantage is that LDO doesn't work in reverse so you would need to add another schottky diode for the TRRS input.

* Mind that LDO can't boost voltage up, it only pushes voltage down. So you can't get 5V from a 3.7V Li-Po battery without a step-up or boost converter. Those things usually include a coil inductor that's way too large for the Pro Micro-sized board and not very energy efficient.

### Charger

Charger can be briefly switched off to read and display the Li-Po's actual value while charging. 

Current 1.2 schematic uses MCP73811 charger by default - it has a separate EN pin and its PROG pin sets the charging current, 0 - 85 mA, 1 - 450 mA. You can also use MCP73831, which is disabled by setting PROG input to float (high-z) and 13K software pull-down on PROG sets ~77 mA current.

### MCP73811 issues

MCP78311 charger (marked KSB7) doesn't work as expected (see [jorne_ble.c](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/jorne_ble.c#L87)). Logical 1 on the PROG pin doesn't enable 450 mA charging current, but sets output to 0V, logical 0 sets output to 4.2V (tested without the battery). STAT pin (EN pin) doesn't seem to affect anything at all. Looks like it works similar to MCP3831 or TP4056 chargers (maybe part mismatch), so shorting PROG to ground might be bad (internal pulldown works fine, but I'm not sure about the charging current).

### Other chargers

* There's a whole bunch of SOT-23-5 chargers it seems ([TP4054, TP4055, TP4065](https://www.aliexpress.com/item/4001017358928.html)), all SOT-23-5 all MCP73831 clones. Using MCP73831 at the time probably was a bad decision, it's just that Adafruit feather uses it. It's worth to go with TP4054 next time. The cheapest substitute with the english datasheet is LN2054Y42AMR.

* For the future builds, note that disabling a charger that uses a pre-defined current set with a PROG resistor (such as TP4054 and MCP73831) is super easy, you don't need MCP73811 with EN pin. Just cut the line after the resistor and put a pin there. Set it to 0 to enable, set it to input (default high-z state) to disable. It's the official documented way to disable a charger.

![](https://i.imgur.com/jSSHjzq.png)

* It's probably even better when the charger is disabled by default, people using non-chargeable batteries all the time, getting a Li-Po is somewhat more complicated.

* You could try to get rid of the battery measuring voltage divider altogether (minus 2 resistors) and use internal input [VDDHDIV5](https://devzone.nordicsemi.com/f/nordic-q-a/46513/how-to-measure-battery-voltage-4-2v-3-0v-without-external-resistors-on-nrf52840) of SAADC (still needs 10 uH inductor for the high voltage mode). Sadly, without the divider you can't measure the battery when the USB is on.

* It's probably worth considering using a smarter charger, like STC3100 with a built in battery gauge (current in/current out over time), but it's controlled via I2C, so that might be too complicated and it's pretty expensive overall: STC3100 costs $1-$1.5 while SOT-23-5 TP4054 or TP4055 cost like $0.05. Current gives way more accurate measurement in terms of battery capacity though, voltage is superflat almost the entire discharge time.

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-discussions-components-files/4/e3e3e3e3.png)

### Voltage drop from EXT_VCC source

I'm using body diode of the P-MOSFET to power the keyboard from TRRS. Voltage drop is about the same 0.7-1V as on regular diodes (it is also fairly slow). Dedicated 1N5819 would be 0.6V max.

* Simulation: http://tinyurl.com/y8qwgr9a

[![](https://i.imgur.com/XKAoMSX.png)](http://tinyurl.com/y8qwgr9a)

Note that P-FET needs active pin high to disable EXT_VCC (opposite to N-FET and EXT_GND). MCU retains GPIO states in off mode, so it should be fine. Will also try internal pull-up/pull-down modes.


### Reversibility issues

E73 modules are a little bit too wide ([picture](https://i.imgur.com/0ePD3N0.jpg)) to fit between two PLC headers when the board is flipped, so you might want to file the sides a little bit (~0.1mm) before soldering if you're using PLC headers (millmax are fine).

When the board is flipped upside down, reception issues aside, E73 modules are still a little bit too large to fit between two pin headers. I moved side holes 0.1mm apart in 1.2 but it could still not fit. 3.5mm headers I'm using are actually pretty slim, other headers are even worse.

![](https://i.imgur.com/0ePD3N0.jpg)

You might need to file the sides of the E73 module a little bit (it needs to be done before soldering).

Video:

[![](http://img.youtube.com/vi/ckfX9zsFPag/hqdefault.jpg)](https://youtu.be/ckfX9zsFPag)

### Soldering issues

Aside from super-tight tolerances in 1.2 that need a fine soldering tip and soldering external 3.3V for flashing the bootloader, I somehow managed to fry the nRF52840 while testing the board (VCC is now shorted to GND). I blame High Voltage mode (maybe accidently shorted 5V to something). Large caps seem okay. Some of the smaller capacitors are shorted, not sure if it's caps or MCU, checking 0201 caps could be problematic because they're just so small. Second board worked okay though. Related issue:

* https://devzone.nordicsemi.com/f/nordic-q-a/8520/nrf51822-showing-short-in-power-after-it-is-first-powered-on-a-custom-board
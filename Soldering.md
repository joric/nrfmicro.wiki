Warning! Don't miss the [[Testing|Soldering#testing]] section about testing with a multimeter, it's super-important!

The interactive Bill Of Materials (iBOM) is here (latest revision):

* https://joric.github.io/nrfmicro

## USB connector

USB connector solders just fine with a drag-soldering technique. Spread a small amount of flux paste over the pins and slowly drag the solder tip with a small amount of solder over them. You don't even really need to drag, just touch them up a little, it's better to not apply lateral force to the USB-C pins, they are super flimsy. Remove excess solder with an iron tip.

## Bluetooth module

### Trimming the module

Modules might need sanding off ~0.1 mm from the sides before soldering. They are a little bit too wide ([picture](https://user-images.githubusercontent.com/852547/175787685-fa2f4721-6c3e-4ae3-b363-ba976c31bc06.jpg)) to fit between two PLC headers when the board is flipped.

[![](http://img.youtube.com/vi/ckfX9zsFPag/hqdefault.jpg)](https://youtu.be/ckfX9zsFPag)

### Unshielding the module

Bluetooth module shielding is taller than everything else on the board, except top-mount USB-C. With the midmount USB-C, shielding adds about 1.15 mm overall, that's quite a lot ([picture](https://i.imgur.com/RJkMWJZ.jpg)), see [[Home]] for height comparison. I usually stick tweezers into one of the corners and use them as a tension wrench, then heat shielding with a hot air gun and remove it from the board. I usually do that AFTER soldering the module.

[![unshielding](https://user-images.githubusercontent.com/852547/210063725-a11839f8-124d-4568-8fe2-8f02b259ccba.jpg)](https://youtu.be/HHN1oMOVxyI?t=109)

### Soldering the module

Inner pads use through-holes for hand-soldering. Pre-tin and flux all the pads both on the module and the PCB. Use solder wick to remove excess solder and level the module. After soldering the outer pads, add solder to the inner pads from the other side. If there's no connection, reach the pad with a fine soldering tip (e.g. T12-ILS) through the hole and add more solder and flux if needed (you can also use a thin wire, e.g. diode leg to scrape the pad surface via the hole, it usually helps).

#### Connect Underpads

If you think the underpad solder is not touching, you can try this:

1. Find a piece of fine wire (single core enamel works best).
2. ???
4. Poke into the hole, add some flux, heat it up and wiggle around, that should bridge the pads together.

I use this method to solve some of my connection issue and it works out quite well, make sure you do it quick and dont heat the pad too long, you might kill the module / that IO pin. Personally I try not to heat a joint more than 5 seconds. ([source](https://discord.com/channels/675924128108118016/718844332760760422/896339159596298272))

The key here is to transfer the heat (and the solder) to the underside pad, you can't do that if there's a air gap.

## Stencil

You can order a production-grade stencil on JLCPCB (additional $7). JLCPCB and other fabs use F.Paste layer from the gerber.

You can also make your own stencil:

* https://lowpowerlab.com/2013/02/11/diy-smd-metal-stencils-the-definitive-tutorial DIY SMD metal stencils (text)
* https://youtu.be/JWUJtmgh55M DIY stencil tutorial (video)

You can remove paint from the outer layer of the aluminum can using a hard sponge ([video](https://youtu.be/z2z9qSiVNJQ)), then use magazine paper for toner transfer. Do not afraid to scratch the aluminum, toner will stick to anything. You can leave the inner layer coated and save on scotch tape.

I'm using Hydrogen Peroxide solution ([Picture](https://github.com/user-attachments/assets/1b14844e-9ac1-42c1-9710-e2b18bfc6664), [Instructions](https://electronics.fandom.com/ru/wiki/%D0%A2%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5_%D0%BF%D0%BB%D0%B0%D1%82%D1%8B)). It etches aluminum just fine (also works with copper PCBs).

1. Hydrogen Peroxide (3% 50ml, or two 1.5g tablets, sells in any drugstore)
2. Baking Citric Acid (2 teaspoons)
3. Cooking Salt (2 teaspoons)

You can download .svg files in the [releases](https://github.com/joric/nrfmicro/releases) section. Print from inkscape to match the scale (on a magazine paper), then thermotransfer to aluminum with the iron, then peel the wet paper off, leaving the ink.

Results are not perfect, it's much thicker than the PCB foil (0.035 mm copper vs 0.1 mm aluminum), may need some fixing.

![stencil2](https://user-images.githubusercontent.com/852547/178273099-02a2d43e-ef76-4c93-bb01-24007e3f08d6.jpg)

![IMWqEPV](https://github.com/joric/nrfmicro/assets/852547/2ecbbc51-295f-4573-bd77-ae4e0b08aace)

### Printed Stencil

People also try 3D printed ones. See [nrfmicro-1.4-stencil-0.8mm.stl](https://github.com/joric/nrfmicro/releases/download/1.4/nrfmicro-1.4-stencil-0.8mm.stl) (made with [KiKit](https://github.com/yaqwsx/KiKit/blob/master/doc/stencil.md)), you can try printing them but it's not recommended, even on [DLP printers with layer 0.15](https://i.imgur.com/J16EGSi.jpg) ([Discord](https://discord.com/channels/675924128108118016/718844332760760422/806407652853678110)). FDM printers need some tuning, e.g. [0.4/0.2 nozzle and layer 0.12](https://user-images.githubusercontent.com/852547/144860988-7fa648eb-2170-4c66-8335-ad601b6a3fb7.jpg). Doesn't really work too well.

FDM Stencil (layer 0.12, nozzles 0.4 and 0.2) | DLP Stencil (layer 0.15) | SLA Stencil (layer 0.2)
---|---|---
![](https://user-images.githubusercontent.com/852547/144860988-7fa648eb-2170-4c66-8335-ad601b6a3fb7.jpg)|![](https://i.imgur.com/J16EGSi.jpg)|![photo_2025-08-25_21-16-47](https://github.com/user-attachments/assets/7fa596d7-22f3-4236-8a65-f7adac496328)

_Ordering 3d printed stencil. The result is quite good. My previous attempt using SLA was from my friend. Maybe he is not to familiar with the printer setting. I also try using fdm printer with the smallest nozzle and the slowest setting possible but the result is terrible. Only can be done with sla printer (0.2 mm height) ([Discord](https://discord.com/channels/675924128108118016/718844332760760422/816898614755983380))_

### LEDs

See [[Components#led-polarity]]. TL;DR: align white bracket on the PCB and the green smidge on the front of the LED.

<details>

<summary>Show picture</summary>

![leds-polarity](https://user-images.githubusercontent.com/852547/213743414-1289320e-da65-451b-a440-3047a316a011.jpg)

</details>

## Testing

### Testing GPIO pins

#### Multimeter

This test actually tests soldering quality. Put multimeter in a DIODE MODE (not the continuity/beeper mode!). DON'T power up the module! Put RED (!) probe on GND pad, BLACK probe to the GPIO pad you want to test. Multimeter shows 0.6-0.9V drop voltage if the pad is connected firmly to GPIO, 0 indicates bad soldering, 0.01 if it's shorted to ground.

![multimeter](https://user-images.githubusercontent.com/852547/134384242-8c0693a9-4de8-4e39-9609-a9816d65c95e.jpg)

* https://aliexpress.com/item/32884093657.html Mastech MS8229 (expensive, see any multimeter with diode mode)

#### Test firmware

You can use this firmware file to test GPIO (you need to flash the bootloader first, see [[Bootloader]] article):

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code, double reset and copy to the internal USB drive)

Note that blinker only blinks on nRFMicro-related GPIOs, it doesn't blink on ALL GPIOs, so it can't be used for other boards.

Use any spare through-hole LED for testing. Connect LED+ to VCC pin and test all the Pro Micro GPIO pins consequently via 1K resistor. If it doesn't blink, it's mostly bad soldering on the underside pads. To reach underside pads through the holes, use fine soldering tip (such as T12-ILS) or a piece of copper wire, add more flux, add more solder, and heat them well to fill the gaps.

### Testing power circuit

Connect USB-C and check the battery charger using pads at the very top, B- (square pad) and B+ (round pad) without connecting the battery, there should be about 4.2V. Red LED (if present) is usually on or flashing. Blue LED is usually off (it's controlled by the user firmware). You can also check voltage between GND and VCC pin there should be 3.3V.

Note that in revision 1.3 charging voltage and output voltage should be explicitly enabled in firmware, so voltages may be off. The only way to check 1.3 voltages is to upload firmware that sets POWER_PIN and PROG_PIN to ground (see [[Pinout]] article).

When something's wrong it's mostly charger (it fries first, usually after reverse polarity), try replacing the charger (TP4054).

### Automated Testers

Nicell made a tool for mass-testing the boards, it's closed source but basically is a pcb in a 3d printed enclosure with manually soldered pogo pins. You don't really need that unless your throughput is really high. There's also open source Aroum's c!n tester here: https://github.com/aroum/cn_tester

Nicell's tester | Aroum's c!n tester
---|---
![nicell_tester](https://github.com/user-attachments/assets/c0b1946a-f8b2-4c3c-9d21-0091a995c9c0)|![aroum_tester](https://github.com/user-attachments/assets/9276e353-51a4-4925-9ac1-7f0015b6cdca)

## Tools

### Irons

#### My irons

I'm mostly using Bakon 950d, don't really like the other ones.

![soldering_irons](https://user-images.githubusercontent.com/852547/202850684-40ce5b58-2daa-4545-a20c-4f038575dfba.jpg)

* https://aliexpress.com/item/32818260663.html 858D Fan (PSU built in), also search for Kaisi/Youyue 8856/8858 stations
* https://aliexpress.com/item/1005001868376803.html SH72, cheap $11 soldering iron (T13 tips, needs 12-24V PSU)
* https://aliexpress.com/item/1005001323205364.html Bakon 950d I use (tips I use are T12-K, T12-D24, T12-ILS)
* https://aliexpress.com/item/1005002253807041.html Chinese JBC station $50 clone (uses superfine T210 tips)
* https://pine64.com/product/pinecil-smart-mini-portable-soldering-iron supports QC/PD/DC, has [Bluetooth client](https://github.com/joric/pinecil).

#### Other irons

New notable soldering irons worth checking will be added here.

* 2022-10-04 - SI012 (both T12 and TS100 tips), L245 (T245 tips) : [Aliexpress](https://aliexpress.com/item/1005004599195489.html), [GitHub](https://github.com/Ralim/IronOS/discussions/1301), [Aliexpress](https://aliexpress.com/item/1005004883610424.html)
* 2023-01-17 - Sequre S99 / Sequre S60 and S60P (JBC 245/210 tips, 100W): [Alexpress](https://aliexpress.com/item/1005005952587987.html), [Aliexpress](https://aliexpress.com/item/1005004988476370.html), [Telegram](https://t.me/devAlphaSierra/555)
* 2023-10-08 - T65 (T65 tips, T13 compatible), Xiaomi Youpin (T65 tips), GD300 (T65 tips): [Aliexpress](https://aliexpress.com/item/1005004051976049.html), [Aliexpress](https://aliexpress.com/item/1005004925265696.html), [Aliexpress](https://aliexpress.com/item/1005004924680357.html)
* 2024-03-30 - S99, T65, T80/T80P, SH73, PTS200, S210 and TS1C (wireless with bluetooth, CH579-based): [YouTube](https://youtu.be/BaF2fTm9Yzw)
* 2024-04-22 - FNIRSI HS-02A/B (JBC 245/210 tips, color HD display, beeper, no BT, BAD performance): [Aliexpress](https://aliexpress.com/item/1005006655028971.html), [GitHub](https://github.com/Ralim/IronOS/discussions/1935)
* 2024-04-26 - AIXUN T380 (JBC stand, 18650 pack), AIFEN A11 (JBC stand, OLED display): [YouTube](https://youtu.be/WKF5xf9vHiU), [Aliexpress](https://aliexpress.com/item/1005006845459714.html)
* 2026-01-23 - Alientek T90A/B/C (210/245/T65 tips, CH571F, color HD display, 140W): [YouTube](https://youtu.be/fKYVZ8fmlXY?t=805), [Ozon](https://www.ozon.ru/product/alientek-payalnik-140-vt-3225430031/), GitHub: [T90](https://github.com/Ralim/IronOS/issues/2195), [T80](https://github.com/Ralim/IronOS/issues/1945).
* 2026-08-08 - Alientek TB1 (28W, C210, MH2213CSU6 32-bit ARM Cortex-M3, 216 MHz, 2x850mAh Li-Po, silicone cap)

Also see https://github.com/Ralim/IronOS/issues/2195 about newest Alientek models.

### Tip Cleaner

I use this one (there are plenty). Brass wool may scratch the metal bit it's still better than wet sponges that give thermal shock.

* https://www.aliexpress.com/item/1005006089045811.html

<img width="512" height="512" alt="brass_wool" src="https://github.com/user-attachments/assets/8c725fc6-79bd-4508-be0c-8ba3cc1fc845" />

### Hotplate

The board does not need a hot air station, and can be done entirely with a soldering iron, but you can also use stencil, soldering paste and a hot air gun or a hotplate.

Soldering with a stencil and a hot air gun (nRFMicro 1.3):

[![](http://img.youtube.com/vi/HHN1oMOVxyI/hqdefault.jpg)](https://youtu.be/HHN1oMOVxyI)

My latest way to solder the modules is to use stencil, soldering paste and a hot air reflow gun but I still have to fix all the inner pads with T12-ILS tip because hot air gun can't heat up the PCB evenly so it ends resting on a cold paste underneath. You can use either a reflow oven or a heating plate, you won't need to fix the board then. 

#### BGA Demolition Plate

Example nRFMicro 1.4 soldering with a "BGA Demolition plate":

[![](http://img.youtube.com/vi/d9fXjE2FuQg/hqdefault.jpg)](https://youtu.be/d9fXjE2FuQg)

* https://aliexpress.com/wholesale?SearchText=bga%20demolition (220V/250C - works great for $3)

Also see (untested):

* https://github.com/makermoekoe/Hotplate-Soldering-Iron (Alternative hotplate, hacky but interesting)
* https://github.com/AfterEarthLTD/Solder-Reflow-Plate (PCB hotplate, aka hotbed, [video](https://youtu.be/QarizoUnRfk))

#### MHP30

* https://aliexpress.com/wholesale?SearchText=mhp30 Miniware MHP30 hotplate (30x30 mm, ~$100)

#### MHP50

Also there's a new Mini Hot Plate Preheater MHP50 from Miniware (50x50mm bed, fan, color LCD, 150W DC, costs $150):

* https://aliexpress.com/item/1005006297252436.html
* https://e-design.com.cn/en/Mini-Hot-Plate-Preheater-MHP50-PG9555615
* https://www.reddit.com/r/flashlight/comments/18abu25/miniware_mhp50

![mhp50](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/291051579-268dbdd9-d1e0-4480-848c-21684535f9be.jpg)

#### GDCPH G3061

Also there's a heater that costs 1/10 of MHP30, with a larger area (55x55mm), and it's pretty good (USB-C PD, costs $10):

GDCPH review: https://t.me/devAlphaSierra/497

* https://aliexpress.com/item/1005005982970654.html
* https://youtu.be/ExcY5Aqhq5w
* https://youtu.be/oJUh5mUzVkE

![Ae5a64807a25e4d898ad655c64a0e0b25c](https://github.com/joric/nrfmicro/assets/852547/c52bcb0c-5553-4d75-98dd-8e7dbb4fba73)

## Solder and Flux

* My solder: Indium 500g, 0.5 mm, 62% tin, 36% lead, 2% silver (SN62/PB36/AG2), FC-1087, NC-HF, made in USA.
* My flux: NC-559-ASM 100g (apparently has [2M residue resistance](https://youtu.be/vNPWo_mAOaY?t=1312)), toxic (Phenol-based), also made in USA (Colifomia).

Solder | Flux
---|---
![indium](https://user-images.githubusercontent.com/852547/222956499-15713c14-1027-4dcf-a6be-2eb24c964b1c.jpg) | ![flux](https://user-images.githubusercontent.com/852547/222956437-2c9c1eb6-95f3-41e2-be83-a7ef9d0dbf0b.jpg)

## References

* https://github.com/joric/nrfmicro/issues/39 (LED polarity explained)
* https://likipiki.gitlab.io/posts/nrfbuild/ Гайд по сборке NRFMicro 1.4 (russian)
* [Getting nRFMicro to work](https://gist.github.com/ramonimbao/46084d633f37828eec351433d4ecaaa7) (from https://rmi-kb.com)
**New!**

* ZMK config for a **dongle-based** setup (better battery life) https://github.com/aroum/zmk-enki42-dongle
* ZMK config for HHKB Pro 2, see [[HHKB Pro 2|ZMK#hhkb-pro-2]].

ZMK is modern, open source [Zephyr](https://www.zephyrproject.org)-based wireless keyboard firmware. Probaby the best choice for now. Also see [[QMK]]. 

* https://zmkfirmware.dev (official site)

ZMK does not need Nordic softdevice (but you don't have to remove softdevice if present either).

## Repositories

* https://github.com/zmkfirmware/zmk (official ZMK repository)

## Building

Note that nRFMicro and Jorne are officially supported now. Read official documentation here:

* https://zmkfirmware.dev/docs

### Build

(Before calling west, set up Zephyr environment, as here https://zmkfirmware.dev/docs/development/setup)

Building jorne (looks like nrfmicro is still not in the build.yml so you'd have to use command line):

```bash
git clone https://github.com/joric/zmk
cd zmk && git checkout jorne
west build -p -b nrfmicro_13 -- -DSHIELD=jorne_left
west build -p -b nrfmicro_13 -- -DSHIELD=jorne_right
```

## Power profiler

See https://github.com/joric/nrfmicro/wiki/Batteries#zmk

## Jorne keyboard

I built ZMK firmware for my [Jorne keyboard](https://github.com/joric/jorne/wiki). You may download binares and code.

## ZMK-Config

This is the latest ZMK for Jorne (clone the repo to rebuild and download artifacts, or get firmware.zip from releases):

* https://github.com/joric/jorne-zmk-config

Keymap editor (fork the repository above and use it on your fork):

* https://nickcoutsos.github.io/keymap-editor

## Jorne branch

This is really outdated and includes patches that are already in the mainstream ZMK but you can peek RGB configuration here.

Direct links to the latest release with RGB sync (this is for nRFMicro 1.3+, double press reset and upload .uf2 to disk as usual):

* [jorne_left_nrfmicro_13_rgb.uf2](https://github.com/joric/zmk/releases/latest/download/jorne_left_nrfmicro_13_rgb.uf2) (left half, central)
* [jorne_right_nrfmicro_13_rgb.uf2](https://github.com/joric/zmk/releases/latest/download/jorne_right_nrfmicro_13_rgb.uf2) (right half, peripheral, won't work without central)

You may also need erasing the flash to reset bonds if nothing else helps:

* [erase_flash.uf2](https://github.com/joric/nrfmicro/releases/download/1.4/erase_flash.uf2)

Direct link to the releases section:

* https://github.com/joric/zmk/releases (sorry I'm not maintaining it too actively)

This firmware supports OLED screens, per-key RGB leds and VCC power saving.

### Code

* https://github.com/joric/zmk/tree/jorne (my base repository)

### Patches

I had to merge a few patches into my base repository, some are already merged to upstream (follow zmk github)

* https://github.com/zmkfirmware/zmk/pull/675 adds delayed init after wakeup, fixes OLED and other issues (closed) 
* https://github.com/zmkfirmware/zmk/issues/288 autorepeat of multitap keys, e.g. shift + backspace (closed)
* https://github.com/zmkfirmware/zmk/pull/547 RGB is sometimes out of sync, this patch fixes that (merged locally)
* https://github.com/zmkfirmware/zmk/pull/516 ties RGB Underglow into sleep statuses
* https://github.com/zmkfirmware/zmk/pull/669 sets RGB min, max and start brightness

### Shortcuts

RGBTOG currently toggles VCC as well (`CONFIG_ZMK_RGB_UNDERGLOW_EXT_POWER=y`). There's no sleep mode or lock shortcuts in ZMK just yet, sleep mode as automatic (15 minutes). 

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>~</kbd> Turn RGB and OLED off (essentially turns off VCC, key matrix still works)
* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>Shift</kbd> Reset Bluetooth bonds

See full keymap here:

* https://github.com/joric/zmk/blob/jorne/app/boards/shields/jorne/jorne.keymap

### Issues

* VCC management seems fine with the latest ZMK, no leak, checked with 26 LEDs per each half, but it needs manual turning off with a shortcut (currently it's tied to RGBTOG). Key matrix still works even with VCC off, it only turns off OLED and RGB.
* OLED initialization is static in Zephyr so it only works if VCC is enabled on startup. To check if OLEDs work, enable RGB+VCC using RGBTOG key binding, then wait at least a minute. After that, that'd be stored to settings and restored at startup/reset (fixed in [#674](https://github.com/zmkfirmware/zmk/issues/674), [#675](https://github.com/zmkfirmware/zmk/issues/675) so you may want to pull fresh ZMK)

### Video

[![](http://img.youtube.com/vi/5Eni0qIMtD0/hqdefault.jpg)](https://youtu.be/5Eni0qIMtD0)

### nRF52833

Instructions on how to configure ZMK to work with nrf52833.

Taken from https://github.com/ci-bus/zmk-nrf52833, also see https://github.com/zmkfirmware/zmk/pull/912.

Let's first see some differences between E73 2G4M08SIE (nrf52833) and E73 2G4M08S1C (nrf52840)

| | E73 2G4M08S1C (nrf52840) | E73 2G4M08SIE (nrf52833) |
| --- | --- | --- |
| Memory | 1024 kB | 512 kB |
| RAM | 256 kB | 128 kB |
| Pin 1 | P1.11 | Not connected |
| Pin 25 | DCCH | Not connected |
| DC / DC output | Yes | No
| SD | Yes | Insufficient memory |

| Partitions | nrf52840 | nrf52833 |
| --- | --- | --- |
| SD / MBR partition | 152kB | 4kB |
| CODE partition | 792kB | 428kB |
| Storage partition | 32kB | 32kB |
| Boot partition | 48kB | 48kB |

#### Loading the bootloader

Flash the [pca10100_bootloader-0.6.2_s140_6.1.1.hex](https://github.com/joric/nrfmicro/releases/download/1.4/pca10100_bootloader-0.6.2_s140_6.1.1.hex) file from this repository

Since with nrf52833 we only have 428kB available it will not be possible to have a screen, or if you have one it must be with a very limited code, the basic zmk code for a 60% keyboard with two layers working via usb and bluetooth needs 312kB, if a that we add the functionality of rgb underglow rises to 328kB

#### Configuring ZMK

Let's see what configurations to do, these examples are based on a board arm like nice_nano or nrfmicro

1. Change the SOC settings in the ** _ config.c ** file

~~~
CONFIG_SOC_NRF52833_QIAA = y
~~~

2. Change base dtsi import and definition of partitions in the **. Dts ** file

~~~
#include <nordic / nrf52833_qiaa.dtsi>

& flash0 {
  partitions {
    compatible = "fixed-partitions";
    # address-cells = <1>;
    # size-cells = <1>;

    sd_partition: partition @ 0 {
      label = "mbr";
      reg = <0x00000000 0x00001000>;
    };

    code_partition: partition @ 1000 {
      label = "code_partition";
      reg = <0x00001000 0x0006b000>;
    };

    storage_partition: partition @ 6c000 {
      label = "storage";
      reg = <0x0006c000 0x00008000>;
    };

    boot_partition: partition @ 74000 {
      label = "adafruit_boot";
      reg = <0x00074000 0x0000c000>;
    };
  };
};
~~~

3. Change in the ** CMakeLists.txt ** file the position where you start writing the code

~~~
  -b 0x1000
~~~
 
With these changes we can now enjoy ZMK on our nrf52833 chip

The bootloader comes from the adafruit repo, to flash the micro you must press reset twice very quickly that will make it appear as a pendrive, then copy the .uf2 file generated by ZMK.

#### Alternative bootloaders

There are nRFMicro-customized bootloaders (nRF52833 only, for 2G4M08S1E modules) in the releases.

Displays seem to work with the latest ZMK, and there's apparently some program space left for RGB as well.

![nrf52833-displays](https://user-images.githubusercontent.com/852547/137604380-0545cb04-17ba-4195-8a5f-4bfcaf37b8f7.jpg)

```
Memory region         Used Size  Region Size  %age Used
           FLASH:      265184 B       280 KB     92.49%
            SRAM:       55791 B       128 KB     42.57%
        IDT_LIST:          0 GB         2 KB      0.00%
```

There is no feature set in which the 833 bests the 840, but E73-C is just not available anymore, and E73-E is the same price now that the E73-C was before so there's basically no practical benefit to the 840.

### ZMK hardware design guide

Super cool guide by @ebastier (features Holyiot 18010 and overdischarge protection for 18650s)

* https://github.com/ebastler/zmk-designguide

## HHKB Pro 2

* You can make HHKB Pro 2 wireless with nRFMicro, Supermini or nice!nano https://github.com/kanru/hhkb-zmk
* There's a [[Holyot|Alternatives#holyiot-yj-18010]] based WIP by @4pplet available here https://github.com/4pplet/SHKB/releases/tag/A1_lite_mini_bt
* If you don't like DIY, buy TMK-based YDKB controller but it has issues, see https://github.com/joric/usb-c/wiki#issues
* Also see https://github.com/joric/qmk/wiki/hhkb_ble (My take on HHKB Pro 2 QMK firmware/nRFMicro)

@kahru powers the entire HHKB switchboard through a GPIO pin in the high power sourcing mode at 3.3V (due to the fact that VCC cutoff requires a Kconfig change so you cannot control everything in the overlay). HHKB consumes 0.8W (about 1/5 of a laptop), nRF52840 LDO is 25 mA and GPIO is just 15 mA max, so that power configuration probably needs revisiting.

_I got the prototype board from @4pplet and I got it working. I figured out how to make Zephyr out-of-tree modules and define gpio nexus nodes in devicetree. Now the code is pushed to the renamed repo https://github.com/kanru/hhkb-zmk and most of the HHKB Pro2 kscan code is extracted to its own shield that can be reused by any boards easily._ ([discord](https://discord.com/channels/719497620560543766/781271311455748136/1173181698851225601))

![hhkb-nicenano-zmk](https://user-images.githubusercontent.com/852547/179525907-a264173c-3d8a-4136-b62d-0f9a502b0f8a.jpg)

![kahru-hhkb-schematics](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/292484924-c9099401-4e91-4e29-a11b-ea792e0ce4cc.png)

![kahru-hhkb-view](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/296556809-5132bddf-4f18-4bd5-ac3e-457dd0578c6d.jpg)

Also see [[Alternatives#hhkb-classic-wireless-mod]]

## Misc

### Trackpoint

See my article about trackpoints: https://github.com/joric/jorne/wiki/Trackpoint There are currently 2 problems:

1. nobody tried trackpoint at 3.3v (edit: tried, it works)
    * [Trying trackpoint on nrfmicro with arduino. Well just reading the ps2 data though, don't know how to make it move. Trying to dig bluemicro to make it work, but it seems complicated, I give up. But it definitely work with 3.3v](https://discord.com/channels/675924128108118016/718844332760760422/841939039938805770)
2. all trackpoints are ps/2 and there's no ps/2 support in ZMK (there's ps/2 driver in zephyr though)
    * https://docs.zephyrproject.org/latest/reference/peripherals/ps2.html (Zephyr ps/2 driver)

TL;DR: trackpoints work with ps/2 Arduino library at 3.3V just fine. There's no ZMK support just yet.

Update: Keyboard Minimalists ran ZMK touchpad and trackball, links to discord (join at https://discord.gg/zUsWqq9ggb):

* [photos](https://discord.com/channels/977736372054003712/979881424612126820/1031022110384062466)
* [firmware](https://discord.com/channels/977736372054003712/1001676854995984385/1033681617895571507)
* [touchpad video](https://discord.com/channels/977736372054003712/1001676854995984385/1036821343406141480)
* [trackball video](https://discord.com/channels/977736372054003712/1001676854995984385/1035377810874843160)

Firmware is here:

* https://github.com/ufan/zmk/tree/ptdevice-refactor

### Screen

Nice!view uses LCD (Sharp LS011B7DH03), Corne-ish Zen uses E-ink (Sharp GDEW0102T4).

#### E-ink

* https://github.com/petejohanson/zephyr/tree/display/il0323-initial-driver (e-ink driver)
* https://www.waveshare.com/wiki/1.02inch_e-paper_Module 1.02" displays used by Corne-ish Zen
* https://www.aliexpress.com/af/Waveshare-1.02inch.html 1.02" displays on aliexpress
* [Version 3 of the e-ink boards are ordered. Third time's the charm, right?](https://discord.com/channels/719497620560543766/763848253996793856/808190002449612831) (discord)
* https://github.com/Nicell/epaper-102 Nicell open sourced 1.02" display module PCB to use with ZMK
* https://www.aliexpress.com/item/4000504958641.html Cheapest 1.02" e-ink display on Aliexpress (GDEW0102T4)

#### LCD

_@Nicell: always been the sharp display. I tinkered with the epaper, but was never happy with the performance so never released it as a product_ ([discord](https://discord.com/channels/675924128108118016/991852441832259714/1226128264540590110))

* https://nicekeyboards.com/nice-view
* https://github.com/karnadii/sharp_memory_display_breakout LS011B7DH03 LCD display breakout (nice!view compatible)
* https://aliexpress.ru/item/1005001809102193.html Karnadii-compatible Sharp LS011B7DH03 screens

Karnadii's board is nice!view compatible, it is about 1 mm thicker, because of the screen connector. Careful with the screens, you may occasionally buy screens for direct soldering, they have different pitch/spacing. Here's a proper screen:

![image](https://github.com/joric/nrfmicro/assets/852547/e5488fd5-53ef-4c96-b370-48d1012fdbca)


## References

* https://deploy-preview-312--zmk.netlify.app/power-profiler/ ZMK power profiler
* https://nickcoutsos.github.io/keymap-editor ZMK keymap editor
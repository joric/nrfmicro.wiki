ZMK is modern, open source [Zephyr](https://www.zephyrproject.org)-based wireless keyboard firmware. Probaby the best choice for now. Also see [[QMK]]. 

* https://zmkfirmware.dev (official site). Note that ZMK does not need Nordic softdevice.

It supports wired USB connection, but the link between the halves is still wireless (in 2024) because developers are lazy.

## TL;DR

Download Jorne firmware from [here](https://github.com/joric/jorne-zmk-config/releases), unzip the archive, press reset twice, upload uf2 file to the last USB drive.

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

## Misc

### nRF52833

See Instructions on how to configure ZMK to work with nrf52833.

* https://github.com/ci-bus/zmk-nrf52833
* https://github.com/zmkfirmware/zmk/pull/912.

### HHKB Pro 2

* You can make HHKB Pro 2 wireless with nRFMicro, Supermini or nice!nano https://github.com/kanru/hhkb-zmk
* There's a [[Holyot|Alternatives#holyiot-yj-18010]] based WIP by @4pplet available here https://github.com/4pplet/SHKB/releases/tag/A1_lite_mini_bt
* If you don't like DIY, buy TMK-based YDKB controller but it has issues, see https://github.com/joric/usb-c/wiki#issues
* Also see https://github.com/joric/qmk/wiki/hhkb_ble (My take on HHKB Pro 2 QMK firmware/nRFMicro)
* Also see [[Alternatives#hhkb-classic-wireless-mod]]

@kahru powers the entire HHKB switchboard through a GPIO pin in the high power sourcing mode at 3.3V (due to the fact that VCC cutoff requires a Kconfig change so you cannot control everything in the overlay). HHKB consumes 0.8W (about 1/5 of a laptop), nRF52840 LDO is 25 mA and GPIO is just 15 mA max, so that power configuration probably needs revisiting.

_I got the prototype board from @4pplet and I got it working. I figured out how to make Zephyr out-of-tree modules and define gpio nexus nodes in devicetree. Now the code is pushed to the renamed repo https://github.com/kanru/hhkb-zmk and most of the HHKB Pro2 kscan code is extracted to its own shield that can be reused by any boards easily._ ([discord](https://discord.com/channels/719497620560543766/781271311455748136/1173181698851225601))

![hhkb-board](https://github.com/user-attachments/assets/cc18a6ee-d646-4340-bb1e-b9af0fa66e8e)

### Trackpoint

See my article about trackpoints: https://github.com/joric/jorne/wiki/Trackpoint There are currently 2 problems:

1. nobody tried trackpoint at 3.3v (edit: tried, it works)
    * [Trying trackpoint on nrfmicro with arduino. Well just reading the ps2 data though, don't know how to make it move. Trying to dig bluemicro to make it work, but it seems complicated, I give up. But it definitely work with 3.3v](https://discord.com/channels/675924128108118016/718844332760760422/841939039938805770)
2. all trackpoints are ps/2 and there's no ps/2 support in ZMK (there's ps/2 driver in zephyr though)
    * https://docs.zephyrproject.org/latest/reference/peripherals/ps2.html (Zephyr ps/2 driver)

TL;DR: trackpoints work with ps/2 Arduino library at 3.3V just fine. There's no ZMK support just yet.

Update: Keyboard Minimalists ran ZMK touchpad and trackball, links to discord (join at https://discord.gg/zUsWqq9ggb):

* Media: [photos](https://discord.com/channels/977736372054003712/979881424612126820/1031022110384062466) | [firmware](https://discord.com/channels/977736372054003712/1001676854995984385/1033681617895571507) | [touchpad video](https://discord.com/channels/977736372054003712/1001676854995984385/1036821343406141480) | [trackball video](https://discord.com/channels/977736372054003712/1001676854995984385/1035377810874843160)
* Firmware: https://github.com/ufan/zmk/tree/ptdevice-refactor

### Displays

Corne-ish Zen uses E-ink (Sharp GDEW0102T4). Nice!view uses LCD (Sharp LS011B7DH03), see [discord](https://discord.com/channels/675924128108118016/991852441832259714/1226128264540590110) (_@Nicell: always been the sharp display. I tinkered with the epaper, but was never happy with the performance so never released it as a product_).

#### E-ink

* https://github.com/petejohanson/zephyr/tree/display/il0323-initial-driver (e-ink driver)
* https://github.com/Nicell/epaper-102 Nicell open sourced 1.02" display module PCB to use with ZMK ([discord](https://discord.com/channels/719497620560543766/763848253996793856/808190002449612831))
* https://www.waveshare.com/wiki/1.02inch_e-paper_Module 1.02" displays used by Corne-ish Zen
* https://www.aliexpress.com/item/4000504958641.html Cheapest 1.02" e-ink display on Aliexpress (GDEW0102T4)

#### LCD

* https://nicekeyboards.com/docs/nice-view/pinout-schematic (note Niceview PCB is 1 mm tall)
* https://github.com/karnadii/sharp_memory_display_breakout LS011B7DH03 LCD display breakout (nice!view compatible)
* https://aliexpress.ru/item/1005001809102193.html Karnadii-compatible Sharp LS011B7DH03 screens (for connector)
* https://aliexpress.ru/item/1005005985359334.html Karnadii screen connectors (the thinniest, about 1mm tall)
* https://github.com/MickiusMousius/Rolio46Keyboard/issues/13 Vista272 screens

Careful with the screens, there are screens for direct soldering, they have different pitch/spacing. Mind that open source board is slightly thicker, because of another connector. Board dimensions are slightly different too. Main branch also has an incompatible pinout. Nice!view compatible branch here: https://github.com/karnadii/sharp_memory_display_breakout/releases

Nice!view | Karnadii
---|---
![niceview](https://github.com/joric/nrfmicro/assets/852547/11f38237-1468-464a-9758-922dcbdda76a)|![karnadii](https://github.com/joric/nrfmicro/assets/852547/f6188229-1314-4264-b58b-f176cf257b9f)

**Upd.** 2024-10-03: you can buy them on Aliexpress now ("Nice View Low Power Screen 1.08-inch Display Screen 160 X68 for ZMK Mechanical Keyboard Nrf52840 Nice!nano V2 Zmk Master Control"):

* https://aliexpress.com/item/1005007797630509.html

## References

* https://deploy-preview-312--zmk.netlify.app/power-profiler/ ZMK power profiler
* https://nickcoutsos.github.io/keymap-editor ZMK keymap editor
* https://github.com/ebastler/zmk-designguide ZMK hardware design guide (recommended!)
* ZMK config for a **dongle-based** setup (better battery life) https://github.com/aroum/zmk-enki42-dongle
* ZMK config for HHKB Pro 2, see [[HHKB Pro 2|ZMK#hhkb-pro-2]].

Modern, open source [Zephyr](https://www.zephyrproject.org)-based wireless keyboard firmware. Probaby the best choice for now.

* https://zmkfirmware.dev (official site)

## Repositories

* https://github.com/zmkfirmware/zmk (official ZMK repository)

## Building

Note that nRFMicro and Jorne are officially supported now. Read official documentation here:

* https://zmkfirmware.dev/docs

### Build

(Before calling west, set up Zephyr environment, as here https://zmkfirmware.dev/docs/development/setup)

Building corne shield from the official repository https://github.com/zmkfirmware/zmk/:

```sh
# cd ~zmk/app/boards/shields/corne && wget https://github.com/joric/zmk/blob/jorne/app/boards/shields/jorne/boards/nrfmicro_13.overlay
# uncomment CONFIG_ZMK_RGB_UNDERGLOW=y, CONFIG_WS2812_STRIP=y, CONFIG_ZMK_DISPLAY=y in corne.conf
west build --pristine -d build/left -b nrfmicro_13 -- -DSHIELD=corne_left
```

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

### Downloads

You may download firmware binaries here (this is for nRFMicro 1.3+, double press reset and upload .uf2 to disk as usual)

* https://github.com/joric/zmk/releases (last update 5 Feb. 2020, sorry I'm not maintaining it very actively)

### Shortcuts

RGBTOG currently toggles VCC as well (`CONFIG_ZMK_RGB_UNDERGLOW_EXT_POWER=y`). There's no sleep mode or lock shortcuts in ZMK just yet, sleep mode as automatic (15 minutes). 

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>~</kbd> Turn RGB and OLED off (essentially turns off VCC, key matrix still works)
* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>Shift</kbd> Reset Bluetooth bonds

See full keymap here:

* https://github.com/joric/zmk/blob/jorne/app/boards/shields/jorne/jorne.keymap

### Issues

* VCC management seems fine with the latest ZMK, no leak, checked with 26 LEDs per each half, but it needs manual turning off with a shortcut (currently it's tied to RGBTOG). Key matrix still works even with VCC off, it only turns off OLED and RGB.
* OLED initialization is static in Zephyr so it only works if VCC is enabled on startup. To check if OLEDs work, enable RGB+VCC using RGBTOG key binding, then wait at least a minute. After that, that'd be stored to settings and restored at startup/reset (fixed in [#674](https://github.com/zmkfirmware/zmk/issues/674), [#675](https://github.com/zmkfirmware/zmk/issues/675) so you may want to pull fresh ZMK)

### Patches

* https://github.com/joric/zmk/tree/jorne (my base repository)

A few patches are merged into my base repository, some are merged to upstream (follow zmk github)

* https://github.com/zmkfirmware/zmk/pull/675 adds delayed init after wakeup, fixes OLED and other issues (closed) 
* https://github.com/zmkfirmware/zmk/issues/288 autorepeat of multitap keys, e.g. shift + backspace (closed)
* https://github.com/zmkfirmware/zmk/pull/547 RGB is sometimes out of sync, this patch fixes that (merged locally)
* https://github.com/zmkfirmware/zmk/pull/516 ties RGB Underglow into sleep statuses
* https://github.com/zmkfirmware/zmk/pull/669 sets RGB min, max and start brightness



### Video

[![](http://img.youtube.com/vi/5Eni0qIMtD0/hqdefault.jpg)](https://youtu.be/5Eni0qIMtD0)

## Misc
### E-ink

* https://github.com/petejohanson/zephyr/tree/display/il0323-initial-driver (e-ink driver)
* https://www.waveshare.com/wiki/1.02inch_e-paper_Module 1.02" displays used by Corne-ish Zen
* https://www.aliexpress.com/af/Waveshare-1.02inch.html 1.02" displays on aliexpress
* [Version 3 of the e-ink boards are ordered. Third time's the charm, right?](https://discord.com/channels/719497620560543766/763848253996793856/808190002449612831) (discord)
* https://github.com/Nicell/epaper-102 Nicell open sourced 1.02" display module PCB to use with ZMK

### Trackpoint

See my article about trackpoints: https://github.com/joric/jorne/wiki/Trackpoint There are currently 2 problems:

1. nobody tried trackpoint at 3.3v (edit: tried, it works)
    * [Trying trackpoint on nrfmicro with arduino. Well just reading the ps2 data though, don't know how to make it move. Trying to dig bluemicro to make it work, but it seems complicated, I give up. But it definitely work with 3.3v](https://discord.com/channels/675924128108118016/718844332760760422/841939039938805770)
2. all trackpoints are ps/2 and there's no ps/2 support in ZMK (there's ps/2 driver in zephyr though)
    * https://docs.zephyrproject.org/latest/reference/peripherals/ps2.html (Zephyr ps/2 driver)

TL;DR: trackpoints work with ps/2 Arduino library at 3.3V just fine. There's no ZMK support just yet.

### ZMK hardware design guide

Super cool guide by @ebastier (features Holyiot 18010 and overdischarge protection for 18650s)

* https://github.com/ebastler/zmk-designguide

## References

* https://deploy-preview-312--zmk.netlify.app/power-profiler/ ZMK power profiler
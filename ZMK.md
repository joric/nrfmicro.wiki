ZMK is modern, open source [Zephyr](https://www.zephyrproject.org)-based wireless keyboard firmware. Probaby the best choice. Also see [[QMK]] and [RMK](#rmk).

* https://zmkfirmware.dev (official site). Note that ZMK does not need Nordic softdevice.

Duplex serial is supported since [#2766](https://github.com/zmkfirmware/zmk/pull/2766), still no dynamic switching at the time: https://zmk.dev/docs/config/split#wired-splits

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

### Displays

See my article about displays: https://github.com/joric/jorne/wiki/Displays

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

## Dongle

ZMK Supports Dongle scheme for 3 controllers (host + 2 halves). It's a little bit more battery friendly (up to a month on a 100 mAh) than a battery-powered BT host.

### Prospector

For the dongle you can just use SuperMini with an USB-C pigtail and/or 3D-print a case.

* Firmware: https://github.com/carrefinho/prospector-zmk-module
* Hardware: https://github.com/carrefinho/prospector

_Prospector is a desktop ZMK dongle with full color LCD screen._

* Seeed Studio XIAO nRF52840 (or Nice!nano/SuperMini with a modded case)
* 1.69-inch IPS LCD screen with curved cover glass (Waveshare LCD Display Module with Touch)
* Auto brightness with ambient light sensor (APDS9960)
* 3D-printed case with externally accessible reset button

![prospector_hero2](https://github.com/user-attachments/assets/418e76aa-c979-429c-bbc3-7d4119ebfc66)

There is also a Pro Micro-sized prospector case in case you don't want to buy a XIAO:

* https://github.com/tokyo2006/prospector-zmk-module/blob/support_nicenano/stl/Back.stl

![image](https://github.com/user-attachments/assets/248d60fa-54df-459c-a068-42ab04de535a)

### Cygnus

A case that mimics vingage Apple Macintosh.

* https://github.com/rain2813/zmk-cygnus-oled

Hardware:

* 4x2mm magnets
* 1.3-inch I2C OLED display
* 1mm thick light gray acrylic
* Any small reset button
* Meihua Ge nrf52840 nice!nano

![3](https://github.com/user-attachments/assets/164b9fe7-74cb-4681-a387-b7354c0eaaeb)

## RMK

[RMK](https://github.com/haobogu/rmk) is a feature-rich keyboard firmware library written in Rust.

Project link: https://github.com/haobogu/rmk

0.4.0

* RMK now has split keyboard support, both wired (over serial) and full wireless(over BLE)!
* The configuration system evolves, makes it easier to customize a keyboard, using only a toml file
* uf2 firmware generation support, via cargo-make
* Wireless real-time keymap editing support, now you can use vial to edit the keymap in both USB/BLE mode
* Optimized power consumption for nRF. The advertise/idle current is reduced to 40/15uA for nRF52840
* esp32c6/hpm5300 support. Now RMK supports Arm(stm32/rp2040/nRF52), RISCV(esp32cX/hpm5300) and Xtensa(esp32s3) chips
* Many other improvements/fixes

0.2.0

* Wireless support for nRF52 and esp32. RMK now supports BLE/USB dual mode with auto-switch feature
* A new configuration system based on toml. Now you can config almost everything of your keyboard with a single keyboard.toml, no Rust code is required! * This makes RMK more user-friendly. If you want do more customization, you can still
* A new rapid debouncer, which would trigger the key first and then do debouncing
* Interrupt triggered matrix scanning, which reduces power consumption a lot
* Support more advanced keyboard feature: mouse key, media key and tap/hold feature
* Documentation and project-template got improved a lot
* According to testing on nRF52840 GH60 board(open-sourced as [rmk-ble-keyboard](https://github.com/HaoboGu/rmk-ble-keyboard)), the key latency of RMK is about 2 ms in wired mode and 10 ms in wireless(BLE) mode. The power consumption is about 200ua when advertising, 450ua when idling and 2ma when typing, which means RMK could provide about 2-3 months battery life with a 2000mah battery.

### RMK Links

* https://www.reddit.com/r/rust/comments/1dfnoev/rmk_hits_020/
* https://www.reddit.com/r/ErgoMechKeyboards/comments/1gfam47/rmk_a_keyboard_firmware_written_in_rust_just/
* https://github.com/haobogu/rmk

## References

* https://deploy-preview-312--zmk.netlify.app/power-profiler/ ZMK power profiler
* https://nickcoutsos.github.io/keymap-editor ZMK keymap editor
* https://github.com/ebastler/zmk-designguide ZMK hardware design guide (recommended!)
* https://github.com/aroum/zmk-enki42-dongle ZMK config for a **dongle-based** setup (better battery life) 

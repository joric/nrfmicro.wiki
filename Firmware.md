Also see [[Bootloader]], [[Bluemicro]] and [[Circuitpython]] articles. Also see my [QMK](https://github.com/joric/qmk/wiki) wiki. I recommend to use ZMK.

## ZMK

ZMK is modern, open source [Zephyr](https://www.zephyrproject.org)-based wireless keyboard firmware.

* https://zmk.dev (official site). Note that ZMK does not use or need Nordic softdevice.
* https://github.com/zmkfirmware/zmk (official ZMK repository)

Duplex serial is supported since [#2766](https://github.com/zmkfirmware/zmk/pull/2766), still no dynamic switching at the time: https://zmk.dev/docs/config/split#wired-splits

### Building ZMK

Note that nRFMicro and Jorne are officially supported now. Read official documentation here:

* https://zmk.dev/docs

Building [jorne](https://github.com/joric/jorne/wiki) for nRFMicro 1.3 locally:

```bash
git clone https://github.com/joric/zmk # or https://github.com/zmkfirmware/zmk
cd zmk && git checkout jorne
west build -p -b nrfmicro_13 -- -DSHIELD=jorne_left
west build -p -b nrfmicro_13 -- -DSHIELD=jorne_right
```

(Before calling west, set up Zephyr environment, as here https://zmk.dev/docs/development/setup)

### Issues

* VCC management seems fine with the latest ZMK, no leak, checked with 26 LEDs per each half, but it needs manual turning off with a shortcut (currently it's tied to RGBTOG). Key matrix still works even with VCC off, it only turns off OLED and RGB.
* OLED initialization is static in Zephyr so it only works if VCC is enabled on startup. To check if OLEDs work, enable RGB+VCC using RGBTOG key binding, then wait at least a minute. After that, that'd be stored to settings and restored at startup/reset (fixed in [#674](https://github.com/zmkfirmware/zmk/issues/674), [#675](https://github.com/zmkfirmware/zmk/issues/675) so you may want to pull fresh ZMK)

### Video

[![](http://img.youtube.com/vi/5Eni0qIMtD0/hqdefault.jpg)](https://youtu.be/5Eni0qIMtD0)

### Misc

#### nRF52833

See Instructions on how to configure ZMK to work with nrf52833.

* https://github.com/ci-bus/zmk-nrf52833
* https://github.com/zmkfirmware/zmk/pull/912.

#### HHKB Pro 2

See https://github.com/joric/nrfmicro/wiki/Alternatives#hhkb-pro-2

#### Displays

See my article about displays: https://github.com/joric/jorne/wiki/Displays

#### Trackpoint

See my article about trackpoints: https://github.com/joric/jorne/wiki/Trackpoint There are currently 2 problems:

1. nobody tried trackpoint at 3.3v (edit: tried, it works)
    * [Trying trackpoint on nrfmicro with arduino. Well just reading the ps2 data though, don't know how to make it move. Trying to dig bluemicro to make it work, but it seems complicated, I give up. But it definitely work with 3.3v](https://discord.com/channels/675924128108118016/718844332760760422/841939039938805770)
2. all trackpoints are ps/2 and there's no ps/2 support in ZMK (there's ps/2 driver in zephyr though)
    * https://docs.zephyrproject.org/latest/reference/peripherals/ps2.html (Zephyr ps/2 driver)

TL;DR: trackpoints work with ps/2 Arduino library at 3.3V just fine. There's no ZMK support just yet.

Update: Keyboard Minimalists ran ZMK touchpad and trackball, links to discord (join at https://discord.gg/zUsWqq9ggb):

* Media: [photos](https://discord.com/channels/977736372054003712/979881424612126820/1031022110384062466) | [firmware](https://discord.com/channels/977736372054003712/1001676854995984385/1033681617895571507) | [touchpad video](https://discord.com/channels/977736372054003712/1001676854995984385/1036821343406141480) | [trackball video](https://discord.com/channels/977736372054003712/1001676854995984385/1035377810874843160)
* Firmware: https://github.com/ufan/zmk/tree/ptdevice-refactor

#### Dongles

Moved to [[Alternatives#dongles]].

## RMK

RMK is a feature-rich keyboard firmware library written in Rust.

* https://github.com/haobogu/rmk
* https://www.reddit.com/r/ErgoMechKeyboards/comments/1gfam47/rmk_a_keyboard_firmware_written_in_rust_just/
* https://www.reddit.com/r/rust/comments/1dfnoev/rmk_hits_020/

## QMK

See https://github.com/joric/qmk/wiki

## KMK

See [[Circuitpython]].

## Bluemicro

See [[Bluemicro]].

## References

* https://deploy-preview-312--zmk.netlify.app/power-profiler/ ZMK power profiler
* https://nickcoutsos.github.io/keymap-editor ZMK keymap editor
* https://github.com/ebastler/zmk-designguide ZMK hardware design guide (recommended!)
* https://github.com/aroum/zmk-enki42-dongle ZMK config for a **dongle-based** setup (better battery life) 

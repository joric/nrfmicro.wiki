Modern, open source [Zephyr](https://www.zephyrproject.org)-based wireless keyboard firmware.

* https://zmkfirmware.dev (official site)
* https://i.imgur.com/MejLW5f.jpg ([Jorne keyboard](https://github.com/joric/jorne/wiki) running ZMK on nRFMicro 1.3)

## Repositories

* https://github.com/zmkfirmware/zmk (official ZMK repository)

## Building

Note that nRFMicro and Jorne are officially supported now. Read official documentation on how to build and upload ZMK for the supported firmware.

* https://zmkfirmware.dev/docs

## Issues

(Maybe already fixed up to date, haven't really checked for a while.)

* RGB LEDs flicker once in a while (maybe every few seconds), also no sync beetween halves
* zmk event handler says behavior returned error -35 from RGB_UNDERGLOW and RGB_TOG
* no power saving handlers for EXT_VCC and charger, OLED is always on (probaby fixed?)
* bonds are not saving (at least at the time), needs reconnecting to computer every power on (FIXED!)

## Power profiler

See https://github.com/joric/nrfmicro/wiki/Batteries#zmk

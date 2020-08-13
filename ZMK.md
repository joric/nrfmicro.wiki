Follow the instructions here:

* https://zmkfirmware.dev/docs/dev-setup (developer setup)


My branch I use, added power on/OLED support for nRFMicro 1.3 and Corne:

* https://github.com/joric/zmk/tree/boards/nrfmicro-prep


Okke branch, you can learn from it:

* https://github.com/okke-formsma/zmk/tree/nrfmicro/app/boards/arm 

nRFMicro changes:

* Disable external XTAL in app/boards/arm/nrfmicro/nrfmicro_defconfig:
```diff
 CONFIG_FLASH_MAP=y
+CONFIG_CLOCK_CONTROL_NRF=y
+CONFIG_CLOCK_CONTROL_NRF_K32SRC_RC=y
```

* Enable EXT_VCC on startup:

See https://github.com/joric/zmk/blob/boards/nrfmicro-prep/app/boards/arm/nrfmicro/pinmux.c

CMakeLists.txt:
```cpp
if(CONFIG_PINMUX)
zephyr_library()
zephyr_library_sources(pinmux.c)
zephyr_library_include_directories(${ZEPHYR_BASE}/drivers)
endif()
```
nrfmicro_defconfig:
```cpp
CONFIG_PINMUX=y
```

Build with (cd to app directory first):

```
west build --force -b nrfmicro -- -DSHIELD=corne_left -DKEYMAP=default
```

Pictures:

* https://i.imgur.com/kXlH3sN.jpg (initial state)
* https://i.imgur.com/EkePenk.jpg (fixed the screen, copied lily58 config to corne)

There's also a cool feature (github actions build):

* https://zmkfirmware.dev/docs/user-setup (won't work with my fork, needs updated docker)

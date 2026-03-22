Also see [[Bootloader]], [[Circuitpython]] articles. Also see my [QMK](https://github.com/joric/qmk/wiki) wiki. I recommend to use ZMK.

## ZMK

ZMK is modern, open source [Zephyr](https://www.zephyrproject.org)-based wireless keyboard firmware. 

* https://zmk.dev (official site). Note that ZMK does not use or need Nordic softdevice.
* https://github.com/zmkfirmware/zmk (official ZMK repository)

Duplex serial is supported since [#2766](https://github.com/zmkfirmware/zmk/pull/2766), still no dynamic switching at the time: https://zmk.dev/docs/config/split#wired-splits

Also supports [[ZMK Dongles|Firmware#zmk-dongles]] (USB-powered central), so you can save on battery for the host. There's also [ESB support](https://github.com/badjeff/zmk-feature-split-esb).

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

You can use this pinout to work with any Pro Micro-compatible module (nRFMicro, SuperMini, etc.)

* https://github.com/joric/qmk/wiki/hhkb_ble HHKB Pro 2 wireless mod (Pro-Micro based, so also could be wired)

There's also ZMK version for Nicenano, wiring is a bit different, uses only one side (top 2 pairs are crossed because GND).

* https://github.com/kanru/hhkb-nicenano-zmk

The battery life is decent, maybe 2 weeks on 2500 mAh, more with an optional motion sensor.

![zmk-nicenano-hhkb](https://user-images.githubusercontent.com/852547/179525907-a264173c-3d8a-4136-b62d-0f9a502b0f8a.jpg)


* You can make HHKB Pro 2 wireless with nRFMicro, Supermini or nice!nano https://github.com/kanru/hhkb-zmk
* There's a [[Holyot|Alternatives#holyiot-yj-18010]] based WIP by @4pplet available here https://github.com/4pplet/SHKB/releases/tag/A1_lite_mini_bt
* If you don't like DIY, buy TMK-based YDKB controller but it has issues, see https://github.com/joric/usb-c/wiki#issues
* Also see https://github.com/joric/qmk/wiki/hhkb_ble (My take on HHKB Pro 2 QMK firmware/nRFMicro)
* Also see [[Adapters#hhkb-classic-wireless-mod]]

@kahru powers the entire HHKB switchboard through a GPIO pin in the high power sourcing mode at 3.3V (due to the fact that VCC cutoff requires a Kconfig change so you cannot control everything in the overlay). HHKB consumes 0.8W (about 1/5 of a laptop), nRF52840 LDO is 25 mA and GPIO is just 15 mA max, so that power configuration probably needs revisiting.

_I got the prototype board from @4pplet and I got it working. I figured out how to make Zephyr out-of-tree modules and define gpio nexus nodes in devicetree. Now the code is pushed to the renamed repo https://github.com/kanru/hhkb-zmk and most of the HHKB Pro2 kscan code is extracted to its own shield that can be reused by any boards easily._ ([discord](https://discord.com/channels/719497620560543766/781271311455748136/1173181698851225601))

![hhkb-board](https://github.com/user-attachments/assets/cc18a6ee-d646-4340-bb1e-b9af0fa66e8e)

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

### ZMK Dongles

Besides true wireless Bluetooth, ZMK also supports Dongle scheme for 3 controllers (host + 2 halves). It's a little bit more battery friendly (up to a month on a 100 mAh) than a battery-powered BT host (up to 7 days).

#### Prospector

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

#### Cygnus

A case in a shape of a vintage Apple Macintosh.

* https://github.com/rain2813/zmk-cygnus-oled

Hardware:

* 1.3-inch I2C OLED display
* Any small reset button
* nrf52840 nice!nano

![cygnus_dongle](https://github.com/user-attachments/assets/b2b4f4ed-c5ca-485e-9648-35becb88ed25)

#### Other Dongles

A bunch of similar-looking dongles with mounting holes and wiring for a reset button, OLED screen and and a 3D printed case.

* [ZMK Dongle Display](https://github.com/englmaxi/zmk-dongle-display) by @englmaxi
* [Dongle ZMK](https://github.com/dohn-joh/dongle-zmk) by @dohn-joh
* [Cyberdeck](https://github.com/rafaelromao/keyboards/tree/main/stls/Dongle) by @rafaelromao
* [Dongle PCB](https://github.com/spe2/zmk_dongle_hardware) by @spe2
* [Redox](https://makerworld.com/en/models/242951) by @rurounikexin
* [sai44 Dongle](https://github.com/leafflat/sai44/tree/main/STL/Dongle) by @leafflat
* [ZMK Display Dongle](https://makerworld.com/en/models/496738) by @yingeling
* [ZMK Nice Nano 128x64 OLED Dongle](https://www.printables.com/model/1207682-zmk-nice-nano-128x64-oled-dongle) by @James_909973

You can also buy a 3d-printed one on Aliexpress (Fallbreeze Store), ready to go:

* https://aliexpress.com/wholesale?SearchText=nrf52840+dongle+oled

![Sbed8deba571647b199ec6205997e4890S](https://github.com/user-attachments/assets/fe9ed1e2-de7c-4b39-b505-fb161a86ddbb)

You can also try looking for other small size nrf52840 adapters on Aliexpress, akin to the official nRF52840 Dongle.

* https://aliexpress.com/wholesale?SearchText=nrf52840+dongle


## Bluemicro

Arduino-based firmware, originally developed for the Bluemicro board, see https://github.com/joric/nrfmicro/wiki/Alternatives#bluemicro

**Bluemicro Repository**

This is Adafruit nRF52 Arduino package-based firmware. You can build it either with build script or with Arduino IDE.

* https://github.com/jpconstantineau/BlueMicro_BLE (I used the recent OLED branch, it also supports RGB LEDs)
* https://github.com/joric/BlueMicro_BLE/tree/jorne (my branch, you may also need my [breakout_mapping.h](https://github.com/joric/BlueMicro_BLE/blob/jorne/firmware/breakout_mapping.h))

For split keyboards just use "left" as master and "right" as slave.  There are usually three configurations: "master", "left" and "right". For standard keyboards, like a 60%, "master" is just a regular layout, in split configurations it is in fact "standalone", it's a single test layout with no layers or any special keys that's used to test that your hardware works fine (every key does register).

**Building Bluemicro**

* Install and run Arduino IDE from https://www.arduino.cc/
* Open Preferences->Additional Boards Manager URLs, paste url: https://adafruit.github.io/arduino-board-index/package_adafruit_index.json
* Open Tools->Board->Boards Manager, Search for "nrf", find "Adafruit nRF52 by Adafruit", hit "Install". Select Tools->Board->Nordic nRF52840DK (PC10056). If there's no board, make sure json is not blocked by the provider, rehost if needed.

**Building from Arduino IDE**

Open the `BlueMicro_BLE\firmware\firmware.ino` file in Arduino IDE, then:

* copy the following files from your favorite keyboard example in the keyboard folder into the "firmware" folder, same place as the ino file:
  - keyboard_config.h
  - keymap.cpp
  - keymap.h
* choose the correct board: "Nordic nRF52840DK (PCA10056)". Don't choose nrf52840 feather - they mix GPIO/Pin numbers...
* compile
* select your serial port where your board is connected (**double press reset to see the port**)
* **upload via serial port in Arduino IDE (press "upload" button)**

Uploading via serial port is **possible for all the boards** because Adafruit UF2 bootloader also supports uploading via DFU (when you press reset twice there's an extra virtual COM port that arrives along with the USB drive).

_You can also export hex binary in Arduino IDE via Sketch->Export compiled binary, it saves hex file (into the .ino directory) that you may convert to UF2 with uf2conv.py for uploading. You can also modify upload scripts (boards.txt and platform.txt) in %localappdata%\Arduino15\packages\adafruit\hardware\nrf52 (e.g. send "dfu" reset command to the debug port, etc.)._

To make firmwares for left and right halves just edit `keyboard_config.h` and rebild ("master" is for non-split keyboards).
```cpp
#define KEYBOARD_SIDE LEFT
//#define KEYBOARD_SIDE RIGHT
// CHANGE THIS FOR THE KEYBOARD TO MATCH WHAT IS BEING FLASHED. OPTIONS: LEFT  RIGHT  MASTER
```

**Building from command line**

This script is supposed to run from the Bluemicro root. You have to specify keyboard name and role (left/right).

```bat
@echo off
set root=%~dp0
cd %root%/build/windows
set keyboard=crkbd
set keymap=jpconstantineau
set role=left
powershell ./build.ps1 %keyboard%:%keymap%:%role% -nrf52840
set path=C:\SDK\gcc-arm-none-eabi-8-2018-q4-major-win32\bin;%path%
cd %root%
set file=%root%/output/crkbd/%keyboard%-%keymap%-%role%.hex
python ./uf2conv.py %file% -c -f 0xADA52840 || exit
echo Waiting for the UF2 drive. Press Reset twice...
echo dfu| plink.exe -serial com9 > nul 2>&1
:loop
if not exist e:\ goto :loop
timeout 1
copy flash.uf2 e:\
```

Required:

* Switch to `USE_LFRC` in `%localappdata%\Arduino15\packages\adafruit\hardware\nrf52\0.20.1\variants\pca10056\variant.h`:
```cpp
//#define USE_LFXO      // Board uses 32khz crystal for LF
#define USE_LFRC    // Board uses RC for LF
```

This firmware uses XTAL (external 32.768 KHz crystal) by default. If you don't have it on the board it can advertise via Bluetooth but would not be able to connect. Since there's no XTAL on some revisions of nRFMicro, you need to edit `pca10056\variant.h` in the board package and set `USE_LFRC` as default:

You can't just replace `pca10056` with `feather52840sense`, `cplaynrf52840` or `cluenrf52840` in the build script, these boards don't use XTAL but they are not supported by this firmware (it uses `pca10056` pin definitions).

* Edit keyboard configuration in `keyboard_config.h`: `#define HARDWARE_MAPPING  NRFMICROV0_3` if you use board flipped with solder jumpers, you have to edit pins (see [[Pinout]]), there's no flipped nRFMicro yet. The file is `breakout_mapping.h`.

```cpp
    #elif HARDWARE_MAPPING == NRFMICROV0_3
        #define BATTERY_TYPE BATT_UNKNOWN
        #define VBAT_PIN  26
    ...
```

* To blink with nRFMicro's onboard LED on start put this into `firmware_main.cpp`:

```cpp
void setup() {
    ...
    #define LED_PIN (32+10) //1.10  = 32+10
    pinMode(LED_PIN, OUTPUT);
    for (int i=0; i<4; i++) { digitalWrite(LED_PIN, i%2 ? LOW : HIGH ); delay(200); }
    ...
}
```
* Use this to enable charger in nRFMicro 1.3+ revisions (put it next to the code above):
```cpp
    #define PROG_PIN 5 // 0.05
    pinMode(PROG_PIN, OUTPUT);
    digitalWrite(PROG_PIN, 0); // enable charger (set PROG to ground)
```

* Use this to enable VCC power mosfet:
```cpp
    #define POWER_PIN 32+9 // 1.09
    pinMode(POWER_PIN, OUTPUT);
    digitalWrite(POWER_PIN, 0); // enable power (0-enable, 1-disable)
```

**Bluemicro Issues**

If the board doesn't connect you probably need to disable external crystal (XTAL, see nRFMicro configuration above).

Building in Arduino IDE is a killer feature no doubt (also built in DFU uploading), but if you're using Arduino IDE, you have to copy  keyboard files to the main folder (this the official way for now, so don't blame me on that). Copying doesn't seem too convenient, you also have to compile twice, for left and right halves, use this define in `keyboard_config.h`:

```cpp
#define KEYBOARD_SIDE LEFT
//#define KEYBOARD_SIDE RIGHT
```

Adding includes to `firmware.ino` probably could be better (could also select hardware configuration there), maybe even use a local config.h so one could contribute keymaps and build things in IDE without altering the repository (not implemented).

**Bluemicro Videos**

**Installing and Testing Arduino IDE for BlueMicro Firmware**

[![](http://img.youtube.com/vi/0skX6HPSZnU/hqdefault.jpg)](https://youtu.be/0skX6HPSZnU)

More videos: https://www.youtube.com/channel/UCFpGp4hHe03nvF9c8_gF_jA

**Bluemicro Mass Storage**

It would be cool to read JSON-formatted layouts from MSC (Mass Storage Class, aka USB drive). My take on that (in progress):

* https://gist.github.com/joric/d04f43a42ad788fde368b36181be3977

I was under impression I could just implement write/read memory location in msc handlers but apparently there's much more than that. It kind of works though (saves and loads data from the internal filesystem) but it doesn't modify FAT entries properly. Still could work with a couple of predefined filenames.

## Bluetosis

Originally written for Mitosis, hence the name. It's a nRF51822 firmware that supports both Bluetooth host and RF (Gazell) protocol. True wireless, supports custom RF receiver as well. **You can switch between Bluetooth and RF protocol in real time.** Left half is RF, right half is BT+RF. Does NOT support 24l01+ (Gazell only supported in nRF5x). Very early, experimental stage. Does not support keyboard matrix, direct pin only.

* https://github.com/joric/bluetosis
* https://github.com/joric/bluetosis/wiki

You can also try to finish my nrf51 QMK fork for nRF51822 MCUs but it never gets into upstream because QMK is shit scared of Nordic licensing terms.

* https://github.com/joric/qmk/wiki/nrf5x

![bluetosis](https://repository-images.githubusercontent.com/144367289/d28ddb00-1761-11ea-96f8-3e8996c8989d)

## RMK

RMK is a feature-rich keyboard firmware library written in Rust.

* https://github.com/haobogu/rmk
* https://www.reddit.com/r/ErgoMechKeyboards/comments/1gfam47/rmk_a_keyboard_firmware_written_in_rust_just/
* https://www.reddit.com/r/rust/comments/1dfnoev/rmk_hits_020/

## QMK

See https://github.com/joric/qmk/wiki

## KMK

See [[Circuitpython]].

## References

* https://deploy-preview-312--zmk.netlify.app/power-profiler/ ZMK power profiler
* https://nickcoutsos.github.io/keymap-editor ZMK keymap editor
* https://github.com/ebastler/zmk-designguide ZMK hardware design guide (recommended!)
* https://github.com/aroum/zmk-enki42-dongle ZMK config for a **dongle-based** setup (better battery life) 

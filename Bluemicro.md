This article is about Bluemicro firmware. Read about Bluemicro hardware in the [[Alternatives]] article.

Clone repository from here (OLED branch has OLED support, use git checkout OLED):

* https://github.com/jpconstantineau/BlueMicro_BLE

It uses Arduino IDE packages. There are usually three configurations in the keyboard folders: "master", "left" and "right".

* The "master" is in fact "standalone", it's a single test layout with no layers or any special keys that's used to test that your hardware works fine (every key does register). For standard keyboards, like a 60%, "master" is just a regular layout.
* For split keyboards just use "left" as master and "right" as slave.

## Building

* Install Arduino IDE from https://www.arduino.cc/
* Run, Preferences->Additional Boards Manager URLs, paste url https://www.adafruit.com/package_adafruit_index.json
* Restart, Tools->Board->Boards Manager->Search for "nrf", find "Adafruit nRF52 by Adafruit", install
(if not present, check that json above is not blocked by the provider, rehost if needed). Select Nordic nRF52840DK (PC10056) board. Close.
* Edit keyboard configuration in `keyboard_config.h`: `#define HARDWARE_MAPPING  NRFMICROV0_3` if you use board flipped with solder jumpers, you have to edit pins in `breakout_mapping.h` (see [[Pinout]]), there's no flipped nRFMicro define just yet.
* Edit `%localappdata%\Arduino15\packages\adafruit\hardware\nrf52\0.20.1\variants\pca10056\variant.h`:
```cpp
//#define USE_LFXO      // Board uses 32khz crystal for LF
#define USE_LFRC    // Board uses RC for LF
```
* Use this bat file to build bluemicro firmware for corne (left is master, right is slave):

```bat
@echo off

set root=%~dp0

cd %root%/build/windows

set keyboard=crkbd
set keymap=jpconstantineau
set role=left

powershell ./build.ps1 %keyboard%:%keymap%:%role% -nrf52840
set path=C:\SDK\gcc-arm-none-eabi-8-2018-q4-major-win32\bin;%path%
cd %~dp0
set file=%root%/output/crkbd/%keyboard%-%keymap%-%role%.hex
python ./uf2conv.py %file% -c -f 0xADA52840 || exit
echo Waiting for the UF2 drive. Press Reset twice...
:loop
if not exist e:\ goto :loop
timeout 1
copy flash.uf2 e:\
```

## Issues

If you build firmware with XTAL (external 32.768 KHz crystal) support and you don't have it on the board it can advertise via Bluetooth but would not be able to connect.

Since there's no XTAL on nRFMicro, you need to edit `%localappdata%\Arduino15\packages\adafruit\hardware\nrf52\0.20.1\variants\pca10056\variant.h` and set `USE_LFRC` define. You can't just replace pca10056 with feather52840sense or cplaynrf52840 or cluenrf52840 (these boards don't use XTAL) because they have different pin configurations.

You can also search for all NRF_CLOCK_LF_SRC_XTAL in %appdata%\Arduino15 and replace it with NRF_CLOCK_LF_SRC_RC. 
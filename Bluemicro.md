This article is about Bluemicro firmware. Read about Bluemicro hardware in the [[Alternatives]] article.

Clone repository from here (OLED branch has OLED support, use git checkout OLED):

* https://github.com/jpconstantineau/BlueMicro_BLE

It uses Arduino IDE packages. There are three configurations in the keyboard folder:

* master (it is is in fact "standalone", used for standard bluetooth keyboards, e.g. 60% or numpads)
* left (split keyboards only, also acts as "master" half for the split keyboards)
* right (split keyboards only, aka "slave" half)

Use left for master, right for slave. "master" configuration is for standalone keyboards, it's single test layout with no layers or any special keys that's used to test if every key does register). For standard keyboards, like a 60%, master is just a regular layout.

* Install Arduino IDE from https://www.arduino.cc/
* Run, Preferences->Additional Boards Manager URLs, paste url https://www.adafruit.com/package_adafruit_index.json
* Restart, Tools->Board->Boards Manager->Search for "nrf", "Adafruit nRF52 by Adafruit", install
(if not present, check json above is not blocked by provider). Select Nordic nRF52840DK (PC10056) board. Close.
* Edit keyboard configuration in `keyboard_config.h`: `#define HARDWARE_MAPPING  NRFMICROV0_3` if you use board flipped with solder jumpers, you have to edit pins in `breakout_mapping.h` (see [[Pinout]]), there's no flipped nRFMicro support just yet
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

Since there's no external crystal (xtal) on the nRFMicro, you need to edit to edit variant.h and set USE_LFRC. Sadly you can't just edit build.ps1 and replace pca10056 with feather52840sense (or cplaynrf52840 or cluenrf52840) boards that don't use xtal because those boards have different pin configurations. You can also search for all NRF_CLOCK_LF_SRC_XTAL in %appdata%\Arduino15 and replace it with NRF_CLOCK_LF_SRC_RC. If your firmware uses XTAL that's not on the board you won't be able to connect via Bluetooth. 
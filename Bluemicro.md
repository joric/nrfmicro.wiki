This article is about Bluemicro firmware. Read about Bluemicro hardware in the [[Alternatives]] article.

Clone repository from here (OLED branch has OLED support, use git checkout OLED):

* https://github.com/jpconstantineau/BlueMicro_BLE

It uses Arduino IDE packages. Use left for master, right for slave (I don't know what's "master" configuration but it's not used).

* Install Arduino IDE from https://www.arduino.cc/
* Preferences->Additional Boards Manager URLs: https://www.adafruit.com/package_adafruit_index.json
* Restart, Tools->Board->Boards Manager->Search for "nrf", "Adafruit nRF52 by Adafruit", install
(if not present, check json above is not blocked by provider). Select Nordic nRF52840DK (PC10056) board. Close.
* Edit keyboard configuration in `keyboard_config.h`: `#define HARDWARE_MAPPING  NRFMICROV0_3`
There's no flipped nRFMicro support just yet, you have to edit pins in `breakout_mapping.h` if you have flipped board.
* Since there's no external crystal (xtal) on the nRFMicro but Arduino uses it by default, you need to edit build.ps1 and replace pca10056 with feather52840sense or cplaynrf52840 or cluenrf52840. You can also search for all NRF_CLOCK_LF_SRC_XTAL in %appdata%\Arduino15 and replace it with NRF_CLOCK_LF_SRC_RC (you also can try selecting Clue/Circuitplay/Sense boards but I haven't checked that). If your firmware uses XTAL that's not on the board you won't be able to connect via Bluetooth. 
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
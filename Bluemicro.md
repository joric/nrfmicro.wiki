This article is about (nRFMicro-compatible) Bluemicro _firmware_. Read about Bluemicro _hardware_ in the [[Alternatives]] article.

## Repository

This is Adafruit nRF52 Arduino package-based firmware. You can build it either with build script or with Arduino IDE.

* https://github.com/jpconstantineau/BlueMicro_BLE (I used the recent OLED branch, it also supports RGB LEDs)
* https://github.com/joric/BlueMicro_BLE/tree/jorne (my branch, use default keymap.cpp from firmware.ino dir)

There are usually three configurations in the keyboard folder: "master", "left" and "right".

* The "master" is in fact "standalone", it's a single test layout with no layers or any special keys that's used to test that your hardware works fine (every key does register). For standard keyboards, like a 60%, "master" is just a regular layout.
* For split keyboards just use "left" as master and "right" as slave.

## Building

### Prerequisites 
* Install and run Arduino IDE from https://www.arduino.cc/
* Open Preferences->Additional Boards Manager URLs, paste url: https://www.adafruit.com/package_adafruit_index.json
* Open Tools->Board->Boards Manager, Search for "nrf", find "Adafruit nRF52 by Adafruit", hit "Install".
(if not present, check that json above is not blocked by the provider, rehost if needed). Select Tools->Board->Nordic nRF52840DK (PC10056).

### Building from Arduino IDE

Open the `BlueMicro_BLE\firmware\firmware.ino` file in Arduino IDE, then:

* copy the following files from your favorite keyboard example in the keyboard folder into the "firmware" folder, same place as the ino file:
  - keyboard_config.h
  - keymap.cpp
  - keymap.h
* choose the correct board: "Nordic nRF52840DK (PCA10056)". Don't choose nrf52840 feather - they mix GPIO/Pin numbers...
* compile
* select your serial port where your board is connected (double press reset)
* upload via Arduino IDE (press "upload" button)

Uploading via serial port is possible because Adafruit UF2 bootloader also supports uploading via DFU (when you press reset twice there's an extra COM port that arrives along with the USB drive).

You can also export hex binary in Arduino IDE via Sketch->Export compiled binary, it saves (into the .ino directory) hex file that you may convert to UF2 with uf2conv.py. You can also modify upload scripts (boards.txt and platform.txt) in %localappdata%\Arduino15\packages\adafruit\hardware\nrf52 (e.g. send "dfu" reset command to the debug port, etc.).

To make firmwares for left and right halves just edit `keyboard_config.h` and rebild ("master" is for non-split keyboards).
```cpp
#define KEYBOARD_SIDE LEFT
//#define KEYBOARD_SIDE RIGHT
// CHANGE THIS FOR THE KEYBOARD TO MATCH WHAT IS BEING FLASHED. OPTIONS: LEFT  RIGHT  MASTER
```

### Building from command line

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

## nRFMicro configuration

### Required

* Switch to `USE_LFRC` in `%localappdata%\Arduino15\packages\adafruit\hardware\nrf52\0.20.1\variants\pca10056\variant.h`:
```cpp
//#define USE_LFXO      // Board uses 32khz crystal for LF
#define USE_LFRC    // Board uses RC for LF
```

* Edit keyboard configuration in `keyboard_config.h`: `#define HARDWARE_MAPPING  NRFMICROV0_3` if you use board flipped with solder jumpers, you have to edit pins (see [[Pinout]]), there's no flipped nRFMicro define just yet. Current pinout mapping looks like so (the file is `breakout_mapping.h`):

```cpp
...
    #elif HARDWARE_MAPPING == NRFMICROV0_3
        #define BATTERY_TYPE BATT_UNKNOWN
        #define VBAT_PIN  26
        #define D3      6  
        #define D2      8   
        #define D1      15  
        #define D0      17  
        #define D4      20
        #define C6      13
        #define D7      24
        #define E6      9
        #define B4      10
        #define B5      38 //1.06  = 32+6

        #define F4      30
        #define F5      31 
        #define F6      29
        #define F7      2 
        #define B1      45 //1.13  = 32+13
        #define B3      3 
        #define B2      28 
        #define B6      43 //1.11 = 32+11
        #define NC      32 //1.00 = 32+0 // NC is for not connected....
...
```

### Misc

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

## Issues

### External crystal

This firmware uses XTAL (external 32.768 KHz crystal) by default. If you don't have it on the board it can advertise via Bluetooth but would not be able to connect. Since there's no XTAL on the lastest revisions of nRFMicro, you need to edit `pca10056\variant.h` in the board package and set `USE_LFRC` as default:

```cpp
//#define USE_LFXO      // Board uses 32khz crystal for LF
#define USE_LFRC    // Board uses RC for LF
```

You can't just replace `pca10056` with `feather52840sense`, `cplaynrf52840` or `cluenrf52840` in the build script, these boards don't use XTAL but they are not supported by this firmware (it uses `pca10056` pin definitions).

### Build system

Building in Arduino IDE is a killer feature no doubt (also built in DFU uploading), but if you're using Arduino IDE, you have to copy  keyboard files to the main folder (this the official way for now, so don't blame me on that). Copying doesn't seem too convenient, you also have to compile twice, for left and right halves, use this define in `keyboard_config.h`:

```cpp
#define KEYBOARD_SIDE LEFT
//#define KEYBOARD_SIDE RIGHT
```

Adding includes to `firmware.ino` probably could be better (could also select hardware configuration there), maybe even use a local config.h so one could contribute keymaps and build things in IDE without altering the repository (not implemented).

## Videos

**Installing and Testing Arduino IDE for BlueMicro Firmware**

[![](http://img.youtube.com/vi/0skX6HPSZnU/hqdefault.jpg)](https://youtu.be/0skX6HPSZnU)

More videos: https://www.youtube.com/channel/UCFpGp4hHe03nvF9c8_gF_jA
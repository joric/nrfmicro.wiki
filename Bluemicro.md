* https://github.com/jpconstantineau/BlueMicro_BLE

Use this bat file to builf bluemicro firmware for corne:

```
@echo off

set root=%~dp0

cd %root%/build/windows

set keyboard=crkbd
set keymap=jpconstantineau
set role=left

powershell ./build.ps1 %keyboard%:%keymap%:%role% -nrf52840

set path=C:\SDK\gcc-arm-none-eabi-8-2018-q4-major-win32\bin;%path%


::copy %root%/output/nyquist/nyquist*.hex %~dp0

cd %~dp0

set file=%root%/output/crkbd/%keyboard%-%keymap%-%role%.hex

python ./uf2conv.py %file% -c -f 0xADA52840 || exit


echo dfu| plink.exe -serial com9

echo Waiting for the UF2 drive. Press Reset twice...

:loop
if not exist e:\ goto :loop

timeout 1

copy flash.uf2 e:\
```
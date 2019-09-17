## Issues

### Lags

Stock QMK nrf52 is pretty laggy. Use these settings from [let's split BLE config.h](https://github.com/sekigon-gonnoc/qmk_firmware/blob/nrf52/keyboards/lets_split_ble/config.h) to make it better.

```
#define BLE_NUS_MIN_INTERVAL 30 // default 60
#define BLE_NUS_MAX_INTERVAL 60 // default 75
#define BLE_HID_MAX_INTERVAL 80 // default 90
#define BLE_HID_SLAVE_LATENCY 10 // default 4
```
It's all usually the smaller the faster, and bigger values save the battery life (e.g. use smaller `BLE_HID_SLAVE_LATENCY` if master-slave link lags). More info here https://github.com/sekigon-gonnoc/BLE-Micro-Pro (in Japanese). Also this guy talks about lags on QMK nrf52 (in Japanese): https://log.brdr.jp/post/395. Also follow this reddit thread: https://redd.it/brcxha. 

Note that in the old version to reconnect master to the computer you had to restart advertising without whitelist yet again, it did not connect automatically (now there is a define that fixes that, `ENABLE_STARTUP_ADV_NOLIST`).

### nrf52832-related issues

Bootloader I used for nRF52832 is `feather_nrf52832_bootloader-0.2.6_s132_6.1.1.hex`.

If there's no radio, try flashing `app_valid_setting_apply_nRF52832.hex`:
```
:020000040007F3
:10F000000100000000000000FE000000FFFFFFFF05
:00000001FF
```
[RMK](https://github.com/haobogu/rmk) is a feature-rich keyboard firmware library written in Rust.

Project link: https://github.com/haobogu/rmk

0.4.0

* RMK now has split keyboard support, both wired(over serial) and full wireless(over BLE)!
* The configuration system evolves, makes it easier to customize a keyboard, using only a toml file
* uf2 firmware generation support, via cargo-make
* Wireless real-time keymap editing support, now you can use vial to edit the keymap in both USB/BLE mode
* Optimized power consumption for nRF. The advertise/idle current is reduced to 40/15uA for nRF52840
* esp32c6/hpm5300 support. Now RMK supports Arm(stm32/rp2040/nRF52), RISCV(esp32cX/hpm5300) and Xtensa(esp32s3) chips
* Many other improvements/fixes

0.2.0

* Wireless support for nRF52 and esp32. RMK now supports BLE/USB dual mode with auto-switch feature
* A new configuration system based on toml. Now you can config almost everything of your keyboard with a single keyboard.toml, no Rust code is required! * This makes RMK more user-friendly. If you want do more customization, you can still
* A new rapid debouncer, which would trigger the key first and then do debouncing
* Interrupt triggered matrix scanning, which reduces power consumption a lot
* Support more advanced keyboard feature: mouse key, media key and tap/hold feature
* Documentation and project-template got improved a lot
* According to testing on nRF52840 GH60 board(open-sourced as [rmk-ble-keyboard](https://github.com/HaoboGu/rmk-ble-keyboard)), the key latency of RMK is about 2 ms in wired mode and 10 ms in wireless(BLE) mode. The power consumption is about 200ua when advertising, 450ua when idling and 2ma when typing, which means RMK could provide about 2-3 months battery life with a 2000mah battery.

## References

* https://www.reddit.com/r/rust/comments/1dfnoev/rmk_hits_020/
* https://www.reddit.com/r/ErgoMechKeyboards/comments/1gfam47/rmk_a_keyboard_firmware_written_in_rust_just/
* https://github.com/haobogu/rmk

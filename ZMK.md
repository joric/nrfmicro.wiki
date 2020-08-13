Follow the instructions here:

* https://zmkfirmware.dev/docs/dev-setup (developer setup)

Added power on/OLED support for nRFMicro 1.3 and corne:

* https://github.com/joric/zmk/tree/boards/nrfmicro-prep

Build with:

```
west build --force -b nrfmicro -- -DSHIELD=corne_left -DKEYMAP=default
```

Pictures:

* https://i.imgur.com/kXlH3sN.jpg (initial state)
* https://i.imgur.com/EkePenk.jpg (fixed the screen, copied lily58 config to corne)

There's also a cool feature (github actions build):

* https://zmkfirmware.dev/docs/user-setup (won't work with my fork, needs updated docker)

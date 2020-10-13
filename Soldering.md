This board does not need a hot air station, and can be done entirely with a soldering iron.

The soldering scheme for all the board is the same as for 1.0. Previous versions moved to [[Archive]].

* The 4.7K resistor sets Li-Po charging current (1000/Rprog, so 1000/4.7 ~= 212 mA). Replaced with 10K so it could charge 100 mA batteries at 1C rate (Icharge = 1000V/Rprog). You can use 5.1K for large batteries (1000/5.1K ~= 196 mA).

* E73 modules are a little bit too [large](https://i.imgur.com/0ePD3N0.jpg) to fit between two hotswap headers when the board is flipped, so you might want to file the sides a little bit (~0.1mm) before soldering.

* Pre-tin and flux inner pads. Use solder wick to level the module. After soldering the outer pads, heat inner pads from the other side. If there's no contact scrape them with a thin wire through the holes and add more solder, if needed.

* Put some tape over MicroUSB pads before soldering the USB-C connector. It works fine without that (there's a small gap) but it's better to make sure that they are insulated.

* Version 1.0 needs bridging 0.26 to analog pin (0.04/AIN2) to read the actual battery voltage (version 1.1 already has this bridge).


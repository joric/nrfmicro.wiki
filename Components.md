This table helps to check part codes and recognize a cheaper substitute (e.g. LD3985 instead of AP2112K).

Part | Code | Package | Description | Comment
---|:-:|---|---|---
1N5819 | S4 | SOD-323 | Schottky diode | 20V, 350 mA
BAT60B | SL | SOD-323 | Schottky diode | 10V, 3A
AO3406 | A69T | SOT-23-3 | N-MOSFET | 30V, 4.1A
AO3407 | A79T | SOT-23-3 | P-MOSFET | 30V, 4.1A
TP4054 | 54B6 | SOT-23-5 | Charger IC | up to 800 mA charging current
LTC4054 | LTH7 | SOT-23-5 | Charger IC | up to 600 mA charging current
MCP73831 | KD25 | SOT-23-5 | Charger IC | up to 500 mA charging current
MCP73811 | KSB7 | SOT-23-5 | Charger IC | 85/450 mA charging current (digital prog.)
AP2112K | G3P | SOT-23-5 | LDO Regulator | 3.3V 600 mA max, quiescent current 55 uA
LD3985 | 4A2D  | SOT-23-5 | LDO Regulator | 3.3V 150 mA max, quiescent current 70 uA
XC6220 | H633P | SOT-23-5 | LDO Regulator | 3.3V 1A max, quiescent current 8 uA

Note that getting parts with current more than 500 mA is pretty much pointless. nRFMicro uses for USB-C 2.0 connector, nRF52840 is USB 2.0 and we're not negotiating for 900 mA as in USB 3.1. Sub-500 mA components, on the other hand, should be avoided.
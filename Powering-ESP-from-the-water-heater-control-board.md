## Option 1: Check RJ12 Pin 6 First (No Disassembly Required on Select Models)

Most newer Rheem water heaters do **not** provide power on the RJ12 diagnostics port, **but several older/select models do provide +12V DC on Pin 6** (for example `PROPH50 T2 RH245`, `PRO H50 T2 RH245 BM`, `XE50T12EH45U0`, `PROUH80 T2 RU350 D`, and RJ45-equipped `HB50ES` — see [Proven Rheem Model Compatibility](https://github.com/esphome-econet/esphome-econet/wiki/Proven-Rheem-Model-Compatibility)).

1. Set up and verify RS485 communication using **USB-C power only** first.
2. With a 6-pin (6P6C) RJ12 cable or male RJ12 screw-terminal breakout, **measure DC voltage between Pin 6 (+) and Pin 5 (GND) with a multimeter** before connecting anything (standard phone cords swap Pin 1 and Pin 6 between ends—never guess by color).
3. If ~12V DC is present, wire Pin 6 to `DC 12V` on an M5Stack A131 ATOMIC RS485 Base (which steps 12V down to 5V for the ATOM) or to a buck converter for DIY boards, and **unplug USB-C**. Do not supply USB-C and 12V simultaneously when testing or flashing. Always use a true power ground (**Pin 5**, **Pin 1**, or control-board GND) for the 12V return—**never Pin 2 (`S-GND`)**, which goes through a 100 Ω 1/2W resistor on some modules.

## Option 2: Non-Soldering Internal Connectors & PoE (Reported by Users in Discussion #118)

If Pin 6 has no 12V and you don't want to solder to the control board:

- **PoE + Isolated RS485:** Use an M5Stack PoE ESP32 board (e.g. PoESP32 or Atomic PoE Base) with an isolated RS485 unit — see [Configuration Examples](https://github.com/esphome-econet/esphome-econet/wiki/Configuration-Examples#use-ethernetpoe-instead-of-wi-fi).
- **Internal headers (varies by PCB revision — always verify with a multimeter first!):** Users in [Discussion #118](https://github.com/esphome-econet/esphome-econet/discussions/118) have tapped power with a Dupont connector from the unused 4th pin of the GRID connector (~11–13V on some newer HPWHs like `XE65T10H45U1` / `XE50T10HS45U1`), `J30` (5V on some hybrid models), or pin 1 of `J10` (~12–13V on some electric tank boards).

## Option 3: Soldering to Control Board Test Pads

If your model has no 12V on Pin 6 and no nearby wall outlet, you can tap power from test pads on the water heater control board.

If you have an M5Stack A131 RS485 Base you can power via the 12V test pad on the control board. If you have an ESP32 or ESP8266 and a generic RS485 converter you can power via the 3.3V test pad.

*Note:* `econet_base.yaml` sets `wifi.power_save_mode: none` by default for Wi-Fi stability (~50–60 mA higher average idle current on ESP32 than `light` modem-sleep, with the same peak TX current). If you are tapping a 3.3V test pad and want to minimize continuous load or heat on the board's regulator, you can re-enable modem-sleep by adding `power_save_mode: light` under `wifi:`.

Thanks to elmoret at
https://discord.com/channels/1148015790038188073/1148327349620838511/1162186716635988009 for the following:

"If anyone else is interested, it's pretty easy. Bezel pops off, 2 screws remove the assembly from the chassis, then there's a black plastic cover on the back that looks like it might be heatstaked to the mounting holes but actually pops off with a bit of force

I tacked a lead onto the 3.3v test pad, so I don't have to run power or a cable to the water heater anymore. Snaked it out through the opening for the RJ12, everything self-contained now"

![C40873A0-BDD5-492E-89D2-1E4D63DBB2EE](https://github.com/esphome-econet/esphome-econet/assets/9987465/8c1e6a7b-f9ee-4ccd-b32d-48e14fa79483)
![XE50T10H45U0 front](https://github.com/esphome-econet/esphome-econet/assets/9987465/6a1fb947-5125-4c17-8064-d691ebeaac7a)
![image](https://github.com/esphome-econet/esphome-econet/assets/9987465/f88b8259-446b-4f4f-be45-723f90600ace)

Thanks to Gob at https://discord.com/channels/1148015790038188073/1148015790520541246/1170432402104004710 for the following:

"Tapping into the TP-12V for the M5 stack was easy peasy"

![esphome-econet-powered-1](https://github.com/esphome-econet/esphome-econet/assets/9987465/3f1f4e0a-c0cb-4ce6-bd8d-c988c7b98327)
![esphome-econet-powered-2](https://github.com/esphome-econet/esphome-econet/assets/9987465/f02cdf9c-0147-4a3f-aa63-c976d6de71b9)
![esphome-econet-powered-3](https://github.com/esphome-econet/esphome-econet/assets/9987465/76a9c482-90c4-4836-b665-0813dccd9417)

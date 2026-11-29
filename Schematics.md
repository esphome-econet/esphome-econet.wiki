These schematics are based on https://github.com/syssi/esphome-solax-x1-mini#schematics and https://github.com/KlausLi/Esp-Soyosource-Controller/blob/main/BastelPlan3000_Soyosource_Controller_by_BavarianSuperGuy.png

**Important pin & termination notes:**

- `econet_base.yaml` defaults to `tx_pin: GPIO19` and `rx_pin: GPIO22` (the M5Stack ATOM Lite pins). If you wire a generic ESP32 board to `GPIO17`/`GPIO16` (or any other pins), you **must** override `tx_pin` and `rx_pin` under `substitutions:`.
- For **ESP8266**, wire `GPIO4` (TX) and `GPIO5` (RX). All ESP8266 configs in the repository use these pins; users have reported issues with other pins:
  ```yaml
  substitutions:
    tx_pin: GPIO4
    rx_pin: GPIO5
  ```
- If your RS485 module does **not** have a built-in 120-ohm termination resistor across `A` and `B` and your appliance does not answer read requests, add a 120-ohm resistor across `A` and `B`.
- For RJ11/RJ12 pin orientation (do **not** wire by phone-cable color), see [Recommended Hardware Purchase and Setup Instructions](https://github.com/esphome-econet/esphome-econet/wiki/Recommended-Hardware-Purchase-and-Setup-Instructions).

#### RS485-TTL module without flow control pin

(This is for auto-direction modules such as HW-0519)

```text
    RJ11/RJ12                RS485                        UART
  (see pinout)
  ┌──────────┐          ┌─────────────┐           ┌─────────────────┐
  │          │          │          GND│<--------->│GND              │
  │   Pin 3  │<--- B -->│  RS485   RXD│<--------->│RX    ESP32/     │
  │   Pin 4  │<--- A -->│  to TTL  TXD│<--------->│TX    ESP8266    │
  │   Pin 5  │<-- GND ->│  module  VCC│<--------->│3.3V          VCC│<--
  │          │          │             │           │              GND│<--
  └──────────┘          └─────────────┘           └─────────────────┘
```

Note: for some RS485-TTL modules (such as MAX13487 or other boards whose `TXD`/`RXD` labels follow UART convention rather than silkscreen pass-through), you need to cross `ESP TX <-> Module RXD` and `ESP RX <-> Module TXD`; see wiring with photos [here](https://github.com/esphome-econet/esphome-econet/issues/130).

#### RS485-TTL module with flow control pin (`DE`/`RE` or `EN`)

(This is for modules such as MAX485, SP3485, ISO3088, or boards with an `EN` direction-enable pin)

```text
    RJ11/RJ12                RS485                        UART
  (see pinout)
  ┌──────────┐          ┌─────────────┐           ┌─────────────────┐
  │          │          │           DI│<--------->│TX               │
  │   Pin 3  │<--- B -->│  RS485    DE│<--┐       │         ESP32/  │
  │   Pin 4  │<--- A -->│  to TTL   RE│<--┴------>│GPIO16   ESP8266 │
  │   Pin 5  │<-- GND ->│  module   RO│<--------->│RX               │
  │          │          │             │           │                 │
  └──────────┘          │          VCC│<--------->│3.3V          VCC│<--
                        │          GND│<--------->│GND           GND│<--
                        └─────────────┘           └─────────────────┘
```

Please make sure to power 3.3V-compatible RS485 modules with 3.3V so the TTL logic levels match the ESP (some 5V-only transceivers like MAX13487 require 5V VCC and level shifting if needed).

If your module has a `DE`/`RE` or `EN` direction pin, tie `DE` and `RE` together (if separate), connect them to a normal **output-capable** GPIO (**do not** use ESP32 input-only pins `GPIO34`–`GPIO39`), and add `flow_control_pin` to your YAML matching the pin you used:

```yaml
econet:
  flow_control_pin: GPIO16
```

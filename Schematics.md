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
- **`A`/`B` vs. `D+`/`D-` naming:** Most MAX485/SP3485/HW-0519 modules (and M5Stack A131) label `A = D+` and `B = D-`, while some industrial/Modbus RS-485 adapters follow strict TIA-485/Modbus naming (`A = D-`, `B = D+`). Match by **`D+` (Pin 4)** and **`D-` (Pin 3)** if labeled, or swap `A`/`B` if you get framing/CRC errors.
- **Pin 2 signal ground (translator modules):** Some modules (such as the SmartTec EcoNet Translator) leave Pin 5 unconnected and provide a 100 Ω current-limited RS-485 signal ground on **Pin 2**. Tie Pin 2 to your RS-485 transceiver's `GND` if Pin 5 has no continuity, but **never** use Pin 2 as the ground return for 12V power.
- For RJ11/RJ12 pin orientation (do **not** wire by phone-cable color), see [Recommended Hardware Purchase and Setup Instructions](https://github.com/esphome-econet/esphome-econet/wiki/Recommended-Hardware-Purchase-and-Setup-Instructions).

#### RS485-TTL module without flow control pin

(This is for auto-direction modules such as HW-0519)

```text
    RJ11/RJ12                 RS485                        UART
  (see pinout)
  ┌──────────┐           ┌─────────────┐           ┌─────────────────┐
  │          │           │          GND│<--------->│GND              │
  │   Pin 3  │<- B (D-) >│  RS485   RXD│<--------->│RX    ESP32/     │
  │   Pin 4  │<- A (D+) >│  to TTL  TXD│<--------->│TX    ESP8266    │
  │   Pin 5* │<-- GND -->│  module  VCC│<--------->│3.3V          VCC│<--
  │          │           │             │           │              GND│<--
  └──────────┘           └─────────────┘           └─────────────────┘
```

Note: for some RS485-TTL modules (such as MAX13487 or other boards whose `TXD`/`RXD` labels follow UART convention rather than silkscreen pass-through), you need to cross `ESP TX <-> Module RXD` and `ESP RX <-> Module TXD`; see wiring with photos [here](https://github.com/esphome-econet/esphome-econet/issues/130).

#### RS485-TTL module with flow control pin (`DE`/`RE` or `EN`)

(This is for modules such as MAX485, SP3485, ISO3088, or boards with an `EN` direction-enable pin)

```text
    RJ11/RJ12                 RS485                        UART
  (see pinout)
  ┌──────────┐           ┌─────────────┐           ┌─────────────────┐
  │          │           │           DI│<--------->│TX               │
  │   Pin 3  │<- B (D-) >│  RS485    DE│<--┐       │         ESP32/  │
  │   Pin 4  │<- A (D+) >│  to TTL   RE│<--┴------>│GPIO16   ESP8266 │
  │   Pin 5* │<-- GND -->│  module   RO│<--------->│RX               │
  │          │           │             │           │                 │
  └──────────┘           │          VCC│<--------->│3.3V          VCC│<--
                         │          GND│<--------->│GND           GND│<--
                         └─────────────┘           └─────────────────┘
```

*\*On EcoNet translator modules where Pin 5 is unconnected, connect Pin 2 (`S-GND`) for RS-485 signal reference only (never as a 12V power return).*

Please make sure to power 3.3V-compatible RS485 modules with 3.3V so the TTL logic levels match the ESP (some 5V-only transceivers like MAX13487 require 5V VCC and level shifting if needed).

If your module has a `DE`/`RE` or `EN` direction pin, tie `DE` and `RE` together (if separate), connect them to a normal **output-capable** GPIO (**do not** use ESP32 input-only pins `GPIO34`–`GPIO39`), and add `flow_control_pin` to your YAML matching the pin you used:

```yaml
econet:
  flow_control_pin: GPIO16
```

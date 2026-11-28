This page lists ESP hardware platforms which are proven/tested to support ESPHome-econet.

- If your RS485 module has a flow control pin (labeled `DE`/`RE` or `EN`), you must set `flow_control_pin` under `econet:` in addition to `tx_pin`/`rx_pin` (use a normal output-capable GPIO, not ESP32 input-only pins `GPIO34`–`GPIO39`). See [Schematics](https://github.com/esphome-econet/esphome-econet/wiki/Schematics).
- Boards without a built-in **120-ohm termination resistor** (including the M5Stack A131 and Tail485) work on many units as-is, but some appliances require bridging a 120-ohm resistor across the `A` and `B` screw terminals.

## Quick Reference

| Board + RS485 Interface | Platform | `tx_pin` | `rx_pin` | `flow_control_pin` | Web Installer | Built-in 120 Ω |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **M5Stack C124 AtomS3 Lite + A131 RS485 Base** *(recommended)* | ESP32-S3 | `GPIO6` | `GPIO5` | None | Yes | No |
| M5Stack C008 ATOM Lite + A131 RS485 Base *(same as EOL K045)* | ESP32 | `GPIO19` | `GPIO22` | None | Yes | No |
| M5Stack C124 AtomS3 Lite + T002 Tail485 | ESP32-S3 | `GPIO2` | `GPIO1` | None | No (YAML) | No |
| M5Stack C008 ATOM Lite + T002 Tail485 | ESP32 | `GPIO26` | `GPIO32` | None | No (YAML) | No |
| Waveshare ESP32-S3-Relay-1CH | ESP32-S3 | `GPIO17` | `GPIO18` | `GPIO21` | No (YAML) | Yes (jumper) |
| M5Stack C125 NanoC6 + U094 Isolated RS485 | ESP32-C6 | `GPIO2` | `GPIO1` | None | No (YAML) | Included (install externally) |
| Generic ESP32 devkit + TTL-RS485 | ESP32 | `GPIO17` | `GPIO16` | If module has DE/RE/EN | No (YAML) | Varies by module |
| Wemos D1 mini + auto-direction TTL-RS485 | ESP8266 | `GPIO4` | `GPIO5` | None | Yes | Varies by module |

## ESP32
* [M5Stack K045](https://shop.m5stack.com/products/atom-rs485-kit?variant=34787900194980) - ATOM Lite kit including RS485 interface
  * M5Stack has marked this kit end-of-life and it is out of stock. Buy the AtomS3 Lite (or ATOM Lite) and the ATOMIC RS485 Base separately instead.
* [M5Stack C124 AtomS3 Lite](https://shop.m5stack.com/products/atoms3-lite-esp32s3-dev-kit) with [M5Stack A131 RS485 Interface](https://shop.m5stack.com/products/atomic-rs485-base) *(recommended)*
  * No change needed - the ESP32-S3 defaults of `tx_pin: GPIO6` and `rx_pin: GPIO5` are correct
  * Note: the A131 has no built-in 120-ohm termination resistor; add one across `A` and `B` if your appliance does not answer read requests
* [M5Stack C008 ATOM Lite](https://shop.m5stack.com/products/atom-lite-esp32-development-kit?variant=32259605200986) with [M5Stack A131 RS485 Interface](https://shop.m5stack.com/products/atomic-rs485-base) - The same as the K045 kit but purchased as two separate components
  * No change needed - the ESP32 defaults of `tx_pin: GPIO19` and `rx_pin: GPIO22` are correct
  * Note: the A131 has no built-in 120-ohm termination resistor; add one across `A` and `B` if your appliance does not answer read requests
* [M5Stack C008 ATOM Lite](https://shop.m5stack.com/products/atom-lite-esp32-development-kit?variant=32259605200986) with [M5Stack T002 Tail485 RS485 Interface](https://shop.m5stack.com/products/atom-tail485?variant=32169041559642)
  * Requires YAML change to `tx_pin: GPIO26` and `rx_pin: GPIO32`
  * No built-in 120-ohm termination resistor; add one across `A` and `B` if needed
* [M5Stack C124 AtomS3 Lite](https://shop.m5stack.com/products/atoms3-lite-esp32s3-dev-kit) with [M5Stack T002 Tail485 RS485 Interface](https://shop.m5stack.com/products/atom-tail485?variant=32169041559642)
  * Requires YAML change to `tx_pin: GPIO2` and `rx_pin: GPIO1`
  * No built-in 120-ohm termination resistor; add one across `A` and `B` if needed
* [Waveshare ESP32-S3-Relay-1CH](https://www.waveshare.com/product/arduino/industrial-controller/esp32-s3-relay-1ch.htm) - DIN-rail mountable, widely available. The CANbus variant with 7-36V input works the same way.
  * Requires YAML change to `tx_pin: GPIO17` and `rx_pin: GPIO18`
  * Uses an SP3485EN with a flow control pin, so it also requires `flow_control_pin: GPIO21` under `econet:`
* [M5Stack C125 NanoC6](https://shop.m5stack.com/products/m5stack-nanoc6-dev-kit) with [M5Stack U094 Isolated RS485 Unit](https://shop.m5stack.com/products/isolated-rs485-unit?variant=36022475948196) - connects with the included Grove cable, no soldering
  * Requires YAML change to `tx_pin: GPIO2` and `rx_pin: GPIO1`, and `variant: esp32c6`
  * The 120 ohm terminating resistor included with the RS485 unit has to be installed across `A` and `B`
* [M5Stack M5StickC Plus](https://shop.m5stack.com/products/m5stickc-plus-esp32-pico-mini-iot-development-kit) with [M5Stack RS485 HAT (AOZ1282CI)](https://shop.m5stack.com/products/m5stickc-rs485-hat-aoz1282ci)
* Generic ESP32 development board (e.g. `esp32doit-devkit-v1`) with a generic TTL to RS485 module - see [Schematics](https://github.com/esphome-econet/esphome-econet/wiki/Schematics) for wiring
  * Requires YAML change to `tx_pin: GPIO17` and `rx_pin: GPIO16` (and `flow_control_pin` if the module has `DE`/`RE`/`EN`)
* [LilyGO T-CAN485](https://github.com/esphome-econet/esphome-econet/discussions/542) - working, but needs a hand-written config; the packages in this repo do not cover it

## ESP8266
* [Wemos D1 mini](https://www.amazon.com/wemos-d1-mini/s?k=wemos+d1+mini) with a generic TTL to RS485 module - see [Schematics](https://github.com/esphome-econet/esphome-econet/wiki/Schematics) for wiring
  * No change needed - the ESP8266 defaults of `tx_pin: GPIO4` and `rx_pin: GPIO5` are correct
  * Users have reported problems with other pins on the ESP8266, so prefer the defaults

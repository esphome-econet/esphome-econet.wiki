This page lists ESP hardware platforms which are proven/tested to support ESPHome-econet.

If your RS485 module has a DE/RE flow control pin, you must set `flow_control_pin` under `econet:` in addition to the TX/RX pins. See [Schematics](https://github.com/esphome-econet/esphome-econet/wiki/Schematics).

## ESP32
* [M5Stack K045](https://shop.m5stack.com/products/atom-rs485-kit?variant=34787900194980) - ATOM Lite kit including RS485 interface
  * M5Stack has marked this kit end-of-life and it is out of stock. Buy the ATOM Lite and the ATOMIC RS485 Base separately instead (next line) - it is the same hardware.
* [M5Stack C008 ATOM Lite](https://shop.m5stack.com/products/atom-lite-esp32-development-kit?variant=32259605200986) with [M5Stack A131 RS485 Interface](https://shop.m5stack.com/products/atomic-rs485-base) - The same as the K045 kit but purchased as two separate components
* [M5Stack C008 ATOM Lite](https://shop.m5stack.com/products/atom-lite-esp32-development-kit?variant=32259605200986) with [M5Stack T002 Tail485 RS485 Interface](https://shop.m5stack.com/products/atom-tail485?variant=32169041559642)
  * Requires change to `tx_pin: GPIO26` and `rx_pin: GPIO32`
* [M5Stack C124 AtomS3 Lite](https://shop.m5stack.com/products/atoms3-lite-esp32s3-dev-kit) with [M5Stack A131 RS485 Interface](https://shop.m5stack.com/products/atomic-rs485-base)
  * No change needed - the ESP32-S3 defaults of `tx_pin: GPIO6` and `rx_pin: GPIO5` are correct
* [M5Stack C124 AtomS3 Lite](https://shop.m5stack.com/products/atoms3-lite-esp32s3-dev-kit) with [M5Stack T002 Tail485 RS485 Interface](https://shop.m5stack.com/products/atom-tail485?variant=32169041559642)
  * Requires change to `tx_pin: GPIO2` and `rx_pin: GPIO1`
* [Waveshare ESP32-S3-Relay-1CH](https://www.waveshare.com/product/arduino/industrial-controller/esp32-s3-relay-1ch.htm) - DIN-rail mountable, widely available. The CANbus variant with 7-36V input works the same way.
  * Requires change to `tx_pin: GPIO17` and `rx_pin: GPIO18`
  * Uses an SP3485EN with a flow control pin, so it also requires `flow_control_pin: GPIO21` under `econet:`
* [M5Stack C125 NanoC6](https://shop.m5stack.com/products/m5stack-nanoc6-dev-kit) with [M5Stack U094 Isolated RS485 Unit](https://shop.m5stack.com/products/isolated-rs485-unit?variant=36022475948196) - connects with the included Grove cable, no soldering
  * Requires change to `tx_pin: GPIO2` and `rx_pin: GPIO1`, and `variant: esp32c6`
  * The 120 ohm terminating resistor included with the RS485 unit has to be installed across A and B
* [M5Stack M5StickC Plus](https://shop.m5stack.com/products/m5stickc-plus-esp32-pico-mini-iot-development-kit) with [M5Stack RS485 HAT (AOZ1282CI)](https://shop.m5stack.com/products/m5stickc-rs485-hat-aoz1282ci)
* Generic ESP32 development board (e.g. `esp32doit-devkit-v1`) with a generic TTL to RS485 module - see [Schematics](https://github.com/esphome-econet/esphome-econet/wiki/Schematics) for wiring
  * Requires change to `tx_pin: GPIO17` and `rx_pin: GPIO16`
* [LilyGO T-CAN485](https://github.com/esphome-econet/esphome-econet/discussions/542) - working, but needs a hand-written config; the packages in this repo do not cover it

## ESP8266
* [Wemos D1 mini](https://www.amazon.com/wemos-d1-mini/s?k=wemos+d1+mini) with a generic TTL to RS485 module - see [Schematics](https://github.com/esphome-econet/esphome-econet/wiki/Schematics) for wiring
  * No change needed - the ESP8266 defaults of `tx_pin: GPIO4` and `rx_pin: GPIO5` are correct
  * Users have reported problems with other pins on the ESP8266, so prefer the defaults

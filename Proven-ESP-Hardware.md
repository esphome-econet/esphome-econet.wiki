This page lists ESP hardware platforms which are proven/tested to support ESPHome-econet.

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

## ESP8266
* 
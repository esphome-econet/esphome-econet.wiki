## Suggested Hardware Setup

To run this package you will need an RS485 interface, an ESP32 microcontroller board, and an RJ11/12 cable. While there are many options, the project has been largely developed and tested using units from M5stack. These can be purchased directly from M5Stack's store, or from popular sites like DigiKey and Mouser.

The recommended combination is the [M5Stack C124 AtomS3 Lite](https://shop.m5stack.com/products/atoms3-lite-esp32s3-dev-kit) with the [M5Stack A131 ATOMIC RS485 Base](https://shop.m5stack.com/products/atomic-rs485-base). They stack together into one unit and need no change to the default pin configuration. The K045 kit referenced in older guides was the same hardware, but M5Stack has marked it end-of-life.

- See [Proven ESP Hardware](https://github.com/esphome-econet/esphome-econet/wiki/Proven-ESP-Hardware)
- One cable: [digikey](https://www.digikey.com/en/products/detail/bel-inc/BC-64SS007F/11193850) or [mouser](https://www.mouser.com/ProductDetail/Bel/BC-64SS014F?qs=wnTfsH77Xs5ze8Pu3GjdOQ%3D%3D), or any other similar RJ11/12 cable as long as it is 6P/6C or 6P/4C (we only need 3 wires for this but the 6 wire version is fine too).

The above hardware will work without any configuration customization, e.g. by [installing from our website](https://esphome-econet.github.io/install/). You can also use many other ESP32 or ESP8266 development boards with the required RS485 converter - the above is just an easy pre-wired setup that only requires you to cut, strip, and attach 3 wires to the screw terminal with no soldering required. See [these schematics](https://github.com/esphome-econet/esphome-econet/wiki/Schematics) how to DIY wire an ESP32 or ESP8266 with an RS485-TTL module.

### Installation Overview

Three wires from a RJ11/12 cable attach via screw terminals to the RS485 interface, and a USB-C cable provides power and an initial programming interface to the ATOM.  Once deployed, the ATOM communicates via WiFi to the local network and the RS485 converter provides the interface between the water heater and the ATOM.  No configuration is required for the converter. The esphome-econet software is compiled and loaded onto the ATOM using standard ESPHome tools.

### Hardware Installation

Select a plug on the 6p4c RJ11 cable that matches colors shown in the photo below.  Cut the connector off *the other end*  of the RJ11/12 cable, then strip and connect the wires to the RS485 device's screw terminals. Pin 3 (green) to B, Pin 4 (red) to A, and Pin 5 (black) to GND.  A and B are for data communication, and G is ground. 12V is left empty.

*NOTE: Standard telephone cables reverse wire position (wire color) orders from one end to the other. If you are using a telephone cable, ensure the colors of the plug going into the equipment match below.  If they are reversed, reverse the ordering below.*

```text
    6P4C RJ11/RJ12 male connector end view   
    
                      +---------+
            1         ---       |
   (unused) 2 (yellow)---       +--+ 
        B   3 (green) ---          |     
        A   4 (red)   ---          |        
       GND  5 (black) ---       +--+
            6         ---       |
                      +---------+
```

This picture shows a correctly wired setup. While wire colors can vary, this images shows the most common color layout reported by users (Green -> B, Red -> A, Black -> GND):

<img src="https://github.com/esphome-econet/econet-docs/blob/main/photos-and-screenshots/Correctly-Wired-K045.jpeg?raw=true" alt="A correctly wired K045 unit." width=50%>

**If your device is not working please double-check your wiring. Swapped wires are the most common cause of units not reading data.**
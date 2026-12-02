## Suggested Hardware Setup

To run this package you will need an RS485 interface, an ESP32 (or ESP8266) microcontroller board, a USB-C power cable, and a way to connect to the appliance's RJ11/RJ12 diagnostics port. While there are many options, the project has been largely developed and tested using units from M5Stack. These can be purchased directly from M5Stack's store, or from popular sites like DigiKey and Mouser.

The recommended combination requires **both** of these parts (they are sold separately and stack together into one unit):

1. [M5Stack C124 AtomS3 Lite](https://shop.m5stack.com/products/atoms3-lite-esp32s3-dev-kit) (ESP32-S3 controller)
2. [M5Stack A131 ATOMIC RS485 Base](https://shop.m5stack.com/products/atomic-rs485-base) (RS485 interface with screw terminals)

They stack together and work with the default ESP32-S3 pin configuration (`tx_pin: GPIO6`, `rx_pin: GPIO5`) with no YAML changes needed. The K045 kit referenced in older guides bundled the older ATOM Lite (`C008`, ESP32) with the same RS485 base, but M5Stack has marked K045 end-of-life.

- See [Proven ESP Hardware](https://github.com/esphome-econet/esphome-econet/wiki/Proven-ESP-Hardware) for all tested boards and required pin overrides.
- **Connection to the RJ11/RJ12 port (choose one):**
  - **Recommended (no wire stripping):** A **male RJ12 (6P6C) to 6-pin screw-terminal breakout adapter** plus short 22 AWG jumper wires. This avoids cutting and stripping flimsy tinsel phone wire and cleanly exposes Pin 6 if your model provides 12V. *Check physical clearance if your appliance's jack is deeply recessed, and always verify pins 1–6 against the gold contacts (some cheap breakout adapters have mirrored silkscreen pin labels).*
  - **Phone cord:** Any 6P6C or 6P4C RJ11/RJ12 cable (for example [DigiKey](https://www.digikey.com/en/products/detail/bel-inc/BC-64SS007F/11193850) or [Mouser](https://www.mouser.com/ProductDetail/Bel/BC-64SS014F?qs=wnTfsH77Xs5ze8Pu3GjdOQ%3D%3D)) — only 3 wires are required for data (`B`, `A`, `G`), though a 6-wire cable is needed if you plan to use Pin 6 for 12V power.
- **Optional (good to have on hand):** A **120-ohm (1/4 W) resistor**. The M5Stack A131 (and Tail485) do **not** have a built-in 120-ohm termination resistor; many appliances work without one, but some models (especially older heat pump water heaters) require a 120-ohm resistor across `A` and `B` before they will answer read requests.

The M5Stack AtomS3 Lite + A131 (or ATOM Lite + A131) will work without any configuration customization by [installing from our website](https://esphome-econet.github.io/install/). You can also use other ESP32 or ESP8266 development boards with a generic RS485-TTL module — see [Schematics](https://github.com/esphome-econet/esphome-econet/wiki/Schematics) for DIY wiring and `flow_control_pin` setup.

### Installation Overview

Three wires from the appliance's RJ11/RJ12 port (`Pin 3`, `Pin 4`, `Pin 5`) attach via screw terminals to the RS485 interface (`B`, `A`, `G`), and a USB-C cable provides power and initial flashing to the ATOM. Once deployed, the ATOM communicates over Wi-Fi to your local network and the RS485 converter bridges between the appliance and the ATOM. No configuration is required on the RS485 converter itself.

### Hardware Installation (Wiring by Pin Number, NOT Color)

**Do NOT wire by color alone.** Two traps account for most setup failures:

1. **Standard flat telephone cords are rollover (reverse-wired) cables:** wire colors flip completely between the two plugs (`1↔6`, `2↔5`, `3↔4`).
2. **M5Stack A131 terminal sticker colors do not match wire colors:** on the A131 label, `B` is blue, `A` is **green**, `DC 12V` is **red**, and `G` is grey. Do not match a green wire to the green `A` label or a red wire to the red `DC 12V` label.

Hold the cable (the end that will plug into the appliance) with the **plug pointing up, gold contacts facing you, and locking clip on the back**. Pins are numbered **1 to 6 from left to right**:

![RJ12 6P6C Pinout and RS485 Wiring](https://raw.githubusercontent.com/wiki/esphome-econet/esphome-econet/images/rj12-pinout.png)

| RJ12 Pin (left to right, plug pointing up, contacts facing you, clip on back) | RS485 Terminal | Common End 1 Color | Common End 2 Color | Notes |
| :---: | :---: | :---: | :---: | :--- |
| 1 | `GND` *(optional / unused)* | Blue | White | Power ground on some models/modules; not needed for standard USB-powered setup |
| 2 | `S-GND` *(fallback)* | Yellow | Black | RS-485 signal ground via 100 Ω 1/2W resistor (used instead of Pin 5 on modules like the SmartTec EcoNet Translator). **Signal reference only — never use as a 12V power return.** |
| **3** | **B** (`D-`) | Green | Red | Data `D-` (`B` on M5Stack A131 / MAX485 / SP3485) |
| **4** | **A** (`D+`) | Red | Green | Data `D+` (`A` on M5Stack A131 / MAX485 / SP3485) |
| **5** | **G** (`GND`) | Black | Yellow | Common ground (if unconnected on your appliance/translator, use Pin 2 for signal ground while powered via USB-C) |
| 6 | **DC 12V** *(optional)* | White | Blue | Leave empty during initial setup (see below) |

**Two hardware notes for non-standard adapters or translator modules:**

- **`A`/`B` vs. `D+`/`D-` polarity:** RS-485 `A`/`B` labels vary by vendor. M5Stack A131 and most MAX485/SP3485 hobbyist boards use `A = D+` and `B = D-`, while strict TIA-485 / Modbus-spec adapters label the reverse (`A = D-`, `B = D+`). When using a non-M5Stack adapter, match by **`D+` (Pin 4)** and **`D-` (Pin 3)** if labeled (swapping A and B is safe to test).
- **SmartTec EcoNet Translator modules (e.g., tankless water heaters):** These modules only populate Pins 2, 3, and 4 on their RJ11/RJ12 jacks—Pin 5 is unconnected, and Pin 2 provides a 100 Ω 1/2W current-limited RS-485 signal ground (TIA/EIA-485-A style). Connect **Pin 2 -> `G`** for signal reference while powering the ESP via USB-C, and **never** use Pin 2 as a 12V power return ground. Both RJ11/RJ12 jacks on the translator module share `D+`/`D-` with independent 100 Ω signal grounds and are interchangeable.

How to apply the table depending on your cable/adapter:

- **Cutting a phone cord:** Cut off one plug and **ignore the cut-off plug completely**. Hold only the **surviving plug** (the one going into the water heater) as pictured above, read the wire colors at *that* plug's Pins 3, 4, and 5, and wire them to `B`, `A`, and `G`.
- **Male RJ12 screw-terminal breakout plugged straight into the appliance:** No rollover cord is involved (`Pin 3 -> B`, `Pin 4 -> A`, `Pin 5 -> G`), **but** verify pins 1–6 directly against the plug's gold contacts (or with a multimeter) in case the breakout board's silkscreen numbers are mirrored.
- **Uncut phone cord into a female RJ12 breakout:** Standard rollover phone cords reverse `1↔6`, `2↔5`, and `3↔4` from jack to jack—check continuity from the appliance-side plug pins 3, 4, and 5 to the breakout terminals with a multimeter.

This photo shows a correctly wired M5Stack unit using an **End 1** 6P4C phone cord (`Green -> B`, `Red -> A`, `Black -> G`, `DC 12V` empty):

<img src="https://github.com/esphome-econet/econet-docs/blob/main/photos-and-screenshots/Correctly-Wired-K045.jpeg?raw=true" alt="A correctly wired K045 unit." width=50%>

### Powering the ESP (USB-C vs. Pin 6 12V)

- **Always start with USB-C power only** (leave `DC 12V` disconnected) until Home Assistant is receiving data reliably. This isolates power problems from RS485 wiring issues.
- **Pin 6 (+12V):** Most newer Rheem models do not supply 12V on Pin 6, **but several older/select models do** (see [Proven Rheem Model Compatibility](https://github.com/esphome-econet/esphome-econet/wiki/Proven-Rheem-Model-Compatibility)). If you want to power an M5Stack A131 directly from Pin 6 (which steps 12V down to 5V for the ATOM), **verify ~12V DC between Pin 6 (+) and Pin 5 (GND) with a multimeter first**—never guess, because rollover cables swap Pin 1 and Pin 6.
- **Do not power via USB-C and `DC 12V` simultaneously** when testing or flashing. Periodic clicking noises or reboot loops while on 12V indicate power brownout or miswired 12V—disconnect `DC 12V` and test on USB-C alone.
- For models without 12V on Pin 6, see [Powering ESP from the water heater control board](https://github.com/esphome-econet/esphome-econet/wiki/Powering-ESP-from-the-water-heater-control-board).

**If all appliance entities show `unknown` after setup, see the [Troubleshooting](https://github.com/esphome-econet/esphome-econet/wiki/Troubleshooting) page.**

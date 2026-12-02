## First: what Home Assistant is showing you

- **`WiFi Signal Strength`** is the **ESP device's** Wi-Fi signal, not the Rheem appliance's. Seeing it in Home Assistant confirms the ESP is flashed and on Wi-Fi, not that it is talking to the appliance.
- **`Microcontroller Connected`** reflects the RS485 serial connection to the **Rheem appliance's** control board (not the ESP itself). Note that if you unplug the cable while testing, it takes up to `mcu_connected_timeout` (default `120s`) before flipping to `Disconnected`.

## No data: every entity is `unknown`

The symptom in the ESPHome log is a repeating warning:

```text
[W][econet]: New read request while waiting for response to previous read request (N in a row)
```

This means a read request went out and the appliance never answered. Recent versions of `esphome-econet` also print a diagnostic hint based on what UART RX actually observed—check that line first, then work through the causes below in order:

1. **RS485 wiring (A/B swapped, wrong pins, or missing GND).** By far the most common cause. Do **not** trust wire colors: standard telephone cables reverse wire order between their two ends (`1↔6`, `2↔5`, `3↔4`), cheap RJ12 breakout adapters sometimes have mirrored silkscreen labels, and M5Stack A131 terminal sticker colors (`B` = blue, `A` = green, `DC 12V` = red, `G` = grey) do not match phone-wire colors. Always verify `Pin 3 -> B (D-)`, `Pin 4 -> A (D+)`, `Pin 5 -> G` directly against the plug's gold contacts (see [Recommended Hardware Purchase and Setup Instructions](https://github.com/esphome-econet/esphome-econet/wiki/Recommended-Hardware-Purchase-and-Setup-Instructions)). If you use a non-M5Stack / Modbus-spec RS-485 adapter, `A` and `B` are often labeled opposite to M5Stack (`A = D-`, `B = D+`)—match by `D+`/`D-` or try swapping A and B. On SmartTec EcoNet Translator modules where Pin 5 is unconnected, wire **Pin 2 (`S-GND`, 100 Ω inline)** to `G` instead (signal ground only—do not draw 12V power return through Pin 2).
2. **Missing 120-ohm termination resistor across A and B.** The recommended **M5Stack A131 ATOMIC RS485 Base** and **T002 Tail485** do **not** have a built-in 120-ohm resistor (measuring ~50 kΩ across `A`–`B` unpowered confirms none is installed). Many units work without one, but some appliances—especially older heat pump water heaters like `PROPH50 T2 RH245`—and isolated RS485 boards (such as the M5Stack U094) **require** a 120-ohm resistor bridged across the `A` and `B` screw terminals before reads are answered.
3. **`tx_pin` and `rx_pin` are swapped, or wrong for your board.** Check your exact board + RS485 combo against [Proven ESP Hardware](https://github.com/esphome-econet/esphome-econet/wiki/Proven-ESP-Hardware) (for example, AtomS3 Lite + A131 uses `tx_pin: GPIO6`, `rx_pin: GPIO5`; ATOM Lite + A131 uses `GPIO19`/`GPIO22`; Tail485 uses different Grove pins). For DIY RS485-TTL modules, some boards require crossing `TX <-> RX` (see [Schematics](https://github.com/esphome-econet/esphome-econet/wiki/Schematics)). **Never invert UART GPIO pins**—EcoNet uses standard non-inverted RS485/UART framing.
4. **Your RS485 module has a flow control pin (`DE`/`RE` or `EN`) and `flow_control_pin` is not set.** Some generic RS485 boards label this pin `EN` instead of `DE`/`RE`. Wire it to a regular output-capable GPIO (**do not** use ESP32 input-only pins `GPIO34`–`GPIO39`) and configure `flow_control_pin` under `econet:`. See [Schematics](https://github.com/esphome-econet/esphome-econet/wiki/Schematics).
5. **Wrong firmware / appliance package (`dst_address`).** Each package targets the default address for that appliance:
   - `0x1280`: **Heat Pump / Hybrid Electric Water Heater** (`econet-hpwh-*`) — older HPWHs at `0x1000` auto-discover automatically via `ClssType=9` broadcasts.
   - `0x1200`: **Electric Tank Water Heater (Non-Hybrid)** (`econet-etwh-*`) — do **not** flash `etwh` onto a Hybrid Electric Heat Pump Water Heater; even if `dst_address` auto-corrects from `0x1200` to `0x1280`, the mode presets and heat-pump sensors will be wrong.
   - `0x1040`: **Tankless Water Heater** (`econet-tlwh-*`).
   - `0x380`: **HVAC** (`econet-hvac_*`).

### Reading the `econet` diagnostic warnings

The hint printed below `New read request while waiting...` tells you which side of the link is failing:

- **`valid EcoNet frames ARE arriving from 0x... (so RX and A/B polarity look OK)`**: Do **not** swap A and B—RX is already working! Focus on adding a **120-ohm resistor across A and B**, checking `flow_control_pin` (`DE`/`RE`/`EN`), verifying `tx_pin`, and confirming `dst_address`/`src_address` match your appliance.
- **`Received N RX bytes (M CRC errors) but no valid EcoNet frames`**: Signal is reaching RX, but frames aren't decoding. Most likely **A and B are swapped**, **GND (Pin 5)** is missing, or a **120-ohm resistor** is needed across A and B.
- **`Saw own TX echo (UART pins and RS485 transceiver look OK), but nothing received from the appliance`**: Your ESP-to-RS485 UART pins and transceiver are working; the problem is on the RJ11/RJ12 cable, A/B wiring, 120-ohm termination, or `dst_address`.
- **`no bytes have been received on UART RX`**: Check `tx_pin`/`rx_pin` for your board, RS485 module power and seating, `flow_control_pin`, and that the cable is plugged into the EcoNet port.
- **`Switching dst_address from 0x1280 to 0x1000`**: Normal once at boot on older HPWH models whose bus address is `0x1000`.

If you set `logger_level: VERBOSE`, `>>>` lines are outgoing frames from the ESP and `<<<` lines are incoming frames from the bus.

## Clicking noise or boot loops when powered by 12V

If the ESP/RS485 unit clicks periodically or keeps rebooting when powered from 12V, disconnect `DC 12V` and power the ESP via USB-C alone to test. Do not power via USB-C and `DC 12V` simultaneously, and verify 12V polarity/voltage on Pin 6 vs. Pin 5 with a multimeter before reconnecting.

## Appliance-specific hardware caveats

- **Tankless water heaters without built-in EcoNet:** Models that only have a 4-pin connector on the main board (no RJ11 EcoNet jack) require Rheem's EcoNet Tankless Translator Kit (`REWRA630TWH` / `PD415188`) to expose the RS485 RJ11 port.
- **HVAC systems:** Connect via the EcoNet port on the furnace, air handler, or thermostat—not arbitrary low-voltage terminals.
- **Older pre-Wi-Fi HPWH units:** Some very old units (e.g., Richmond `12E50-HP` at `0x1000`) broadcast `ClssType=9` announcements but do not answer direct reads without an EcoNet coordinator/thermostat present on the bus.

## `Writing datapoint XXXXXXXX before any value for it has been read from the MCU`

You changed a mode or a setpoint before any read request was ever answered, so there is no known value to write against. This is not a separate problem - fix the no-data case above and this goes away.

## `XXXXXXXX: UNSUPPORTED`

That datapoint name is not valid on your model. It is harmless, but it costs bus time on every poll. Remove the entity from your config:

```yaml
sensor:
  - id: !remove hours_lower_heater
```

## `Component econet took a long time for an operation (NN ms)`

Expected when the log level is more granular than `WARN`, or when the appliance answers many datapoints with `UNSUPPORTED`. Harmless.

## Intermittent Wi-Fi dropouts, ping loss, or slow commands (ESP32)

ESPHome defaults ESP32-class chips (ESP32, ESP32-C3, ESP32-S3) to `power_save_mode: light` (modem-sleep), which can cause heavy ping loss, sluggish Home Assistant commands, failed OTA updates, or intermittent unavailability on some access points (for example MediaTek-based UniFi APs) even when `WiFi Signal Strength` looks strong and the device still shows as connected.

`econet_base.yaml` disables modem-sleep by default (`power_save_mode: none`), so rebuilding from `main` (or flashing a release after v3.8.6) fixes this automatically. If you are on an older firmware release or pinned ref, add it explicitly to your `wifi:` block:

```yaml
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  power_save_mode: none
```

If you specifically want to re-enable modem-sleep to reduce idle current draw or heat (for example on a 3.3V control-board tap or off-grid setup), override it with `power_save_mode: light` under `wifi:`. For other Wi-Fi stability issues (such as `fast_connect` or static IP), see the [ESPHome Wi-Fi troubleshooting FAQ](https://esphome.io/guides/faq/#my-node-keeps-reconnecting-randomly).

## The device restarted into safe mode

ESPHome's boot loop protection. It triggers when a device is restarted several times in quick succession. Leave it alone for a few minutes and it will boot normally.

## A sensor's value is right but its last-updated time never advances

By default a datapoint is only published when its value differs from the previous read, so a steady value stops updating in Home Assistant. If you need every read recorded, set `force_update` on that sensor:

```yaml
sensor:
  - id: !extend power
    force_update: true
```

## Still stuck

Post your full YAML, clear photos of both the RJ11/RJ12 plug gold contacts and the RS485 screw terminals, and a log captured at `logger_level: VERBOSE` in a [discussion](https://github.com/esphome-econet/esphome-econet/discussions), or ask on [Discord](https://discord.gg/cRpxtjkQQ3).

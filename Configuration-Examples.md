## Use Ethernet/PoE Instead of Wi-Fi

```yaml
ethernet:
  type: IP101
  mdc_pin: GPIO23
  mdio_pin: GPIO18
  clk:
    mode: CLK_EXT_IN
    pin: GPIO0
  phy_addr: 1
  power_pin: GPIO5

# The default tx_pin/rx_pin collide with the Ethernet RMII interface, which on the ESP32
# hardcodes GPIO0, 19, 21, 22, 25, 26 and 27. You must override them with two pins that are
# free on your board. Without this the config fails to validate with
# "GPIO19 is reserved for Ethernet RMII (EMAC_TXD0) and cannot be used".
substitutions:
  tx_pin: GPIOxx
  rx_pin: GPIOyy

# Remove all things related to Wifi as the PoESP32 series does not support it
wifi: !remove
captive_portal: !remove

sensor:
  - id: !remove wifi_signal_sensor
```

_Note: Remove directives require ESPHome >= 2023.12.0_

_Note: `clk_mode` was replaced by the `clk` block in ESPHome 2026.9.0._

## m5Stack ATOM Lite Customizations

```yaml
substitutions:
  board: m5stack-atom

binary_sensor:
  - platform: gpio
    id: atom_button
    pin:
      number: GPIO39
      inverted: true
    name: "ATOM Lite Button"
    icon: "mdi:gesture-tap-button"
    entity_category: "diagnostic"
    disabled_by_default: true

light:
  - platform: esp32_rmt_led_strip
    name: "ATOM Lite LED"
    id: atom_led
    pin: GPIO27
    chipset: SK6812
    num_leds: 1
    rmt_channel: 0
    rgb_order: GRB
    icon: "mdi:led-off"
    entity_category: "config"
    disabled_by_default: true
    effects:
      - random:
      - flicker:
      - addressable_rainbow:
      - pulse:
          name: "Slow Pulse"
          transition_length: 1.5s
          update_interval: 2s
      - pulse:
          name: "Fast Pulse"
          transition_length: 0.5s
          update_interval: 0.5s

output:
  - platform: template
    id: atom_led_output
    type: binary
    write_action:
      if:
        condition:
          lambda: return state;
        then:
          - light.turn_on: atom_led
        else:
          - light.turn_off: atom_led
```

## Zone HVAC system with furnace, zones 1,2,3, and electronic bypass
```yaml
substitutions:
  zone1name: Zone 1 Name
  zone2name: Zone 2 Name
  zone3name: Zone 3 name
  zone4name: Zone 4 Name
  zone5name: Zone 5 Name
  zone6name: Bypass
#  wifi_module_address: "0x341"  # see "About wifi_module_address" below

packages:
  econet:
    url: https://github.com/esphome-econet/esphome-econet
    files: [
        # for hvac zones, uncomment lines below as appropriate.  requires an econet-hvac-furnace or econet-hvac-air-handler
      econet_hvac_furnace.yaml,
      # econet_hvac_air_handler.yaml,
      # econet_hvac_odu.yaml,  # Depends on econet_hvac_[furnace or air_handler].yaml
      hvac-zone-yaml/econet_hvac_zone123status.yaml, #include if using zones 1,2, or 3
      hvac-zone-yaml/econet_hvac_zone456status.yaml, #include if using zones 4,5, or 6
      hvac-zone-yaml/econet_hvac_zone1.yaml,
      hvac-zone-yaml/econet_hvac_zone2.yaml,
      hvac-zone-yaml/econet_hvac_zone3.yaml,
      # , hvac-zone-yaml/econet_hvac_zone3_electronicbypass.yaml,
      # zones 4, 5, 6 not yet supported.  only zone6 as bypass is supported.  if you have these zones, please file an issue
      hvac-zone-yaml/econet_hvac_zone6_electronicbypass.yaml


```

## About `wifi_module_address`

`wifi_module_address` (the `src_address` of the `econet:` component) defaults to `0x340`, which is the address of Rheem's own EcoNet WiFi module. The ESP impersonates it.

You can leave the stock EcoNet WiFi module installed and connected. Reads and writes both work with it in place. Change this address (`0x341` is the conventional second value) only when you need to avoid a collision, such as a multi-zone HVAC system with more than one device claiming `0x340`.

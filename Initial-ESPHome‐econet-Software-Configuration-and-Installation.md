## Software Installation

If you are using the recommended M5Stack **AtomS3 Lite + A131**, **ATOM Lite + A131**, or an **ESP8266 Wemos D1 mini** wired to `GPIO4`/`GPIO5`, the easiest method is the [web installer](https://esphome-econet.github.io/install/) over USB. If you are using any other board, custom UART pins (such as M5Stack Tail485), or an RS485 module with a `DE`/`RE`/`EN` flow control pin, follow the YAML instructions below.

Setup can be done from the command line using the ESPHome Docker image, or graphically using the ESPHome Device Builder / Dashboard; see Getting Started at <https://esphome.io/index.html> for full ESPHome installation and usage instructions. Initial installation must be done over USB. After this, updates and configuration changes can be made over Wi-Fi.

Installation is a three-step process:

1. Customize the basic configuration YAML for your device and environment
2. Deploy to the device via command line or ESPHome Dashboard
3. Add your device to Home Assistant

### Step 1: Customizing the esphome-econet YAML for Your Device

Before installing, create a customized YAML for your device/environment. Start with one of the starter YAMLs in the [build-yaml directory](https://github.com/esphome-econet/esphome-econet/tree/main/build-yaml) of the repo, matching **both** your appliance type and your ESP chip:

- **Appliance prefix:**
  - **Heat Pump / Hybrid Electric Water Heaters**: `econet-hpwh-*.yaml` (`dst_address: 0x1280`; older units at `0x1000` auto-discover)
  - **Electric Tank Water Heaters (Non-Hybrid)**: `econet-etwh-*.yaml` (`dst_address: 0x1200`)
  - **Tankless Water Heaters**: `econet-tlwh-*.yaml` (`dst_address: 0x1040`)
  - **HVAC Systems**: `econet-hvac_furnace-*.yaml` or `econet-hvac_air_handler-*.yaml` (`dst_address: 0x380`). A communicating outdoor unit is added on top of a furnace or air handler config with the `econet_hvac_odu.yaml` package; it is not a starter file on its own.
- **Chip suffix:**
  - `*-esp32s3.yaml` for the recommended **M5Stack AtomS3 Lite (`C124`) + A131** (`tx_pin: GPIO6`, `rx_pin: GPIO5`)
  - `*-esp32.yaml` for the older **M5Stack ATOM Lite (`C008`) / K045 + A131** (`tx_pin: GPIO19`, `rx_pin: GPIO22`)
  - `*-esp32c3.yaml` for ESP32-C3 boards (`tx_pin: GPIO21`, `rx_pin: GPIO20`)
  - `*-esp8266.yaml` for Wemos D1 mini / ESP8266 (`tx_pin: GPIO4`, `rx_pin: GPIO5`)

Using the file that matches your appliance matters: Hybrid Electric Heat Pump Water Heaters must use `econet-hpwh-*`, not `econet-etwh-*`, or the mode presets and heat-pump sensors will not match.

At a minimum, you will want to either [put in your own WiFi network details](https://esphome.io/components/wifi) or provide a `secrets.yaml` file with the `wifi_ssid` and `wifi_password` fields configured. An example `secrets.yaml` looks like:

```yaml
wifi_ssid: "your ssid"
wifi_password: "your password"
```

Note that `econet_base.yaml` sets `power_save_mode: none` under `wifi:` to disable ESP32 Wi-Fi modem-sleep for better responsiveness and reliability on mains-powered installs. If you want ESPHome's default ESP32 modem-sleep instead (to minimize idle current draw or heat), set `power_save_mode: light` in your `wifi:` block.

If you are using other hardware (for example M5Stack Tail485, a generic ESP32 devkit, or an RS485 module with a `DE`/`RE`/`EN` flow control pin), update `tx_pin`, `rx_pin`, and `flow_control_pin` according to [Proven ESP Hardware](https://github.com/esphome-econet/esphome-econet/wiki/Proven-ESP-Hardware) and [Schematics](https://github.com/esphome-econet/esphome-econet/wiki/Schematics).

### Step 2: Compiling and Uploading esphome-econet to Your Device

Once you've customized your YAML you can install it either by copying your YAML file (and `secrets.yaml` file) to the config directory of your ESPHome Dashboard installation and running Install, or by using the ESPHome command line via Docker.

#### Installing via ESPHome in a Docker Container

Run `ls /dev/ttyUSB*` (or `ls /dev/ttyACM*` on ESP32-S3 boards like AtomS3 Lite) from a command line to list the USB ports currently in use. Then plug the USB-C cable into the ATOM and into the computer running ESPHome, run the command again, and note the new port shown (e.g. `/dev/ttyACM0` or `/dev/ttyUSB1`).

Run the following command from the directory containing your configuration file and your `secrets.yaml` to compile and upload esphome-econet to the ATOM. Adjust the YAML filename and serial port as necessary:

```bash
docker run --rm -v "${PWD}":/config --device=/dev/ttyACM0 -it esphome/esphome run econet-hpwh-esp32s3.yaml
```

The program should compile and ask whether to install OTA or via USB. Choose USB. It should then upload.

Once uploaded, unplug the USB cable from the computer and move the device to the appliance. Connect the RJ11/RJ12 cable to the EcoNet diagnostics port and provide power via USB-C first while verifying communication (see [Recommended Hardware Purchase and Setup Instructions](https://github.com/esphome-econet/esphome-econet/wiki/Recommended-Hardware-Purchase-and-Setup-Instructions)).

### Step 3: Adding New Device to Home Assistant

Open Home Assistant and add a new [ESPHome Integration](https://my.home-assistant.io/redirect/config_flow_start?domain=esphome), inputting the hostname of your device (e.g. `econet-hpwh.local` by default for Heat Pump Water Heaters). The device may be discovered automatically, in which case just accept the new device and wait a few moments. Once added, visit the device's details page (via `Settings -> Devices & Services`) to confirm all sensors are reporting.

If Home Assistant shows `WiFi Signal Strength` (which is the ESP's Wi-Fi) but every appliance entity stays `unknown`, head to [Troubleshooting](https://github.com/esphome-econet/esphome-econet/wiki/Troubleshooting).

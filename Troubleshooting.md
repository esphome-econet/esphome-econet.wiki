## No data: every entity is `unknown`

The symptom in the log is a repeating warning:

```text
[W][econet]: New read request while waiting for response to previous read request
```

This means a read request went out and nothing answered, so the next poll arrives while the component is still waiting. It is almost always one of the following, in the order they turn out to be the cause.

1. **The RS485 A and B lines are swapped.** By far the most common cause. See [Recommended Hardware Purchase and Setup Instructions](https://github.com/esphome-econet/esphome-econet/wiki/Recommended-Hardware-Purchase-and-Setup-Instructions) for the pinout, and note that a standard telephone cable reverses the wire order between its two ends.
2. **`tx_pin` and `rx_pin` are swapped, or wrong for your board.** Check them against [Proven ESP Hardware](https://github.com/esphome-econet/esphome-econet/wiki/Proven-ESP-Hardware). If you set the logger to `VERBOSE` and see only `>>>` lines and never a `<<<` line, the ESP is transmitting correctly and listening on the wrong pin.
3. **Your RS485 module has a DE/RE flow control pin and `flow_control_pin` is not set.** See [Schematics](https://github.com/esphome-econet/esphome-econet/wiki/Schematics).
4. **You are using the config for the wrong appliance.** Each package sets the `dst_address` that appliance answers on: `0x1280` heat pump water heater, `0x1200` electric tank water heater, `0x1040` tankless. A heat pump unit will not answer on `0x1200`.
5. **The RS485 bus is not terminated.** Some adapters ship with a 120 ohm resistor that has to be installed across A and B.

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

Post your full YAML and a log captured at `logger: level: VERBOSE` in a [discussion](https://github.com/esphome-econet/esphome-econet/discussions), or ask on [Discord](https://discord.gg/cRpxtjkQQ3).

# Objects

See <https://github.com/esphome-econet/econet-docs/blob/main/protocol-documentation/Rheem%20BACnet%20Specification.pdf> for a known BACnet object list.

Depending on the object type you can use the following components:

Object type | econet component
----------- | ---------
Analog      | `sensor`
Character String | `text_sensor`
Binary      | `sensor` to get 0 or 1, `text_sensor` to get 'Off' or 'On', `switch` if access is R/W
Multi-State | `sensor` to get enum index, `text_sensor` to get the enum text, `number` or `select` if access is R/W
RAW         | `on_datapoint_update`

e.g. for `WHTRCNFG` which is multi-state R/W you can use:

```yaml
sensor:
  - platform: econet
    name: "WHTRCNFG"
    sensor_datapoint: WHTRCNFG

text_sensor:
  - platform: econet
    name: "WHTRCNFG text"
    sensor_datapoint: WHTRCNFG

number:
  - platform: econet
    name: "WHTRCNFG number"
    number_datapoint: WHTRCNFG
    min_value: 0
    max_value: 100
    step: 1
    mode: box

select:
  - platform: econet
    name: "WHTRCNFG select"
    enum_datapoint: WHTRCNFG
    options:
      0: "Off"
      1: "Eco Mode"
      2: "Heat Pump"
      3: "High Demand"
      4: "Electric"
      5: "Vacation"
```

e.g. for `DEFAULTS` (be careful using this since it will clear model number and serial number) which is binary R/W you can have a hidden switch and a button that flips it:

```yaml
switch:
  - platform: econet
    id: defaults
    switch_datapoint: DEFAULTS
    request_mod: none
    internal: true

button:
  - platform: template
    name: "Restore program defaults"
    id: restore_program_defaults
    entity_category: "config"
    on_press:
      - switch.turn_on: defaults
      - delay: 1s
      - switch.turn_off: defaults
```

For objects that are RAW, e.g. `AIRHSTAT` you can follow this example:

```yaml
econet:
  on_datapoint_update:
    - sensor_datapoint: AIRHSTAT
      datapoint_type: raw
      then:
        - lambda: |-
            ESP_LOGD("main", "on_datapoint_update %s", format_hex_pretty(x).c_str());
            id(blower_cfm).publish_state((x[16] << 8) + x[17]);

sensor:
  - platform: template
    name: "Air Handler CFM"
    id: blower_cfm
```

You can use `request_mod` to group requests for some objects together. It defaults to 0. Objects with the same `request_mod` will be requested together. This is needed to make sure we get a response especially when requesting large string values. e.g. we can only request up to 2 alarm history objects. Anything more and there is no response. You can use `request_mod: none` if there is no need to request some objects. They will still be updated if another device, e.g. thermostat, requests these objects in the bus.

You can use `request_once: true` for objects that aren't expected to change, e.g. serial number.

## Home Assistant Actions

To try out new object strings:

1. Navigate to <http://homeassistant.local:8123/developer-tools/action>.

2. Search for and select your device's read action, e.g., `esphome.econet_hpwh_read`.

3. Enter the `datapoint_id` (e.g., `ALARM_BC`) and click **Perform Action**.

```yaml
action: esphome.econet_hpwh_read
data:
  datapoint_id: ALARM_BC
```

4. A response box will appear immediately on the screen containing the result:

```yaml
datapoint_id: ALARM_BC
type: ENUM_TEXT
value: "0"
value_string: "No"
```

If you want to write a value you can use the `esphome.econet_hpwh_write_float` or `esphome.econet_hpwh_write_enum` actions.

## Extracting Objects from Wi-Fi Firmware

Rheem hosts the Marvell/AzureWave Wi-Fi module firmware binaries at `https://upgrade.rheemcert.com/` (use `curl -k` because the host uses a private CA). You can read `SWMVERSN` on your device to see which Wi-Fi firmware version it is running (for example `RH-WIFI-02-01-25.bin` or `RH-WIFI-05-00-15.bin`):

```bash
curl -kO https://upgrade.rheemcert.com/RH-WIFI-02-01-25.bin
curl -kO https://upgrade.rheemcert.com/RH-WIFI-05-00-15.bin
```

Running `strings -n 8` on these binaries misses many objects because the firmware stores its object descriptors in packed structs where names may be preceded by printable bytes, shorter than 8 characters (null-padded, e.g. `DEBUG`, `ANTENNA`), or mixed-case (`ALARMh01`, `timeZone`).

To decode the firmware's internal object descriptor table directly (including type, read/write access, 24-byte description, and enum labels), parse the `MRVL` image segments and walk the descriptor pointer array in `.data` starting at `PRODMODN`:

```python
import struct, sys

TYPES = {0x80: "FLOAT", 0x81: "TEXT", 0x82: "ENUM", 0x83: "ENUM_NUM", 0x84: "RAW"}

for path in sys.argv[1:]:
    data = open(path, "rb").read()
    mrvl = data.find(b"MRVL")
    seg_cnt = struct.unpack_from("<I", data, mrvl + 12)[0]
    segs = [
        (mrvl + off, sz, laddr)
        for _, off, sz, laddr, _ in (
            struct.unpack_from("<5I", data, mrvl + 20 + i * 20) for i in range(seg_cnt)
        )
    ]

    def read_vma(vma, n):
        for foff, sz, laddr in segs:
            if laddr <= vma and vma + n <= laddr + sz:
                return data[foff + (vma - laddr) : foff + (vma - laddr) + n]
        return None

    # Find PRODMODN descriptor in flash (seg[1]) and its pointer table entry in .data (seg[2])
    f1, sz1, l1 = segs[1]
    pos = f1
    while (i := data.find(b"PRODMODN", pos, f1 + sz1)) != -1:
        if data[i + 8] == 0x81 and data[i + 9] == 32:
            p_first = l1 + (i - f1)
            break
        pos = i + 1

    f2, sz2, _ = segs[2]
    tbl_off = data.find(struct.pack("<I", p_first), f2, f2 + sz2)

    print(f"=== {path} ===")
    k = 0
    while tbl_off + k * 4 + 4 <= f2 + sz2:
        ptr = struct.unpack_from("<I", data, tbl_off + k * 4)[0]
        raw = read_vma(ptr, 44)
        if not raw or raw[8] not in TYPES or not all(b == 0 or 32 <= b < 127 for b in raw[:8]):
            break
        name = raw[:8].split(b"\x00")[0].decode("ascii").rstrip()
        otype = raw[8]
        rw = "RW" if (struct.unpack_from("<H", raw, 10)[0] & 0x03) else "RO"
        p_def, stride, _, p_desc, p_enum = struct.unpack_from("<5I", raw, 12)
        dbytes = read_vma(p_desc, 24)
        desc = dbytes.split(b"\x00")[0].decode("ascii", "replace").rstrip() if dbytes else ""
        enums = ""
        if otype == 0x82 and stride > 0:
            mm = read_vma(p_def, 12)
            if mm:
                mn, mx, _ = struct.unpack("<3f", mm)
                cnt = int(mx) - int(mn) + 1
                if 1 <= cnt <= 32 and stride <= 32 and (eb := read_vma(p_enum, cnt * stride)):
                    labels = [
                        eb[j * stride : (j + 1) * stride].split(b"\x00")[0].decode("ascii", "replace").rstrip()
                        for j in range(cnt)
                    ]
                    enums = " [" + ", ".join(f"{int(mn) + j}:{lbl}" for j, lbl in enumerate(labels)) + "]"
        if name and name != "________":
            print(f"{name:8s} {TYPES[otype]:8s} {rw}  {desc:24s}{enums}")
        k += 1
```

This decodes all 249 objects in `RH-WIFI-02-01-25.bin` and 280 objects in `RH-WIFI-05-00-15.bin`. Note that appliance-side objects polled by the Wi-Fi module (such as `WHTR*`, `IRTC*`, `CTA_*`, `WIFIRSET`, `DRESJA13`) live outside this table in separate lookup/poll string tables, so combining the script above with `strings -n 8 <fw.bin> | grep -E '^[_A-Z0-9]{8}$' | sort -u` gives the broadest candidate list to test with the `read` action.

## Water Heater

The following list was obtained with:
```bash
curl -k https://upgrade.rheemcert.com/RH-WIFI-02-01-25.bin | strings -n 8 | grep -E '^[_A-Z0-9]{8}$' | sort -u
```
and tested on a HPWH:

```
ALARMH01 : ()
ALARMH20 : ()
ALARMNUM : 65.000000
ALARM_01 : ()
ALARM_20 : ()
ALARM_BC : 0 (No)
ALRMALRT : 0.000000
API_SRVR : (http://api.rheemcert.com:80)
AWMACADR : (CC-XX-XX-XX-XX-XX)
BOOT_CRC : 14115.000000
CNAPSSID : (guest)
CNCONFIG : (1)
CNPSSWRD : (XX)
DEFAULTS : 0 (No)
EE_WRITE : 94.000000
FTFS_CRC : 7267.000000
HRSLOHTR : 0.000000
HRSUPHTR : 0.000000
INSTANCE : 1.000000
LOHTRTMP : 121.259674
MAIN_CNT : 1648.000000
MAXONOFF : 3600.000000
MAXONTIM : 43200.000000
PRGMWCRC : 55562.000000
PRGM_CRC : 29486.000000
PRODLOCA : ()
PRODMODN : ()
PRODSERN : ()
SAFEHILM : 152.000000
SAFELOLM : 103.000000
SECCOUNT : 486523.000000
SHUTDOWN : 0 (No)
SW_VERSN : (WH-HPW5-H6-01-04)
UPHTRTMP : 125.704582
VACADAYS : 7.000000
VACALEFT : 0.000000
VACASAVE : 1.000000
VACATIME : 10000.000000
VACATION : 0 (No)
VACA_NET : 0 (Off)
WFFW_CRC : 42599.000000
WFGTWYAD : ()
WFIPADDR : ()
WHTRCNFG : 1 (Energy Saver)
WHTRCTRL : 1 (Energy Saver)
WHTRENAB : 1 (Enabled)
WHTRMODE : 4 (Off: No Demand)
WHTRSETP : 120.000000
WLSTATUS : (Ready To Connect)
```

The following additional objects were obtained by decoding the internal object descriptor tables and strings in `RH-WIFI-02-01-25.bin` and `RH-WIFI-05-00-15.bin` and confirmed via `esphome.econet_hpwh_read` on a Gen 5 HPWH (`WH-HPW5-H6-01-04` / `RH-WIFI-05-00-15`):

### Wi-Fi & Cloud

| Datapoint | Type | Example Value | Access & Description |
| --- | --- | --- | --- |
| `ANTENNA` | `ENUM_TEXT` | `2 (Auto)` | RW — Antenna Type Selection (`0:Internal`, `1:External`, `2:Auto`) |
| `AWUPGSTA` | `FLOAT` | `0` | RO — AW Firmware Upgrade Status |
| `AWUPGTYP` | `ENUM_TEXT` | `0 (FW)` | RW — AW Firmware Upgrade Type (`0:FW`, `1:FS`, `2:WF`, `3:CF`) |
| `AWUPGURL` | `TEXT` | `https://upgrade.rheemcert.com/` | RW — AW Firmware Upgrade URL |
| `AWUPG_EN` | `ENUM_TEXT` | `0 (No)` | RW — AW Firmware Upgrade Enable (`0:No`, `1:Yes`) |
| `AW_SWVER` | `TEXT` | `14.88.36.p144` | RO — AzureWave Wi-Fi Chip Firmware Version |
| `CANTENNA` | `FLOAT` | `65535` | RO — AW Current Antenna |
| `CNSCURTY` | `TEXT` | `4` | RW — Connected Network Security Mode |
| `PROVISIN` | `ENUM_TEXT` | `0 (No)` | RW — Reset to Provisioning (`0:No`, `1:Yes`). Clears PSM `network.configured` and reboots into setup AP; if `CNCONFIG` is still `1`, it restores the saved network after 25 min (`LMTIMOUT`). |
| `SRVRSTAT` | `ENUM_TEXT` | `2 (APIfailed)` | RO — Server Connection Status (`0:Unknown`/`HTPinitial`, `1:APIstarting`/`HTPstarting`, `2:APIfailed`/`HTPfailed`, `3:APIcomplete`/`HTPcomplete`, `4:SVRstarting`, `5:SVRfailed`, `6:SVRcomplete`) |
| `SRVR_URL` | `TEXT` | `rheemprod.rheemcert.com` | RO — Socket Server URL |
| `SVRRCVCT` | `FLOAT` | `0` | RO — Messages received from cloud |
| `SWMVERSN` | `TEXT` | `RH-WIFI-05-00-15` | RW — Wi-Fi Module Software Version Number |
| `WFNETMSK` | `TEXT` | `255.255.255.0` | RO — Wi-Fi Netmask |
| `WFSIGNAL` | `FLOAT` | `-55` | RO — Wi-Fi Signal Strength (dBm) |
| `WF_SSID` | `TEXT` | `guest` | RO — SSID of connected access point |
| `WIFIRSET` | `ENUM_TEXT` | `0 (No)` | RW — Wi-Fi Reset (`0:No`, `1:Yes`) |
| `WIFISTAT` | `FLOAT` | `0` | RO — Wi-Fi Status (MCU-side) |
| `WIFISTMR` | `FLOAT` | `0` | RO — Wi-Fi Status Timer (MCU-side) |
| `WLANSTAT` | `ENUM_TEXT` | `6 (Connected)` | RO — Wi-Fi Network Status (`0:Unknown`, `1:Booted`, `2:Initialized`, `3:Provision..`, `4:Connecting`, `5:LinkLost`, `6:Connected`, `7:Reset2Prov`, `8:ProvComplte`, `9:ProvResetRQ`) |

### Internal RTC & Time

| Datapoint | Type | Example Value | Access & Description |
| --- | --- | --- | --- |
| `DST_ENAB` | `ENUM_TEXT` | `1 (Yes)` | RW — Daylight Saving Time Enabled (`0:No`, `1:Yes`) |
| `HAVETIME` | `ENUM_TEXT` | `0 (No)` | RW — Received Time and Date (`0:No`, `1:Yes`) |
| `IRTCDAYS` | `FLOAT` | `8` | Internal RTC Day |
| `IRTCHOUR` | `FLOAT` | `23` | Internal RTC Hour |
| `IRTCMINS` | `FLOAT` | `25` | Internal RTC Minute |
| `IRTCMONT` | `FLOAT` | `12` | Internal RTC Month |
| `IRTCSECS` | `FLOAT` | `53` | Internal RTC Second |
| `IRTCYEAR` | `FLOAT` | `26` | Internal RTC Year (2-digit) |
| `NEEDTIME` | `ENUM_TEXT` | `0 (No)` | RW — Wi-Fi Needs Local Time (`0:No`, `1:Yes`) |

### Demand Response, CTA-2045 & TOU

| Datapoint | Type | Example Value | Access & Description |
| --- | --- | --- | --- |
| `CTA_MODE` | `ENUM_TEXT` | `0 (Normal)` | CTA-2045 Mode |
| `CTA_STAT` | `ENUM_TEXT` | `5 (End Event)` | CTA-2045 Status |
| `DRESJA13` | `FLOAT` | `0` | JA13 Demand Response Event Status |
| `TOUSCHED` | `ENUM_TEXT` | `1 (A)` | RW — Active Company TOU Schedule (`0:Off`, `1:A`, `2:B`, `3:C`, `4:D`, `5:E`) |

### Alarms & Alarm History

| Datapoint | Type | Example Value | Access & Description |
| --- | --- | --- | --- |
| `ALERTS` | `FLOAT` | `0` | RO — Current Alerts Count |
| `ALARMH21`–`ALARMH25` | `TEXT` | `15:54:47 11/20/26 ...` | RO — Alarm History (extends `ALARMH01`–`ALARMH20` up to 25 entries; `ALARMH26` is unsupported) |
| `ALARMh01`–`ALARMh06` | `TEXT` | `T504 Wifi Chip Communication Error` | RO — Wi-Fi Module Alarm History (6 entries, lowercase `h`, without timestamps; `ALARMh07` is unsupported) |

### System, Diagnostics & Display

| Datapoint | Type | Example Value | Access & Description |
| --- | --- | --- | --- |
| `ALRMBEEP` | `ENUM_TEXT` | `1 (Yes)` | RW — Beep on alarm (`0:No`, `1:Yes`) |
| `DEBUG` | `ENUM_TEXT` | `0 (No)` | RW — Access to low-level data (`0:No`, `1:Yes`) |
| `DEFAULTW` | `ENUM_TEXT` | `0 (No)` | RW — Restore Wi-Fi module program defaults (`0:No`, `1:Yes`). Resets the Wi-Fi module's EEPROM (including `CN*` Wi-Fi credentials), unlike `DEFAULTS` which targets the water heater controller. |
| `DISPUNIT` | `ENUM_TEXT` | `0 (Fahrenheit)` | RW — Display temperature unit (`0:Fahrenheit`, `1:Celsius`) |
| `FORCEOVR` | `ENUM_TEXT` | `0 (No)` | RW — Force constrain override (`0:No`, `1:Yes`) |
| `LIMITOVR` | `ENUM_TEXT` | `0 (No)` | RW — Limit constrain override (`0:No`, `1:Yes`) |
| `POINTNUM` | `FLOAT` | `659` | RO — Point Directory Size (total objects in MCU directory) |
| `SCRNLOCK` | `ENUM_TEXT` | `0 (No)` | RW — Display screen lock (`0:No`, `1:Yes`) |

The following list was obtained by decompiling https://play.google.com/store/apps/details?id=com.rheem.contractor looking at `com.rheem.bluetooth.data.model.communication.ObjectCommand` and tested on a HPWH:

```
EXV_SHSP : 8.000000
EXACTUAL : 100.000000
EXVSUPER : 2.433578
ALARMS : 0.000000
ECONTROL : 100.000000
ALRESET : 0 (No)
ALHISCLR : 0 (No)
RESETDEV : 0 (No)
```


The following was obtained from https://community.hubitat.com/t/rheem-econet-integration-maintained-by-kris-linquist/116913/30

```
{
      "AMBIENTT": 50.82814,
      "POWRWATT": 46.138278,
      "SUCTIONT": 46.925575,
      "DISCTEMP": 50.778808,
      "I_RMSVAL": 0.184961,
      "EVAPTEMP": 50.30442,
      "WHTRCNFG": 1,
      "LOHTRTMP": 112.441062,
      "UPHTRTMP": 114.267372,
      "VACA_NET": 0,
      "WHTRMODE": 4,
      "TOTALKWH": 72.767707,
      "FAN_CTRL": 0,
      "COMP_RLY": 0,
      "EXACTUAL": 100,
      "HRSLOFAN": 36.22084,
      "HRS_COMP": 102.196487,
      "WHTRENAB": 1,
      "WHTRSETP": 120,
      "HOTWATER": 100,
      "HRSHIFAN": 66.070373,
      "PRODDESC": "Heat Pump Water Heater          ",
      "PRODSERN": "XXXXXXXX                      ",
      "UNITTYPE": 4,
      "PRODMODN": "XE80T10H+45U0                   ",
      "SW_VERSN": "WH-HPW5-H6-01-04",
      "SERIAL_N": [
        "XXXXXX"
      ],
      "UPELSIZE": 4.5,
      "LOELSIZE": 4.5,
      "LSDETECT": 0,
      "HEATCTRL": 0,
      "SHUTOFFV": 0,
      "SHUTOVER": 0,
      "ANODEA2D": 42405,
      "ANODESTS": 2,
      "SHUTOPEN": 0,
      "SHUTCLOS": 0,
      "HRSUPHTR": 2.938611,
      "HRSLOHTR": 0.002222,
      "DRESOVER": 0,
      "ALRMALRT": 0,
      "ALARM_01": "                                                ",
      "ALARM_02": "                                                ",
      "ALARM_03": "                                                ",
      "ALARM_04": "                                                ",
    }
```

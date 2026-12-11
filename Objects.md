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

## Extracting Objects from Firmware

Rheem hosts firmware binaries for both Wi-Fi modules (`RH-WIFI-*.bin`) and EcoNet Smart Thermostats (`AC-RHUI-*.bin`) at `https://upgrade.rheemcert.com/` (an S3 bucket listing available versions; use `curl -k` because the host uses a private CA).

### Wi-Fi Module Firmware (`RH-WIFI-*.bin`)

Read `SWMVERSN` on your device to see which Wi-Fi firmware version it is running (for example `RH-WIFI-02-01-25.bin` or `RH-WIFI-05-00-15.bin`):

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

### Thermostat Firmware (`AC-RHUI-*.bin`)

Read `SW_VERSN` from address `0x380` to check your EcoNet Smart Thermostat firmware version (for example `AC-RHUI-03-03-09.bin`):

```bash
curl -kO https://upgrade.rheemcert.com/AC-RHUI-03-03-09.bin
```

Unlike `RH-WIFI-*.bin` (`MRVL` segments), `AC-RHUI-*.bin` is a stream of EcoNet RS-485 bootloader packets (preceded by a `0x50`-byte signature header on signed builds) containing `0x0a 0x01` flash-write chunks for the thermostat's Renesas RX MCU (`0xffe00000`+). Reassembling those chunks produces the raw flash image, which uses the exact same 44-byte object descriptor struct and `.data` pointer table:

```python
import struct, sys

TYPES = {0x80: "FLOAT", 0x81: "TEXT", 0x82: "ENUM", 0x83: "ENUM_NUM", 0x84: "RAW"}

for path in sys.argv[1:]:
    data = open(path, "rb").read()
    # Skip optional 0x50-byte signature header and reassemble EcoNet 0x0a 0x01 flash-write packets
    pos = data.find(b"\x80\x00\x00\xf1")
    chunks = []
    while 0 <= pos < len(data) - 16 and data[pos] == 0x80:
        flen = data[pos + 10] | (data[pos + 11] << 8)
        cmd = data[pos + 13]
        payload = data[pos + 14 : pos + 14 + flen]
        if cmd == 0x1f and len(payload) >= 8 and payload[0] == 0x0a and payload[1] == 0x01:
            clen = struct.unpack_from(">H", payload, 2)[0]
            addr = struct.unpack_from(">I", payload, 4)[0]
            chunks.append((addr, payload[8 : 8 + clen]))
        pos += 14 + flen + 2

    chunks.sort(key=lambda x: x[0])
    base = chunks[0][0]
    img = bytearray()
    for addr, body in chunks:
        if addr > base + len(img):
            img.extend(b"\xff" * (addr - (base + len(img))))
        img.extend(body)
    img = bytes(img)

    # Locate PRODMODN descriptor and the longest descriptor pointer table starting with it
    p = 0
    while (i := img.find(b"PRODMODN", p)) != -1:
        if img[i + 8] == 0x81 and img[i + 9] == 32:
            p_first = base + i
            break
        p = i + 1

    pat = struct.pack("<I", p_first)
    tbl_vma, cnt, p = 0, 0, 0
    while (i := img.find(pat, p)) != -1:
        k = 0
        while i + k * 4 + 4 <= len(img):
            ptr = struct.unpack_from("<I", img, i + k * 4)[0]
            if not (base <= ptr <= base + len(img) - 44):
                break
            raw = img[ptr - base : ptr - base + 44]
            if raw[8] not in TYPES or not all(b == 0 or 32 <= b < 127 for b in raw[:8]):
                break
            k += 1
        if k > cnt:
            tbl_vma, cnt = base + i, k
        p = i + 1

    # Resolve Renesas RX .data copy-table entry so RAM-backed min/max pointers decode too
    dmap = None
    for off in range(0, len(img) - 12, 4):
        s, e, d = struct.unpack_from("<3I", img, off)
        if base <= s <= tbl_vma < e <= base + len(img) and 0 < d < 0x100000:
            dmap = (d, d + (e - s), s)
            break

    def read_vma(vma, n):
        if base <= vma and vma + n <= base + len(img):
            return img[vma - base : vma - base + n]
        if dmap and dmap[0] <= vma and vma + n <= dmap[1]:
            faddr = dmap[2] + (vma - dmap[0])
            return img[faddr - base : faddr - base + n]
        return None

    print(f"=== {path} ({cnt} objects) ===")
    for k in range(cnt):
        ptr = struct.unpack_from("<I", img, tbl_vma - base + k * 4)[0]
        raw = read_vma(ptr, 44)
        name = raw[:8].split(b"\x00")[0].decode("ascii").rstrip()
        otype = raw[8]
        rw = "RW" if (struct.unpack_from("<H", raw, 10)[0] & 0x03) else "RO"
        p_def, stride, _, p_desc, p_enum = struct.unpack_from("<5I", raw, 12)
        dbytes = read_vma(p_desc, 24)
        desc = dbytes.split(b"\x00")[0].decode("ascii", "replace").rstrip() if dbytes else ""
        enums = ""
        if otype == 0x82 and stride > 0 and (mm := read_vma(p_def, 8)):
            mn, mx = struct.unpack("<2f", mm)
            ecnt = int(mx) - int(mn) + 1
            if p_enum < p_desc < p_enum + ecnt * stride:
                ecnt = (p_desc - p_enum) // stride
            if 1 <= ecnt <= 64 and stride <= 64 and (eb := read_vma(p_enum, ecnt * stride)):
                labels = [
                    eb[j * stride : (j + 1) * stride].split(b"\x00")[0].decode("ascii", "replace").rstrip()
                    for j in range(ecnt)
                ]
                enums = " [" + ", ".join(f"{int(mn) + j}:{lbl}" for j, lbl in enumerate(labels)) + "]"
        if name and name != "________":
            print(f"{name:8s} {TYPES[otype]:8s} {rw}  {desc:24s}{enums}")
```

This decodes all 881 objects in `AC-RHUI-03-01-38.bin` and 1,152 objects in `AC-RHUI-03-03-09.bin`. Additional remote-device objects polled by the thermostat on connected equipment (ODU, furnace, air handler, zone controllers, Wi-Fi module, water heater) are stored in packed 8-byte ASCII tables in the reassembled flash image (around `0xffef0a30`–`0xffef1050` in `AC-RHUI-03-03-09.bin`).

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
| `DST_DONE` | `ENUM_TEXT` | `0 (No)` | RO — Daylight Saving Time Changed (`0:No`, `1:Yes`) |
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
| `CTADURAT` | `FLOAT` | `0` | CTA-2045 Event Duration |
| `CTAOVRRD` | `ENUM_TEXT` | `0 (FALSE)` | CTA-2045 Event Override (`0:FALSE`, `1:TRUE`) |
| `CTA_MODE` | `ENUM_TEXT` | `0 (Normal)` | CTA-2045 Mode |
| `CTA_STAT` | `ENUM_TEXT` | `5 (End Event)` | CTA-2045 Status |
| `DRESJA13` | `FLOAT` | `0` | JA13 Demand Response Event Status |
| `DRESOVER` | `ENUM_TEXT` | `0 (FALSE)` | Demand Response Override (`0:FALSE`, `1:TRUE`) |
| `ENGYCURR` | `FLOAT` | `12052` | RO — Stored Thermal Energy (Wh) |
| `ENGYTOTL` | `FLOAT` | `13732` | RO — Total Thermal Energy Capacity (Wh) |
| `TOUSCHED` | `ENUM_TEXT` | `1 (A)` | RW — Active Company TOU Schedule (`0:Off`, `1:A`, `2:B`, `3:C`, `4:D`, `5:E`) |
| `VACAPREV` | `ENUM_TEXT` | `2 (Heat Pump)` | Previous Water Heater Mode before Vacation |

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
| `CNDLEAKR` | `FLOAT` | `9999999` | RO — Condensate / Leak Sensor Resistance (Ω; `9999999` = dry / open circuit) |
| `DEBUG` | `ENUM_TEXT` | `0 (No)` | RW — Access to low-level data (`0:No`, `1:Yes`) |
| `DEFAULTW` | `ENUM_TEXT` | `0 (No)` | RW — Restore Wi-Fi module program defaults (`0:No`, `1:Yes`). Resets the Wi-Fi module's EEPROM (including `CN*` Wi-Fi credentials), unlike `DEFAULTS` which targets the water heater controller. |
| `DISPUNIT` | `ENUM_TEXT` | `0 (Fahrenheit)` | RW — Display temperature unit (`0:Fahrenheit`, `1:Celsius`) |
| `FORCEOVR` | `ENUM_TEXT` | `0 (No)` | RW — Force constrain override (`0:No`, `1:Yes`) |
| `LIMITOVR` | `ENUM_TEXT` | `0 (No)` | RW — Limit constrain override (`0:No`, `1:Yes`) |
| `POINTNUM` | `FLOAT` | `659` | RO — Point Directory Size (total objects in MCU directory) |
| `SCRNLOCK` | `ENUM_TEXT` | `0 (No)` | RW — Display screen lock (`0:No`, `1:Yes`) |

#### Leak Detection & Shut-Off Valve Notes (Gen 5 HPWH vs. Aurora)

On Gen 5 HPWH (`WH-HPW5-*`), six leak/valve objects exist: `CNDLEAKR` (leak sensor resistance in Ω, `9999999` when dry/uninstalled), `LSDETECT`, `SHUTOFFV`, `SHUTOVER`, `SHUTOPEN`, and `SHUTCLOS` (all `ENUM_TEXT` `0:No` / `1:Yes`). On units without LeakGuard/shut-off hardware, all five booleans read `0 (No)`. On LeakGuard-equipped units, community testing indicates `LSDETECT` and `SHUTOFFV` reflect hardware presence/configuration rather than live leak or valve position, and direct writes to `SHUTOPEN`/`SHUTCLOS` can trigger valve fault alarms; do **not** write them blindly. Newer Aurora (`WH-AURO-*`) firmware uses a different object set (`LEAK_DET`, `LEAKSHUT`, `LSOPTINS`, `SHUTCNFG`, `SHUTSTAT`) that returns `UNSUPPORTED` on Gen 5 HPWH.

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

## Thermostat (HVAC)

The tables below were decoded directly from the Rheem EcoNet Smart Thermostat firmware `AC-RHUI-03-03-09.bin` (address `0x380`, 1,152 objects total).

> **Note:** Unlike the Water Heater section above, these objects were extracted from firmware and have **not** been tested against a live HVAC system. Actual availability and values depend on connected equipment (heat pump, furnace, air handler, humidifier, HRV/ERV, zoning panels, A2L refrigerant leak sensors, ZMOD IAQ chip). For the complete unfiltered 1,152-object dump (including internal PID gains, ADC counts, and touch calibration registers), see [Thermostat Objects](https://github.com/esphome-econet/esphome-econet/wiki/Thermostat-Objects).

### Core Control, Setpoints, Fan & Sensors

| Datapoint | Type | Access | Description | Range / Enum Values |
| --- | --- | --- | --- | --- |
| `STATMODE` | `ENUM` | RW | Thermostat Mode | `0:Heating`, `1:Cooling`, `2:Auto`, `3:Fan Only`, `4:Off`, `5:Emergency Heat` |
| `HVACMODE` | `ENUM` | RO | Thermostat Mode: | `0:Off`, `1:Fan`, `2:Low Cool`, `3:High Cool`, `4:Low Heat`, `5:High Heat` |
| `HVAC_DES` | `ENUM` | RO | Desired Thermostat Mode | `0:Off`, `1:Fan`, `2:Low Cool`, `3:High Cool`, `4:Low Heat`, `5:High Heat` |
| `AUTOMODE` | `ENUM` | RW | Auto Mode Selection | `0:Heating`, `1:Cooling` |
| `MODESTIK` | `ENUM` | RW | HVAC Control Mode | `0:Cool`, `1:Heat` |
| `COOLSETP` | `FLOAT` | RW | Cool Set Point | `52..92` |
| `HEATSETP` | `FLOAT` | RW | Heat Set Point | `50..90` |
| `COOL_SET` | `FLOAT` | RO | Cool Set Point [control] | `52..92` |
| `HEAT_SET` | `FLOAT` | RO | Heat Set Point [control] | `50..90` |
| `COOL_MIN` | `FLOAT` | RW | Cool Set Point Minimum | `52..92` |
| `HEAT_MAX` | `FLOAT` | RW | Heat Set Point Maximum | `52..92` |
| `DEADBAND` | `FLOAT` | RW | Set Point Deadband | `0..6` |
| `ENAHSETP` | `ENUM` | RW | Enable Heat Set Point | `0:No`, `1:Yes` |
| `ENACSETP` | `ENUM` | RW | Enable Cool Set Point | `0:No`, `1:Yes` |
| `MODELOCK` | `ENUM` | RW | Mode Lock? | `0:No`, `1:Yes` |
| `BOOSTMOD` | `ENUM` | RW | Comfort Boost Mode? | `0:No`, `1:Yes` |
| `STAT_FAN` | `ENUM` | RW | Thermostat Fan Control | `0:Off`, `1:Low`, `2:Med.Lo`, `3:Medium`, `4:Med.Hi`, `5:High` |
| `STATNFAN` | `ENUM` | RW | Fan Speed if No Schedule | `0:Auto`, `1:Low`, `2:Med.Lo`, `3:Medium`, `4:Med.Hi`, `5:High` |
| `FAN_MODE` | `ENUM` | RO | Fan Mode: | `0:Continuous`, `1:Timed, 10 min.`, `2:Timed, 20 min.`, `3:Timed, 30 min.`, `4:Timed, 40 min.` |
| `FANTIMER` | `FLOAT` | RW | Continuous Fan Timer | `0..65535` |
| `STATFCFM` | `FLOAT` | RW | Thermostat Fan Vent CFM | `0..2500` |
| `SPT` | `FLOAT` | RW | Inside Temp: | `-40..99` |
| `SPT_STAT` | `FLOAT` | RO | Inside Temp Stat Display | `0..99` |
| `RELH7005` | `FLOAT` | RW | Inside Rel.Humidity: | `0..100` |
| `OAT_TEMP` | `FLOAT` | RW | Outside Temp: | `-40..200` |
| `RELH_OUT` | `FLOAT` | RW | Outside Rel. Humidity: | `0..100` |
| `RELH_ODU` | `FLOAT` | RW | ODU Humidity: | `0..100` |
| `OATSELCT` | `ENUM` | RW | Outside Temp Selection? | `0:Internet`, `1:Equipment` |
| `ROOMSNSE` | `ENUM` | RW | S1/S2 Sensor Selection | `0:Not Used`, `1:Remote Room`, `2:Averaged`, `3:Outside Temp` |
| `TEMPOFFS` | `FLOAT` | RW | Temperature Offset | `-9.5..9.5` |
| `RELHOFFS` | `FLOAT` | RW | Relative Humidity Offset | `-30..30` |
| `ANTICIPT` | `FLOAT` | RW | Anticipator | `-5..5` |
| `AUTOANTI` | `ENUM` | RW | Anticipator | `0:-5`, `1:-4`, `2:-3`, `3:-2`, `4:-1`, `5:Auto`, `6:0`, `7:1`, `8:2`, `9:3`, `10:4`, `11:5` |
| `AUTOTIME` | `FLOAT` | RW | Auto-Changeover Time | `5..60` |
| `EQUIPCFG` | `ENUM` | RW | Equipment Configuration: | `0:FN/AC`, `1:FN/HP`, `2:AH/AC/EL`, `3:AH/HP/EL`, `4:AH/AC/HY`, `5:AH/HP/HY` |
| `EOS_TEXT` | `TEXT` | RW | Equipment Status | len `27` |
| `HTDEMAND` | `FLOAT` | RO | Heat Demand | `-999..999` |
| `CLDEMAND` | `FLOAT` | RO | Cool Demand | `-999..999` |

### Schedule, Smart Recovery, Away & Vacation

| Datapoint | Type | Access | Description | Range / Enum Values |
| --- | --- | --- | --- | --- |
| `SCHEDULE` | `ENUM` | RW | Follow Schedule ? | `0:No`, `1:Yes` |
| `SCHEDULS` | `RAW` | RW | Schedules | len `113` |
| `SCHEDOVR` | `FLOAT` | RW | Schedule Override Time | `1..10` |
| `SCHEDOVH` | `FLOAT` | RW | Sched.Overide Heat Timer | `0..65535` |
| `SCHEDOVC` | `FLOAT` | RW | Sched.Overide Cool Timer | `0..65535` |
| `SCHEDOVF` | `FLOAT` | RW | Sched.Overide Fan Timer | `0..65535` |
| `NEXTCLSP` | `FLOAT` | RO | Next Schedule Cool S.P. | `52..92` |
| `NEXTHTSP` | `FLOAT` | RO | Next Schedule Heat S.P. | `50..90` |
| `SMARTREC` | `ENUM` | RW | Smooth Arrival Enabled ? | `0:No`, `1:Yes` |
| `SRACTIVE` | `ENUM` | RO | Smart Recovery Active ? | `0:No`, `1:Yes` |
| `SRMINUTE` | `FLOAT` | RO | Smart Recovery Minutes | `0..65535` |
| `AWAYMODE` | `ENUM` | RW | Away Mode Enabled | `0:No`, `1:Yes` |
| `VACAENAB` | `ENUM` | RW | Vacation Schedule Enable | `0:No`, `1:Yes` |
| `VACSTATE` | `ENUM` | RW | Vacation Active | `0:No`, `1:Yes` |
| `VACA_NET` | `ENUM` | RW | Vacation Network Command | `0:Off`, `1:Timed`, `2:Permanent` |
| `VACANETB` | `ENUM` | RW | Vacation Broadcast | `0:No`, `1:Yes` |
| `VACA_FAN` | `ENUM` | RW | Vacation Fan Control | `0:Off`, `1:Low`, `2:Med.Lo`, `3:Medium`, `4:Med.Hi`, `5:High` |
| `COOLVACA` | `FLOAT` | RW | Vacation Cool Set Point | `52..92` |
| `HEATVACA` | `FLOAT` | RW | Vacation Heat Set Point | `50..90` |
| `VACASTIM` / `VACAETIM` | `FLOAT` | RW | Vacation Start / End Time (15-min slots) | `0..95` |
| `VACASDAY` / `VACAEDAY` | `FLOAT` | RW | Vacation Start / End Day | `1..31` |
| `VACASMON` / `VACAEMON` | `FLOAT` | RW | Vacation Start / End Month | `0..11` |
| `VACASYOC` / `VACAEYOC` | `FLOAT` | RW | Vacation Start / End Year | `17..99` |

### Humidity, Dehumidification & HRV/ERV Ventilation

| Datapoint | Type | Access | Description | Range / Enum Values |
| --- | --- | --- | --- | --- |
| `HUMDCNFG` | `ENUM` | RW | Enable Humidification ? | `0:No`, `1:Yes` |
| `HUMSMART` | `ENUM` | RW | Humidity Control | `0:Off`, `1:Low`, `2:Medium`, `3:High` |
| `HUMDCTRL` | `ENUM` | RW | Humidify During... | `0:Heat`, `1:Heat/Fan`, `2:Heat/Fan/Cool` |
| `HMFACTOR` | `FLOAT` | RW | Smart Control | `1..9` |
| `HUMDSETP` | `FLOAT` | RW | Humidify Set Point | `15..46` |
| `HUM_WFAN` | `ENUM` | RW | Humidify With Fan | `0:Off`, `1:Low`, `2:Med.Lo`, `3:Medium`, `4:Med.Hi`, `5:High` |
| `HUMD_CFM` | `FLOAT` | RW | Min CFM to Humidify: | `300..2000` |
| `HMTARGET` | `FLOAT` | RO | Humidification SP Target | `0..100` |
| `HUM_RELY` | `ENUM` | RW | Humidifier Relay | `0:Off`, `1:On` |
| `HUMDCONT` | `ENUM` | RW | Humidity Control: | `0:`, `1:Dehumidifying`, `2:Humidifying` |
| `DHUMENAB` | `ENUM` | RW | Dehum: Config Enable | `0:No`, `1:Yes` |
| `DHUMSETP` | `FLOAT` | RW | Dehum: Config Set Point | `40..60` |
| `DHUM_OCL` | `FLOAT` | RW | Dehum: Config Over-Cool | `0..5` |
| `DHUM_HYS` | `FLOAT` | RW | Dehum: Config Hysteresis | `1..5` |
| `DHUMFLAG` | `ENUM` | RW | Dehum: Active? | `0:No`, `1:Yes` |
| `DHUMSPOS` | `FLOAT` | RO | Dehumid. Cool offset | `-20..20` |
| `DH_DRAIN` | `FLOAT` | RW | Dehumidify Drain Time | `0..61` |
| `REHEATEN` | `ENUM` | RW | Reheat Dehumidification: | `0:No`, `1:Yes` |
| `HRVEXIST` | `ENUM` | RO | HRV/ERV Present?: | `0:Unknown`, `1:Yes`, `2:No` |
| `HRV__SET` | `ENUM` | RW | Ventilator Setting: | `0:Off`, `1:Smart`, `2:Low`, `3:High`, `4:15 Min/Hr Lo`, `5:15 Min/Hr Hi`, `6:30 Min/Hr Lo`, `7:30 Min/Hr Hi`, `8:45 Min/Hr Lo`, `9:45 Min/Hr Hi`, `10:Schedule` |
| `HRV_MODE` | `ENUM` | RW | HRV/ERV Mode: | `0:Off`, `1:Low`, `2:High` |
| `HRV_STAT` | `ENUM` | RW | HRV/ERV Status: | `0:Off`, `1:On`, `2:Alarm` |
| `HRVSCHED` | `RAW` | RW | Ventilator Schedule: | len `4` |

### Dual-Fuel, Heat Pump / ODU Status & Clamps

| Datapoint | Type | Access | Description | Range / Enum Values |
| --- | --- | --- | --- | --- |
| `HEATPUMP` | `ENUM` | RW | Heat Pump Installed ? | `0:No`, `1:Yes` |
| `CCHPEXST` | `ENUM` | RW | Cold-Climate HP Exists? | `0:No`, `1:Yes` |
| `ODU_CNFG` | `ENUM` | RW | Outside Unit Selection | `0:none`, `1:EcoNet`, `2:no-com` |
| `ODU_TYPE` | `FLOAT` | RO | ODU Type: | `3..5` |
| `ODU_SIZE` | `FLOAT` | RO | AC/HP Size | `2..5` |
| `ODUNCTYP` | `ENUM` | RW | ODU non-comm.type: | `4:AC`, `5:HP` |
| `ODUNCSTG` | `ENUM` | RW | ODU non-comm. stages | `1:1 stage`, `2:2 stage` |
| `ODUNCSIZ` | `FLOAT` | RW | AC/HP Size: non-comm. | `1.5..5` |
| `ODU_OATL` | `FLOAT` | RW | HP Locked Out Below | `-30..55` |
| `FURNOATL` | `FLOAT` | RW | Furnace Locked Out Above | `0..56` |
| `AUXHLDOF` | `FLOAT` | RW | Aux Heat Hold Off Time | `0..60` |
| `AUXHDTMR` | `FLOAT` | RW | Aux Heat Hold Off Timer | `0..65535` |
| `AUX_DEFR` | `ENUM` | RW | Aux Heat For Defrost: | `0:None`, `1:On`, `2:1 Stage`, `3:2 Stages` |
| `FURN_END` | `ENUM` | RW | End Heat Cycle w/Furnace | `0:No`, `1:Yes` |
| `REVVALVE` | `ENUM` | RW | Reversing Valve Logic: | `0:B Type`, `1:O Type` |
| `ODU_LOKD` | `ENUM` | RO | ODU Locked Out | `0:No`, `1:Yes` |
| `ODU_LOCK` | `ENUM` | RW | ODU Lockout Reason: | `0:No lock`, `1:OAT User`, `2:OAT Xtrem`, `3:No HP`, `4:STATHEAT`, `5:EHeat`, `6:U Input`, `7:Aux Input`, `8:Alarm`, `9:Not Supt.`, `10:DR Event`, `11:Furn Only` |
| `AIRSLOKD` | `ENUM` | RO | Air Source Locked Out | `0:No`, `1:Yes` |
| `AIR_LOCK` | `ENUM` | RW | ODU Lockout Reason: | `0:No lock`, `1:Aux Timer`, `2:OAT User`, `3:STATHEAT`, `4:Aux Input`, `5:Alarm`, `6:Min Comp`, `7:No Aux Ht`, `8:DR Event` |
| `LOCKTIMR` | `FLOAT` | RW | EcoNet ODU Lockout Timer | `0..65535` |
| `ODUQTSRT` | `ENUM` | RW | ODU Quiet Time Start | `0:Disabled`, `1:7:00 pm`, `2:7:30 pm`, `3:8:00 pm`, `4:8:30 pm`, `5:9:00 pm`, `6:9:30 pm`, `7:10:00 pm`, `8:10:30 pm`, `9:11:00 pm` |
| `ODUQTEND` | `ENUM` | RW | ODU Quiet Time End | `0:5:00 am`, `1:5:30 am`, `2:6:00 am`, `3:6:30 am`, `4:7:00 am`, `5:7:30 am`, `6:8:00 am`, `7:8:30 am`, `8:9:00 am` |
| `ODUQUIET` | `FLOAT` | RW | ODU Quiet Speed | `40..70` |
| `ODU_NABA` | `ENUM` | RW | ODU Noise Abatement | `0:No`, `1:Yes` |
| `MAXCLAMP` | `FLOAT` | RW | Max RPM | `0..8000` |
| `MAXCLMPH` | `FLOAT` | RW | Max Heating Capacity | `40..250` |
| `MAXCLMPC` | `FLOAT` | RW | Max Cooling Capacity | `40..250` |
| `CAPCLAMP` | `FLOAT` | RW | Capacity Clamp (Tons): | `1..5` |
| `ODAIRADJ` | `FLOAT` | RW | ODU Airflow Cool Adjust | `-5..4` |
| `ODAIHADJ` | `FLOAT` | RW | ODU Airflow Heat Adjust: | `-5..4` |
| `ISCSPEED` | `FLOAT` | RW | Compressor Running Speed | `0..8000` |
| `INVSPEED` | `FLOAT` | RO | Comp. Internal Speed Cmd | `0..9999` |
| `MIN__RPM` | `FLOAT` | RW | Comp.Min.Operating Speed | `0..9999` |
| `MAX__RPM` | `FLOAT` | RO | Comp.Max.Operating Speed | `0..9999` |
| `ODUCHCAP` | `FLOAT` | RO | Heat Capacity Current | `0..100` |
| `ODUCCCAP` | `FLOAT` | RO | Cool Capacity Current | `0..100` |
| `VSODUCAP` | `FLOAT` | RW | VSODU Capacity Delivered | `0..200` |
| `ODU_DEFR` | `FLOAT` | RW | Defrost Active | `0..255` |
| `DEFTERMT` | `FLOAT` | RW | Defrost Terminate Temp: | `40..80` |
| `OILRCIRC` | `ENUM` | RW | ODU Oil Recirc? | `0:No`, `1:Yes` |
| `OIL_CIRC` | `ENUM` | RW | Oil Circulation? | `0:No`, `1:Yes` |
| `MISMATCH` | `ENUM` | RO | AH/ODU Mismatch | `0:No`, `1:Yes` |
| `REFGTYPE` | `ENUM` | RW | ODU Refrigerant Type | `0:R410a`, `1:R454b` |
| `ODU_TEMP` | `FLOAT` | RW | ODU - Outside Air Temp | `-40..250` |
| `ODU_COIL` | `FLOAT` | RO | ODU - Coil Temperature | `-40..250` |
| `TEMP_CPT` | `FLOAT` | RW | Compressor Temperature | `-40..250` |
| `TEMP_EVP` | `FLOAT` | RW | Evap.Line Temperature | `-40..250` |
| `TEMP_OST` | `FLOAT` | RW | Suction Line Temp. | `-40..250` |
| `TEMP_SST` | `FLOAT` | RW | Saturated Suction Temp. | `-40..250` |
| `TEMP_SLT` | `FLOAT` | RW | Saturated Liquid Temp. | `-40..250` |
| `TEMP_OLT` | `FLOAT` | RW | Liquid Line Temp. | `-40..250` |
| `PRES_SUC` | `FLOAT` | RW | Suction Pressure | `0..400` |
| `PRES_LIQ` | `FLOAT` | RW | Liquid Pressure | `0..800` |
| `EXACTUAL` | `FLOAT` | RW | EXV Current Position | `0..100` |
| `EXVSUPER` | `FLOAT` | RW | Superheat Calculation | `-100..100` |
| `EXVOSHSP` | `FLOAT` | RO | ODU Superheat Setpoint: | `6..12` |
| `EXVSHOFF` | `ENUM` | RW | EXV Superheat Offset | `-2:-2`, `-1:-1`, `0:0`, `1:1`, `2:2`, `3:3`, `4:4` |
| `SUB_COOL` | `FLOAT` | RO | Subcooling Calculation | `-100..100` |
| `ISACINPV` | `FLOAT` | RW | AC Input Voltage | `0..2000` |
| `ISACINPC` | `FLOAT` | RO | AC Input Current | `0..2000` |
| `IS_COMPC` | `FLOAT` | RO | Compressor Current | `0..2000` |
| `ODU_POWR` | `FLOAT` | RW | ODU Instant. Power | `0..65535` |
| `ODU__KWH` | `FLOAT` | RO | ODU Lifetime KWH Used | `0..4.29497e+09` |
| `ODULHS1C`–`ODULCS2C` | `FLOAT` | RW | Lifetime Lo/Hi Heat & Cool Cycles (4 counters) | `0..4.29497e+09` |
| `ODULHS1H`–`ODULCS2H` | `FLOAT` | RW | Lifetime Lo/Hi Heat & Cool Hours (4 counters) | `0..4.29497e+09` |
| `OCOMMAND` | `FLOAT` | RO | ODU Command Bytes | `0..4.29497e+09` |
| `ODUSWVER` | `TEXT` | RW | ODU Software Version | len `16` |
| `ODU_SERN` | `TEXT` | RW | ODU Serial Number: | len `33` |
| `ODUADDRS` | `FLOAT` | RO | Econet ODU Address | `0..4.29497e+09` |
| `ODU_CRIT` | `FLOAT` | RO | Critical Fault | `0..255` |
| `ODU_MINR` | `FLOAT` | RO | Minor Fault | `0..255` |
| `ODF_CRIT` | `TEXT` | RO | ODU Fault - Critical | len `28` |
| `ODF_MINR` | `TEXT` | RO | ODU Fault - Minor | len `28` |
| `ODUALARM` | `TEXT` | RW | ODU Alarm 1 | len `48` |

### Furnace & Air Handler Mirrors (on `0x380`)

| Datapoint | Type | Access | Description | Range / Enum Values |
| --- | --- | --- | --- | --- |
| `HFURNACE` | `ENUM` | RW | Honeywell Furnace Attach | `0:No`, `1:Yes` |
| `AIRHANDL` | `ENUM` | RW | Rheem Air Handler Attach | `0:No`, `1:Yes` |
| `TWINFURN` | `ENUM` | RO | Twinned Furnace Exists | `0:No`, `1:Yes` |
| `AHYDRONC` | `ENUM` | RW | Hydronic Heat Installed? | `0:No`, `1:Yes` |
| `FURNTYPE` | `ENUM` | RW | Furnace Type | `0:2-Stg HW`, `1:Mod HW`, `2:1-Stg Rheem`, `3:2-Stg Rheem` |
| `GAS_TYPE` | `ENUM` | RW | Fuel Type | `0:Natural Gas`, `1:Propane` |
| `ELEVATIN` | `ENUM` | RW | Elevation (feet) | `0:US, CN 0-2000`, `1:US 2001-3000`, `2:CN 2001-4500`, `3:US 3001-4000`, `4:US 4001-5000`, `5:US 5001-6000`, `6:US 6001-7000`, `7:US 7001-8000`, `8:US 8001-9000`, `9:US >9001` |
| `FURNLOCA` | `ENUM` | RW | Country | `0:United States`, `1:Canada` |
| `FURNCLMP` | `FLOAT` | RW | Max. Furnace Capacity: | `40..100` |
| `FAIRFLOW` | `ENUM` | RW | Heating Airflow Select | `0:Comfort`, `1:Efficiency` |
| `FAIRHADJ` | `ENUM` | RW | Hi Heat Airflow Adjust | `0:Lowest Airflow`, `1:Lower Airflow`, `2:None`, `3:Higher Airflow`, `4:Highest Airflow` |
| `FAIRLADJ` | `ENUM` | RW | Lo Heat Airflow Adjust | `0:Lowest Airflow`, `1:Lower Airflow`, `2:None`, `3:Higher Airflow`, `4:Highest Airflow` |
| `FURNGFAN` | `ENUM` | RW | G Input Fan Control | `0:Off`, `1:Low`, `2:Medium Lo`, `3:Medium`, `4:Medium Hi`, `5:High` |
| `FURNBLOD` | `ENUM_NUM` | RW | Furnace Blower Off Delay (s) | `90..180` (step `30`) |
| `FDORIENT` | `ENUM` | RW | LED Display Orientation | `0:Upflow`, `1:Downflow` |
| `F_ACTCFM` | `FLOAT` | RW | Furn/Airh Actual CFM | `0..2500` |
| `F_ACTRPM` | `FLOAT` | RW | Furnace: Current RPM | `0..2500` |
| `F_CMDCFM` | `FLOAT` | RW | Furn/Airh Commanded CFM | `0..2500` |
| `F_HT_ACT` | `FLOAT` | RO | Furnace: Heating Actual | `0..100` |
| `F_HT_CMD` | `FLOAT` | RW | Furnace: Heating Command | `0..100` |
| `F_CL_CMD` | `FLOAT` | RW | Furnace: Cooling Command | `0..2` |
| `F_MINCFM` | `FLOAT` | RW | Furnace: Minimum CFM | `0..2500` |
| `F_MAXCFM` | `FLOAT` | RW | Furnace: Maximum CFM | `0..2500` |
| `FURNSTMP` | `FLOAT` | RW | Furnace: Supply Air Temp | `-40..200` |
| `FURNRTMP` | `FLOAT` | RW | Furnace: Return Air Temp | `-40..200` |
| `FURNTEMP` | `FLOAT` | RW | Furnace:Outside Air Temp | `-40..200` |
| `FURNHBTU` | `FLOAT` | RO | Furnace: High Stage BTUs | `0..200000` |
| `FURNLBTU` | `FLOAT` | RO | Furnace: Low Stage BTUs | `0..200000` |
| `FURNAFUE` | `FLOAT` | RO | Furnace: AFUE | `0..200000` |
| `BLWRWATT` | `FLOAT` | RW | Furnace Blower Watts | `0..2000` |
| `FLAMESNS` | `FLOAT` | RW | Furnace Flame Sensor | `0..2000` |
| `FLAMEPRS` | `ENUM` | RW | Flame Status Detected? | `0:No`, `1:Yes` |
| `STRENGTH` | `ENUM` | RW | Flame Strength | `0:Error`, `1:Strong`, `2:Medium`, `3:Weak`, `4:Very Weak`, `5:Off` |
| `GASSTATE` | `TEXT` | RW | Gas Control State | len `24` |
| `INDSTATE` | `ENUM` | RW | Inducer Motor State | `0:Off`, `1:Lo Speed`, `2:Hi Speed` |
| `INDUCELP` | `ENUM` | RW | INDUCELP Discrete Input | `0:Open`, `1:Closed` |
| `INDUCEHP` | `ENUM` | RW | INDUCEHP Discrete Input | `0:Open`, `1:Closed` |
| `STG1DRIV` | `ENUM` | RW | Stg.1 Valve Drive Contrl | `0:No`, `1:Yes` |
| `STG2DRIV` | `ENUM` | RW | Stg.2 Valve Drive Contrl | `0:No`, `1:Yes` |
| `ROLL_OUT` | `ENUM` | RW | ROLL_OUT Discrete Input | `0:Closed`, `1:Open` |
| `HTEXOTMP` | `ENUM` | RW | HTEXOTMP Discrete Input | `0:Closed`, `1:Open` |
| `FPRES_SW` | `FLOAT` | RW | Furnace Pressure Switchs | `0..255` |
| `HW_G_FAN` | `ENUM` | RW | Furnace: G Input [fan] | `0:Off`, `1:On` |
| `HW_AUX_1` | `ENUM` | RW | Furnace: Aux Input #1 | `0:Off`, `1:On` |
| `HW_AUX_2` | `ENUM` | RW | Furnace: Aux Input #2 | `0:Off`, `1:On` |
| `FURNMODN` | `TEXT` | RW | Furnace Model Number: | len `24` |
| `FURNSERN` | `TEXT` | RW | Furnace Serial Number: | len `24` |
| `FRNVERSN` | `TEXT` | RO | Furnace Software Version | len `16` |
| `FURNAL01` | `TEXT` | RW | Current Furnace Alarm 1 | len `48` |
| `FURNAL02` | `TEXT` | RW | Current Furnace Alarm 2 | len `48` |
| `ELECHEAT` | `ENUM` | RW | Electric Heat Installed? | `0:No`, `1:Yes` |
| `ELECCNFG` | `ENUM` | RW | Electric Heat Configured | `0:No`, `1:Yes` |
| `ELECSIZE` | `ENUM` | RW | Electric Heater Size | `0:None`, `1:3 KW`, `2:5 KW`, `3:8 KW`, `4:10 KW`, `5:15 KW`, `6:18 KW`, `7:20 KW`, `8:25 KW` |
| `ELEC__KW` | `FLOAT` | RW | Elec. Htr Size (KW) | `0..30` |
| `EHSELECT` | `ENUM` | RW | Elec.Heat Airflow Select | `0:Airflow 1`, `1:Airflow 2`, `2:Airflow 3`, `3:Airflow 4` |
| `EHEATCMD` | `ENUM` | RO | AHU: Elec.Heat Command | `0:Off`, `1:Low`, `2:High`, `3:Mid` |
| `EHEATCOM` | `ENUM` | RO | AHU: Elec.Ht Communicatd | `0:Off`, `1:Low`, `2:High`, `3:Mid` |
| `AIRHSTAT` | `RAW` | RO | AHU: Status Byte Stream | len `151` |
| `AIRH_CMD` | `RAW` | RO | AHU: Command Byte Stream | len `11` |
| `AIRH_FAN` | `ENUM` | RW | AHU: Fan Control | `0:Off`, `1:Low`, `2:High` |
| `AECMMOTR` | `ENUM` | RO | AHU: ECM Installed ? | `0:No`, `1:Yes` |
| `AEXVENAB` | `ENUM` | RO | AHU: EXV Enabled ? | `0:No`, `1:Yes` |
| `ECCURCFM` | `FLOAT` | RO | AHU: ECM Current CFM | `0..2500` |
| `ECM_CCFM` | `FLOAT` | RO | AHU: ECM Commanded CFM | `0..2500` |
| `ECM_RRPM` | `FLOAT` | RW | AHU: Current Running RPM | `0..2500` |
| `ECM_WATT` | `FLOAT` | RW | ECM Motor Watt Calc. | `0..5000` |
| `CUT_BACK` | `ENUM` | RO | AHU: ECM in Cut Back ? | `0:No`, `1:Yes` |
| `TEMP_LAT` | `FLOAT` | RO | AHU: Supply Air Temp | `-40..200` |
| `TEMP_RAT` | `FLOAT` | RO | AHU: Return Air Temp | `-40..200` |
| `TEMP_WIT` | `FLOAT` | RO | AHU: Water Inlet Temp | `-40..200` |
| `EXACTUAA` | `FLOAT` | RO | EXV Current Position | `0..100` |
| `EXVSUPEA` | `FLOAT` | RO | EXV Current Superheat | `-100..100` |
| `PRES_SUA` | `FLOAT` | RO | Suction Pressure | `0..400` |
| `TEMP_SSA` | `FLOAT` | RO | Saturated Suction Temp | `-40..250` |
| `TEMP_OSA` | `FLOAT` | RO | Suction Line Temp | `-40..250` |
| `EXVISHSP` | `FLOAT` | RO | IDU Superheat Setpoint: | `6..12` |
| `STATIC_P` | `FLOAT` | RW | Static Pressure | `0..20` |
| `AHUSWVER` | `TEXT` | RO | AHU: SW Version Number | len `16` |
| `AH_SERN` | `TEXT` | RW | AHU Serial Number: | len `33` |

### Zoning (Zones 1–6)

| Datapoint | Type | Access | Description | Range / Enum Values |
| --- | --- | --- | --- | --- |
| `ZONEENAB` | `ENUM` | RW | Zoning Enabled ? | `0:No`, `1:Yes` |
| `ZONE_NUM` | `FLOAT` | RW | Number Of Zones | `0..6` |
| `ZONE_ALL` | `ENUM` | RW | All Zones Follow Zone 1? | `0:No`, `1:Yes` |
| `ZSCHEDUL` | `ENUM` | RW | Zone Schedules Aligned? | `0:No`, `1:Yes` |
| `BYPASS2Z` | `ENUM` | RW | Bypass Damper Installed? | `0:No`, `1:Yes` |
| `Z_BYPASS` | `ENUM` | RW | Zoning Bypass Damper? | `0:No`, `1:Yes` |
| `ZHUM_AVG` | `ENUM` | RW | Humidity Sensor to Use | `0:Zone 1`, `1:Average All Zones`, `2:Zone 2`, `3:Zone 3`, `4:Zone 4`, `5:Zone 5`, `6:Zone 6` |
| `ZOVRCOND` | `FLOAT` | RW | Over-Conditioning | `0..11` |
| `BYP__LIM` | `FLOAT` | RO | Bypass Temp Limit | `100..160` |
| `ZON1ENAB`–`ZON6ENAB` | `ENUM` | RW | Zone 1–6 Enabled? | `0:No`, `1:Yes` |
| `Z1__NAME`–`Z6__NAME` | `TEXT` | RW | Zone 1–6 Name Text | len `17` |
| `ZON1_SPT`–`ZON6_SPT` | `FLOAT` | RO | Zone 1–6 Space Temperature | `-200..200` |
| `ZON1HUMD`–`ZON6HUMD` | `FLOAT` | RO | Zone 1–6 Humidity | `-200..200` |
| `ZON1COOL`–`ZON6COOL` | `FLOAT` | RO | Zone 1–6 Cool Set Point | `-200..200` |
| `ZON1HEAT`–`ZON6HEAT` | `FLOAT` | RO | Zone 1–6 Heat Set Point | `-200..200` |
| `ZONE1POS`–`ZONE6POS` | `FLOAT` | RO | Zone 1–6 Damper Position | `0..255` |
| `ZONE1CMD`–`ZONE6CMD` | `FLOAT` | RW | Zone 1–6 Damper Command | `0..255` |
| `ZALL_CMD` | `FLOAT` | RW | All Zones Damper Cmnd | `0..255` |
| `ZONE1CFM`–`ZONE6CFM` | `FLOAT` | RO | Zone 1–6 Airflow (CFM) | `0..2000` |
| `Z1CFMDSP`–`Z6CFMDSP` | `FLOAT` | RO | Zone 1–6 CFM for Display | `0..3000` |
| `Z1DEMAND`–`Z6DEMAND` | `FLOAT` | RO | Zone 1–6 Demand | `-10..10` |
| `Z1_NOISE`–`Z6_NOISE` | `ENUM` | RW | Zone 1–6 Airflow Setting | `0:Unlimited`, `1:High`, `2:Medium-High`, `3:Medium`, `4:Medium-Low`, `5:Low` |
| `Z1CFMLIM`–`Z6CFMLIM` | `FLOAT` | RW | Zone 1–6 CFM Limit | `150..2000` |
| `ZONE1TMP`–`ZONE6TMP` | `FLOAT` | RW | Zone 1–6 Damper Board Temperature | `0..255` |
| `ZONE1_SP`–`ZONE6_SP` | `FLOAT` | RW | Zone 1–6 Static Pressure | `0..2` |
| `ZONE1MOD` / `ZONE2MOD` | `TEXT` | RO | Zone Controller 1 / 2 Model Number | len `24` |
| `ZONE1_SN` / `ZONE2_SN` | `TEXT` | RO | Zone Controller 1 / 2 Serial Number | len `24` |
| `ZONE1_SW` / `ZONE2_SW` | `TEXT` | RO | Zone Controller 1 / 2 SW Version | len `16` |
| `DUCTASES` | `ENUM` | RW | Duct Assessment State | `0:Wait`, `1:Starting`, `2:Opening zones`, `3:Zone 1`, `4:Zone 2`, `5:Zone 3`, `6:Zone 4`, `7:Zone 5`, `8:Zone 6`, `9:Closing zones`, `10:Finished`, `11:Standby` |
| `DUCTAOFF` | `ENUM` | RW | Zone Measurement? | `0:Weekly`, `1:Monthly`, `2:2 Months`, `3:3 Months`, `4:Never` |
| `ZONETEST` | `ENUM` | RW | Zoning System Test | `0:Off`, `1:Duct Measurement`, `2:Linearize Dampers`, `3:Zone Airflow`, `4:Zone Damper Test` |

### Energy, Demand Response & Maintenance Reminders

| Datapoint | Type | Access | Description | Range / Enum Values |
| --- | --- | --- | --- | --- |
| `INDOORKW` | `FLOAT` | RW | Indoor Unit Power Used | `0..4.29497e+09` |
| `GAS_USED` | `FLOAT` | RW | Lifetime Gas Used   FT^3 | `0..4.29497e+09` |
| `GAS_RATE` | `FLOAT` | RW | Gas Rate (BTU/Cubic Ft.) | `800..1300` |
| `KWH_LIFE` | `FLOAT` | RW | Lifetime Power Used KWH | `0..4.29497e+09` |
| `KWH_DALY` | `RAW` | RW | KWH Used Daily | len `62` |
| `GAS_DALY` | `RAW` | RW | Gas Used Daily | len `62` |
| `REHEATKW` | `FLOAT` | RW | Reheat Energy Accum. | `0..99999` |
| `ENERGYSC` | `ENUM` | RW | Energy Screens Active? | `0:No`, `1:Yes` |
| `TOTALPWR` | `FLOAT` | RW | DR Total Inst. Power | `0..65535` |
| `DR_ODUIP` | `FLOAT` | RW | DR ODU Inst. Power | `0..65535` |
| `UTIL_CFG` | `ENUM` | RW | Utility Input Enabled? | `0:No`, `1:Yes` |
| `U__INPUT` | `ENUM` | RW | Util Input Currently On? | `0:No`, `1:Yes` |
| `DR_EVENT` | `ENUM` | RW | Demand Response Event | `0:None`, `1:ODU Off`, `2:Fuel Pri.`, `3:Event 3`, `4:Event 4`, `5:Event 5`, `6:Event 6`, `7:Event 7`, `8:Event 8`, `9:Event 9` |
| `DR_ORIDE` | `ENUM` | RW | Demand Response Override | `0:None`, `1:Time`, `2:Temp`, `3:User`, `4:Utility`, `5:not used`, `6:not used` |
| `DR_OPRST` | `ENUM` | RW | Demand Response Op State | `0:Off`, `1:On Norm`, `2:On Curt`, `3:On Heigh`, `4:Off Curt`, `5:Comm Err`, `6:Off Heig`, `7:NA`, `8:NA`, `9:NA`, `10:NA`, `11:Off Opt`, `12:On Opt` |
| `DR_CLAMP` | `FLOAT` | RW | ODU Demand Rsponse Clamp | `40..100` |
| `DR_TOFFS` | `FLOAT` | RW | Max. DR Temp. Offset: | `0..20` |
| `DR_CYCON` | `FLOAT` | RW | DR Cycle On Time | `0..255` |
| `DR_CYCOF` | `FLOAT` | RW | DR Cycle Off Time | `5..255` |
| `DRELAPSD` | `FLOAT` | RW | DR Event Elapsed Time | `0..65535` |
| `FILTUSED` | `FLOAT` | RW | Filter Percentage Used | `0..100` |
| `FILTTYPE` | `ENUM` | RW | Filter Type | `0:Media`, `1:EAC`, `2:EAC w/Media` |
| `FILT_CHK` | `ENUM` | RW | Force Filter Check | `0:No`, `1:Yes` |
| `FILT_CFM` | `FLOAT` | RW | Filter Check CFM | `0..2200` |
| `FILTHOUR` | `FLOAT` | RW | Filter Check Hour | `0..23` |
| `R_AIRFLT`, `R_HUMPAD`, `R_UVLITE`, `R_SERCAL` | `FLOAT` | RW | Reminder intervals (months): Air Filter (`1..18`), Hum Pad (`1..24`), UV (`1..48`), Service (`1..36`) |  |
| `REAIRFLT`, `REHUMPAD`, `REUVLITE`, `RESERCAL` | `ENUM` | RW | Reminder alert enables (Air Filter, Hum Pad, UV Lights, Service Call) | `0:disabled`, `1:enabled` |
| `RRAIRFLT`, `RRHUMPAD`, `RRUVLITE`, `RRSERCAL` | `FLOAT` | RW | Reminder remaining timer blocks | `0..65535` |

### A2L Refrigerant Leak Detection, Motion & IAQ (`ZMOD`)

| Datapoint | Type | Access | Description | Range / Enum Values |
| --- | --- | --- | --- | --- |
| `ENABLEAK` | `ENUM` | RW | Enable Ref. Leak Detect? | `0:No`, `1:Yes` |
| `REFRIGLK` | `ENUM` | RW | Refrig. Leak Detected | `0:No`, `1:Yes` |
| `A2L_SENS` | `RAW` | RO | A2L Sensors Present | len `4` |
| `A2LSWVER` | `TEXT` | RW | A2L Sensor SW Version | len `24` |
| `POSTLEAK` | `FLOAT` | RW | A2L Post Leak Timer | `0..65535` |
| `LEAK_CNT` | `FLOAT` | RW | Leak Detection Count | `0..255` |
| `A2LFTCTR` | `FLOAT` | RW | A2L Fault Counter | `0..65535` |
| `A2L_RFG1`–`A2L_RFG4` | `ENUM` | RW | A2L Sensor 1–4 Refrigerant Detected? | `0:No`, `1:Yes` |
| `A2L_VAL1`–`A2L_VAL4` | `FLOAT` | RW | A2L Sensor 1–4 Value | `0..65535` |
| `A2L_FLT1`–`A2L_FLT4` | `ENUM` | RW | A2L Sensor 1–4 Fault? | `0:No`, `1:Yes` |
| `MOT_ENAB` | `ENUM` | RO | Proximity Sensing? | `0:No`, `1:Yes` |
| `MOTION` | `ENUM` | RW | Motion Detected | `0:No`, `1:Yes` |
| `MOT_DATA` | `FLOAT` | RO | Motion Sensor Data | `0..99999` |
| `MOT_TEMP` | `FLOAT` | RO | Motion Sensor Temp Data | `0..999` |
| `ZMODECO2` | `FLOAT` | RO | ZMOD Calc Est. CO2 | `0..4.29497e+09` |
| `ZMODTVOC` | `FLOAT` | RO | ZMOD Calc TVOC value | `0..4.29497e+09` |
| `ZMOD_IAQ` | `FLOAT` | RW | ZMOD Calc IAQ Index | `0..4.29497e+09` |
| `ZMODSIAQ` | `TEXT` | RO | ZMOD IAQ Description | len `79` |
| `ZMODCSST` | `ENUM` | RW | ZMOD Odor Control Signal | `0:Off`, `1:On` |

### Display, UI, Wi-Fi Proxy, RTC, Alarms & System

| Datapoint | Type | Access | Description | Range / Enum Values |
| --- | --- | --- | --- | --- |
| `SCRNLOCK` | `ENUM` | RW | Screen Lock ? | `0:No`, `1:Yes` |
| `DISPUNIT` | `ENUM` | RW | Temperature Display | `0:Fahrenheit`, `1:Celsius` |
| `ALRMBEEP` | `ENUM` | RW | Alarm Beep Enable ? | `0:No`, `1:Yes` |
| `BL__ENAB` | `ENUM` | RW | Backlight Enabled? | `0:No`, `1:Yes` |
| `LCD_ENAB` | `ENUM` | RW | LCD Backlight Enable | `0:No`, `1:Yes` |
| `LCDLOPWM` | `FLOAT` | RW | LCD Backlight Intensity | `0..100` |
| `LCD__PWM` | `FLOAT` | RW | LCD Backlight Intensity | `0..100` |
| `BACKGRND` | `ENUM` | RW | Background Theme Color | `0:default`, `1:color02`, `2:color03`, `3:color04`, `4:color05`, `5:color06`, `6:color07`, `7:color08`, `8:color09`, `9:color10`, `10:color11`, `11:color12` |
| `RGBRBACK`, `RGBGBACK`, `RGBBBACK` | `FLOAT` | RW | RGB Background Color (Red, Green, Blue) | `0..255` |
| `WEATHER` | `ENUM` | RW | Weather Icon Select | `0:Partly_Sunny`, `1:Sunny`, `2:Cloudy`, `3:Freezing_Rain`, `4:Raining`, `5:Snowing`, `6:Thunderstorm`, `7:Windy`, `8:Clear_Night`, `9:Cloudy_Night`, `10:Light Rain`, `11:Fog`, `12:Smoke`, `13:Frost` |
| `WEATH_BS` | `RAW` | RO | Weather Byte Stream | len `58` |
| `BRAND` | `ENUM` | RW | Thermostat Brand | `0:EcoNet`, `1:Rheem`, `2:Ruud`, `3:Friedrich` |
| `CI_COMPN`, `CI__NAME`, `CI_PHONE`, `CI_EMAIL`, `CI_URL` | `TEXT` | RW | Contractor Contact Info (Company, Name, Phone, Email, URL) | len `32` |
| `STOPWIFI` | `ENUM` | RW | Stop WIFI functionality | `0:No`, `1:Yes` |
| `WLSTATUS` | `TEXT` | RO | WiFi Network Status | len `24` |
| `WIFIWLAN` | `FLOAT` | RW | WiFi WLANSTAT | `0..255` |
| `WIFIRSET` | `ENUM` | RW | Force a WIFI Reset | `0:No`, `1:Yes` |
| `PROVISIN` | `ENUM` | RW | Command wifi to provisin | `0:No`, `1:Yes` |
| `DEFAULTW` | `ENUM` | RW | Restore WIFI defaults | `0:No`, `1:Yes` |
| `WF_VERSN` | `TEXT` | RO | WiFi Software Version: | len `16` |
| `AWMACADR` | `TEXT` | RO | WiFi MAC Address | len `18` |
| `ANTENNA` | `ENUM` | RW | Antenna Type Selection | `0:Internal`, `1:External`, `2:Auto`, `3:Failed` |
| `CANTENNA` | `FLOAT` | RO | Current WiFi Antenna Cfg | `0..65535` |
| `SWUPDATE` | `ENUM` | RW | Software Update Avail. | `0:No`, `1:Yes` |
| `SWUPCNFM` | `ENUM` | RW | Software Update Confirm | `0:No`, `1:Yes` |
| `IRTCYEAR`–`IRTCSECS` | `FLOAT` | RW | Internal RTC Year, Month, Day, Hour, Minute, Second (`IRTCYEAR`, `IRTCMONT`, `IRTCDAYS`, `IRTCHOUR`, `IRTCMINS`, `IRTCSECS`) |  |
| `DST_ENAB` | `ENUM` | RW | Daylight Savings Enable | `0:No`, `1:Yes` |
| `ALRMALRT` | `FLOAT` | RO | Current Alarms & Alerts | `0..65535` |
| `ALARMS` | `FLOAT` | RO | Current Alarms Count | `0..65535` |
| `ALERTS` | `FLOAT` | RO | Current Alerts Count | `0..65535` |
| `ALRESET` | `ENUM` | RW | Current Alarms Clear? | `0:No`, `1:Yes` |
| `ALHISCLR` | `ENUM` | RW | Alarm History Clear? | `0:No`, `1:Yes` |
| `ALARM_01`–`ALARM_20` | `TEXT` | RO | Active Alarms (20 slots) | len `48` |
| `ALARMH01`–`ALARMH25` | `TEXT` | RO | Alarm History (25 slots) | len `66` |
| `SW_VERSN` | `TEXT` | RO | Software Version Number: | len `16` |
| `SWVEROLD` | `TEXT` | RW | Previous Software Ver. | len `17` |
| `PRODMODN` | `TEXT` | RW | Product Model Number: | len `32` |
| `PRODSERN` | `TEXT` | RW | Product Serial Number: | len `32` |
| `PRODLOCA` | `TEXT` | RW | Product Location: | len `32` |
| `PRODDESC` | `TEXT` | RW | Product Description: | len `32` |
| `ECOSYSTM` | `RAW` | RO | Econet System Addresses | len `32` |
| `SYSTEMID` | `RAW` | RO | System ID List | len `128` |
| `SECCOUNT` | `FLOAT` | RO | Seconds since last reset | `0..4.29497e+09` |
| `POINTNUM` | `FLOAT` | RO | Point Directory Size | `0..65535` |
| `ALARMNUM` | `FLOAT` | RO | Alarm Directory Size | `0..65535` |
| `RESET_PU` | `ENUM` | RW | Power Up Reset Reason | `0:IWDTRF`, `1:WDTRF`, `2:SWRF`, `3:PORF`, `4:LVD0RF`, `5:LVD1RF`, `6:LVD2RF`, `7:PIN` |
| `RESETDEV` | `ENUM` | RW | Reset Microcontroller? | `0:No`, `1:Yes` |
| `DEFAULTS` | `ENUM` | RW | Restore program defaults | `0:No`, `1:Yes` |
| `SHUTDOWN` | `ENUM` | RW | Shut down communications | `0:No`, `1:Yes` |
| `DEBUG` | `ENUM` | RW | Access to low level data | `0:No`, `1:Yes` |

### Remote-Device Objects Polled by the Thermostat

In addition to its own 1,152-object table, `AC-RHUI-03-03-09.bin` contains packed 8-byte poll tables (`0xffef0a30`–`0xffef1050`) referencing objects on other EcoNet bus devices that are not part of `0x380`'s own descriptor table:

| Target Device | Objects Polled by Thermostat |
| --- | --- |
| Outdoor Unit / Heat Pump (`0x400`) | `TEMP_OAT`, `ODURCS1H`, `ODURCS2H`, `ODURHS1H`, `ODURHS2H`, `ODURCS1C`, `ODURCS2C`, `ODURHS1C`, `ODURHS2C`, `ODURDEFC`, `ODULDEFC`, `ODU_DAYS`, `CMP_HRPM`, `CMP_CRPM`, `MAX_RPMC`, `MAX_RPMH`, `HEATLRPM`, `COOLLRPM`, `LOPRESLQ`, `CTTANDEM`, `PRGMBCRC` |
| Air Handler / Furnace (`0x3c0` / `0x240`) | `TEMPSUCT`, `EXV_SHSP`, `EXV_CNFG`, `ELECDCFM`, `RESIPACK` |
| Zone Controllers (`0x381`–`0x385`) | `ZN_NOISE`, `ZNCFMLIM` *(plus mirrored `COOL_SET`, `HEAT_SET`, `SPT`, `RELH7005`, `STAT_FAN`, `STATNFAN`, `PRODLOCA`, `SCHEDULE`, `ZOVRCOND`, `CAP_ADDR`)* |
| Wi-Fi Module (`0x340`) | `AW_SWVER`, `WFSIGNAL`, `WLANSTAT`, `WF_SSID`, `WFIPADDR`, `WFGTWYAD`, `WFNETMSK`, `UAP_SSID` |
| Water Heater (`0x1280`) | `WHTRSETP`, `WHTRCNFG`, `WHTRMODE` |

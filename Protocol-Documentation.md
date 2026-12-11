# EcoNet Protocol Documentation

This document describes the Rheem EcoNet RS-485 wire protocol, frame structure, command classes, data types, and internal object descriptors as verified by reverse-engineering Rheem Wi-Fi module firmware (`RH-WIFI-05-00-15.bin`) and EcoNet Smart Thermostat firmware (`AC-RHUI-03-01-38.bin`, `AC-RHUI-03-03-09.bin`).

## Message Structure

Every EcoNet message consists of a **14-byte Header**, a variable-length **Payload (`N` bytes)**, and a **2-byte CRC-16 Footer**.

### Frame Layout

| Offset | Field | Length | Description |
| :--- | :--- | :--- | :--- |
| `0–3` | **Destination Address** | 4 bytes | 31-bit big-endian Device ID with MSB (`0x80` in byte `0`) always set on the wire |
| `4` | **Destination Bus ID** | 1 byte | Target `SCI0_BUS` number (`0x00` matches any bus; `0xF1` matches broadcasts) |
| `5–8` | **Source Address** | 4 bytes | 31-bit big-endian Device ID with MSB (`0x80` in byte `5`) always set on the wire |
| `9` | **Source Bus ID** | 1 byte | Sender's `SCI0_BUS` number (normally `0x00`) |
| `10` | **Data Length (`N`)** | 1 byte | Payload length in bytes (`0..240`; total firmware RX/TX buffer is 256 bytes, `14 + N + 2 ≤ 256`; Class 2 responses cap `N ≤ 238`) |
| `11` | **Reserved / Length Hi** | 1 byte | Must be `0x00`; firmware UART RX immediately aborts and resets the frame if byte `11` is non-zero |
| `12` | **Packet Count / Flags** | 1 byte | `0x00` for normal frames; holds `device_count` (`1..40`) in Class 9 System Device List Read ACKs and Write Broadcasts |
| `13` | **Command** | 1 byte | Operation code (`0x06`, `0x15`, `0x1E`, `0x1F`, `0x20–0x22`) |
| `14..14+N-1` | **Payload** | `N` bytes | Command-specific data |
| `14+N..15+N` | **CRC** | 2 bytes | CRC-16/ARC over bytes `0..13+N`, transmitted **Little Endian** (`crc_lo`, `crc_hi`) |

### Addressing

Addresses are 31-bit big-endian integers on the wire with bit 31 forced to `1` (`tx[0] |= 0x80`, `tx[5] |= 0x80`). On reception, firmware masks bit 31 off (`b[0] & 0x7F`, `b[5] & 0x7F`).

- **System Broadcast:** `0x0000F1` (`241`) — accepted by all devices when `b[4]` is `0x00`, `0xF1`, or matches the receiver's `SCI0_BUS`.
- **Group / Secondary Broadcast:** `0x0000F2` (`242`) — accepted when `b[4]` is `0x00`, `0xF1`, or matches `SCI0_BUS`.
- **Unicast Device Classes:** Device types are assigned 64-address (`0x40`) blocks, offset by `INSTANCE - 1` (`INSTANCE` in `1..64`):

| Base Address | Device Type |
| :--- | :--- |
| `0x0040` | Bootloader |
| `0x01C0` | Furnace / Gas Control |
| `0x0340` | Wi-Fi Module (`0x33F + INSTANCE`) |
| `0x0380`–`0x0385` | Smart Thermostat (`0x380` = Zone 1) & Zone Thermostats (`0x381`–`0x385` = Zones 2–6) |
| `0x03C0` | Air Handler |
| `0x0400` | Outdoor Unit / Heat Pump / AC |
| `0x0540` | Zone Control Board |
| `0x1000` | Heat Pump Water Heater (alternate / Gen 4–5) |
| `0x1040` | Tankless Water Heater |
| `0x1200` | Electric Tank Water Heater |
| `0x1280` | Heat Pump Water Heater (Gen 5) |

### CRC-16/ARC

The 2-byte trailer uses **CRC-16/ARC** (also known as CRC-16/IBM or CRC-16/ANSI):

- **Polynomial:** `0x8005` (reflected `0xA001`)
- **Initial value:** `0x0000`
- **Reflected input & output:** Yes (`RefIn = true`, `RefOut = true`)
- **Final XOR:** `0x0000`
- **Byte order:** Little Endian (`crc & 0xFF`, then `crc >> 8`)

Because the CRC is appended little-endian without a final XOR, running the incremental CRC over all `14 + N + 2` bytes (header + payload + CRC) produces `0x0000` for any valid frame.

## Commands (Opcodes)

| Opcode (Dec) | Opcode (Hex) | Name | Description |
| :--- | :--- | :--- | :--- |
| `6` | `0x06` | **ACK** | Positive acknowledgement / response payload |
| `21` | `0x15` | **NAK** | Negative acknowledgement (1-byte error code in `pdata[0]`) |
| `30` | `0x1E` | **READ** | Request object values, metadata, alarms, clock, device ID, or system list |
| `31` | `0x1F` | **WRITE** | Write object values, relinquish priority, broadcast time/device list, or join bus |
| `32–34` | `0x20–0x22` | **BOOTLOADER** | Firmware update control commands (return `NAK 1` in normal application mode) |

### NAK Error Codes (`0x15`)

A `NAK` frame normally carries a 1-byte payload (`N = 1`) identifying the error:

| Code (Dec) | Code (Hex) | Meaning |
| :--- | :--- | :--- |
| `0` | `0x00` | Generic failure / Class 2 response payload overflow (`> 238` bytes) |
| `1` | `0x01` | Object, class, property, or command not found / unsupported |
| `2` | `0x02` | Read-only object (descriptor `b40 & 0x20` set while `FORCEOVR != 1`), or invalid alarm index in Class 4 |
| `3` | `0x03` | Write priority error (`priority == 0`, `priority > 15`, or lower priority than the object's active lock) |
| `4` | `0x04` | Data type mismatch |
| `7` | `0x07` | Value outside `[min, max]` range (while `LIMITOVR != 1`), or invalid write type |
| `13` | `0x0D` | Real-time clock not set (Class 7 DateTime Read) |

## Object Naming & Lookup

Datapoints ("objects") are addressed by a **2-byte 1-based directory index** (`idx_be16`, big-endian) followed by an **8-byte ASCII name** (null-padded for names shorter than 8 characters, e.g., `SPT`, `DEBUG`, `ANTENNA`):

```text
[idx_hi] [idx_lo] [N0] [N1] [N2] [N3] [N4] [N5] [N6] [N7]
```

- When `idx_be16 != 0`: the target device looks up the object directly by 1-based index (`1..POINTNUM`) in its internal object directory, ignoring the 8-byte name.
- When `idx_be16 == 0`: the target device searches its directory by the 8-byte ASCII name.

## Read Requests (`0x1E`) & ACK Responses (`0x06`)

All `READ` payloads begin with `[Class] [PropType]`.

### Class 1 — Single Object Read

Request payload (`12` bytes):

```text
[0x01] [PropType] [idx_hi] [idx_lo] [name[0..7]]
```

| `PropType` | Purpose | ACK Payload Structure |
| :--- | :--- | :--- |
| `0` | **Full Metadata + Value** | **50-byte header**: `[type(1), idx_be16(2), name(8), desc(24), type(1), size(1), flags_lo(1), flags_hi(1), prio<<4(1), status_lo(1), b40(1), min(f32_be), max(f32_be)]` + encoded value. For `ENUM_TEXT` (`0x82`), appends the entire enum label table (`(max - min + 1) * stride` bytes). |
| `1` | **Short Value Read** | **11-byte header**: `[type(1), prio<<4(1), status_lo(1), min(f32_be), max(f32_be)]` + encoded value (see [Data Types](#data-types)). |
| `2` | **Descriptor Flags** | **5 bytes**: `[type(1), size(1), flags_lo(1), flags_hi(1), b40(1)]`. |
| `3` | **Directory Entry** | **34 bytes**: `[idx_be16(2), name(8), desc(24)]`. |

### Class 2 — Multi-Object Batch Read (`PropType = 1`)

Request payload (`2 + 10 * K` bytes, up to `K = 25` objects):

```text
[0x02] [0x01]  [idx_0(2) name_0(8)]  [idx_1(2) name_1(8)] ...
```

For each requested object, the target device internally builds a Class 1 `PropType 1` response and then **strips the 8-byte `min`/`max` floats**, yielding a **3-byte header** `[type, prio<<4, status_lo]` followed by the value, prefixed with a 1-byte `item_len`:

```text
[item_len_0] [item_data_0 (item_len_0 bytes)]  [item_len_1] [item_data_1] ...
```

- **Unsupported / missing object:** Encoded inline as `0x01 0x15` (`item_len = 1`, payload = `0x15` NAK), without aborting the rest of the batch.
- **Payload overflow:** If the accumulated response exceeds **238 bytes**, the device aborts the batch and replies with `NAK 0x00`.
- **RAW objects:** Small `RAW` objects (such as 8-byte `SERIAL_N`, which encodes as `12` bytes: `84 00 00 <8 bytes> 00`) can be returned in Class 2, whereas large `RAW` blobs (`AIRHSTAT`, `HWSTATUS`, `ZONESTAT`) are queried individually via Class 1 `PropType 1`.

### Other Read Classes

| Class | `PropType` | Request Payload | ACK Payload |
| :--- | :--- | :--- | :--- |
| `4` | `1` | `[04, 01, alarm_idx_be16]` | **52 bytes** (Alarm Entry): `[idx_be16(2), flags(1), active(1: 0/1), desc(48)]` (or `NAK 2` if index invalid) |
| `7` | `1` | `[07, 01]` | **8 bytes** (DateTime): `[wday(0..6), sec(0..59), min(0..59), hour(0..23), day(1..31), month(1..12), year_be16]` (or `NAK 13` if clock unset) |
| `8` | `1` | `[08, 01]` | **152 bytes** (Device Identity): `SW_VERSN[16], SERIAL_N[8], PRODMODN[32], PRODSERN[32], PRODLOCA[32], PRODDESC[32]` |
| `9` | `1` | `[09, 01]` | **System Device List:** Header byte `12 = count` (`1..40`), `N = count * 4`, payload = `count` × 4-byte BE device addresses |
| `10` (`0x0A`) | `1` | `[0A, 01, 00, len, addr_be32]` | Diagnostics / memory read (`len` bytes) |

## Write Requests (`0x1F`)

All `WRITE` payloads begin with `[Class] [PropType]`.

### Class 1, `PropType = 1` — Write Object Value

```text
[0x01] [0x01] [DataType (0..4)] [Priority (1..15)] [idx_hi] [idx_lo] [name[0..7]] [Value...]
```

- **Priority (`pdata[3]`):** `1` is the highest priority and `15` is the lowest (modeled on BACnet priority arrays; `0` or `> 15` returns `NAK 3`). A device rejects a write with `NAK 3` if the object currently holds a higher-priority (smaller numerical) lock.
- **Value encoding:**
  - `FLOAT (0)`, `ENUM_TEXT (2)`, and `ENUM_NUM (3)`: **4-byte big-endian IEEE-754 float** (firmware accepts `DataType = 0` for all three numeric/enum types, or the object's matching type ID).
  - `TEXT (1)`: `size` bytes (space-padded after any NUL terminator).
  - `RAW (4)`: `size` raw bytes.
- **Response:** `ACK` with 1-byte payload `0x01` (or `NAK` with error code).

### Class 1, `PropType = 4` — Relinquish Priority

```text
[0x01] [0x04] [DataType] [Priority (1..15)] [idx_hi] [idx_lo] [name[0..7]]
```

Clears an active write priority lock on the object when `Priority <= current_priority`. Replies `ACK` with 1-byte payload `0x00`.

### Other Write Classes

| Class | `PropType` | Destination | Payload | Behavior / ACK |
| :--- | :--- | :--- | :--- | :--- |
| `7` | `1` | Unicast or `0xF1` | `[07, 01, wday(0..6), sec(0..59), min(0..59), hour(0..23), day(1..31), month(1..12), year_be16(2000..9999)]` | Sets/broadcasts system clock (`pdata[2]` is day-of-week `tm_wday`, not fractional seconds). Replies `ACK 0x00`. |
| `8` | `2..5` | Unicast | `[08, prop, text...]` | Writes `PRODMODN` (`2`), `PRODSERN` (`3`), `PRODLOCA` (`4`), or `PRODDESC` (`5`). |
| `8` | `6` | `0xF1` | `[08, 06, SERIAL_N[8]]` | **Device Join Announcement** sent on startup/reconnect. Bus coordinator replies `ACK 0x00` and adds device to Class 9 list. |
| `9` | `1` | `0xF1` | `[09, 01, addr_0(4), ..., addr_{k-1}(4)]` (with header byte `12 = k`, `1..40`) | **System Device List Broadcast / Heartbeat.** The second device in the list (`addr_1`) replies `ACK 0x02` as a bus heartbeat. |
| `10` (`0x0A`) | `1` | `0xF1` / Unicast | `[0A, 01, len_be16, flash_addr_be32, data[len]]` | **Bootloader Flash Write** (only active in bootloader mode; also the exact packet format stored inside `AC-RHUI-*.bin` update files). |

## Data Types

In ACK responses, bit 7 (`0x80`) of the type byte is always set (`0x80`–`0x84`); mask with `0x7F` to obtain the base type ID (`0`–`4`).

| Base ID | Response Byte | Name | Value Payload (after 3B Class 2 or 11B Class 1 header) | Class 2 `item_len` | Class 1 `PropType 1` `N` | Write Payload (`WRITE_DATA`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `0` | `0x80` | **FLOAT** | 4-byte IEEE-754 float (Big Endian) | `7` | `15` | 4-byte float (BE) |
| `1` | `0x81` | **TEXT** | `size` ASCII bytes (space-padded) + `0x00` terminator | `4 + size` | `12 + size` | `size` ASCII bytes |
| `2` | `0x82` | **ENUM_TEXT** | `[value (1B)] [label_len (1B)] [ASCII label (label_len B, space-padded)]` | `5 + label_len` | `13 + label_len` | 4-byte float (BE) |
| `3` | `0x83` | **ENUM_NUM** | `[value (4B float BE)] [step (2B uint16 BE)]` | `9` | `17` | 4-byte float (BE) |
| `4` | `0x84` | **RAW** | `size` binary bytes + `0x00` terminator | `4 + size` | `12 + size` | `size` raw bytes |

### Encoding Examples

- **FLOAT (`COOLSETP = 72.0`):**
  - IEEE-754 BE for `72.0`: `42 90 00 00`
  - Class 2 ACK item: `07 80 00 00 42 90 00 00`
  - Class 1 (`PropType 1`) ACK (`min=52.0`, `max=92.0`): `80 00 00 42 50 00 00 42 B8 00 00 42 90 00 00`
  - Write (`priority=1`): `01 01 00 01 00 00 43 4F 4F 4C 53 45 54 50 42 90 00 00`
- **ENUM_TEXT (`STATMODE = 1`, `"Cooling"` padded to 14 bytes):**
  - Class 2 ACK item: `13 82 00 00 01 0E 43 6F 6F 6C 69 6E 67 20 20 20 20 20 20 20`
  - Write (`priority=1`, `value=1.0`): `01 01 02 01 00 00 53 54 41 54 4D 4F 44 45 3F 80 00 00`
- **ENUM_NUM (`FURNBLOD = 90`, `step = 30`):**
  - Class 2 ACK item: `09 83 00 00 42 B4 00 00 00 1E` (`42 B4 00 00` = `90.0f`, `00 1E` = step `30`)
  - Write (`priority=1`, `value=120.0`): `01 01 03 01 00 00 46 55 52 4E 42 4C 4F 44 42 F0 00 00`

## Firmware Object Descriptor Structure

Both `RH-WIFI-*.bin` (ARM Cortex-M3) and `AC-RHUI-*.bin` (Renesas RX) store every object in an identical **44-byte packed descriptor struct** referenced from a pointer array in `.data` starting at `PRODMODN`:

| Offset | Size | Field | Notes |
| :--- | :--- | :--- | :--- |
| `+0` | `8` | `name` | 8-byte ASCII name (null-padded) |
| `+8` | `1` | `type` | Wire type byte (`0x80`–`0x84`) |
| `+9` | `1` | `size` | Byte length for `TEXT`/`RAW`; BCD-like display format for `FLOAT`/`ENUM_NUM` (high nibble = integer digits, low nibble = decimal places, e.g. `0x32` = 3 digits / 2 decimals) |
| `+10` | `1` | `access` | UI / BACnet access flag (`0x00` = hidden/RO in UI, `0x03` = RW). Does **not** block EcoNet wire writes by itself (see `b40 & 0x20`). |
| `+11` | `1` | `units` | Engineering units ID (see table below) |
| `+12` | `4` | `p_def` | Pointer to `{float min, float max}` (and a 3rd `float default` when `b40 & 0x80` is set) |
| `+16` | `4` | `stride` | Enum label width for `0x82` (`ENUM_TEXT`); integer step size for `0x83` (`ENUM_NUM`) |
| `+20` | `4` | `p_val` | Pointer to current value in RAM |
| `+24` | `4` | `p_desc` | Pointer to 24-byte ASCII description string |
| `+28` | `4` | `p_enum` | Pointer to enum label table (for `0x82`) |
| `+32` | `4` | `p_status` | Pointer to status/priority byte (`high nibble = active write priority 0..15`) |
| `+36` | `4` | `p_changed` | Pointer to change-notification flag byte |
| `+40` | `1` | `b40` | Attribute bitfield + internal C storage type (see below) |
| `+41` | `3` | *(pad)* | Struct alignment padding |

### `b40` Bitfield & Storage Types

- **Bit 7 (`0x80`):** EEPROM-backed persistent setting (has a 3rd `default` float at `p_def[2]`).
- **Bit 6 (`0x40`):** Internal / hidden object.
- **Bit 5 (`0x20`):** Wire read-only — EcoNet `WRITE` returns `NAK 2` unless `FORCEOVR == 1`.
- **Bit 4 (`0x10`):** Protected from `DEFAULTS` factory reset.
- **Bits `3..0`:** Internal C storage type: `1`/`2` = `uint8_t`, `3` = `int8_t`, `4` = `uint16_t`, `5` = `int16_t`, `6` = `uint32_t`, `7` = `float`, `8` = `int16_t * 10`, `9` = `int16_t * 1000`, `11` = `char[]`, `12` = `raw[]`.

### Engineering Units (`+11`)

| ID (Hex) | Unit | ID (Hex) | Unit | ID (Hex) | Unit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `0x00` | None / dimensionless | `0x24` | psi | `0x3F` | CFM |
| `0x01` | °F | `0x2B` | kWh / energy accum | `0x44` | seconds (`s`) |
| `0x02` | RPM | `0x2C` | Watts (`W`) | `0x50` | minutes (`min`) |
| `0x03` | `%` / `%RH` | `0x2F` | Amps (`A`) | `0x51` | hours (`h`) |
| `0x04` | inWC (static pressure) | `0x30` | Volts (`V`) | `0xE0` | Hex / CRC / address |
| `0x06` | Δ°F (temp differential) | `0x36` | Tons (cooling capacity) | | |

## Physical Layer, Bus Arbitration & RJ12 Electrical Reference

- **Serial framing:** 38400 baud, 8 data bits, no parity, 1 stop bit (8N1), half-duplex RS-485.
- **Bus arbitration (CSMA/CA):** Firmware waits for the bus to remain idle for `17 + 3 × tx_priority` timer ticks before asserting TX. If a collision or RX activity interrupts transmission, it backs off by `18 + 15 × tx_priority + (tick & 0x0F)` ticks before retrying.
- **Leading zero filtering:** Firmware UART RX discards any leading `0x00` bytes received while idle (between frames) to suppress RS-485 bus turnaround glitches.
- **`A`/`B` polarity convention:** EcoNet Pin 4 is `D+` (idle high) and Pin 3 is `D-` (idle low). M5Stack A131 and most MAX485/SP3485 transceiver boards label `A = D+` and `B = D-`, whereas strict TIA/EIA-485-A and Modbus-over-Serial-Line (Section 3.3.2) adapters label `A = D-` and `B = D+`. Always match by `D+` (`Pin 4`) and `D-` (`Pin 3`) when using other hardware.

### Observed 6P6C RJ12 Pinout (EcoNet WiFi Module & SmartTec Translator)

Pins are numbered 1 to 6 left to right when holding the cable with the plug pointing up, gold contacts facing you, and locking clip on the back:

| Pin | Function | Electrical Notes (observed on EcoNet WiFi module / SmartTec Translator) |
| :---: | :--- | :--- |
| 1 | `GND` | Power ground (populated on EcoNet WiFi module; not connected on SmartTec Translator) |
| 2 | `S-GND` | RS-485 signal ground tied to local GND via a 100 Ω 1/2W resistor (per TIA/EIA-485-A to limit ground-loop current while staying within ±7V common-mode range). **Signal reference only—never use as a power return path.** |
| 3 | `D-` | RS-485 inverting data line (`B` on M5Stack A131 / MAX485 / SP3485); pulled down to GND via 4.87 kΩ fail-safe bias resistor on EcoNet WiFi module |
| 4 | `D+` | RS-485 non-inverting data line (`A` on M5Stack A131 / MAX485 / SP3485); pulled up to internal 5V via 4.87 kΩ fail-safe bias resistor on EcoNet WiFi module |
| 5 | `GND` | Common ground on most EcoNet appliance jacks and the EcoNet WiFi module (not connected on SmartTec Translator modules) |
| 6 | `+12V` | Optional 12V DC supply on select appliance models (diode-OR'd with external DC power input inside the EcoNet WiFi module) |

On the **SmartTec EcoNet Translator** module (used on some tankless water heaters), only Pins 2, 3, and 4 are populated on its two RJ11/RJ12 jacks; both jacks share `D+`/`D-` with independent 100 Ω signal grounds on Pin 2, making the two jacks interchangeable.

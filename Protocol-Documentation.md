## Message Structure
Messages follow a strict frame structure containing a Header, Payload (Data), and Footer (CRC).

### Frame Layout
The header is **14 bytes** long.

| Offset | Field | Length | Description |
| :--- | :--- | :--- | :--- |
| 0 | **DST Addr Header** | 1 byte | Always `0x80` |
| 1-3 | **DST Address** | 3 bytes | Destination Device ID (24-bit) |
| 4 | **Separator** | 1 byte | Always `0x00` |
| 5 | **SRC Addr Header** | 1 byte | Always `0x80` |
| 6-8 | **SRC Address** | 3 bytes | Source Device ID (24-bit) |
| 9 | **Separator** | 1 byte | Always `0x00` |
| 10 | **Data Length** | 1 byte | Length of the payload (N) |
| 11-12 | **Padding** | 2 bytes | Always `0x00 0x00` |
| 13 | **Command** | 1 byte | Operation Code |
| 14 | **Payload** | N bytes | Data (Variable length) |
| 14+N | **CRC** | 2 bytes | CRC-16 (Little Endian) |

### Addressing

*   **Broadcast/Controller Address:** `0x000000`.
*   **Source Address:** Configured in YAML.

### CRC
The last 2 bytes of the message are a 16-bit CRC calculated over the entire message (Header + Payload). It is transmitted in Little Endian format (Low byte, then High byte).

## Commands (Opcodes)

| Opcode (Dec) | Opcode (Hex) | Name | Description |
| :--- | :--- | :--- | :--- |
| 6 | `0x06` | **ACK** | Acknowledge / Response containing requested data. |
| 30 | `0x1E` | **READ** | Request to read specific objects (Datapoints). |
| 31 | `0x1F` | **WRITE** | Request to change a value. |

## Object Naming
Data points in Econet are identified by **8-character ASCII strings**.

## Payload Structures

### 1. Read Request (`0x1E`)
Used to poll the device for status updates.

*   **Byte 0:** Request Type (Usually `0x01` for single raw read, or `0x02` for batched object read).
*   **Byte 1:** Property Type (Usually `0x01`).
*   **Objects:** A list of objects to read. Each object is prepended by `0x00 0x00`.
    *   Format: `[0x00] [0x00] [N0] [N1] [N2] [N3] [N4] [N5] [N6] [N7]` (Where N is the ASCII char of the object name).

### 2. Write Request (`0x1F`)
Used to change settings on the device.

*   **Byte 0-1:** `0x01 0x01` (Class/Property).
*   **Byte 2:** **Data Type** (see below).
*   **Byte 3-5:** `0x01 0x00 0x00`.
*   **Byte 6-13:** **Object Name** (8 bytes, ASCII).
*   **Byte 14+:** **Value** (Format depends on Data Type).

### 3. Response / ACK (`0x06`)
Contains the data requested.
*   **Byte 0:** Item Length (in batch responses).
*   **Byte 1:** **Data Type** (masked with `0x7F`).
*   **Byte 2-3:** `0x00 0x00`.
*   **Byte 4+:** **Value**.

## Data Types
The protocol defines how specific values are encoded.

| ID | Type | Description | Structure on Wire |
| :--- | :--- | :--- | :--- |
| 0 | **FLOAT** | Floating point number | 4 bytes (IEEE 754 float), **Big Endian**. |
| 1 | **TEXT** | ASCII String | Variable length string. |
| 2 | **ENUM_TEXT** | Enumerated value with label | `[Value (1 byte)]` + `[Length (1 byte)]` + `[ASCII Label]`. |
| 4 | **RAW** | Raw Data | Binary blob. |

### Encoding Examples

**Float (e.g., Temperature):**
To write 72.0:
1.  Convert 72.0 to IEEE 754 Hex: `0x42900000`.
2.  Wire Payload: `0x42 0x90 0x00 0x00`.

**Enum (e.g., Mode):**
To report "Heating" (Enum ID 1):
Wire Payload: `0x01` (ID) + `0x07` (Length of "Heating") + `H e a t i n g`.

## Physical Layer & RJ12 Electrical Reference

- **Serial framing:** 38400 baud, 8 data bits, no parity, 1 stop bit (8N1), half-duplex RS-485.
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

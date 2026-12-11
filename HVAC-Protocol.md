See [Protocol Documentation](https://github.com/esphome-econet/esphome-econet/wiki/Protocol-Documentation) for the full EcoNet frame header, CRC, command classes, and data type definitions.

## Addresses
| Address | Description |
| :---: | :---: |
| `0xF1` | System Broadcast |
| `0x340` | Wi-Fi Module |
| `0x380` | Thermostat |
| `0x3C0` | Air Handler |
| `0x400` | Heat Pump / ODU |

## Heartbeat (Class 9 — System Device List Broadcast)

The bus coordinator (`0x380`) periodically broadcasts the active system device list to `0xF1` using Write Class 9, Property 1 (header byte `12` holds the device count). The second device in the list (`devices[1]`) replies with `ACK 0x02` as a heartbeat.

| Payload | Command / Class | Value | Description |
| :---: | :---: | :---: | :--- |
| `09.01.00.00.03.80.00.00.04.00.00.00.03.C0` | `WRITE` (`0x1F`), Class 9 Prop 1 | `0x380`, `0x400`, `0x3C0` (3 devices) | Coordinator broadcasts active device list to `0xF1` |
| `02` | `ACK` (`0x06`) | `0x02` | Heartbeat ACK from second device in list |
| `09.01.00.00.03.80.00.00.03.40.00.00.03.C0.00.00.04.00` | `WRITE` (`0x1F`), Class 9 Prop 1 | `0x380`, `0x340`, `0x3C0`, `0x400` (4 devices) | Updated system list after Wi-Fi module joined |

<details>
  <summary>Raw Data</summary>

## Command 31 0x380 to 0xf1
09.01.00.00.03.80.00.00.04.00.00.00.03.C0
## Command 6 0xf1 to 0x380
02

</details>

## Device Joining Network (Class 8, Property 6)

When a new device boots or reconnects to the bus, it broadcasts a Write Class 8, Property 6 join announcement containing its 8-byte `SERIAL_N` to `0xF1`. The coordinator replies `ACK 0x00`, queries the new device's identity/status datapoints, and then broadcasts an updated Class 9 device list.

| Payload | Command / Class | Value | Description |
| :---: | :---: | :---: | :--- |
| `08.06.0A.01.0E.0B.39.20.C9.A7` | `WRITE` (`0x1F`), Class 8 Prop 6 | `SERIAL_N = 0A.01.0E.0B.39.20.C9.A7` | Device join announcement sent to `0xF1` |
| `00` | `ACK` (`0x06`) | `0x00` | Coordinator ACK to joining device |
| `See Raw Data for more` | `READ` Class 2 + `WRITE` Class 9 | `SW_VERSN`, `AW_SWVER`, `AWMACADR`, `WFSIGNAL`, `WLANSTAT` | Thermostat queries Wi-Fi info, then broadcasts updated 4-device Class 9 list |

<details>
  <summary>Raw Data</summary>

## All Messages below occurred within 1 second after connecting the wifi module and during this process network traffic halted presumably to allow this exchange to occur
## Command 31 0x340 to 0xf1
08.06.0A.01.0E.0B.39.20.C9.A7
## Command 6 0xf1 to 0x340
00
## Command 30 0x380 to 0x340
02.01.00.00.53.57.5F.56.45.52.53.4E.00.00.41.57.5F.53.57.56.45.52.00.00.41.57.4D.41.43.41.44.52.00.00.57.46.53.49.47.4E.41.4C.00.00.57.4C.41.4E.53.54.41.54
SW_VERSN
AW_SWVER
AWMACADR
WFSIGNAL
WLANSTAT
## Command 6 0x340 to 0x380
14.81.00.00.52.48.2D.57.49.46.49.2D.30.30.2D.30.31.2D.31.35.00.12.81.00.00.31.2E.30.2E.38.20.20.20.20.20.20.20.20.20.00.15.81.00.00.44.43.2D.38.35.2D.44.45.2D.42.41.2D.32.36.2D.44.34.00.07.80.00.00.C2.6C.00.00.10.82.00.00.06.0B.43.6F.6E.6E.65.63.74.65.64.20.20
SW_VERSN: RH-WIFI-00-01-15
AW_SWVER: 1.0.8
AWMACADR: DC-85-DE-BA-26-D4
WFSIGNAL: -59.000000
WLANSTAT: 6 (Connected)
## Command 31 0x380 to 0xf1
09.01.00.00.03.80.00.00.03.C0.00.00.04.00.00.00.03.40
## Command 6 0xf1 to 0x380
02

</details>

## Device Detected as Offline (Class 7 DateTime + Class 9 Retries)

When the second device in the Class 9 list (`0x340`) stops answering Class 9 heartbeats, the coordinator retries the Class 9 broadcast (interleaved with its periodic Class 7 DateTime sync broadcast) before dropping the unresponsive device from the list.

| Payload | Command / Class | Value | Description |
| :---: | :---: | :---: | :--- |
| `07.01.01.12.26.0E.1D.05.07.E7` | `WRITE` (`0x1F`), Class 7 Prop 1 | `wday=1` (Mon), `2023-05-29 14:38:18` | Periodic DateTime broadcast (`07.01` + `wday, sec, min, hr, day, mon, year_be16`) |
| `00` | `ACK` (`0x06`) | `0x00` | ACK to DateTime broadcast |
| `09.01.00.00.03.80.00.00.03.40.00.00.03.C0.00.00.04.00` | `WRITE` (`0x1F`), Class 9 Prop 1 | `0x380`, `0x340`, `0x3C0`, `0x400` | Unanswered Class 9 heartbeat retries (no `ACK 0x02` from `0x340`) |

<details>
  <summary>Raw Data</summary>

## All Messages below occurred within 1 second less than 20 seconds after removing the wifi module
## Command 31 0x380 to 0xf1
07.01.01.12.26.0E.1D.05.07.E7
## Command 6 0xf1 to 0x380
00
## Command 31 0x380 to 0xf1
09.01.00.00.03.80.00.00.03.40.00.00.03.C0.00.00.04.00
## Command 31 0x380 to 0xf1
09.01.00.00.03.80.00.00.03.40.00.00.03.C0.00.00.04.00

</details>

## Fan Modes (`STATNFAN`)
| Mode Name | Enum / Float # | Description |
| :---: | :---: | :---: |
| `Auto` | 0 | Auto (`Off` on `STAT_FAN`) |
| `Low` | 1 | Low |
| `Med.Lo` | 2 | Medium Low |
| `Medium` | 3 | Medium |
| `Med.Hi` | 4 | Medium High |
| `High` | 5 | High |

## Fan Mode Commands
| Payload | DataType | Value | Description |
| :---: | :---: | :---: | :---: |
| `01 01 02 01 00 00 53 54 41 54 4E 46 41 4E 00 00 00 00` | ENUM_TEXT (`0x02`, float BE) | 0 | Auto |
| `01 01 02 01 00 00 53 54 41 54 4E 46 41 4E 3F 80 00 00` | ENUM_TEXT (`0x02`, float BE) | 1 | Low |
| `01 01 02 01 00 00 53 54 41 54 4E 46 41 4E 40 00 00 00` | ENUM_TEXT (`0x02`, float BE) | 2 | Med.Lo |
| `01 01 02 01 00 00 53 54 41 54 4E 46 41 4E 40 40 00 00` | ENUM_TEXT (`0x02`, float BE) | 3 | Medium |
| `01 01 02 01 00 00 53 54 41 54 4E 46 41 4E 40 80 00 00` | ENUM_TEXT (`0x02`, float BE) | 4 | Med.Hi |
| `01 01 02 01 00 00 53 54 41 54 4E 46 41 4E 40 A0 00 00` | ENUM_TEXT (`0x02`, float BE) | 5 | High |

## Thermostat Request Data
| Name | Description |
| :---: | :--- |
| `AUTOMODE` | Auto Mode Selection (`0:Heating`, `1:Cooling`) |
| `AWAYMODE` | Away Mode Enabled |
| `COOLSETP` | Cooling Set Point |
| `DEADBAND` | Set Point Deadband |
| `FURNGFAN` | G Input Fan Control |
| `HEATSETP` | Heat Set Point |
| `HVACMODE` | Running State (e.g., `Low Cool`) |
| `HW_G_FAN` | Furnace G Input (Fan) |
| `RELH7005` | Inside Relative Humidity |
| `SPT` | Inside Temperature |
| `SPT_STAT` | Inside Temperature (Thermostat Display) |
| `STATMODE` | HVAC Set Mode |
| `STATNFAN` | Fan Speed if No Schedule |
| `STAT_FAN` | Thermostat Fan Control |
| `VACSTATE` | Vacation Active |
| `DHUMENAB` | Dehumidification Enabled |
| `DHUMSETP` | Dehumidification Set Point |
| `DHUM_OCL` | Dehumidification Over-Cool Deviation below Set Temperature |
| `DH_DRAIN` | Dehumidify Drain Time |
| `HUMDCNFG` | Humidifier Configured with the System |
| `HUMDCTRL` | Humidify During (`Heat`, `Heat/Fan`, `Heat/Fan/Cool`) |
| `HUMDSETP` | Humidify Set Point |
| `HUMSMART` | Smart Humidity Control (`Off`, `Low`, `Medium`, `High`) |
| `AUTOTIME` | Auto-Changeover Time (minutes) |
| `SMARTREC` | Smooth Arrival / Smart Recovery Enabled |
| `ALRMBEEP` | Alarm Beep Enable |
| `SCRNLOCK` | Screen Lock |
| `TEMPOFFS` | Temperature Offset |
| `DISPUNIT` | Temperature Display Unit (`Fahrenheit` / `Celsius`) |
| `EQP_NAME` | Equipment Name (unsupported on this thermostat firmware) |
| `OAT_TEMP` | Outdoor Air Temperature |
| `CI_EMAIL` | Installer Email |
| `CI__NAME` | Installer Name |
| `CI_COMPN` | Installer Company Name |
| `CI_PHONE` | Installer Phone Number |

<details>
  <summary>Raw Data Request</summary>

## Command 30 0x340 to 0x380 AUTOMODE to VACSTATE
02.01.00.00.41.55.54.4F.4D.4F.44.45.00.00.41.57.41.59.4D.4F.44.45.00.00.43.4F.4F.4C.53.45.54.50.00.00.44.45.41.44.42.41.4E.44.00.00.46.55.52.4E.47.46.41.4E.00.00.48.45.41.54.53.45.54.50.00.00.48.56.41.43.4D.4F.44.45.00.00.48.57.5F.47.5F.46.41.4E.00.00.52.45.4C.48.37.30.30.35.00.00.53.50.54.00.00.00.00.00.00.00.53.50.54.5F.53.54.41.54.00.00.53.54.41.54.4D.4F.44.45.00.00.53.54.41.54.4E.46.41.4E.00.00.53.54.41.54.5F.46.41.4E.00.00.56.41.43.53.54.41.54.45
## Command 30 0x340 to 0x380 TEMPOFFS to CI_PHONE
02.01.00.00.54.45.4D.50.4F.46.46.53.00.00.44.49.53.50.55.4E.49.54.00.00.45.51.50.5F.4E.41.4D.45.00.00.4F.41.54.5F.54.45.4D.50.00.00.43.49.5F.45.4D.41.49.4C.00.00.43.49.5F.5F.4E.41.4D.45.00.00.43.49.5F.43.4F.4D.50.4E.00.00.43.49.5F.50.48.4F.4E.45

</details>

## Thermostat Response to Data Request
| Request | Response | Type | Value |
| :---: | :--- | :---: | :--- |
| `AUTOMODE` | `0C.82.00.00.01.07.43.6F.6F.6C.69.6E.67` | ENUM_TEXT | `1` (`Cooling`) |
| `AWAYMODE` | `01.15` | NAK | Unsupported |
| `COOLSETP` | `07.80.00.00.42.80.00.00` | FLOAT | `64` |
| `DEADBAND` | `07.80.00.00.40.00.00.00` | FLOAT | `2` |
| `FURNGFAN` | `0E.82.00.00.00.09.4F.66.66.20.20.20.20.20.20` | ENUM_TEXT | `0` (`Off`) |
| `HEATSETP` | `07.80.00.00.42.74.00.00` | FLOAT | `61` |
| `HVACMODE` | `0F.82.00.00.02.0A.4C.6F.77.20.43.6F.6F.6C.20.00` | ENUM_TEXT | `2` (`Low Cool`) |
| `HW_G_FAN` | `08.82.00.00.00.03.4F.66.66` | ENUM_TEXT | `0` (`Off`) |
| `RELH7005` | `07.80.00.00.42.39.3D.BF` | FLOAT | `46.3103` |
| `SPT` | `07.80.00.00.42.80.52.4F` | FLOAT | `64.1608` |
| `SPT_STAT` | `07.80.00.00.42.80.00.00` | FLOAT | `64` |
| `STATMODE` | `13.82.00.00.01.0E.43.6F.6F.6C.69.6E.67.20.20.20.20.20.20.20` | ENUM_TEXT | `1` (`Cooling`) |
| `STATNFAN` | `0B.82.00.00.00.06.41.75.74.6F.20.20` | ENUM_TEXT | `0` (`Auto`) |
| `STAT_FAN` | `0B.82.00.00.00.06.4F.66.66.20.20.20` | ENUM_TEXT | `0` (`Off`) |
| `VACSTATE` | `08.82.00.00.00.03.4E.6F.20` | ENUM_TEXT | `0` (`No`) |
| `DHUMENAB` | `08.82.00.00.00.03.4E.6F.20` | ENUM_TEXT | `0` (`No`) |
| `DHUMSETP` | `07.80.00.00.42.34.00.00` | FLOAT | `45` |
| `DHUM_OCL` | `07.80.00.00.40.00.00.00` | FLOAT | `2` |
| `DH_DRAIN` | `07.80.00.00.40.A0.00.00` | FLOAT | `5` |
| `HUMDCNFG` | `08.82.00.00.00.03.4E.6F.20` | ENUM_TEXT | `0` (`No`) |
| `HUMDCTRL` | `12.82.00.00.00.0D.48.65.61.74.20.20.20.20.20.20.20.20.20` | ENUM_TEXT | `0` (`Heat`) |
| `HUMDSETP` | `07.80.00.00.41.F0.00.00` | FLOAT | `30` |
| `HUMSMART` | `0B.82.00.00.00.06.4F.66.66.20.20.20` | ENUM_TEXT | `0` (`Off`) |
| `AUTOTIME` | `07.80.00.00.40.A0.00.00` | FLOAT | `5` |
| `SMARTREC` | `08.82.00.00.01.03.59.65.73` | ENUM_TEXT | `1` (`Yes`) |
| `ALRMBEEP` | `08.82.00.00.00.03.4E.6F.20` | ENUM_TEXT | `0` (`No`) |
| `SCRNLOCK` | `08.82.00.00.00.03.4E.6F.20` | ENUM_TEXT | `0` (`No`) |
| `TEMPOFFS` | `07.80.00.00.C0.00.00.00` | FLOAT | `-2` |
| `DISPUNIT` | `0F.82.00.00.00.0A.46.61.68.72.65.6E.68.65.69.74` | ENUM_TEXT | `0` (`Fahrenheit`) |
| `EQP_NAME` | `01.15` | NAK | Unsupported |
| `OAT_TEMP` | `07.80.00.00.42.5A.BD.1D` | FLOAT | `54.684681` |
| `CI_EMAIL` | `01.15` | NAK | Unsupported |
| `CI__NAME` | `01.15` | NAK | Unsupported |
| `CI_COMPN` | `01.15` | NAK | Unsupported |
| `CI_PHONE` | `10.81.00.00.38.30.30.2D.34.33.34.2D.32.37.39.34.00` | TEXT | `"800-434-2794"` |

<details>
  <summary>Raw Data Response</summary>

## Command 6 0x380 to 0x340 AUTOMODE to VACSTATE
0C.82.00.00.01.07.43.6F.6F.6C.69.6E.67.01.15.07.80.00.00.42.80.00.00.07.80.00.00.40.00.00.00.0E.82.00.00.00.09.4F.66.66.20.20.20.20.20.20.07.80.00.00.42.74.00.00.0F.82.00.00.02.0A.4C.6F.77.20.43.6F.6F.6C.20.00.08.82.00.00.00.03.4F.66.66.07.80.00.00.42.39.3D.BF.07.80.00.00.42.80.52.4F.07.80.00.00.42.80.00.00.13.82.00.00.01.0E.43.6F.6F.6C.69.6E.67.20.20.20.20.20.20.20.0B.82.00.00.00.06.41.75.74.6F.20.20.0B.82.00.00.00.06.4F.66.66.20.20.20.08.82.00.00.00.03.4E.6F.20
## Command 6 0x380 to 0x340 DHUMENAB to SCRNLOCK
08.82.00.00.00.03.4E.6F.20.07.80.00.00.42.34.00.00.07.80.00.00.40.00.00.00.07.80.00.00.40.A0.00.00.08.82.00.00.00.03.4E.6F.20.12.82.00.00.00.0D.48.65.61.74.20.20.20.20.20.20.20.20.20.07.80.00.00.41.F0.00.00.0B.82.00.00.00.06.4F.66.66.20.20.20.07.80.00.00.40.A0.00.00.08.82.00.00.01.03.59.65.73.08.82.00.00.00.03.4E.6F.20.08.82.00.00.00.03.4E.6F.20
## Command 6 0x380 to 0x340 TEMPOFFS to CI_PHONE
07.80.00.00.C0.00.00.00.0F.82.00.00.00.0A.46.61.68.72.65.6E.68.65.69.74.01.15.07.80.00.00.42.5A.BD.1D.01.15.01.15.01.15.10.81.00.00.38.30.30.2D.34.33.34.2D.32.37.39.34.00

</details>

## HVAC Modes (`STATMODE`)
| Mode Name | Enum / Float # | Description |
| :---: | :---: | :---: |
| `Heating` | 0 | Heat |
| `Cooling` | 1 | AC |
| `Auto` | 2 | Heat/AC |
| `Fan Only` | 3 | Fan |
| `Off` | 4 | Off |
| `Emergency Heat` | 5 | Aux / Emergency Heat |

## HVAC Mode Command
| Payload | DataType | Value | Mode Name |
| :---: | :---: | :---: | :---: |
| `01.01.02.01.00.00.53.54.41.54.4D.4F.44.45.3F.80.00.00` | ENUM_TEXT (`0x02`, float BE) | 1 | Cooling |
| `01.01.02.01.00.00.53.54.41.54.4D.4F.44.45.40.00.00.00` | ENUM_TEXT (`0x02`, float BE) | 2 | Auto |

## Set Temperature Command
| Payload | DataType | Value |
| :---: | :---: | :---: |
| `01.01.00.01.00.00.43.4F.4F.4C.53.45.54.50.42.7C.00.00` | FLOAT (`0x00`) | 63 |
| `01.01.00.01.00.00.43.4F.4F.4C.53.45.54.50.42.80.00.00` | FLOAT (`0x00`) | 64 |

## Thermostat Ack
`80 00 03 40 00 80 00 03 80 00 01 00 00 06 01 BD 09`

## Dehumidification Commands
| Name | Payload | DataType | Value |
| :---: | :---: | :---: | :---: |
| `DHUMSETP` | `01.01.00.01.00.00.44.48.55.4D.53.45.54.50.42.54.00.00` | FLOAT (`0x00`) | 53.00 |
| `DHUMSETP` | `01.01.00.01.00.00.44.48.55.4D.53.45.54.50.42.58.00.00` | FLOAT (`0x00`) | 54.00 |
| `DHUMENAB` | `01.01.02.01.00.00.44.48.55.4D.45.4E.41.42.00.00.00.00` | ENUM_TEXT (`0x02`, float BE) | 0.00 (`No`) |
| `DHUMENAB` | `01.01.02.01.00.00.44.48.55.4D.45.4E.41.42.3F.80.00.00` | ENUM_TEXT (`0x02`, float BE) | 1.00 (`Yes`) |

# HVAC Diagnostic Data

## Thermostat Request for Diagnostic Data from Air Handler

| Name | Description |
| :---: | :--- |
| `AAUX1CFM` | Air Handler Aux Heat Stage 1 Airflow (CFM) |
| `AAUX2CFM` | Air Handler Aux Heat Stage 2 Airflow (CFM) |
| `AAUX3CFM` | Air Handler Aux Heat Stage 3 Airflow (CFM) |
| `AAUX4CFM` | Air Handler Aux Heat Stage 4 Airflow (CFM) |
| `AIRHSTAT` | Air Handler Status Byte Stream (`RAW`, Class 1 read) |

<details>
  <summary>Raw Data Request</summary>

## Command 30 0x380 to 0x3c0 AAUX1CFM to AAUX4CFM
02.01.00.00.41.41.55.58.31.43.46.4D.00.00.41.41.55.58.32.43.46.4D.00.00.41.41.55.58.33.43.46.4D.00.00.41.41.55.58.34.43.46.4D
## Command 30 0x380 to 0x3c0 AIRHSTAT
01.01.00.00.41.49.52.48.53.54.41.54

</details>

## Air Handler Response

| Request | Response | Type | Value |
| :---: | :--- | :---: | :--- |
| `AAUX1CFM` | `07.80.00.00.44.C8.00.00` | FLOAT | `1600` |
| `AAUX2CFM` | `07.80.00.00.44.C8.00.00` | FLOAT | `1600` |
| `AAUX3CFM` | `07.80.00.00.44.48.00.00` | FLOAT | `800` |
| `AAUX4CFM` | `07.80.00.00.44.16.00.00` | FLOAT | `600` |
| `AIRHSTAT` | `See Raw Data Response` | RAW (`0x84`) | 11-byte Class 1 header (`84.00.00` + 8-byte `min`/`max`) + 151-byte status blob (includes `"AC-AIRH-00-01-10"` at offset 41) + NUL |

<details>
  <summary>Raw Data Response</summary>

## Command 6 0x3c0 to 0x380 AAUX1CFM to AAUX4CFM
07.80.00.00.44.C8.00.00.07.80.00.00.44.C8.00.00.07.80.00.00.44.48.00.00.07.80.00.00.44.16.00.00
## Command 6 0x3c0 to 0x380 AIRHSTAT
84.00.00.00.00.00.00.00.00.00.00.DB.01.08.07.00.00.00.00.00.00.00.00.40.06.40.06.00.00.00.00.00.00.00.00.00.00.00.00.00.00.41.43.2D.41.49.52.48.2D.30.30.2D.30.31.2D.31.30.00.42.48.AE.FC.42.55.55.20.C2.20.00.00.00.00.01.00.27.00.00.00.00.00.00.00.75.00.00.00.0A.A2.00.00.09.69.00.00.27.53.00.00.00.5E.00.00.01.DE.00.00.01.6B.00.00.44.F2.08.09.00.1A.82.05.00.00.00.00.00.00.00.00.00.00.00.00.00.00.00.01.01.00.00.42.C0.00.00.41.1B.F0.94.42.6E.87.17.42.47.8A.F2.43.1C.FD.68.00.00.00

</details>

## Thermostat Request for Diagnostic Data from Heat Pump

| Name | Description |
| :---: | :--- |
| `ALARM_01` | Active Alarm Slot 1 |
| `ALARM_02` | Active Alarm Slot 2 |
| `ALARM_03` | Active Alarm Slot 3 |
| `ALARM_04` | Active Alarm Slot 4 |
| `LOCKTIMR` | Hold Off / Lockout Timer |
| `TEMP_OAT` | Outdoor Air Temperature |
| `TEMP_EVP` | Evaporator / Coil Temperature |
| `ODU_DEFR` | Outdoor Unit Defrost Active |
| `ODURCS1H` | Low Cool Two Week Hours |
| `ODURCS2H` | High Cool Two Week Hours |
| `ODURHS1H` | Low Heat Two Week Hours |
| `ODURHS2H` | High Heat Two Week Hours |
| `ODURCS1C` | Low Cool Two Week Cycles |
| `ODURCS2C` | High Cool Two Week Cycles |
| `ODURHS1C` | Low Heat Two Week Cycles |
| `ODURHS2C` | High Heat Two Week Cycles |
| `ODULCS1H` | Low Cool Lifetime Hours |
| `ODULCS2H` | High Cool Lifetime Hours |
| `ODULHS1H` | Low Heat Lifetime Hours |
| `ODULHS2H` | High Heat Lifetime Hours |
| `ODULCS1C` | Low Cool Lifetime Cycles |
| `ODULCS2C` | High Cool Lifetime Cycles |
| `ODULHS1C` | Low Heat Lifetime Cycles |
| `ODULHS2C` | High Heat Lifetime Cycles |
| `ODURDEFC` | Defrost Cycles (Two Week) |
| `ODULDEFC` | Defrost Cycles (Lifetime) |
| `ODU_DAYS` | ODU Operating Days |
| `MAXSPEED` | Max Compressor Speed (RPM) |
| `MIN__RPM` | Min Compressor Operating Speed (RPM) |
| `CMP_TYPE` | Compressor Type |
| `U__INPUT` | Utility Input Currently On |
| `ISCSPEED` | Inverter Compressor Speed (RPM) |
| `TEMP_CPT` | Compressor / Crankcase Temperature |
| `EXACTUAL` | EXV Current Position (%) |
| `EXVSUPER` | EXV Current Superheat (Δ°F) |
| `TEMP_EVP` | Coil Temperature |
| `TEMP_OST` | Suction Line Temperature |
| `TEMP_SST` | Saturated Suction Temperature |
| `PRES_SUC` | Suction Pressure (PSIA) |
| `SP_AVAIL` | Suction Pressure Sensor Available |

<details>
  <summary>Raw Data Request</summary>

## Command 30 0x380 to 0x400 ALARM_01 to ALARM_04
02.01.00.00.41.4C.41.52.4D.5F.30.31.00.00.41.4C.41.52.4D.5F.30.32.00.00.41.4C.41.52.4D.5F.30.33.00.00.41.4C.41.52.4D.5F.30.34
## Command 30 0x380 to 0x400 LOCKTIMR to ODU_DEFR
02.01.00.00.4C.4F.43.4B.54.49.4D.52.00.00.54.45.4D.50.5F.4F.41.54.00.00.54.45.4D.50.5F.45.56.50.00.00.4F.44.55.5F.44.45.46.52
## Command 30 0x380 to 0x400 ODURCS1H to U__INPUT
02.01.00.00.4F.44.55.52.43.53.31.48.00.00.4F.44.55.52.43.53.32.48.00.00.4F.44.55.52.48.53.31.48.00.00.4F.44.55.52.48.53.32.48.00.00.4F.44.55.52.43.53.31.43.00.00.4F.44.55.52.43.53.32.43.00.00.4F.44.55.52.48.53.31.43.00.00.4F.44.55.52.48.53.32.43.00.00.4F.44.55.4C.43.53.31.48.00.00.4F.44.55.4C.43.53.32.48.00.00.4F.44.55.4C.48.53.31.48.00.00.4F.44.55.4C.48.53.32.48.00.00.4F.44.55.4C.43.53.31.43.00.00.4F.44.55.4C.43.53.32.43.00.00.4F.44.55.4C.48.53.31.43.00.00.4F.44.55.4C.48.53.32.43.00.00.4F.44.55.52.44.45.46.43.00.00.4F.44.55.4C.44.45.46.43.00.00.4F.44.55.5F.44.41.59.53.00.00.4D.41.58.53.50.45.45.44.00.00.4D.49.4E.5F.5F.52.50.4D.00.00.43.4D.50.5F.54.59.50.45.00.00.55.5F.5F.49.4E.50.55.54
## Command 30 0x380 to 0x400 ISCSPEED to SP_AVAIL
02.01.00.00.49.53.43.53.50.45.45.44.00.00.54.45.4D.50.5F.43.50.54.00.00.45.58.41.43.54.55.41.4C.00.00.45.58.56.53.55.50.45.52.00.00.54.45.4D.50.5F.45.56.50.00.00.54.45.4D.50.5F.4F.53.54.00.00.54.45.4D.50.5F.53.53.54.00.00.50.52.45.53.5F.53.55.43.00.00.53.50.5F.41.56.41.49.4C

</details>

## Heat Pump Response

| Request | Response | Type | Value |
| :---: | :--- | :---: | :--- |
| `ALARM_01` | `34.81.00.00.<48 × 0x20>.00` | TEXT (`0x81`) | `""` (empty / no active alarm) |
| `ALARM_02` | `34.81.00.00.<48 × 0x20>.00` | TEXT (`0x81`) | `""` (empty / no active alarm) |
| `ALARM_03` | `34.81.00.00.<48 × 0x20>.00` | TEXT (`0x81`) | `""` (empty / no active alarm) |
| `ALARM_04` | `34.81.00.00.<48 × 0x20>.00` | TEXT (`0x81`) | `""` (empty / no active alarm) |
| `LOCKTIMR` | `07.80.00.00.00.00.00.00` | FLOAT | `0` |
| `TEMP_OAT` | `07.80.00.00.42.83.EE.98` | FLOAT | `65.966` |
| `TEMP_EVP` | `07.80.00.00.42.85.BF.0A` | FLOAT | `66.8731` |
| `ODU_DEFR` | `07.80.00.00.00.00.00.00` | FLOAT | `0` |
| `ODURCS1H` | `07.80.00.00.42.D2.00.00` | FLOAT | `105` |
| `ODURCS2H` | `07.80.00.00.3F.80.00.00` | FLOAT | `1` |
| `ODURHS1H` | `07.80.00.00.40.00.00.00` | FLOAT | `2` |
| `ODURHS2H` | `07.80.00.00.40.00.00.00` | FLOAT | `2` |
| `ODURCS1C` | `07.80.00.00.41.E8.00.00` | FLOAT | `29` |
| `ODURCS2C` | `07.80.00.00.40.40.00.00` | FLOAT | `3` |
| `ODURHS1C` | `07.80.00.00.41.60.00.00` | FLOAT | `14` |
| `ODURHS2C` | `07.80.00.00.40.E0.00.00` | FLOAT | `7` |
| `ODULCS1H` | `07.80.00.00.45.C8.F0.00` | FLOAT | `6430` |
| `ODULCS2H` | `07.80.00.00.44.56.00.00` | FLOAT | `856` |
| `ODULHS1H` | `07.80.00.00.45.6C.50.00` | FLOAT | `3781` |
| `ODULHS2H` | `07.80.00.00.45.A6.58.00` | FLOAT | `5323` |
| `ODULCS1C` | `07.80.00.00.45.7F.70.00` | FLOAT | `4087` |
| `ODULCS2C` | `07.80.00.00.44.59.00.00` | FLOAT | `868` |
| `ODULHS1C` | `07.80.00.00.46.32.80.00` | FLOAT | `11424` |
| `ODULHS2C` | `07.80.00.00.45.C5.D0.00` | FLOAT | `6330` |
| `ODURDEFC` | `07.80.00.00.3F.80.00.00` | FLOAT | `1` |
| `ODULDEFC` | `07.80.00.00.44.8F.20.00` | FLOAT | `1145` |
| `ODU_DAYS` | `07.80.00.00.45.0F.D0.00` | FLOAT | `2301` |
| `MAXSPEED` | `07.80.00.00.45.2F.00.00` | FLOAT | `2800` |
| `MIN__RPM` | `07.80.00.00.44.C8.00.00` | FLOAT | `1600` |
| `CMP_TYPE` | `07.80.00.00.3F.80.00.00` | FLOAT | `1` |
| `U__INPUT` | `08.82.00.00.01.03.59.65.73` | ENUM_TEXT (`0x82`) | `1` (`Yes`) |
| `ISCSPEED` | `07.80.00.00.44.FF.60.00` | FLOAT | `2043` |
| `TEMP_CPT` | `07.80.00.00.42.4E.C3.97` | FLOAT | `51.691` |
| `EXACTUAL` | `07.80.00.00.42.C0.00.00` | FLOAT | `96` |
| `EXVSUPER` | `07.80.00.00.42.70.00.00` | FLOAT | `60` |
| `TEMP_EVP` | `07.80.00.00.42.A5.BC.4F` | FLOAT | `86.8678` |
| `TEMP_OST` | `07.80.00.00.42.DF.E8.D5` | FLOAT | `111.955` |
| `TEMP_SST` | `07.80.00.00.41.FF.85.50` | FLOAT | `31.9401` |
| `PRES_SUC` | `07.80.00.00.42.E7.89.E2` | FLOAT | `115.769` |
| `SP_AVAIL` | `07.80.00.00.3F.80.00.00` | FLOAT | `1` |

<details>
  <summary>Raw Data Response</summary>

## Command 6 0x400 to 0x380 ALARM_01 to ALARM_04
34.81.00.00.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.00.34.81.00.00.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.00.34.81.00.00.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.00.34.81.00.00.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.20.00
## Command 6 0x400 to 0x380 LOCKTIMR to ODU_DEFR
07.80.00.00.00.00.00.00.07.80.00.00.42.83.EE.98.07.80.00.00.42.85.BF.0A.07.80.00.00.00.00.00.00
## Command 6 0x400 to 0x380 ODURCS1H to U__INPUT
07.80.00.00.42.D2.00.00.07.80.00.00.3F.80.00.00.07.80.00.00.40.00.00.00.07.80.00.00.40.00.00.00.07.80.00.00.41.E8.00.00.07.80.00.00.40.40.00.00.07.80.00.00.41.60.00.00.07.80.00.00.40.E0.00.00.07.80.00.00.45.C8.F0.00.07.80.00.00.44.56.00.00.07.80.00.00.45.6C.50.00.07.80.00.00.45.A6.58.00.07.80.00.00.45.7F.70.00.07.80.00.00.44.59.00.00.07.80.00.00.46.32.80.00.07.80.00.00.45.C5.D0.00.07.80.00.00.3F.80.00.00.07.80.00.00.44.8F.20.00.07.80.00.00.45.0F.D0.00.07.80.00.00.45.2F.00.00.07.80.00.00.44.C8.00.00.07.80.00.00.3F.80.00.00.08.82.00.00.01.03.59.65.73
## Command 6 0x400 to 0x380 ISCSPEED to SP_AVAIL
07.80.00.00.44.FF.60.00.07.80.00.00.42.4E.C3.97.07.80.00.00.42.C0.00.00.07.80.00.00.42.70.00.00.07.80.00.00.42.A5.BC.4F.07.80.00.00.42.DF.E8.D5.07.80.00.00.41.FF.85.50.07.80.00.00.42.E7.89.E2.07.80.00.00.3F.80.00.00

</details>

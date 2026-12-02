Below are models with known/tested ESPHome-econet compatibiilty.

## Heat Pump Water Heaters
| Type | Series | Model Number | 12V on Pin6 | Notes |
|--------------|-----------|------------|------------|------------|
| ProTerra Hybrid Electric Water Heater | Professional Prestige | PROPH80 T2 RH375-30 | NO |  |
| ProTerra Hybrid Electric Water Heater | Professional Prestige | PROPH80 T2 RH400-30 | NO |  |
| ProTerra Hybrid Electric Water Heater | Professional Prestige | PROPH65 T2 RH375-SO | NO |  |
| ProTerra Hybrid Electric Water Heater | Professional Prestige | PROPH50 T2 RH375-30 | NO |  |
| ProTerra Hybrid Electric Water Heater | Professional Prestige | CPROPH50 T2 RH400-SO | NO |  |
| Hybrid Electric Water Heater | Professional Prestige | PROPH50 T2 RH245 / PRO H50 T2 RH245 BM | YES | Bus address `0x1000` (auto-discovered); may require a 120-ohm resistor across A and B on M5Stack A131 |
| ProTerra Hybrid Electric Water Heater | Performance Platinum  | XE50T10H45U0        | NO |  |
| ProTerra Hybrid Electric Water Heater | Performance Platinum  | XE50T12EH45U0       | YES |  |
| Professional Ultra Hybrid Electric Water Heater | Professional Ultra | PROUH80 T2 RU350 D | YES |  |
| ProTerra Hybrid Electric Water Heater | Performance Platinum  | XE65T10HS45U1       | NO |  |
| ProTerra Hybrid Electric Water Heater | Performance Platinum  | XE50T10H45U1        | NO |  |
| ProTerra Hybrid Electric Water Heater | Performance Platinum  | XE65T10H45U1        | NO |  |


## Tankless Water Heaters
| Type | Series | Model Number | 12V on Pin6 | Notes |
|--------------|-----------|------------|------------|------------|
| LP Indoor Tankless Water Heater | Performance Platinum | ECOH180DVLP-2 | NO |  |
| Indoor Tankless Water Heater | Ikonic | RTGH-SR11i | NO | Two RJ11 ports on the side of the control unit, under the cover; use the top one |


## Electric Tank Water Heaters
| Type | Series | Model Number |
|--------------|-----------|------------|
| Gladiator | Performance Platinum | XE50T12CS55U0  |
| Gladiator | Performance Platinum | XE40M12CS55U1  |
| Gladiator | Performance Platinum | XE40M12CG45U0  |

## HVAC Units
| Type | Series | Model Number |
|--------------|-----------|------------|
| Furnace | Endeavor Classic |  R801V1255A24UH |
| Heat Pump | Endeavor Prestige |  RD18AY48AJVC|
| Furnace | Endeavor Classic Plus | R962V0703A17M4SCAP |
| Air Conditioner (ODU) | Endeavor Classic Plus iM | RA16AZ |
| Furnace | Prestige | R96VA0702317MSA |
| Furnace | - | S98MV0703A17UPSJAP |
| Heat Pump (ODU) | - | RD18AY36AJVCA |
| Zone Control Board | - | REPNL700ZON |
| Thermostat | - | CETST800SYS |
| Zone Thermostat | - | RECTL800ZON |

## Units with an RJ45 Connector

Some older units use an RJ45 jack rather than RJ11/RJ12.

| Type | Model Number | 12V Available | Notes |
|--------------|------------|------------|------------|
| Heat Pump Water Heater | HB50ES | YES |  |

For the HB50ES, using the standard T-568B RJ45 pinout:

* `B` = Blue
* `A` = Blue/White
* `G` = Green
* `12V` = Brown/White

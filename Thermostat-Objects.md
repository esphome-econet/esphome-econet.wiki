# Thermostat Objects (`AC-RHUI-03-03-09.bin`)

Complete unfiltered object descriptor table decoded directly from the Rheem EcoNet Smart Thermostat firmware `AC-RHUI-03-03-09.bin` (EcoNet address `0x380`, 1,152 entries total, including internal PID gains, ADC counts, and touch calibration registers).

> **Note:** Extracted from firmware only — not tested against live HVAC hardware. Availability of equipment-specific objects depends on installed components (heat pump, furnace, air handler, humidifier, HRV/ERV, zoning, A2L sensors, ZMOD IAQ chip). See [Objects](https://github.com/esphome-econet/esphome-econet/wiki/Objects#thermostat-hvac) for categorized tables of the most useful HVAC datapoints and the Python script used to generate this list.

| # | Datapoint | Type | Access | Description | Range / Enum Values |
| ---: | --- | --- | --- | --- | --- |
| 0 | `PRODMODN` | `TEXT` | RW | Product Model Number: | len `32` |
| 1 | `PRODSERN` | `TEXT` | RW | Product Serial Number: | len `32` |
| 2 | `SCRNLOCK` | `ENUM` | RW | Screen Lock ? | `0:No`, `1:Yes` |
| 3 | `DISPUNIT` | `ENUM` | RW | Temperature Display | `0:Fahrenheit`, `1:Celsius` |
| 4 | `ENAHSETP` | `ENUM` | RW | Enable Heat Set Point | `0:No`, `1:Yes` |
| 5 | `ENACSETP` | `ENUM` | RW | Enable Cool Set Point | `0:No`, `1:Yes` |
| 6 | `ALRMBEEP` | `ENUM` | RW | Alarm Beep Enable ? | `0:No`, `1:Yes` |
| 7 | `TEMPOFFS` | `FLOAT` | RW | Temperature Offset | `-9.5..9.5` |
| 8 | `RELHOFFS` | `FLOAT` | RW | Relative Humidity Offset | `-30..30` |
| 9 | `COOLSETP` | `FLOAT` | RW | Cool Set Point | `52..92` |
| 10 | `HEATSETP` | `FLOAT` | RW | Heat Set Point | `50..90` |
| 11 | `DEADBAND` | `FLOAT` | RW | Set Point Deadband | `0..6` |
| 12 | `STAT_FAN` | `ENUM` | RW | Thermostat Fan Control | `0:Off`, `1:Low`, `2:Med.Lo`, `3:Medium`, `4:Med.Hi`, `5:High` |
| 13 | `STATNFAN` | `ENUM` | RW | Fan Speed if No Schedule | `0:Auto`, `1:Low`, `2:Med.Lo`, `3:Medium`, `4:Med.Hi`, `5:High` |
| 14 | `STATMODE` | `ENUM` | RW | Thermostat Mode | `0:Heating`, `1:Cooling`, `2:Auto`, `3:Fan Only`, `4:Off`, `5:Emergency Heat` |
| 15 | `STATHEAT` | `ENUM` | RW | Heat Source |  |
| 16 | `SCHEDULE` | `ENUM` | RW | Follow Schedule ? | `0:No`, `1:Yes` |
| 17 | `SMARTREC` | `ENUM` | RW | Smooth Arrival Enabled ? | `0:No`, `1:Yes` |
| 18 | `SCHEDOVR` | `FLOAT` | RW | Schedule Override Time | `1..10` |
| 19 | `SCHEDULS` | `RAW` | RW | Schedules | len `113` |
| 20 | `ODAIRADJ` | `FLOAT` | RW | ODU Airflow Cool Adjust | `-5..4` |
| 21 | `VACAENAB` | `ENUM` | RW | Vacation Schedule Enable | `0:No`, `1:Yes` |
| 22 | `VACA_FAN` | `ENUM` | RW | Vacation Fan Control | `0:Off`, `1:Low`, `2:Med.Lo`, `3:Medium`, `4:Med.Hi`, `5:High` |
| 23 | `COOLVACA` | `FLOAT` | RW | Vacation Cool Set Point | `52..92` |
| 24 | `HEATVACA` | `FLOAT` | RW | Vacation Heat Set Point | `50..90` |
| 25 | `COOLSAVE` | `FLOAT` | RW | Vacation Cool SetPt Save | `52..92` |
| 26 | `HEATSAVE` | `FLOAT` | RW | Vacation Heat SetPt Save | `50..90` |
| 27 | `VACASTIM` | `FLOAT` | RW | Vacation Start Time | `0..95` |
| 28 | `VACAETIM` | `FLOAT` | RW | Vacation End Time | `0..95` |
| 29 | `VACASDAY` | `FLOAT` | RW | Vacation Start Day | `1..31` |
| 30 | `VACAEDAY` | `FLOAT` | RW | Vacation End Day | `1..31` |
| 31 | `VACASMON` | `FLOAT` | RW | Vacation Start Month | `0..11` |
| 32 | `VACAEMON` | `FLOAT` | RW | Vacation End Month | `0..11` |
| 33 | `VACASYOC` | `FLOAT` | RW | Vacation Start Year | `17..99` |
| 34 | `VACAEYOC` | `FLOAT` | RW | Vacation End Year | `17..99` |
| 35 | `AWAYMODE` | `ENUM` | RW | Away Mode Enabled | `0:No`, `1:Yes` |
| 36 | `R_SERCAL` | `FLOAT` | RW | Service Call | `1..36` |
| 37 | `R_AIRFLT` | `FLOAT` | RW | Air Filter | `1..18` |
| 38 | `R_HUMPAD` | `FLOAT` | RW | Humidifier Pad | `1..24` |
| 39 | `R_UVLITE` | `FLOAT` | RW | UV Lights | `1..48` |
| 40 | `RESERCAL` | `ENUM` | RW | ServiceCall Alert Enable | `0:disabled`, `1:enabled` |
| 41 | `REAIRFLT` | `ENUM` | RW | Air Filter Alert Enable | `0:disabled`, `1:enabled` |
| 42 | `REHUMPAD` | `ENUM` | RW | Hum.Pad Alert Enable | `0:disabled`, `1:enabled` |
| 43 | `REUVLITE` | `ENUM` | RW | UV Lights Alert Enable | `0:disabled`, `1:enabled` |
| 44 | `RRSERCAL` | `FLOAT` | RW | Service Call Timer Blocs | `0..65535` |
| 45 | `RRAIRFLT` | `FLOAT` | RW | Air Filter Timer Blocks | `0..65535` |
| 46 | `RRHUMPAD` | `FLOAT` | RW | Humid. Pad Timer Blocks | `0..65535` |
| 47 | `RRUVLITE` | `FLOAT` | RW | UV Lights Timer Blocks | `0..65535` |
| 48 | `CI_PHONE` | `TEXT` | RW | Contact Info: Phone # | len `10` |
| 49 | `CI__NAME` | `TEXT` | RW | Contact Info: Name | len `32` |
| 50 | `CI_COMPN` | `TEXT` | RW | Contact Info: Name | len `32` |
| 51 | `CI_EMAIL` | `TEXT` | RW | Contact Info: E-mail | len `40` |
| 52 | `ECOSYSTM` | `RAW` | RO | Econet System Addresses | len `32` |
| 53 | `VACANETB` | `ENUM` | RW | Vacation Broadcast | `0:No`, `1:Yes` |
| 54 | `DST_ENAB` | `ENUM` | RW | Daylight Savings Enable | `0:No`, `1:Yes` |
| 55 | `ELECCNFG` | `ENUM` | RW | Electric Heat Configured | `0:No`, `1:Yes` |
| 56 | `FILTHOUR` | `FLOAT` | RW | Filter Check Hour | `0..23` |
| 57 | `ROOMSNSE` | `ENUM` | RW | S1/S2 Sensor Selection | `0:Not Used`, `1:Remote Room`, `2:Averaged`, `3:Outside Temp` |
| 58 | `BRAND` | `ENUM` | RW | Thermostat Brand | `0:EcoNet`, `1:Rheem`, `2:Ruud`, `3:Friedrich` |
| 59 | `BRANDED` | `ENUM` | RW | Thermostat Brand Saved | `0:No`, `1:Yes` |
| 60 | `INDOORKW` | `FLOAT` | RW | Indoor Unit Power Used | `0..4.29497e+09` |
| 61 | `GAS_USED` | `FLOAT` | RW | Lifetime Gas Used   FT^3 | `0..4.29497e+09` |
| 62 | `FIRSTIME` | `ENUM` | RW | First Time Screen Setup? | `0:No`, `1:Yes` |
| 63 | `BL__ENAB` | `ENUM` | RW | Backlight Enabled? | `0:No`, `1:Yes` |
| 64 | `GAS_RATE` | `FLOAT` | RW | Gas Rate (BTU/Cubic Ft.) | `800..1300` |
| 65 | `ANTICIPT` | `FLOAT` | RW | Anticipator | `-5..5` |
| 66 | `ENABLEAK` | `ENUM` | RW | Enable Ref. Leak Detect? | `0:No`, `1:Yes` |
| 67 | `AUTOTIME` | `FLOAT` | RW | Auto-Changeover Time | `5..60` |
| 68 | `HEATPUMP` | `ENUM` | RW | Heat Pump Installed ? | `0:No`, `1:Yes` |
| 69 | `ODU_OATL` | `FLOAT` | RW | HP Locked Out Below | `-30..55` |
| 70 | `FURNOATL` | `FLOAT` | RW | Furnace Locked Out Above | `0..56` |
| 71 | `MOT_ENAB` | `ENUM` | RO | Proximity Sensing? | `0:No`, `1:Yes` |
| 72 | `AUXHLDOF` | `FLOAT` | RW | Aux Heat Hold Off Time | `0..60` |
| 73 | `ODU_CNFG` | `ENUM` | RW | Outside Unit Selection | `0:none`, `1:EcoNet`, `2:no-com` |
| 74 | `ODUNCSTG` | `ENUM` | RW | ODU non-comm. stages | `1:1 stage`, `2:2 stage` |
| 75 | `ODUNCTYP` | `ENUM` | RW | ODU non-comm.type: | `4:AC`, `5:HP` |
| 76 | `ODUNCSIZ` | `FLOAT` | RW | AC/HP Size: non-comm. | `1.5..5` |
| 77 | `ODU_TYPE` | `FLOAT` | RO | ODU Type: | `3..5` |
| 78 | `ODU_SIZE` | `FLOAT` | RO | AC/HP Size | `2..5` |
| 79 | `HUMDCNFG` | `ENUM` | RW | Enable Humidification ? | `0:No`, `1:Yes` |
| 80 | `HUMSMART` | `ENUM` | RW | Humidity Control | `0:Off`, `1:Low`, `2:Medium`, `3:High` |
| 81 | `HUMDCTRL` | `ENUM` | RW | Humidify During... | `0:Heat`, `1:Heat/Fan`, `2:Heat/Fan/Cool` |
| 82 | `HMFACTOR` | `FLOAT` | RW | Smart Control | `1..9` |
| 83 | `HUMDSETP` | `FLOAT` | RW | Humidify Set Point | `15..46` |
| 84 | `HUM_WFAN` | `ENUM` | RW | Humidify With Fan | `0:Off`, `1:Low`, `2:Med.Lo`, `3:Medium`, `4:Med.Hi`, `5:High` |
| 85 | `DH_DRAIN` | `FLOAT` | RW | Dehumidify Drain Time | `0..61` |
| 86 | `DHUMENAB` | `ENUM` | RW | Dehum: Config Enable | `0:No`, `1:Yes` |
| 87 | `DHUMSETP` | `FLOAT` | RW | Dehum: Config Set Point | `40..60` |
| 88 | `DHUM_OCL` | `FLOAT` | RW | Dehum: Config Over-Cool | `0..5` |
| 89 | `FURNGFAN` | `ENUM` | RW | G Input Fan Control | `0:Off`, `1:Low`, `2:Medium Lo`, `3:Medium`, `4:Medium Hi`, `5:High` |
| 90 | `FAUX1CFG` | `ENUM` | RW |  |  |
| 91 | `FAUX2CFG` | `ENUM` | RW | Aux #2 Config |  |
| 92 | `FAUX1LOG` | `ENUM` | RW | Aux Input #1 Logic | `0:N.O.`, `1:N.C.` |
| 93 | `FAUX2LOG` | `ENUM` | RW | Aux Input #2 Logic | `0:N.O.`, `1:N.C.` |
| 94 | `FDORIENT` | `ENUM` | RW | LED Display Orientation | `0:Upflow`, `1:Downflow` |
| 95 | `FURNBLOD` | `ENUM_NUM` | RW | Furnace Blower Off Delay |  |
| 96 | `FAIRHADJ` | `ENUM` | RW | Hi Heat Airflow Adjust | `0:Lowest Airflow`, `1:Lower Airflow`, `2:None`, `3:Higher Airflow`, `4:Highest Airflow` |
| 97 | `FAIRLADJ` | `ENUM` | RW | Lo Heat Airflow Adjust | `0:Lowest Airflow`, `1:Lower Airflow`, `2:None`, `3:Higher Airflow`, `4:Highest Airflow` |
| 98 | `FAIRFLOW` | `ENUM` | RW | Heating Airflow Select | `0:Comfort`, `1:Efficiency` |
| 99 | `GAS_TYPE` | `ENUM` | RW | Fuel Type | `0:Natural Gas`, `1:Propane` |
| 100 | `ELEVATIN` | `ENUM` | RW | Elevation (feet) | `0:US, CN 0-2000`, `1:US 2001-3000`, `2:CN 2001-4500`, `3:US 3001-4000`, `4:US 4001-5000`, `5:US 5001-6000`, `6:US 6001-7000`, `7:US 7001-8000`, `8:US 8001-9000`, `9:US >9001` |
| 101 | `FURNLOCA` | `ENUM` | RW | Country | `0:United States`, `1:Canada` |
| 102 | `EHSELECT` | `ENUM` | RW | Elec.Heat Airflow Select | `0:Airflow 1`, `1:Airflow 2`, `2:Airflow 3`, `3:Airflow 4` |
| 103 | `ELECSIZE` | `ENUM` | RW | Electric Heater Size | `0:None`, `1:3 KW`, `2:5 KW`, `3:8 KW`, `4:10 KW`, `5:15 KW`, `6:18 KW`, `7:20 KW`, `8:25 KW` |
| 104 | `EXVSHOFF` | `ENUM` | RW | EXV Superheat Offset | `-2:-2`, `-1:-1`, `0:0`, `1:1`, `2:2`, `3:3`, `4:4` |
| 105 | `ELECHEAT` | `ENUM` | RW | Electric Heat Installed? | `0:No`, `1:Yes` |
| 106 | `STATIC01` | `FLOAT` | RW | Filter SP Baseline | `-999..99999` |
| 107 | `MAXCLAMP` | `FLOAT` | RW | Max RPM | `0..8000` |
| 108 | `MAXCLMPH` | `FLOAT` | RW | Max Heating Capacity | `40..250` |
| 109 | `MAXCLMPC` | `FLOAT` | RW | Max Cooling Capacity | `40..250` |
| 110 | `UTIL_CFG` | `ENUM` | RW | Utility Input Enabled? | `0:No`, `1:Yes` |
| 111 | `FILTTYPE` | `ENUM` | RW | Filter Type | `0:Media`, `1:EAC`, `2:EAC w/Media` |
| 112 | `ZONEENAB` | `ENUM` | RW | Zoning Enabled ? | `0:No`, `1:Yes` |
| 113 | `ZSCHEDUL` | `ENUM` | RW | Zone Schedules Aligned? | `0:No`, `1:Yes` |
| 114 | `ZON1SIZE` | `FLOAT` | RW | Zone 1 Size | `0..1` |
| 115 | `ZON2SIZE` | `FLOAT` | RW | Zone 2 Size | `0..1` |
| 116 | `ZON3SIZE` | `FLOAT` | RW | Zone 3 Size | `0..1` |
| 117 | `ZON4SIZE` | `FLOAT` | RW | Zone 4 Size | `0..1` |
| 118 | `ZON5SIZE` | `FLOAT` | RW | Zone 5 Size | `0..1` |
| 119 | `ZON6SIZE` | `FLOAT` | RW | Zone 6 Size | `0..1` |
| 120 | `CLSDSIZE` | `FLOAT` | RW | Leakage Size | `0..1` |
| 121 | `ZON1_LIN` | `RAW` | RW | Zone 1 CFM Linear Corr. | len `32` |
| 122 | `ZON2_LIN` | `RAW` | RW | Zone 2 CFM Linear Corr. | len `32` |
| 123 | `ZON3_LIN` | `RAW` | RW | Zone 3 CFM Linear Corr. | len `32` |
| 124 | `ZON4_LIN` | `RAW` | RW | Zone 4 CFM Linear Corr. | len `32` |
| 125 | `ZON5_LIN` | `RAW` | RW | Zone 5 CFM Linear Corr. | len `32` |
| 126 | `ZON6_LIN` | `RAW` | RW | Zone 6 CFM Linear Corr. | len `32` |
| 127 | `Z1_NOISE` | `ENUM` | RW | Zone 1 Airflow Setting | `0:Unlimited`, `1:High`, `2:Medium-High`, `3:Medium`, `4:Medium-Low`, `5:Low` |
| 128 | `Z2_NOISE` | `ENUM` | RW | Zone 2 Airflow Setting | `0:Unlimited`, `1:High`, `2:Medium-High`, `3:Medium`, `4:Medium-Low`, `5:Low` |
| 129 | `Z3_NOISE` | `ENUM` | RW | Zone 3 Airflow Setting | `0:Unlimited`, `1:High`, `2:Medium-High`, `3:Medium`, `4:Medium-Low`, `5:Low` |
| 130 | `Z4_NOISE` | `ENUM` | RW | Zone 4 Airflow Setting | `0:Unlimited`, `1:High`, `2:Medium-High`, `3:Medium`, `4:Medium-Low`, `5:Low` |
| 131 | `Z5_NOISE` | `ENUM` | RW | Zone 5 Airflow Setting | `0:Unlimited`, `1:High`, `2:Medium-High`, `3:Medium`, `4:Medium-Low`, `5:Low` |
| 132 | `Z6_NOISE` | `ENUM` | RW | Zone 6 Airflow Setting | `0:Unlimited`, `1:High`, `2:Medium-High`, `3:Medium`, `4:Medium-Low`, `5:Low` |
| 133 | `ZHUM_AVG` | `ENUM` | RW | Humidity Sensor to Use | `0:Zone 1`, `1:Average All Zones`, `2:Zone 2`, `3:Zone 3`, `4:Zone 4`, `5:Zone 5`, `6:Zone 6` |
| 134 | `Z1__NAME` | `TEXT` | RW | Zone 1 Name Text | len `17` |
| 135 | `Z2__NAME` | `TEXT` | RW | Zone 2 Name Text | len `17` |
| 136 | `Z3__NAME` | `TEXT` | RW | Zone 3 Name Text | len `17` |
| 137 | `Z4__NAME` | `TEXT` | RW | Zone 4 Name Text | len `17` |
| 138 | `Z5__NAME` | `TEXT` | RW | Zone 5 Name Text | len `17` |
| 139 | `Z6__NAME` | `TEXT` | RW | Zone 6 Name Text | len `17` |
| 140 | `ZONE_ALL` | `ENUM` | RW | All Zones Follow Zone 1? | `0:No`, `1:Yes` |
| 141 | `BYP__LIM` | `FLOAT` | RO | Bypass Temp Limit | `100..160` |
| 142 | `ZOVRCOND` | `FLOAT` | RW | Over-Conditioning | `0..11` |
| 143 | `EQP_NAME` | `TEXT` | RW | Zone 1 Name Text | len `17` |
| 144 | `BYPASS2Z` | `ENUM` | RW | Bypass Damper Installed? | `0:No`, `1:Yes` |
| 145 | `OATSELCT` | `ENUM` | RW | Outside Temp Selection? | `0:Internet`, `1:Equipment` |
| 146 | `COOL_MIN` | `FLOAT` | RW | Cool Set Point Minimum | `52..92` |
| 147 | `HEAT_MAX` | `FLOAT` | RW | Heat Set Point Maximum | `52..92` |
| 148 | `AUX_DEFR` | `ENUM` | RW | Aux Heat For Defrost: | `0:None`, `1:On`, `2:1 Stage`, `3:2 Stages` |
| 149 | `FIRST_DA` | `ENUM` | RW | First Duct Assess Done | `0:No`, `1:Yes` |
| 150 | `FAN_MODE` | `ENUM` | RO | Fan Mode: | `0:Continuous`, `1:Timed, 10 min.`, `2:Timed, 20 min.`, `3:Timed, 30 min.`, `4:Timed, 40 min.` |
| 151 | `FURNCLMP` | `FLOAT` | RW | Max. Furnace Capacity: | `40..100` |
| 152 | `REVVALVE` | `ENUM` | RW | Reversing Valve Logic: | `0:B Type`, `1:O Type` |
| 153 | `MODELOCK` | `ENUM` | RW | Mode Lock? | `0:No`, `1:Yes` |
| 154 | `HRV__SET` | `ENUM` | RW | Ventilator Setting: | `0:Off`, `1:Smart`, `2:Low`, `3:High`, `4:15 Min/Hr Lo`, `5:15 Min/Hr Hi`, `6:30 Min/Hr Lo`, `7:30 Min/Hr Hi`, `8:45 Min/Hr Lo`, `9:45 Min/Hr Hi`, `10:Schedule` |
| 155 | `HRVSCHED` | `RAW` | RW | Ventilator Schedule: | len `4` |
| 156 | `AUTOANTI` | `ENUM` | RW | Anticipator | `0:-5`, `1:-4`, `2:-3`, `3:-2`, `4:-1`, `5:Auto`, `6:0`, `7:1`, `8:2`, `9:3`, `10:4`, `11:5` |
| 157 | `DUCTAOFF` | `ENUM` | RW | Zone Measurement? | `0:Weekly`, `1:Monthly`, `2:2 Months`, `3:3 Months`, `4:Never` |
| 158 | `HRVEXIST` | `ENUM` | RO | HRV/ERV Present?: | `0:Unknown`, `1:Yes`, `2:No` |
| 159 | `HYDROCFM` | `FLOAT` | RW | Hydronic Airflow: | `300..2000` |
| 160 | `FAIRH_M1` | `ENUM` | RW | Hi Heat Rise Adjust | `0:Factory`, `1:+7`, `2:Side Return`, `3:+12` |
| 161 | `FAIRL_M1` | `ENUM` | RW | Lo Heat Rise Adjust | `0:Factory`, `1:+7`, `2:Side Return`, `3:+12` |
| 162 | `ODAIHADJ` | `FLOAT` | RW | ODU Airflow Heat Adjust: | `-5..4` |
| 163 | `CAPCLAMP` | `FLOAT` | RW | Capacity Clamp (Tons): | `1..5` |
| 164 | `HUMD_CFM` | `FLOAT` | RW | Min CFM to Humidify: | `300..2000` |
| 165 | `DR_TOFFS` | `FLOAT` | RW | Max. DR Temp. Offset: | `0..20` |
| 166 | `Z1CFMLIM` | `FLOAT` | RW | Zone 1 CFM Limit | `150..2000` |
| 167 | `Z2CFMLIM` | `FLOAT` | RW | Zone 2 CFM Limit | `150..2000` |
| 168 | `Z3CFMLIM` | `FLOAT` | RW | Zone 3 CFM Limit | `150..2000` |
| 169 | `Z4CFMLIM` | `FLOAT` | RW | Zone 4 CFM Limit | `150..2000` |
| 170 | `Z5CFMLIM` | `FLOAT` | RW | Zone 5 CFM Limit | `150..2000` |
| 171 | `Z6CFMLIM` | `FLOAT` | RW | Zone 6 CFM Limit | `150..2000` |
| 172 | `RES_CADJ` | `FLOAT` | RW | Airflow Cool Adjust | `-2..7` |
| 173 | `RES_HADJ` | `FLOAT` | RW | Airflow Heat (HP) Adjust | `-2..7` |
| 174 | `ESTG2_ON` | `FLOAT` | RW | Electric Ht. 2nd Stg On | `0..10` |
| 175 | `ESTG2OFF` | `FLOAT` | RW | Electric Ht. 2nd Stg Off | `0..10` |
| 176 | `ESTG3_ON` | `FLOAT` | RW | Electric Ht. 3rd Stg On | `0..10` |
| 177 | `ESTG3OFF` | `FLOAT` | RW | Electric Ht. 3rd Stg Off | `0..10` |
| 178 | `SWVEROLD` | `TEXT` | RW | Previous Software Ver. | len `17` |
| 179 | `RMSNSWCH` | `ENUM` | RW | Room Sensor Switched? | `0:No`, `1:Yes` |
| 180 | `REHEATEN` | `ENUM` | RW | Reheat Dehumidification: | `0:No`, `1:Yes` |
| 181 | `CI_URL` | `TEXT` | RW | Contact Info: URL | len `184` |
| 182 | `FURN_END` | `ENUM` | RW | End Heat Cycle w/Furnace | `0:No`, `1:Yes` |
| 183 | `BOOSTMOD` | `ENUM` | RW | Comfort Boost Mode? | `0:No`, `1:Yes` |
| 184 | `PERSISTE` | `RAW` | RW | Persistance End | len `8` |
| 185 | `PRODLOCA` | `TEXT` | RW | Product Location: | len `32` |
| 186 | `PRODDESC` | `TEXT` | RW | Product Description: | len `32` |
| 187 | `DEBUG` | `ENUM` | RW | Access to low level data | `0:No`, `1:Yes` |
| 188 | `LIMITOVR` | `ENUM` | RW | Limit constrain override | `0:No`, `1:Yes` |
| 189 | `FORCEOVR` | `ENUM` | RW | Force constrain override | `0:No`, `1:Yes` |
| 190 | `EE_WRITE` | `FLOAT` | RW | Config write counter: | `0..999999` |
| 191 | `SCI6_BUS` | `FLOAT` | RW | SCI6 Bus | `0..239` |
| 192 | `INSTANCE` | `FLOAT` | RW | SCI6 product instance | `1..64` |
| 193 | `ALARM_BC` | `ENUM` | RW | Alarm Broadcast Enable | `0:No`, `1:Yes` |
| 194 | `RHOFFSET` | `FLOAT` | RW | RH Offset Correction % | `-50..50` |
| 195 | `SCI6DLAY` | `FLOAT` | RW | Transmit delay tester | `38..255` |
| 196 | `AVERAGE` | `FLOAT` | RW | A2D weighting: | `1..1024` |
| 197 | `AVERAGRH` | `FLOAT` | RW | A2D weight humidity sens | `1..16384` |
| 198 | `A2DCAVER` | `FLOAT` | RW | A2D weight for temp sens | `1..16384` |
| 199 | `T1T2OFFS` | `FLOAT` | RW | T2 Equilibrium Offset | `-10..10` |
| 200 | `TEMP_SMD` | `FLOAT` | RW | Stat.Mean Diff. [T1-T2] | `-10..100` |
| 201 | `FORCESYS` | `ENUM` | RW | Force Sys Manager Role? | `0:No`, `1:Yes` |
| 202 | `A2D_SAVE` | `FLOAT` | RW | SPT Slightly Avg. Gain | `0..20000` |
| 203 | `LCDLOPWM` | `FLOAT` | RW | LCD Backlight Intensity | `0..100` |
| 204 | `CAP_ADDR` | `FLOAT` | RW | Cap Touch i2c Address | `0..255` |
| 205 | `BUZZFREQ` | `FLOAT` | RW | Buzzer Frequency Select | `100..65535` |
| 206 | `CLIKFREQ` | `FLOAT` | RW | Click Frequency Select | `100..65535` |
| 207 | `WIFIINST` | `FLOAT` | RW | WiFi Module Instance | `1..64` |
| 208 | `TOUCHES` | `FLOAT` | RW | Consecutive Touches | `0..255` |
| 209 | `ACCDATIM` | `FLOAT` | RW | Accumulated DA Time | `0..4.29497e+09` |
| 210 | `AH__DATA` | `RAW` | RO | AH Model Data Bytestream | len `185` |
| 211 | `COEFTABL` | `RAW` | RO | AH Coeff. Table Bytestrm | len `120` |
| 212 | `CLIMATET` | `ENUM` | RW | C-T Translator Attach | `0:No`, `1:Yes` |
| 213 | `AHYDRONC` | `ENUM` | RW | Hydronic Heat Installed? | `0:No`, `1:Yes` |
| 214 | `RGBRBACK` | `FLOAT` | RW | RGB Red - Background | `0..255` |
| 215 | `RGBGBACK` | `FLOAT` | RW | RGB Green - Background | `0..255` |
| 216 | `RGBBBACK` | `FLOAT` | RW | RGB Blue - Background | `0..255` |
| 217 | `DATETIMX` | `FLOAT` | RW | Date & Time - Start X | `0..480` |
| 218 | `FRAMSETX` | `FLOAT` | RW | Set Point Frame X Start | `0..480` |
| 219 | `FRAMSETY` | `FLOAT` | RW | Set Point Frame Y Start | `0..272` |
| 220 | `TEMPXPOS` | `FLOAT` | RW | Temperature X center | `0..480` |
| 221 | `TEMPYPOS` | `FLOAT` | RW | Temperature Y center | `0..272` |
| 222 | `BACKGRND` | `ENUM` | RW | Background Theme Color | `0:default`, `1:color02`, `2:color03`, `3:color04`, `4:color05`, `5:color06`, `6:color07`, `7:color08`, `8:color09`, `9:color10`, `10:color11`, `11:color12` |
| 223 | `DST_DONE` | `ENUM` | RW | Daylight Savings Changed | `0:No`, `1:Yes` |
| 224 | `FC__CHCK` | `ENUM` | RW | Perform Frozen Coil | `0:No`, `1:Yes` |
| 225 | `SUCTTIME` | `FLOAT` | RW | Stable Suction Pres Time | `0..65535` |
| 226 | `LEAKTIME` | `FLOAT` | RW | Post Leak Lockout Time | `0..65535` |
| 227 | `T_OFF_K1` | `FLOAT` | RW | Temp Offset Constant 1 | `-999..999` |
| 228 | `T_OFF_K2` | `FLOAT` | RW | Temp Offset Constant 2 | `-999..999` |
| 229 | `T_OFF_K3` | `FLOAT` | RW | Temp Offset Constant 3 | `-999..999` |
| 230 | `TCONSTNT` | `FLOAT` | RW | Space Temp Time Constant | `0..200000` |
| 231 | `TEXPTIME` | `FLOAT` | RW | Temp Exponent Time | `0..65535` |
| 232 | `ANT_TIME` | `FLOAT` | RW | Antenna Rotate Time | `0..65535` |
| 233 | `NTC_K1_1` | `FLOAT` | RW | NTC Coeff K1, sensor 1 | `-999..999` |
| 234 | `NTC_K2_1` | `FLOAT` | RW | NTC Coeff K2, sensor 1 | `-999..999` |
| 235 | `NTC_K3_1` | `FLOAT` | RW | NTC Coeff K3, sensor 1 | `-999..999` |
| 236 | `NTC_K4_1` | `FLOAT` | RW | NTC Coeff K4, sensor 1 | `-999..999` |
| 237 | `NTC_K1_2` | `FLOAT` | RW | NTC Coeff K1, sensor 2 | `-999..999` |
| 238 | `NTC_K2_2` | `FLOAT` | RW | NTC Coeff K2, sensor 2 | `-999..999` |
| 239 | `NTC_K3_2` | `FLOAT` | RW | NTC Coeff K3, sensor 2 | `-999..999` |
| 240 | `NTC_K4_2` | `FLOAT` | RW | NTC Coeff K4, sensor 2 | `-999..999` |
| 241 | `AGNCYTST` | `ENUM` | RW | Enable Agency Test Mode | `0:No`, `1:Yes` |
| 242 | `SYSLEARN` | `ENUM` | RW | System Learned ? | `0:No`, `1:Yes` |
| 243 | `KWH_DALY` | `RAW` | RW | KWH Used Daily | len `62` |
| 244 | `GAS_DALY` | `RAW` | RW | Gas Used Daily | len `62` |
| 245 | `REMOTAVG` | `FLOAT` | RW | Remote Sensor Avg Weight | `0..16384` |
| 246 | `HTSETDAY` | `FLOAT` | RW | Avg Heat Set Point 24Hr. | `50..90` |
| 247 | `CLSETDAY` | `FLOAT` | RW | Avg Cool Set Point 24Hr. | `50..90` |
| 248 | `SPT__DAY` | `FLOAT` | RW | Avg Space Temp 24Hr. | `0..99` |
| 249 | `HTCAPDAY` | `FLOAT` | RW | Heat Capacity Accum.24Hr | `0..100` |
| 250 | `CLCAPDAY` | `FLOAT` | RW | Cool Capacity Accum.24Hr | `0..100` |
| 251 | `ELEC_DAY` | `FLOAT` | RW | Electric Capacity 24Hr. | `0..9999` |
| 252 | `HTSETAVG` | `FLOAT` | RW | Avg Heat Set Point | `50..90` |
| 253 | `CLSETAVG` | `FLOAT` | RW | Avg Cool Set Point | `50..90` |
| 254 | `SPT__AVG` | `FLOAT` | RW | Avg Space Temp Accum. | `0..99` |
| 255 | `HTCAPAVG` | `FLOAT` | RW | Heat Capacity Accum. | `0..100` |
| 256 | `CLCAPAVG` | `FLOAT` | RW | Cool Capacity Accum. | `0..100` |
| 257 | `ELEC_AVG` | `FLOAT` | RW | Electric Capacity Accum. | `0..9999` |
| 258 | `EHEATAVG` | `FLOAT` | RW | Eheat Capacity Accum. | `0..9999` |
| 259 | `REHEATKW` | `FLOAT` | RW | Reheat Energy Accum. | `0..99999` |
| 260 | `EHEATDAY` | `FLOAT` | RW | Eheat Capacity 24Hr. | `0..9999` |
| 261 | `ENERGYSC` | `ENUM` | RW | Energy Screens Active? | `0:No`, `1:Yes` |
| 262 | `HLDSPTIM` | `FLOAT` | RW | Space Temp Hold Time | `0..65535` |
| 263 | `DRCANCEL` | `FLOAT` | RW | DR Cancel Timer | `0..65535` |
| 264 | `DR_CYOAT` | `FLOAT` | RW | DR OAT for Cycling | `-40..120` |
| 265 | `SAT_COOL` | `FLOAT` | RW | SAT Cooling Limit: | `-50..50` |
| 266 | `SAT_HEAT` | `FLOAT` | RW | SAT Aux. Heat Limit | `0..255` |
| 267 | `SAT_HPHT` | `FLOAT` | RW | SAT Heat Pump Limit: | `0..255` |
| 268 | `SAT_HYHT` | `FLOAT` | RW | SAT Hydronic Limit: | `0..255` |
| 269 | `EQUPTIME` | `FLOAT` | RW | SAT Alert Run Time: | `0..65535` |
| 270 | `SAT_TIME` | `FLOAT` | RW | SAT Error Time: | `0..65535` |
| 271 | `LEAKTIME` | `FLOAT` | RW | Post Leak Lockout Time | `0..65535` |
| 272 | `A2LFTCTR` | `FLOAT` | RW | A2L Fault Counter | `0..65535` |
| 273 | `SUPPENAB` | `ENUM` | RW | Supply Temp Diagnostic? | `0:No`, `1:Yes` |
| 274 | `CFM_RAMP` | `FLOAT` | RW | CFM Ramp Rate/Second | `0..1` |
| 275 | `HPBONTIM` | `FLOAT` | RW | HP Blower On Delay | `0..255` |
| 276 | `HPBONSST` | `FLOAT` | RW | HP Blw On Sat. Liq. Temp | `0..250` |
| 277 | `MAXC_LIM` | `FLOAT` | RW | Max Cooling Clamp | `0..250` |
| 278 | `MAXH_LIM` | `FLOAT` | RW | Max Heating Clamp | `0..250` |
| 279 | `ODU__PID` | `FLOAT` | RW | ODU PID Algorithm | `0..1` |
| 280 | `ODUHIGH2` | `FLOAT` | RW | ODU PID High 2 Trip | `0..6` |
| 281 | `ODUHIGH1` | `FLOAT` | RW | ODU PID High 1 Trip | `0..6` |
| 282 | `ODUDEAD2` | `FLOAT` | RW | ODU PID Dead Band 2 | `-2..2` |
| 283 | `ODUDEAD1` | `FLOAT` | RW | ODU PID Dead Band 1 | `-2..2` |
| 284 | `ODU_LOW1` | `FLOAT` | RW | ODU PID Low 1 Trip | `-6..0` |
| 285 | `ODU_LOW2` | `FLOAT` | RW | ODU PID Low 2 Trip | `-6..0` |
| 286 | `ODUTDEAD` | `FLOAT` | RW | ODU PID Trend Deadband | `0..6` |
| 287 | `ODUG__1A` | `FLOAT` | RW | ODU Error Gain 1 A | `-1000..1000` |
| 288 | `ODUGB_1A` | `FLOAT` | RW | ODU Error Gain 1 A Boost | `-1000..1000` |
| 289 | `ODUG__1B` | `FLOAT` | RW | ODU Trend Gain 1 B | `-1000..1000` |
| 290 | `ODUG__2A` | `FLOAT` | RW | ODU Error Gain 2 A | `-1000..1000` |
| 291 | `ODUGB_2A` | `FLOAT` | RW | ODU Error Gain 2 A Boost | `-1000..1000` |
| 292 | `ODUG__2B` | `FLOAT` | RW | ODU Trend Gain 2 B | `-2000..2000` |
| 293 | `ODUG__3A` | `FLOAT` | RW | ODU Error Gain 3 A | `-1000..1000` |
| 294 | `ODUG__3B` | `FLOAT` | RW | ODU Trend Gain 3 B | `-2000..2000` |
| 295 | `ODUG__4A` | `FLOAT` | RW | ODU Error Gain 4 A | `-1000..1000` |
| 296 | `ODUGB_4A` | `FLOAT` | RW | ODU Error Gain 4 A Boost | `-1000..1000` |
| 297 | `ODUG__4B` | `FLOAT` | RW | ODU Trend Gain 4 B | `-2000..2000` |
| 298 | `ODUG__5A` | `FLOAT` | RW | ODU Error Gain 5 A | `-1000..1000` |
| 299 | `ODUGB_5A` | `FLOAT` | RW | ODU Error Gain 5 A Boost | `-1000..1000` |
| 300 | `ODUG__5B` | `FLOAT` | RW | ODU Trend Gain 5 B | `-2000..2000` |
| 301 | `ODUG__6A` | `FLOAT` | RW | ODU Error Gain 6 A | `-1000..1000` |
| 302 | `ODUG__6B` | `FLOAT` | RW | ODU Trend Gain 6 B | `-2000..2000` |
| 303 | `ODUG__7A` | `FLOAT` | RW | ODU Error Gain 7 A | `-1000..1000` |
| 304 | `ODUG__7B` | `FLOAT` | RW | ODU Trend Gain 7 B | `-1000..1000` |
| 305 | `ODUG__8A` | `FLOAT` | RW | ODU Error Gain 8 A | `-1000..1000` |
| 306 | `ODUG__8B` | `FLOAT` | RW | ODU Trend Gain 8 B | `-2000..2000` |
| 307 | `ODUG__9A` | `FLOAT` | RW | ODU Error Gain 9 A | `-1000..1000` |
| 308 | `ODUG__9B` | `FLOAT` | RW | ODU Trend Gain 9 B | `-2000..2000` |
| 309 | `ODUG_10A` | `FLOAT` | RW | ODU Error Gain 10 A | `-1000..1000` |
| 310 | `ODUG_10B` | `FLOAT` | RW | ODU Trend Gain 10 B | `-2000..2000` |
| 311 | `ODUG_11A` | `FLOAT` | RW | ODU Error Gain 11 A | `-1000..1000` |
| 312 | `ODUG_11B` | `FLOAT` | RW | ODU Trend Gain 11 B | `-2000..2000` |
| 313 | `ODUG_12A` | `FLOAT` | RW | ODU Error Gain 12 A | `-1000..1000` |
| 314 | `ODUG_12B` | `FLOAT` | RW | ODU Trend Gain 12 B | `-1000..1000` |
| 315 | `ODUG_13A` | `FLOAT` | RW | ODU Error Gain 13 A | `-1000..1000` |
| 316 | `ODUG_13B` | `FLOAT` | RW | ODU Trend Gain 13 B | `-1000..1000` |
| 317 | `ODUG_14A` | `FLOAT` | RW | ODU Error Gain 14 A | `-1000..1000` |
| 318 | `ODUG_14B` | `FLOAT` | RW | ODU Trend Gain 14 B | `-2000..2000` |
| 319 | `ODUG_15A` | `FLOAT` | RW | ODU Error Gain 15 A | `-1000..1000` |
| 320 | `ODUG_15B` | `FLOAT` | RW | ODU Trend Gain 15 B | `-1000..1000` |
| 321 | `ODUG_16A` | `FLOAT` | RW | ODU Error Gain 16 A | `-1000..1000` |
| 322 | `DMDLHON` | `FLOAT` | RW | Dmd Level    Lo Heat ON | `0..2` |
| 323 | `DMDHHON` | `FLOAT` | RW | Demand For High Heat On | `0..5` |
| 324 | `DMDLHOFF` | `FLOAT` | RW | Dmd Level(-) Lo Heat OFF | `0.1..2` |
| 325 | `DMDHHOFF` | `FLOAT` | RW | Dmd Level(-) Hi Heat OFF | `-0.5..2` |
| 326 | `DMDLCON` | `FLOAT` | RW | Dmd Level    Lo Cool ON | `0..2` |
| 327 | `DMDHCON` | `FLOAT` | RW | Dmd Level(+) Hi Cool ON | `0.5..20` |
| 328 | `DMDLCOFF` | `FLOAT` | RW | Dmd Level(-) Lo Cool OFF | `0.1..2` |
| 329 | `DMDHCOFF` | `FLOAT` | RW | Dmd Level(-) Hi Cool OFF | `-0.5..2` |
| 330 | `CTRENDLV` | `FLOAT` | RW | Cool Trend Demand Level | `0..5` |
| 331 | `HTRENDLV` | `FLOAT` | RW | Heat Trend Demand Level | `0..5` |
| 332 | `CTRENDTM` | `FLOAT` | RW | Cool Trend Time | `30..600` |
| 333 | `HTRENDTM` | `FLOAT` | RW | Heat Trend Time | `30..600` |
| 334 | `CTRENDEN` | `ENUM` | RW | Cool Trend Enable | `0:No`, `1:Yes` |
| 335 | `HTRENDEN` | `ENUM` | RW | Heat Trend Enable | `0:No`, `1:Yes` |
| 336 | `LOHTTGRL` | `FLOAT` | RW | Lo Heat Timeguard Reload | `30..900` |
| 337 | `HIHTTGRL` | `FLOAT` | RW | High Aux Heat Time | `5..65` |
| 338 | `LOCLTGRL` | `FLOAT` | RW | Lo Cool Timeguard Reload | `30..900` |
| 339 | `HICLTGRL` | `FLOAT` | RW | Hi Cool Timeguard Reload | `30..900` |
| 340 | `CENDFAND` | `FLOAT` | RW | ODU Cool End FanOn Delay | `0..180` |
| 341 | `DMDLIMIT` | `FLOAT` | RW | Demand Limit Override | `1..10` |
| 342 | `FILT7005` | `FLOAT` | RW | Filter for TEMP7005 | `0..9999` |
| 343 | `FILT_MOT` | `FLOAT` | RW | Filter for Motion Sensor | `0..9999` |
| 344 | `MOTDETCT` | `FLOAT` | RW | Motion Detect Trigger | `0..99999` |
| 345 | `STHTPREV` | `FLOAT` | RW | STATHEAT Previous | `0..255` |
| 346 | `DHUM_ERR` | `FLOAT` | RW | Dehum: Config Error | `2..20` |
| 347 | `DHUM_CFM` | `FLOAT` | RW | Dehum: Config CFM | `200..350` |
| 348 | `DHUMLCFM` | `FLOAT` | RW | Dehum: Config CFM Low | `175..325` |
| 349 | `DHUMLTIM` | `FLOAT` | RW | Dehum: Config CFM LoTime | `0..1200` |
| 350 | `DHUM_HYS` | `FLOAT` | RW | Dehum: Config Hysteresis | `1..5` |
| 351 | `MODFTIME` | `FLOAT` | RW | Mod Furn Cap Change Time | `5..900` |
| 352 | `MODFCAPK` | `FLOAT` | RW | Mod Furn Cap K Gain | `0..10000` |
| 353 | `MODFCAPP` | `FLOAT` | RW | Mod Furn Cap P Gain | `0..5` |
| 354 | `MODFCAPD` | `FLOAT` | RW | Mod Furn Cap D Gain | `0..100` |
| 355 | `MODFCAPH` | `FLOAT` | RW | Mod Furn Cap H Gain | `0..5` |
| 356 | `MODFERRC` | `FLOAT` | RW | Mod Furn Cap Error Clamp | `0..10` |
| 357 | `MODFOVRD` | `ENUM` | RW | Force Mod Furnace ? | `0:No`, `1:Yes` |
| 358 | `INDUCERT` | `FLOAT` | RW | Ind.Fan Cap Change Delay | `0..900` |
| 359 | `FURNTYPE` | `ENUM` | RW | Furnace Type | `0:2-Stg HW`, `1:Mod HW`, `2:1-Stg Rheem`, `3:2-Stg Rheem` |
| 360 | `ODUHCAIR` | `FLOAT` | RO | AC/HP High Cool Airflow | `0..2000` |
| 361 | `ODULCAIR` | `FLOAT` | RO | AC/HP Low Cool Airflow | `0..2000` |
| 362 | `ODUHHAIR` | `FLOAT` | RO | HP High Heat Airflow | `0..2000` |
| 363 | `ODULHAIR` | `FLOAT` | RO | HP Low Heat Airflow | `0..2000` |
| 364 | `ODU_NABA` | `ENUM` | RW | ODU Noise Abatement | `0:No`, `1:Yes` |
| 365 | `HFURNACE` | `ENUM` | RW | Honeywell Furnace Attach | `0:No`, `1:Yes` |
| 366 | `AIRHANDL` | `ENUM` | RW | Rheem Air Handler Attach | `0:No`, `1:Yes` |
| 367 | `LINE_OAT` | `FLOAT` | RW | Line Operation OAT | `50..150` |
| 368 | `AECMMOTR` | `ENUM` | RO | AHU: ECM Installed ? | `0:No`, `1:Yes` |
| 369 | `AEXVENAB` | `ENUM` | RO | AHU: EXV Enabled ? | `0:No`, `1:Yes` |
| 370 | `FILT_CFM` | `FLOAT` | RW | Filter Check CFM | `0..2200` |
| 371 | `STOPCOMM` | `ENUM` | RW | Stop Equipment Comms? | `0:No`, `1:Yes` |
| 372 | `ODUSWVER` | `TEXT` | RW | ODU Software Version | len `16` |
| 373 | `ODUADDRS` | `FLOAT` | RO | Econet ODU Address | `0..4.29497e+09` |
| 374 | `ODU_TIME` | `FLOAT` | RW | ODU Speed Change Time | `5..900` |
| 375 | `MAXSPEED` | `FLOAT` | RW | Max RPM Clamp from ODU | `3500..8000` |
| 376 | `MIN__RPM` | `FLOAT` | RW | Comp.Min.Operating Speed | `0..9999` |
| 377 | `SPEED_PG` | `FLOAT` | RW | Var Speed P Gain | `0..5` |
| 378 | `SPEED_IG` | `FLOAT` | RW | Var Speed I Gain | `0..2` |
| 379 | `SPEED_DG` | `FLOAT` | RW | Var Speed D Gain | `0..100` |
| 380 | `SPEED_KG` | `FLOAT` | RW | Var Speed K Gain | `0..10000` |
| 381 | `SPEED_HG` | `FLOAT` | RW | Var Speed H Gain | `0..5` |
| 382 | `ERRCLAMP` | `FLOAT` | RW | Var Speed Error Clamp | `0..10` |
| 383 | `ODUQTSRT` | `ENUM` | RW | ODU Quiet Time Start | `0:Disabled`, `1:7:00 pm`, `2:7:30 pm`, `3:8:00 pm`, `4:8:30 pm`, `5:9:00 pm`, `6:9:30 pm`, `7:10:00 pm`, `8:10:30 pm`, `9:11:00 pm` |
| 384 | `ODUQTEND` | `ENUM` | RW | ODU Quiet Time End | `0:5:00 am`, `1:5:30 am`, `2:6:00 am`, `3:6:30 am`, `4:7:00 am`, `5:7:30 am`, `6:8:00 am`, `7:8:30 am`, `8:9:00 am` |
| 385 | `ODUQUIET` | `FLOAT` | RW | ODU Quiet Speed | `40..70` |
| 386 | `DR_CLAMP` | `FLOAT` | RW | ODU Demand Rsponse Clamp | `40..100` |
| 387 | `SP_AVAIL` | `ENUM` | RW | Suction Press. Available | `0:No`, `1:Yes` |
| 388 | `MAXCFMSP` | `FLOAT` | RW | Max RPM For CFM Calc. | `900..8000` |
| 389 | `DUCTCHCK` | `ENUM` | RW | Duct SP Checked? | `0:No`, `1:Yes` |
| 390 | `CCHPEXST` | `ENUM` | RW | Cold-Climate HP Exists? | `0:No`, `1:Yes` |
| 391 | `E_RPM_ON` | `FLOAT` | RW | ODU RPM Eheat On Hyst. | `0..3000` |
| 392 | `E_RPMOFF` | `FLOAT` | RW | ODU RPM Eheat Off Hyst. | `0..3000` |
| 393 | `ERPMON_T` | `FLOAT` | RW | ODU Max RPM Time for Eht | `0..3000` |
| 394 | `ERPMOFFT` | `FLOAT` | RW | ODU Max RPM Time No Eht | `0..3000` |
| 395 | `REGAL_GN` | `FLOAT` | RW | AC/HP High Cool Airflow | `0..100` |
| 396 | `Z_BYPASS` | `ENUM` | RW | Zoning Bypass Damper? | `0:No`, `1:Yes` |
| 397 | `ZON1ENAB` | `ENUM` | RW | Zone 1 Enabled ? | `0:No`, `1:Yes` |
| 398 | `ZON2ENAB` | `ENUM` | RW | Zone 2 Enabled ? | `0:No`, `1:Yes` |
| 399 | `ZON3ENAB` | `ENUM` | RW | Zone 3 Enabled ? | `0:No`, `1:Yes` |
| 400 | `ZON4ENAB` | `ENUM` | RW | Zone 4 Enabled ? | `0:No`, `1:Yes` |
| 401 | `ZON5ENAB` | `ENUM` | RW | Zone 5 Enabled ? | `0:No`, `1:Yes` |
| 402 | `ZON6ENAB` | `ENUM` | RW | Zone 6 Enabled ? | `0:No`, `1:Yes` |
| 403 | `DAMPTIME` | `FLOAT` | RO | Damper Move Time | `0..255` |
| 404 | `HIGH__SP` | `ENUM` | RW | High Duct Static  > 1.1 | `0:No`, `1:Yes` |
| 405 | `DA__TIME` | `FLOAT` | RW | Duct Assess Interval | `0..4.29497e+09` |
| 406 | `VSODUADJ` | `FLOAT` | RW | Zoning VS Adjust Factor | `-10..10` |
| 407 | `ZN_ALARM` | `ENUM` | RW | Zoning Disabling Alarm | `0:No`, `1:Yes` |
| 408 | `ZONECHCK` | `FLOAT` | RW | Zoning Panels Learned  ? | `0..2` |
| 409 | `DA_AIRFL` | `FLOAT` | RW | Duct Assessment Airflow | `200..2000` |
| 410 | `OPEN__SP` | `FLOAT` | RW | Open Static Pressure | `0..2` |
| 411 | `ZONE1_SP` | `FLOAT` | RW | Zone 1 Static Pressure | `0..2` |
| 412 | `ZONE2_SP` | `FLOAT` | RW | Zone 2 Static Pressure | `0..2` |
| 413 | `ZONE3_SP` | `FLOAT` | RW | Zone 3 Static Pressure | `0..2` |
| 414 | `ZONE4_SP` | `FLOAT` | RW | Zone 4 Static Pressure | `0..2` |
| 415 | `ZONE5_SP` | `FLOAT` | RW | Zone 5 Static Pressure | `0..2` |
| 416 | `ZONE6_SP` | `FLOAT` | RW | Zone 6 Static Pressure | `0..2` |
| 417 | `CLOSEDSP` | `FLOAT` | RW | Closed Static Pressure | `0..5` |
| 418 | `DA__GOOD` | `ENUM` | RW | Good Duct Assess Done? | `0:No`, `1:Yes` |
| 419 | `SAMPCFM0` | `FLOAT` | RW | CFM Sample 0 | `0..2500` |
| 420 | `SAMPCFM1` | `FLOAT` | RW | CFM Sample 1 | `0..2500` |
| 421 | `SAMPCFM2` | `FLOAT` | RW | CFM Sample 2 | `0..2500` |
| 422 | `SAMPCFM3` | `FLOAT` | RW | CFM Sample 3 | `0..2500` |
| 423 | `SAMPCFM4` | `FLOAT` | RW | CFM Sample 4 | `0..2500` |
| 424 | `SAMPCFM5` | `FLOAT` | RW | CFM Sample 5 | `0..2500` |
| 425 | `SAMPCFM6` | `FLOAT` | RW | CFM Sample 6 | `0..2500` |
| 426 | `SAMPCFM7` | `FLOAT` | RW | CFM Sample 7 | `0..2500` |
| 427 | `SAMPCFM8` | `FLOAT` | RW | CFM Sample 8 | `0..2500` |
| 428 | `SAMPCFM9` | `FLOAT` | RW | CFM Sample 9 | `0..2500` |
| 429 | `SAMP_SP0` | `FLOAT` | RW | SP Sample 0 | `0..2` |
| 430 | `SAMP_SP1` | `FLOAT` | RW | SP Sample 1 | `0..2` |
| 431 | `SAMP_SP2` | `FLOAT` | RW | SP Sample 2 | `0..2` |
| 432 | `SAMP_SP3` | `FLOAT` | RW | SP Sample 3 | `0..2` |
| 433 | `SAMP_SP4` | `FLOAT` | RW | SP Sample 4 | `0..2` |
| 434 | `SAMP_SP5` | `FLOAT` | RW | SP Sample 5 | `0..2` |
| 435 | `SAMP_SP6` | `FLOAT` | RW | SP Sample 6 | `0..2` |
| 436 | `SAMP_SP7` | `FLOAT` | RW | SP Sample 7 | `0..2` |
| 437 | `SAMP_SP8` | `FLOAT` | RW | SP Sample 8 | `0..2` |
| 438 | `SAMP_SP9` | `FLOAT` | RW | SP Sample 9 | `0..2` |
| 439 | `STOPWIFI` | `ENUM` | RW | Stop WIFI functionality | `0:No`, `1:Yes` |
| 441 | `WLSTATUS` | `TEXT` | RO | WiFi Network Status | len `24` |
| 442 | `WM_SETUP` | `ENUM` | RW | WiFi setup status |  |
| 443 | `WIFIRSET` | `ENUM` | RW | Force a WIFI Reset | `0:No`, `1:Yes` |
| 444 | `ANTENNA` | `ENUM` | RW | Antenna Type Selection | `0:Internal`, `1:External`, `2:Auto`, `3:Failed` |
| 445 | `CANTENNA` | `FLOAT` | RO | Current WiFi Antenna Cfg | `0..65535` |
| 446 | `SVRRCVCT` | `FLOAT` | RO | Messages rcvd from servr | `0..999999` |
| 447 | `PRGMWCRC` | `FLOAT` | RO | Program CRC | `0..65535` |
| 448 | `BOOT_CRC` | `FLOAT` | RO | Bootloader CRC | `0..65535` |
| 449 | `FTFS_CRC` | `FLOAT` | RO | File System CRC | `0..65535` |
| 450 | `WFFW_CRC` | `FLOAT` | RO | WiFi-Firmware CRC | `0..65535` |
| 451 | `DEFAULTW` | `ENUM` | RW | Restore WIFI defaults | `0:No`, `1:Yes` |
| 452 | `AWUPGTYP` | `ENUM` | RW | AW Firmware Upgrade Type | `0:FW`, `1:FS`, `2:WF`, `3:CF` |
| 453 | `AWUPG_EN` | `ENUM` | RW | AW Firmware Upgrade Enab | `0:No`, `1:Yes` |
| 454 | `AWUPGSTA` | `FLOAT` | RO | AW Firmware Upgrade Stat | `-800..511` |
| 455 | `PROVISIN` | `ENUM` | RW | Command wifi to provisin | `0:No`, `1:Yes` |
| 456 | `API_SRVR` | `TEXT` | RW | NETTRAN API Server URL: | len `64` |
| 457 | `AWUPGURL` | `TEXT` | RW | AW Firmware Upgrade URL | len `125` |
| 458 | `SRVR_URL` | `TEXT` | RO | Socket Server URL: | len `64` |
| 459 | `WIFISTMR` | `FLOAT` | RW | WiFi Stop Timer | `0..65535` |
| 460 | `WF_VERSN` | `TEXT` | RO | WiFi Software Version: | len `16` |
| 461 | `EHEATLOW` | `FLOAT` | RO | AHU: Electric Heat Low | `0..2500` |
| 462 | `EHEATMID` | `FLOAT` | RO | AHU: Electric Heat Mid | `0..2500` |
| 463 | `EHEAT_HI` | `FLOAT` | RO | AHU: Electric Heat High | `0..2500` |
| 464 | `oduhcair` | `FLOAT` | RO | AC/HP High Cool Airflow | `0..2000` |
| 465 | `odulcair` | `FLOAT` | RO | AC/HP Low Cool Airflow | `0..2000` |
| 466 | `oduhhair` | `FLOAT` | RO | HP High Heat Airflow | `0..2000` |
| 467 | `odulhair` | `FLOAT` | RO | HP Low Heat Airflow | `0..2000` |
| 468 | `ODMHCAIR` | `FLOAT` | RO | AC/HP High Cool Airflow | `0..2000` |
| 469 | `ODMLCAIR` | `FLOAT` | RO | AC/HP Low Cool Airflow | `0..2000` |
| 470 | `ODMHHAIR` | `FLOAT` | RO | HP High Heat Airflow | `0..2000` |
| 471 | `ODMLHAIR` | `FLOAT` | RO | HP Low Heat Airflow | `0..2000` |
| 472 | `STAT_INS` | `FLOAT` | RW | STAT:odd-b-y2-y1-w2-w1-g | `0..255` |
| 473 | `STAT_CFM` | `FLOAT` | RW | Air Handler: Command CFM | `0..2500` |
| 474 | `AIRSLOCK` | `ENUM` | RW | Air Source Lockout Cmd. | `0:No`, `1:Yes` |
| 475 | `ODUCLAMP` | `FLOAT` | RW | Max RPM Internal Clamp | `0..10000` |
| 476 | `LOWCLAMP` | `ENUM` | RW | Lowest Capacity Clamp | `0:No`, `1:Yes` |
| 477 | `SCRNTIMR` | `FLOAT` | RW | Touch Screen Press Timer | `0..32000` |
| 478 | `MODEOVER` | `FLOAT` | RO | Mode Override | `0..255` |
| 479 | `STAT_CFM` | `FLOAT` | RW | Air Handler: Command CFM | `0..2500` |
| 480 | `MODE_TMR` | `FLOAT` | RW | Mode Drop Timer | `0..2500` |
| 481 | `ODU_STOP` | `FLOAT` | RW | ODU Stop State: | `0..255` |
| 482 | `ZONE1MOD` | `TEXT` | RO | Zone Ctrl 1 Model Number | len `24` |
| 483 | `ZONE2MOD` | `TEXT` | RO | Zone Ctrl 2 Model Number | len `24` |
| 484 | `ZONE1_SN` | `TEXT` | RO | Zone Ctrl 1 SerialNumber | len `24` |
| 485 | `ZONE2_SN` | `TEXT` | RO | Zone Ctrl 2 SerialNumber | len `24` |
| 486 | `ZONE1_SW` | `TEXT` | RO | Zone Ctrl 1 SW Version | len `16` |
| 487 | `ZONE2_SW` | `TEXT` | RO | Zone Ctrl 2 SW Version | len `16` |
| 488 | `ZALL_CMD` | `FLOAT` | RW | All Zones Damper Cmnd | `0..255` |
| 489 | `ZONE1CMD` | `FLOAT` | RW | Zone 1 Damper Command | `0..255` |
| 490 | `ZONE2CMD` | `FLOAT` | RW | Zone 2 Damper Command | `0..255` |
| 491 | `ZONE3CMD` | `FLOAT` | RW | Zone 3 Damper Command | `0..255` |
| 492 | `ZONE4CMD` | `FLOAT` | RW | Zone 4 Damper Command | `0..255` |
| 493 | `ZONE5CMD` | `FLOAT` | RW | Zone 5 Damper Command | `0..255` |
| 494 | `ZONE6CMD` | `FLOAT` | RW | Zone 6 Damper Command | `0..255` |
| 495 | `ZONE1POS` | `FLOAT` | RO | Zone 1 Damper Position | `0..255` |
| 496 | `ZONE2POS` | `FLOAT` | RO | Zone 2 Damper Position | `0..255` |
| 497 | `ZONE3POS` | `FLOAT` | RO | Zone 3 Damper Position | `0..255` |
| 498 | `ZONE4POS` | `FLOAT` | RO | Zone 4 Damper Position | `0..255` |
| 499 | `ZONE5POS` | `FLOAT` | RO | Zone 5 Damper Position | `0..255` |
| 500 | `ZONE6POS` | `FLOAT` | RO | Zone 6 Damper Position | `0..255` |
| 501 | `ZONE1TMP` | `FLOAT` | RW | Zone 1 Temperature [1] | `0..255` |
| 502 | `ZONE2TMP` | `FLOAT` | RW | Zone 2 Temperature [1] | `0..255` |
| 503 | `ZONE3TMP` | `FLOAT` | RW | Zone 3 Temperature [1] | `0..255` |
| 504 | `ZONE4TMP` | `FLOAT` | RW | Zone 4 Temperature [2] | `0..255` |
| 505 | `ZONE5TMP` | `FLOAT` | RW | Zone 5 Temperature [2] | `0..255` |
| 506 | `ZONE6TMP` | `FLOAT` | RW | Zone 6 Temperature [2] | `0..255` |
| 507 | `ZONEMAX1` | `FLOAT` | RO | Zone Board 1 Max Pos | `0..255` |
| 508 | `ZONEMAX2` | `FLOAT` | RO | Zone Board 2 Max Pos | `0..255` |
| 509 | `ZONEELS1` | `FLOAT` | RO | Zone Board 1 secs alive | `0..4.29497e+09` |
| 510 | `ZONEELS2` | `FLOAT` | RO | Zone Board 2 secs alive | `0..4.29497e+09` |
| 511 | `ZONEBYP1` | `FLOAT` | RO | Zone Board 1 Bypass | `0..255` |
| 512 | `ZONEBYP2` | `FLOAT` | RO | Zone Board 2 Bypass | `0..255` |
| 513 | `ZONESEND` | `RAW` | RO | Control Center to Zones | len `133` |
| 514 | `ZONE1CFM` | `FLOAT` | RO | Zone 1 Airflow | `0..2000` |
| 515 | `ZONE2CFM` | `FLOAT` | RO | Zone 2 Airflow | `0..2000` |
| 516 | `ZONE3CFM` | `FLOAT` | RO | Zone 3 Airflow | `0..2000` |
| 517 | `ZONE4CFM` | `FLOAT` | RO | Zone 4 Airflow | `0..2000` |
| 518 | `ZONE5CFM` | `FLOAT` | RO | Zone 5 Airflow | `0..2000` |
| 519 | `ZONE6CFM` | `FLOAT` | RO | Zone 6 Airflow | `0..2000` |
| 520 | `Z1CFMDSP` | `FLOAT` | RO | Zone 1 CFM for display | `0..3000` |
| 521 | `Z2CFMDSP` | `FLOAT` | RO | Zone 2 CFM for display | `0..3000` |
| 522 | `Z3CFMDSP` | `FLOAT` | RO | Zone 3 CFM for display | `0..3000` |
| 523 | `Z4CFMDSP` | `FLOAT` | RO | Zone 4 CFM for display | `0..3000` |
| 524 | `Z5CFMDSP` | `FLOAT` | RO | Zone 5 CFM for display | `0..3000` |
| 525 | `Z6CFMDSP` | `FLOAT` | RO | Zone 6 CFM for display | `0..3000` |
| 526 | `FIXED_SP` | `FLOAT` | RW | Fixed Static Pressure | `-1..1` |
| 527 | `CLSD_CFM` | `FLOAT` | RW | Leakage CFM | `0..65535` |
| 528 | `DAMP_LIN` | `ENUM` | RW | Damper Linearization | `0:No`, `1:Yes` |
| 529 | `LINSTATE` | `ENUM` | RW | Damper Linear State | `0:Start`, `1:Open`, `2:Zone`, `3:Calc`, `4:Standby` |
| 530 | `ZNCFMMOD` | `FLOAT` | RW | Zoning CFM Modifier | `0..2000` |
| 531 | `Z1DEMAND` | `FLOAT` | RO | Zone 1 Demand | `-10..10` |
| 532 | `Z2DEMAND` | `FLOAT` | RO | Zone 2 Demand | `-10..10` |
| 533 | `Z3DEMAND` | `FLOAT` | RO | Zone 3 Demand | `-10..10` |
| 534 | `Z4DEMAND` | `FLOAT` | RO | Zone 4 Demand | `-10..10` |
| 535 | `Z5DEMAND` | `FLOAT` | RO | Zone 5 Demand | `-10..10` |
| 536 | `Z6DEMAND` | `FLOAT` | RO | Zone 6 Demand | `-10..10` |
| 537 | `ZONETEST` | `ENUM` | RW | Zoning System Test | `0:Off`, `1:Duct Measurement`, `2:Linearize Dampers`, `3:Zone Airflow`, `4:Zone Damper Test` |
| 538 | `ZONETST2` | `ENUM` | RW | Zoning System Test2 | `0:Off`, `1:Duct Measurement`, `2:Linearize Dampers`, `3:Zone Airflow`, `4:Zone Damper Test` |
| 539 | `LINEARST` | `ENUM` | RW | Damper Linear State | `0:Wait`, `1:Setting dampers`, `2:Setting airflow`, `3:Zone 1`, `4:Zone 2`, `5:Zone 3`, `6:Zone 4`, `7:Zone 5`, `8:Zone 6`, `9:Closing zones`, `10:Done`, `11:Done` |
| 540 | `ZON1L_SP` | `RAW` | RW | Zone 1 SP Linear Data | len `32` |
| 541 | `ZON2L_SP` | `RAW` | RW | Zone 2 SP Linear Data | len `32` |
| 542 | `ZON3L_SP` | `RAW` | RW | Zone 3 SP Linear Data | len `32` |
| 543 | `ZON4L_SP` | `RAW` | RW | Zone 4 SP Linear Data | len `32` |
| 544 | `ZON5L_SP` | `RAW` | RW | Zone 5 SP Linear Data | len `32` |
| 545 | `ZON6L_SP` | `RAW` | RW | Zone 6 SP Linear Data | len `32` |
| 546 | `Z1CERROR` | `FLOAT` | RO | Zone 1 Cool Error | `-20..20` |
| 547 | `Z2CERROR` | `FLOAT` | RO | Zone 2 Cool Error | `-20..20` |
| 548 | `Z3CERROR` | `FLOAT` | RO | Zone 3 Cool Error | `-20..20` |
| 549 | `Z4CERROR` | `FLOAT` | RO | Zone 4 Cool Error | `-20..20` |
| 550 | `Z5CERROR` | `FLOAT` | RO | Zone 5 Cool Error | `-20..20` |
| 551 | `Z6CERROR` | `FLOAT` | RO | Zone 6 Cool Error | `-20..20` |
| 552 | `Z1HERROR` | `FLOAT` | RO | Zone 1 Heat Error | `-20..20` |
| 553 | `Z2HERROR` | `FLOAT` | RO | Zone 2 Heat Error | `-20..20` |
| 554 | `Z3HERROR` | `FLOAT` | RO | Zone 3 Heat Error | `-20..20` |
| 555 | `Z4HERROR` | `FLOAT` | RO | Zone 4 Heat Error | `-20..20` |
| 556 | `Z5HERROR` | `FLOAT` | RO | Zone 5 Heat Error | `-20..20` |
| 557 | `Z6HERROR` | `FLOAT` | RO | Zone 6 Heat Error | `-20..20` |
| 558 | `DAMPTIMR` | `FLOAT` | RO | Damper Wait Timer | `0..2000` |
| 559 | `DES__CFM` | `FLOAT` | RW | Desired Equip. CFM | `0..2500` |
| 560 | `ZONE_ERR` | `RAW` | RO | Zone Comm Errors | len `6` |
| 561 | `ZONE_NUM` | `FLOAT` | RW | Number Of Zones | `0..6` |
| 562 | `ZON1COOL` | `FLOAT` | RO | Cool Set Point [zone 1] | `-200..200` |
| 563 | `ZON1HEAT` | `FLOAT` | RO | Heat Set Point [zone 1] | `-200..200` |
| 564 | `ZON1_SPT` | `FLOAT` | RO | Space Temp     [zone 1] | `-200..200` |
| 565 | `ZON1HUMD` | `FLOAT` | RO | Humidity       [zone 1] | `-200..200` |
| 566 | `ZON2COOL` | `FLOAT` | RO | Cool Set Point [zone 2] | `-200..200` |
| 567 | `ZON2HEAT` | `FLOAT` | RO | Heat Set Point [zone 2] | `-200..200` |
| 568 | `ZON2_SPT` | `FLOAT` | RO | Space Temp     [zone 2] | `-200..200` |
| 569 | `ZON2HUMD` | `FLOAT` | RO | Humidity       [zone 2] | `-200..200` |
| 570 | `ZON3COOL` | `FLOAT` | RO | Cool Set Point [zone 3] | `-200..200` |
| 571 | `ZON3HEAT` | `FLOAT` | RO | Heat Set Point [zone 3] | `-200..200` |
| 572 | `ZON3_SPT` | `FLOAT` | RO | Space Temp     [zone 3] | `-200..200` |
| 573 | `ZON3HUMD` | `FLOAT` | RO | Humidity       [zone 3] | `-200..200` |
| 574 | `ZON4COOL` | `FLOAT` | RO | Cool Set Point [zone 4] | `-200..200` |
| 575 | `ZON4HEAT` | `FLOAT` | RO | Heat Set Point [zone 4] | `-200..200` |
| 576 | `ZON4_SPT` | `FLOAT` | RO | Space Temp     [zone 4] | `-200..200` |
| 577 | `ZON4HUMD` | `FLOAT` | RO | Humidity       [zone 4] | `-200..200` |
| 578 | `ZON5COOL` | `FLOAT` | RO | Cool Set Point [zone 5] | `-200..200` |
| 579 | `ZON5HEAT` | `FLOAT` | RO | Heat Set Point [zone 5] | `-200..200` |
| 580 | `ZON5_SPT` | `FLOAT` | RO | Space Temp     [zone 5] | `-200..200` |
| 581 | `ZON5HUMD` | `FLOAT` | RO | Humidity       [zone 5] | `-200..200` |
| 582 | `ZON6COOL` | `FLOAT` | RO | Cool Set Point [zone 6] | `-200..200` |
| 583 | `ZON6HEAT` | `FLOAT` | RO | Heat Set Point [zone 6] | `-200..200` |
| 584 | `ZON6_SPT` | `FLOAT` | RO | Space Temp     [zone 6] | `-200..200` |
| 585 | `ZON6HUMD` | `FLOAT` | RO | Humidity       [zone 6] | `-200..200` |
| 586 | `DUCTASES` | `ENUM` | RW | Duct Assessment State | `0:Wait`, `1:Starting`, `2:Opening zones`, `3:Zone 1`, `4:Zone 2`, `5:Zone 3`, `6:Zone 4`, `7:Zone 5`, `8:Zone 6`, `9:Closing zones`, `10:Finished`, `11:Standby` |
| 587 | `DUCTTIME` | `FLOAT` | RW | Duct damper timer | `0..65535` |
| 588 | `STGEBACK` | `FLOAT` | RO | Stage Down For Cutback | `0..1` |
| 589 | `FORCEOFF` | `FLOAT` | RO | Openness Forced Off Mode | `0..1` |
| 590 | `ZONEAERR` | `FLOAT` | RW | Zone Airflw Error (zone) |  |
| 591 | `FILT_CHK` | `ENUM` | RW | Force Filter Check | `0:No`, `1:Yes` |
| 592 | `COOL_ERR` | `FLOAT` | RO | Cooling Error | `-99..99` |
| 593 | `HEAT_ERR` | `FLOAT` | RO | Heating Error | `-99..99` |
| 594 | `TEMPTIMR` | `FLOAT` | RW | Space Temp Ave Timer | `0..1000000` |
| 595 | `TEMP_AVE` | `FLOAT` | RW | Space Temp Averaging | `0..1000000` |
| 596 | `HUM_RELY` | `ENUM` | RW | Humidifier Relay | `0:Off`, `1:On` |
| 597 | `LOCKTIMR` | `FLOAT` | RW | EcoNet ODU Lockout Timer | `0..65535` |
| 598 | `OCOMMAND` | `FLOAT` | RO | ODU Command Bytes | `0..4.29497e+09` |
| 599 | `SPEEDCMD` | `FLOAT` | RW | EcoNet ODU Speed Command | `0..65535` |
| 600 | `ODU_TIMR` | `FLOAT` | RW | ODU Speed Change Timer | `0..1200` |
| 601 | `ODUVSADL` | `FLOAT` | RW | VS ODU Airflow Offset Lo | `0..2000` |
| 602 | `ODUVSADH` | `FLOAT` | RW | VS ODU Airflow Offset Hi | `0..2000` |
| 603 | `ODUVSOUT` | `FLOAT` | RW | Var Speed PID Output | `0..8000` |
| 604 | `ODU_STEP` | `FLOAT` | RW | ODU RPM Step for PID | `-1000..1000` |
| 605 | `U__INPUT` | `ENUM` | RW | Util Input Currently On? | `0:No`, `1:Yes` |
| 606 | `ISCSPEED` | `FLOAT` | RW | Compressor Running Speed | `0..8000` |
| 607 | `TEMP_CPT` | `FLOAT` | RW | Compressor Temperature | `-40..250` |
| 608 | `EXACTUAL` | `FLOAT` | RW | EXV Current Position | `0..100` |
| 609 | `EXVSUPER` | `FLOAT` | RW | Superheat Calculation | `-100..100` |
| 610 | `TEMP_EVP` | `FLOAT` | RW | Evap.Line Temperature | `-40..250` |
| 611 | `TEMP_OST` | `FLOAT` | RW | Suction Line Temp. | `-40..250` |
| 612 | `TEMP_SST` | `FLOAT` | RW | Saturated Suction Temp. | `-40..250` |
| 613 | `PRES_SUC` | `FLOAT` | RW | Suction Pressure | `0..400` |
| 614 | `TEMP_SLT` | `FLOAT` | RW | Saturated Liquid Temp. | `-40..250` |
| 615 | `OILRCIRC` | `ENUM` | RW | ODU Oil Recirc? | `0:No`, `1:Yes` |
| 616 | `ODU__OFF` | `FLOAT` | RW | ODU Turned Off | `0..255` |
| 617 | `ODUSTATE` | `FLOAT` | RW | ODU Comm Baton State | `0..255` |
| 618 | `MAXRPMH4` | `FLOAT` | RW | Maximum RPM H4 Satori | `0..65535` |
| 619 | `ODUERROR` | `FLOAT` | RW | ODU PID Error | `-10..10` |
| 620 | `ODUTREND` | `FLOAT` | RW | ODU PID Trend | `-10..10` |
| 621 | `1000TSET` | `FLOAT` | RW | Test Point Name 1 | `0..255` |
| 622 | `2000TSET` | `FLOAT` | RW | Test Point Name 2 | `0..255` |
| 623 | `A2D_VREF` | `FLOAT` | RW | A2D Counts Ch A: Vref | `0..4095` |
| 624 | `WIRELESS` | `ENUM` | RW | Wireless Device Found? | `0:No`, `1:Yes` |
| 625 | `EOS_TEXT` | `TEXT` | RW | Equipment Status | len `27` |
| 626 | `WEATH_BS` | `RAW` | RO | Weather Byte Stream | len `58` |
| 627 | `WX_RCVD` | `FLOAT` | RW | Seconds since WX rceived | `0..65535` |
| 628 | `TESTSCRN` | `FLOAT` | RW | Test Screen Pattern | `0..255` |
| 629 | `REFRIGLK` | `ENUM` | RW | Refrig. Leak Detected | `0:No`, `1:Yes` |
| 630 | `A2L_RFG1` | `ENUM` | RW | A2L 1 Refrig. Detected? | `0:No`, `1:Yes` |
| 631 | `A2L_RFG2` | `ENUM` | RW | A2L 2 Refrig. Detected? | `0:No`, `1:Yes` |
| 632 | `A2L_RFG3` | `ENUM` | RW | A2L 3 Refrig. Detected? | `0:No`, `1:Yes` |
| 633 | `A2L_RFG4` | `ENUM` | RW | A2L 4 Refrig. Detected? | `0:No`, `1:Yes` |
| 634 | `A2L_VAL1` | `FLOAT` | RW | A2L Sensor 1 Value | `0..65535` |
| 635 | `A2L_VAL2` | `FLOAT` | RW | A2L Sensor 2 Value | `0..65535` |
| 636 | `A2L_VAL3` | `FLOAT` | RW | A2L Sensor 3 Value | `0..65535` |
| 637 | `A2L_VAL4` | `FLOAT` | RW | A2L Sensor 4 Value | `0..65535` |
| 638 | `A2L_SENS` | `RAW` | RO | A2L Sensors Present | len `4` |
| 639 | `A2L_FLT1` | `ENUM` | RW | A2L Sensor 1 Fault? | `0:No`, `1:Yes` |
| 640 | `A2L_FLT2` | `ENUM` | RW | A2L Sensor 2 Fault? | `0:No`, `1:Yes` |
| 641 | `A2L_FLT3` | `ENUM` | RW | A2L Sensor 3 Fault? | `0:No`, `1:Yes` |
| 642 | `A2L_FLT4` | `ENUM` | RW | A2L Sensor 4 Fault? | `0:No`, `1:Yes` |
| 643 | `A2LSWVER` | `TEXT` | RW | A2L Sensor SW Version | len `24` |
| 644 | `REFGTYPE` | `ENUM` | RW | ODU Refrigerant Type | `0:R410a`, `1:R454b` |
| 645 | `AIRHSTAT` | `RAW` | RO | AHU: Status Byte Stream | len `151` |
| 646 | `AIRH_CMD` | `RAW` | RO | AHU: Command Byte Stream | len `11` |
| 647 | `AIRH_FAN` | `ENUM` | RW | AHU: Fan Control | `0:Off`, `1:Low`, `2:High` |
| 648 | `EHEATCMD` | `ENUM` | RO | AHU: Elec.Heat Command | `0:Off`, `1:Low`, `2:High`, `3:Mid` |
| 649 | `EHEATCOM` | `ENUM` | RO | AHU: Elec.Ht Communicatd | `0:Off`, `1:Low`, `2:High`, `3:Mid` |
| 650 | `EHEATDES` | `ENUM` | RO | Zoning Desired Eheat | `0:Off`, `1:Low`, `2:High`, `3:Mid` |
| 651 | `ELEC__KW` | `FLOAT` | RW | Elec. Htr Size (KW) | `0..30` |
| 652 | `ABMINCFM` | `FLOAT` | RO | AHU: Absolute Min CFM | `0..2500` |
| 653 | `ABCFMLIM` | `FLOAT` | RO | AHU: Blower CFM Limit | `0..2500` |
| 654 | `ECM_CCFM` | `FLOAT` | RO | AHU: ECM Commanded CFM | `0..2500` |
| 655 | `ECCURCFM` | `FLOAT` | RO | AHU: ECM Current CFM | `0..2500` |
| 656 | `ECM_RRPM` | `FLOAT` | RW | AHU: Current Running RPM | `0..2500` |
| 657 | `ECM_STAT` | `FLOAT` | RO | AHU: ECM Status Bits | `0..65535` |
| 658 | `AAUX1CFM` | `FLOAT` | RO | AHU: Aux Heat #1 CFM | `0..2500` |
| 659 | `AAUX2CFM` | `FLOAT` | RO | AHU: Aux Heat #2 CFM | `0..2500` |
| 660 | `AAUX3CFM` | `FLOAT` | RO | AHU: Aux Heat #3 CFM | `0..2500` |
| 661 | `AAUX4CFM` | `FLOAT` | RO | AHU: Aux Heat #4 CFM | `0..2500` |
| 662 | `AUX1_SIG` | `ENUM` | RO | AHU: Aux #1 Input | `0:Off`, `1:On` |
| 663 | `AUX2_SIG` | `ENUM` | RO | AHU: Aux #2 Input | `0:Off`, `1:On` |
| 664 | `CUT_BACK` | `ENUM` | RO | AHU: ECM in Cut Back ? | `0:No`, `1:Yes` |
| 665 | `G_RAW_IN` | `ENUM` | RO | AHU: G Input State | `0:Off`, `1:On` |
| 666 | `HUMCRELY` | `ENUM` | RO | AHU: Humidifier Relay | `0:Off`, `1:On` |
| 667 | `HT1_RELY` | `ENUM` | RO | AHU: Heater #1 Relay | `0:Off`, `1:On` |
| 668 | `HT2_RELY` | `ENUM` | RO | AHU: Heater #2 Relay | `0:Off`, `1:On` |
| 669 | `GLOWRELY` | `ENUM` | RO | AHU: Constant Torq Low | `0:Off`, `1:On` |
| 670 | `SPD_RELY` | `ENUM` | RO | AHU: Constant Torq Speed | `0:Off`, `1:On` |
| 671 | `TEMP_LAT` | `FLOAT` | RO | AHU: Supply Air Temp | `-40..200` |
| 672 | `TEMP_RAT` | `FLOAT` | RO | AHU: Return Air Temp | `-40..200` |
| 673 | `TEMP_WIT` | `FLOAT` | RO | AHU: Water Inlet Temp | `-40..200` |
| 674 | `AHUSWVER` | `TEXT` | RO | AHU: SW Version Number | len `16` |
| 675 | `EXACTUAA` | `FLOAT` | RO | EXV Current Position | `0..100` |
| 676 | `EXVSUPEA` | `FLOAT` | RO | EXV Current Superheat | `-100..100` |
| 677 | `PRES_SUA` | `FLOAT` | RO | Suction Pressure | `0..400` |
| 678 | `TEMP_SSA` | `FLOAT` | RO | Saturated Suction Temp | `-40..250` |
| 679 | `TEMP_OSA` | `FLOAT` | RO | Suction Line Temp | `-40..250` |
| 680 | `STATIC02` | `FLOAT` | RW | Filter SP Measurement | `-999..99999` |
| 681 | `FILT_CHG` | `FLOAT` | RW | Filter Change Static | `0..100` |
| 682 | `ECM_WATT` | `FLOAT` | RW | ECM Motor Watt Calc. | `0..5000` |
| 683 | `EXVISHSP` | `FLOAT` | RO | IDU Superheat Setpoint: | `6..12` |
| 684 | `COOL_SET` | `FLOAT` | RO | Cool Set Point [control] | `52..92` |
| 685 | `HEAT_SET` | `FLOAT` | RO | Heat Set Point [control] | `50..90` |
| 686 | `COOLOFFS` | `FLOAT` | RO | Smart Recovery CL Offset | `-20..20` |
| 687 | `HEATOFFS` | `FLOAT` | RO | Smart Recovery HT Offset | `-20..20` |
| 688 | `NEXTCLSP` | `FLOAT` | RO | Next Schedule Cool S.P. | `52..92` |
| 689 | `NEXTHTSP` | `FLOAT` | RO | Next Schedule Heat S.P. | `50..90` |
| 690 | `STATIC_P` | `FLOAT` | RW | Static Pressure | `0..20` |
| 691 | `TEST_SPR` | `FLOAT` | RW | Static Pressure RPM*** | `0..20` |
| 692 | `TEST_SPC` | `FLOAT` | RW | Static Pressure CFM*** | `0..20` |
| 693 | `OAT_TEMP` | `FLOAT` | RW | Outside Temp: | `-40..200` |
| 694 | `STATFCFM` | `FLOAT` | RW | Thermostat Fan Vent CFM | `0..2500` |
| 695 | `AUTOMODE` | `ENUM` | RW | Auto Mode Selection | `0:Heating`, `1:Cooling` |
| 696 | `SCHEDOVH` | `FLOAT` | RW | Sched.Overide Heat Timer | `0..65535` |
| 697 | `SCHEDOVC` | `FLOAT` | RW | Sched.Overide Cool Timer | `0..65535` |
| 698 | `SCHEDOVF` | `FLOAT` | RW | Sched.Overide Fan Timer | `0..65535` |
| 699 | `SRACTIVE` | `ENUM` | RO | Smart Recovery Active ? | `0:No`, `1:Yes` |
| 700 | `SRMINUTE` | `FLOAT` | RO | Smart Recovery Minutes | `0..65535` |
| 701 | `VACSTATE` | `ENUM` | RW | Vacation Active | `0:No`, `1:Yes` |
| 702 | `HUMDCONT` | `ENUM` | RW | Humidity Control: | `0:`, `1:Dehumidifying`, `2:Humidifying` |
| 703 | `FILTUSED` | `FLOAT` | RW | Filter Percentage Used | `0..100` |
| 704 | `MOT_SWVR` | `FLOAT` | RO | Motion Sensor Soft Ver. | `0..999` |
| 705 | `MOT_DATA` | `FLOAT` | RO | Motion Sensor Data | `0..99999` |
| 706 | `MOT_TEMP` | `FLOAT` | RO | Motion Sensor Temp Data | `0..999` |
| 707 | `MOT_FILT` | `FLOAT` | RW | Motion Sensor Filtered | `0..20000` |
| 708 | `MOT_DIFF` | `FLOAT` | RW | Motion Diff of Filt/Raw | `0..20000` |
| 709 | `MOTION` | `ENUM` | RW | Motion Detected | `0:No`, `1:Yes` |
| 710 | `MOTIONST` | `RAW` | RO | Motion Reset Pin States | len `20` |
| 711 | `FC__FILT` | `ENUM` | RW | Froz Coil Filter Check | `0:No`, `1:Yes` |
| 712 | `FCINIT_R` | `FLOAT` | RO | Froz. Coil Init Restrict | `0..999` |
| 713 | `FCCURR_R` | `FLOAT` | RO | Froz. Coil Curr Restrict | `0..999` |
| 714 | `FCCURRRD` | `FLOAT` | RO | Froz. Coil Current Delta | `0..999` |
| 715 | `FCFILTLS` | `FLOAT` | RO | Froz. Coil Last Filter R | `0..999` |
| 716 | `FCFILTNW` | `FLOAT` | RO | Froz. Coil New Filter R | `0..999` |
| 717 | `FC_RZONE` | `FLOAT` | RO | Froz. Coil R Zoned | `0..999` |
| 718 | `FC_RFIXD` | `FLOAT` | RO | Froz. Coil R Fixed | `0..999` |
| 719 | `T_RUNING` | `FLOAT` | RW | Space Tmp Running Offset | `0..999` |
| 720 | `T_START` | `FLOAT` | RW | Space Tmp Start Offset | `0..999` |
| 721 | `T_OFFSET` | `FLOAT` | RW | Space Tmp Current Offset | `0..999` |
| 722 | `T_SECOND` | `FLOAT` | RW | Temp Exponent Timer | `0..65535` |
| 723 | `STOP7005` | `ENUM` | RW | Reset the Temp/Rh Chip | `0:No`, `1:Yes` |
| 724 | `WEATHER` | `ENUM` | RW | Weather Icon Select | `0:Partly_Sunny`, `1:Sunny`, `2:Cloudy`, `3:Freezing_Rain`, `4:Raining`, `5:Snowing`, `6:Thunderstorm`, `7:Windy`, `8:Clear_Night`, `9:Cloudy_Night`, `10:Light Rain`, `11:Fog`, `12:Smoke`, `13:Frost` |
| 725 | `KWH_LIFE` | `FLOAT` | RW | Lifetime Power Used KWH | `0..4.29497e+09` |
| 726 | `I2CERROR` | `FLOAT` | RW | 7005 Chip I2C Errors | `0..255` |
| 727 | `CL_WRITE` | `FLOAT` | RW | Cool Set Pt Write Count | `0..255` |
| 728 | `HT_WRITE` | `FLOAT` | RW | Heat Set Pt Write Count | `0..255` |
| 729 | `TOUCHCNT` | `FLOAT` | RW | Screen Touch Counter | `0..65535` |
| 730 | `CAPRESET` | `ENUM` | RO | Cap Touch Reset |  |
| 731 | `CPRSTCNT` | `FLOAT` | RW | Cap Chip Reset Count | `0..255` |
| 732 | `SCRNPRES` | `ENUM` | RW | Touch Screen Pressed? | `0:No`, `1:Yes` |
| 733 | `AVG_CAPD` | `FLOAT` | RW | Average Delivrd Capacity | `0..100` |
| 734 | `AUXHDTMR` | `FLOAT` | RW | Aux Heat Hold Off Timer | `0..65535` |
| 735 | `SR_STATE` | `FLOAT` | RW | Smart Recovery State | `0..255` |
| 736 | `DR_EVENT` | `ENUM` | RW | Demand Response Event | `0:None`, `1:ODU Off`, `2:Fuel Pri.`, `3:Event 3`, `4:Event 4`, `5:Event 5`, `6:Event 6`, `7:Event 7`, `8:Event 8`, `9:Event 9` |
| 737 | `DR_ORIDE` | `ENUM` | RW | Demand Response Override | `0:None`, `1:Time`, `2:Temp`, `3:User`, `4:Utility`, `5:not used`, `6:not used` |
| 738 | `DR_OPRST` | `ENUM` | RW | Demand Response Op State | `0:Off`, `1:On Norm`, `2:On Curt`, `3:On Heigh`, `4:Off Curt`, `5:Comm Err`, `6:Off Heig`, `7:NA`, `8:NA`, `9:NA`, `10:NA`, `11:Off Opt`, `12:On Opt` |
| 739 | `DR_CYCON` | `FLOAT` | RW | DR Cycle On Time | `0..255` |
| 740 | `DR_CYCOF` | `FLOAT` | RW | DR Cycle Off Time | `5..255` |
| 741 | `DRELAPSD` | `FLOAT` | RW | DR Event Elapsed Time | `0..65535` |
| 742 | `FANTIMER` | `FLOAT` | RW | Continuous Fan Timer | `0..65535` |
| 743 | `CLRTIMRS` | `ENUM` | RW | Clear Timers? |  |
| 744 | `WIFIWLAN` | `FLOAT` | RW | WiFi WLANSTAT | `0..255` |
| 745 | `WIFIUNKN` | `FLOAT` | RW | WLANSTAT UNKNOWN Count | `0..255` |
| 746 | `AWRSTLIN` | `FLOAT` | RW | AW300 Reset Line Status | `0..4.29497e+09` |
| 747 | `AW300BAD` | `ENUM` | RW | AW300 in Bad State? | `0:No`, `1:Yes` |
| 748 | `CF_FILE1` | `TEXT` | RO | Control FW name in flash | len `32` |
| 749 | `CF_SIZE1` | `FLOAT` | RO | Control FW size in flash | `0..4.29497e+09` |
| 750 | `CFDESTAD` | `FLOAT` | RW | Dest Addr for CF Update | `256..2.14748e+09` |
| 751 | `CFUPG_EN` | `ENUM` | RW | CF Firmware Upgrade Enab | `0:No`, `1:Yes` |
| 752 | `CFUPGSTA` | `FLOAT` | RO | CF Firmware Upgrade Stat | `-800..511` |
| 753 | `SWUPDATE` | `ENUM` | RW | Software Update Avail. | `0:No`, `1:Yes` |
| 754 | `SWUPCNFM` | `ENUM` | RW | Software Update Confirm | `0:No`, `1:Yes` |
| 755 | `AWMACADR` | `TEXT` | RO | WiFi MAC Address | len `18` |
| 756 | `HRV_MODE` | `ENUM` | RW | HRV/ERV Mode: | `0:Off`, `1:Low`, `2:High` |
| 757 | `HRV_STAT` | `ENUM` | RW | HRV/ERV Status: | `0:Off`, `1:On`, `2:Alarm` |
| 758 | `HLDSPTMR` | `FLOAT` | RW | SPT Hold Timer | `0..65535` |
| 759 | `EQUIPCFG` | `ENUM` | RW | Equipment Configuration: | `0:FN/AC`, `1:FN/HP`, `2:AH/AC/EL`, `3:AH/HP/EL`, `4:AH/AC/HY`, `5:AH/HP/HY` |
| 760 | `SAT_TIMR` | `FLOAT` | RW | SAT Error Timer: | `0..65535` |
| 761 | `SUPPDROP` | `FLOAT` | RW | SAT Drop | `-100..100` |
| 762 | `EQUIPTMR` | `FLOAT` | RW | Equipment Run Timer | `0..65535` |
| 763 | `POSTLEAK` | `FLOAT` | RW | A2L Post Leak Timer | `0..65535` |
| 764 | `MDEHTTMR` | `FLOAT` | RW | Mid Eheat Timer | `0..65535` |
| 765 | `HIEHTTMR` | `FLOAT` | RW | Hi Eheat Timer | `0..65535` |
| 766 | `BUSY_CNT` | `FLOAT` | RW | SCI6 Busy Count | `0..65535` |
| 767 | `SYSIDBUF` | `RAW` | RO | System ID Rcv Buf | len `64` |
| 768 | `ODU_SERN` | `TEXT` | RW | ODU Serial Number: | len `33` |
| 769 | `AH_SERN` | `TEXT` | RW | AHU Serial Number: | len `33` |
| 770 | `FURNSERN` | `TEXT` | RW | Furnace Serial Number: | len `24` |
| 771 | `COMMTEST` | `FLOAT` | RW | Comm Test Flag | `0..255` |
| 772 | `TRIPLOHT` | `FLOAT` | RO | Trip Point: Lo Heat | `0..255` |
| 773 | `TRIPHIHT` | `FLOAT` | RO | Trip Point: Hi Heat | `0..255` |
| 774 | `TRIPLOCL` | `FLOAT` | RO | Trip Point: Lo Cool | `0..255` |
| 775 | `TRIPHICL` | `FLOAT` | RO | Trip Point: Hi Cool | `0..255` |
| 776 | `DROPLOHT` | `FLOAT` | RO | Drop Point: Lo Heat | `0..255` |
| 777 | `DROPHIHT` | `FLOAT` | RO | Drop Point: Hi Heat | `0..255` |
| 778 | `DROPLOCL` | `FLOAT` | RO | Drop Point: Lo Cool | `0..255` |
| 779 | `DROPHICL` | `FLOAT` | RO | Drop Point: Hi Cool | `0..255` |
| 780 | `W1_SPTTG` | `FLOAT` | RW | W1 Timeguard Timer | `0..65535` |
| 781 | `W2_SPTTG` | `FLOAT` | RW | W2 Timeguard Timer | `0..65535` |
| 782 | `Y1_SPTTG` | `FLOAT` | RW | Y1 Timeguard Timer | `0..65535` |
| 783 | `Y2_SPTTG` | `FLOAT` | RW | Y2 Timeguard Timer | `0..65535` |
| 784 | `HTRNDTMR` | `FLOAT` | RW | Heat Trend Timer | `0..65535` |
| 785 | `CTRNDTMR` | `FLOAT` | RW | Cool Trend Timer | `0..65535` |
| 786 | `HVACMODE` | `ENUM` | RO | Thermostat Mode: | `0:Off`, `1:Fan`, `2:Low Cool`, `3:High Cool`, `4:Low Heat`, `5:High Heat` |
| 787 | `HVAC_DES` | `ENUM` | RO | Desired Thermostat Mode | `0:Off`, `1:Fan`, `2:Low Cool`, `3:High Cool`, `4:Low Heat`, `5:High Heat` |
| 788 | `ODU_LOHT` | `ENUM` | RO | ODU Low Speed Flag | `0:No`, `1:Yes` |
| 789 | `FURNLOHT` | `ENUM` | RO | Furnace Low Speed Flag | `0:No`, `1:Yes` |
| 790 | `ODU_LOKD` | `ENUM` | RO | ODU Locked Out | `0:No`, `1:Yes` |
| 791 | `ODU_LOCK` | `ENUM` | RW | ODU Lockout Reason: | `0:No lock`, `1:OAT User`, `2:OAT Xtrem`, `3:No HP`, `4:STATHEAT`, `5:EHeat`, `6:U Input`, `7:Aux Input`, `8:Alarm`, `9:Not Supt.`, `10:DR Event`, `11:Furn Only` |
| 792 | `AIRSLOKD` | `ENUM` | RO | Air Source Locked Out | `0:No`, `1:Yes` |
| 793 | `AIR_LOCK` | `ENUM` | RW | ODU Lockout Reason: | `0:No lock`, `1:Aux Timer`, `2:OAT User`, `3:STATHEAT`, `4:Aux Input`, `5:Alarm`, `6:Min Comp`, `7:No Aux Ht`, `8:DR Event` |
| 794 | `AIRSLTMR` | `FLOAT` | RW | Air Source Lockout Timer | `0..65535` |
| 795 | `MODESTIK` | `ENUM` | RW | HVAC Control Mode | `0:Cool`, `1:Heat` |
| 796 | `E_HTLTMR` | `FLOAT` | RW | E-Heat Holdoff Timer | `0..2500` |
| 797 | `HOLDHICL` | `ENUM` | RW | High Cool Mode Holdoff | `0:No`, `1:Yes` |
| 798 | `HOLDHIHT` | `ENUM` | RW | High Heat Mode Holdoff | `0:No`, `1:Yes` |
| 799 | `HVACSAVE` | `ENUM` | RO | Thermostat Mode, saved: | `0:Off`, `1:Fan`, `2:Low Cool`, `3:High Cool`, `4:Low Heat`, `5:High Heat` |
| 800 | `HTDEMAND` | `FLOAT` | RO | Heat Demand | `-999..999` |
| 801 | `CLDEMAND` | `FLOAT` | RO | Cool Demand | `-999..999` |
| 802 | `USECTODU` | `ENUM` | RO | ODU Available for Use | `0:No`, `1:Yes` |
| 803 | `RESETODU` | `ENUM` | RW | CT - Reset ODU | `0:No`, `1:Yes` |
| 804 | `ODU_AIRF` | `FLOAT` | RO | AC/HP Airflow Requested | `0..2000` |
| 805 | `ODU_SNUM` | `TEXT` | RO | ODU Serial Number: | len `16` |
| 806 | `ODU_TEMP` | `FLOAT` | RW | ODU - Outside Air Temp | `-40..250` |
| 807 | `ODU_COIL` | `FLOAT` | RO | ODU - Coil Temperature | `-40..250` |
| 808 | `ODU_CRIT` | `FLOAT` | RO | Critical Fault | `0..255` |
| 809 | `ODU_MINR` | `FLOAT` | RO | Minor Fault | `0..255` |
| 810 | `ODUTCRIT` | `FLOAT` | RO | Critical Fault (tandem) | `0..255` |
| 811 | `ODUTMINR` | `FLOAT` | RO | Minor Fault (tandem) | `0..255` |
| 812 | `ODUCHCAP` | `FLOAT` | RO | Heat Capacity Current | `0..100` |
| 813 | `ODUCCCAP` | `FLOAT` | RO | Cool Capacity Current | `0..100` |
| 814 | `ODU_DEFR` | `FLOAT` | RW | Defrost Active | `0..255` |
| 815 | `ODUREADY` | `ENUM` | RO | ODU CT-Comm Established | `0:No`, `1:Yes` |
| 816 | `ODF_CRIT` | `TEXT` | RO | ODU Fault - Critical | len `28` |
| 817 | `ODF_MINR` | `TEXT` | RO | ODU Fault - Minor | len `28` |
| 818 | `ODFTCRIT` | `TEXT` | RO | ODU Fault - Critical (2) | len `28` |
| 819 | `ODFTMINR` | `TEXT` | RO | ODU Fault - Minor (2) | len `28` |
| 820 | `ODU_HCMD` | `FLOAT` | RW | ODU Heat Command | `0..100` |
| 821 | `ODU_CCMD` | `FLOAT` | RW | ODU Cool Command | `0..100` |
| 822 | `ODUCAHIS` | `ENUM` | RW | ODU Clear Alarm History | `0:No`, `1:Yes` |
| 823 | `ODU_HPAF` | `FLOAT` | RO | Airflow - non-comm. | `0..2000` |
| 824 | `MID__RPM` | `FLOAT` | RO | Comp.Mid.Operating Speed | `0..9999` |
| 825 | `MAX__RPM` | `FLOAT` | RO | Comp.Max.Operating Speed | `0..9999` |
| 826 | `ODU_TEST` | `ENUM` | RW | Var Speed ODU Test | `0:Off`, `1:Low Cool`, `2:Mid Cool`, `3:Hi Cool`, `4:Low Heat`, `5:Mid Heat`, `6:Hi Heat`, `7:Heat Charge`, `8:Cool Charge`, `9:Defrost` |
| 827 | `ODUTEST2` | `ENUM` | RW | Var Speed ODU Test | `0:Off`, `1:Low Cool`, `2:Mid Cool`, `3:Hi Cool`, `4:Low Heat`, `5:Mid Heat`, `6:Hi Heat`, `7:Heat Charge`, `8:Cool Charge`, `9:Defrost` |
| 828 | `ODU_HOLD` | `ENUM` | RW | ODU Checkout Disabled: |  |
| 829 | `ODU_2SPD` | `ENUM` | RW | Two Speed ODU Test | `0:Off`, `1:Low Cool`, `2:Hi Cool` |
| 830 | `ODU22SPD` | `ENUM` | RW | Two Speed ODU Test | `0:Off`, `1:Low Cool`, `2:Hi Cool` |
| 831 | `ODRIVENO` | `ENUM` | RW | Disable Overdrive ? | `0:No`, `1:Yes` |
| 832 | `HOLD_RPM` | `ENUM` | RW | Hold Charging RPM ? | `0:No`, `1:Yes` |
| 833 | `LEAK_CNT` | `FLOAT` | RW | Leak Detection Count | `0..255` |
| 834 | `PRES_LIQ` | `FLOAT` | RW | Liquid Pressure | `0..800` |
| 835 | `TEMP_OLT` | `FLOAT` | RW | Liquid Line Temp. | `-40..250` |
| 836 | `SUB_COOL` | `FLOAT` | RO | Subcooling Calculation | `-100..100` |
| 837 | `ODU__KWH` | `FLOAT` | RO | ODU Lifetime KWH Used | `0..4.29497e+09` |
| 838 | `ODUERRST` | `FLOAT` | RW | ODU Comm Error State | `0..255` |
| 839 | `MISMATCH` | `ENUM` | RO | AH/ODU Mismatch | `0:No`, `1:Yes` |
| 840 | `VSODUCAP` | `FLOAT` | RW | VSODU Capacity Delivered | `0..200` |
| 841 | `EXVOSHSP` | `FLOAT` | RO | ODU Superheat Setpoint: | `6..12` |
| 842 | `DEFTERMT` | `FLOAT` | RW | Defrost Terminate Temp: | `40..80` |
| 843 | `ODUMINST` | `FLOAT` | RO | ODU Min Start RPM Mult. | `0..1` |
| 844 | `LINEENAB` | `ENUM` | RO | ODU Line Op. Enabled | `0:No`, `1:Yes` |
| 845 | `MINRPMTM` | `FLOAT` | RW | Min RPM Timer | `0..65535` |
| 846 | `ODULHS1C` | `FLOAT` | RW | Lifetime Lo Heat Cycles | `0..4.29497e+09` |
| 847 | `ODULHS2C` | `FLOAT` | RW | Lifetime Hi Heat Cycles | `0..4.29497e+09` |
| 848 | `ODULCS1C` | `FLOAT` | RW | Lifetime Lo Cool Cycles | `0..4.29497e+09` |
| 849 | `ODULCS2C` | `FLOAT` | RW | Lifetime Hi Cool Cycles | `0..4.29497e+09` |
| 850 | `ODULHS1H` | `FLOAT` | RW | Lifetime Lo Heat Hours | `0..4.29497e+09` |
| 851 | `ODULHS2H` | `FLOAT` | RW | Lifetime Hi Heat Hours | `0..4.29497e+09` |
| 852 | `ODULCS1H` | `FLOAT` | RW | Lifetime Lo Cool Hours | `0..4.29497e+09` |
| 853 | `ODULCS2H` | `FLOAT` | RW | Lifetime Hi Cool Hours | `0..4.29497e+09` |
| 854 | `ODUHDTMR` | `FLOAT` | RW | ODU Mode Hold Off Timer | `0..255` |
| 855 | `CMPMNTMR` | `FLOAT` | RW | Comp. Min On Timer | `0..65535` |
| 856 | `CMP_TYPE` | `FLOAT` | RO | 3 Stg, Var,Regal, BS | `0..3` |
| 857 | `OIL_CIRC` | `ENUM` | RW | Oil Circulation? | `0:No`, `1:Yes` |
| 858 | `ODUALARM` | `TEXT` | RW | ODU Alarm 1 | len `48` |
| 859 | `ODU_POWR` | `FLOAT` | RW | ODU Instant. Power | `0..65535` |
| 860 | `DRCONTMR` | `FLOAT` | RW | DR Cycle On Timer | `0..65535` |
| 861 | `DRCOFTMR` | `FLOAT` | RW | DR Cycle Off Timer | `0..65535` |
| 862 | `DR_ODUIP` | `FLOAT` | RW | DR ODU Inst. Power | `0..65535` |
| 863 | `TOTALPWR` | `FLOAT` | RW | DR Total Inst. Power | `0..65535` |
| 864 | `MAXRPMCL` | `FLOAT` | RW | Maximum RPM Clamp | `0..65535` |
| 865 | `BYPSSTRT` | `ENUM` | RW | Bypass ODU Start Up. | `0:No`, `1:Yes` |
| 866 | `HMTARGET` | `FLOAT` | RO | Humidification SP Target | `0..100` |
| 867 | `DHUMFLAG` | `ENUM` | RW | Dehum: Active? | `0:No`, `1:Yes` |
| 868 | `DH_DTIMR` | `FLOAT` | RW | Dehumidify Drain Timer | `0..3600` |
| 869 | `DHUMSPOS` | `FLOAT` | RO | Dehumid. Cool offset | `-20..20` |
| 870 | `DHUMCCFM` | `FLOAT` | RW | Dehumidify CFM/ton | `0..3600` |
| 871 | `USEFURNC` | `ENUM` | RO | Furnace Available to Use | `0:No`, `1:Yes` |
| 872 | `F_HT_ACT` | `FLOAT` | RO | Furnace: Heating Actual | `0..100` |
| 873 | `F_HT_CMD` | `FLOAT` | RW | Furnace: Heating Command | `0..100` |
| 874 | `F_CL_CMD` | `FLOAT` | RW | Furnace: Cooling Command | `0..2` |
| 875 | `F_REVVLV` | `FLOAT` | RW | Furnace: Reversing Valve | `0..1` |
| 876 | `F_CMDCFM` | `FLOAT` | RW | Furn/Airh Commanded CFM | `0..2500` |
| 877 | `F_DFROST` | `FLOAT` | RW | Furnace: Defrost Valve | `0..1` |
| 878 | `F_HUMIDI` | `FLOAT` | RW | Furnace: Humidifier | `0..1` |
| 879 | `F_TESTIN` | `FLOAT` | RW | Furnace: Test Mode | `0..1` |
| 880 | `FCDISPLY` | `FLOAT` | RW | Furnace: Display Orient | `0..1` |
| 881 | `FCHTBLOD` | `FLOAT` | RW | Furnace: Ht Blower Off | `0..120` |
| 882 | `FCHIHTAD` | `FLOAT` | RW | Furnace: Hi Heat Adjust | `0..4` |
| 883 | `FCLOHTAD` | `FLOAT` | RW | Furnace: Lo Heat Adjust | `0..4` |
| 884 | `FCHTRISE` | `FLOAT` | RW | Furnace: Heat Rise | `0..1` |
| 885 | `F1CLRALR` | `FLOAT` | RW | Furnace: Clear Alarms | `0..1` |
| 886 | `F1DFAULT` | `FLOAT` | RW | Furnace: Factory Default | `0..1` |
| 887 | `F1CLRHIS` | `FLOAT` | RW | Furnace: Clr.Alarm Hist. | `0..1` |
| 888 | `HW_G_FAN` | `ENUM` | RW | Furnace: G Input [fan] | `0:Off`, `1:On` |
| 889 | `IDM_OUTP` | `FLOAT` | RO | Furnace: IDM Output | `0..255` |
| 890 | `HW_AUX_1` | `ENUM` | RW | Furnace: Aux Input #1 | `0:Off`, `1:On` |
| 891 | `HW_AUX_2` | `ENUM` | RW | Furnace: Aux Input #2 | `0:Off`, `1:On` |
| 892 | `HWALARM1` | `FLOAT` | RW | Furnace: Alarm #1 | `0..1` |
| 893 | `HWALARM2` | `FLOAT` | RW | Furnace: Alarm #2 | `0..1` |
| 894 | `F_ACTCFM` | `FLOAT` | RW | Furn/Airh Actual CFM | `0..2500` |
| 895 | `F_ACTRPM` | `FLOAT` | RW | Furnace: Current RPM | `0..2500` |
| 896 | `F_MINCFM` | `FLOAT` | RW | Furnace: Minimum CFM | `0..2500` |
| 897 | `F_MAXCFM` | `FLOAT` | RW | Furnace: Maximum CFM | `0..2500` |
| 898 | `F_STAGE1` | `FLOAT` | RW | Furnace: Low Stage CFM | `0..2500` |
| 899 | `F_STAGE2` | `FLOAT` | RW | Furnace: High Stage CFM | `0..2500` |
| 900 | `FURNTEMP` | `FLOAT` | RW | Furnace:Outside Air Temp | `-40..200` |
| 901 | `FURNSTMP` | `FLOAT` | RW | Furnace: Supply Air Temp | `-40..200` |
| 902 | `FURNRTMP` | `FLOAT` | RW | Furnace: Return Air Temp | `-40..200` |
| 903 | `FURNHBTU` | `FLOAT` | RO | Furnace: High Stage BTUs | `0..200000` |
| 904 | `FURNLBTU` | `FLOAT` | RO | Furnace: Low Stage BTUs | `0..200000` |
| 905 | `FURNAFUE` | `FLOAT` | RO | Furnace: AFUE | `0..200000` |
| 906 | `FURNMODN` | `TEXT` | RW | Furnace Model Number: | len `24` |
| 907 | `FURNAL01` | `TEXT` | RW | Current Furnace Alarm 1 | len `48` |
| 908 | `FURNAL02` | `TEXT` | RW | Current Furnace Alarm 2 | len `48` |
| 909 | `FUR2AL01` | `TEXT` | RW | Current Furnace 2 Alrm 1 | len `48` |
| 910 | `FUR2AL02` | `TEXT` | RW | Current Furnace 2 Alrm 2 | len `48` |
| 911 | `BLWRWATT` | `FLOAT` | RW | Furnace Blower Watts | `0..2000` |
| 912 | `FLAMESNS` | `FLOAT` | RW | Furnace Flame Sensor | `0..2000` |
| 913 | `FRNBTCRC` | `FLOAT` | RW | BLE Program CRC- Furnace | `0..65535` |
| 914 | `FRNVERSN` | `TEXT` | RO | Furnace Software Version | len `16` |
| 915 | `INDSTATE` | `ENUM` | RW | Inducer Motor State | `0:Off`, `1:Lo Speed`, `2:Hi Speed` |
| 916 | `INDUCELP` | `ENUM` | RW | INDUCELP Discrete Input | `0:Open`, `1:Closed` |
| 917 | `INDUCEHP` | `ENUM` | RW | INDUCEHP Discrete Input | `0:Open`, `1:Closed` |
| 918 | `GASSTATE` | `TEXT` | RW | Gas Control State | len `24` |
| 919 | `STG1DRIV` | `ENUM` | RW | Stg.1 Valve Drive Contrl | `0:No`, `1:Yes` |
| 920 | `STG2DRIV` | `ENUM` | RW | Stg.2 Valve Drive Contrl | `0:No`, `1:Yes` |
| 921 | `FLAMEPRS` | `ENUM` | RW | Flame Status Detected? | `0:No`, `1:Yes` |
| 922 | `STRENGTH` | `ENUM` | RW | Flame Strength | `0:Error`, `1:Strong`, `2:Medium`, `3:Weak`, `4:Very Weak`, `5:Off` |
| 923 | `ROLL_OUT` | `ENUM` | RW | ROLL_OUT Discrete Input | `0:Closed`, `1:Open` |
| 924 | `HTEXOTMP` | `ENUM` | RW | HTEXOTMP Discrete Input | `0:Closed`, `1:Open` |
| 925 | `FPRES_SW` | `FLOAT` | RW | Furnace Pressure Switchs | `0..255` |
| 926 | `TWINFURN` | `ENUM` | RO | Twinned Furnace Exists | `0:No`, `1:Yes` |
| 927 | `HCOMMAND` | `RAW` | RW | HW Furnace Commands | len `8` |
| 928 | `FTS1_CNT` | `FLOAT` | RW | Flame Sense 1 Counter | `0..65535` |
| 929 | `FTS2_CNT` | `FLOAT` | RW | Flame Sense 2 Counter | `0..65535` |
| 930 | `A014_CNT` | `FLOAT` | RW | A014 Counter | `0..65535` |
| 931 | `A127_CNT` | `FLOAT` | RW | A127 Counter | `0..65535` |
| 932 | `A116_CNT` | `FLOAT` | RW | A116 Counter | `0..65535` |
| 933 | `A224_CNT` | `FLOAT` | RW | A224 Counter | `0..65535` |
| 934 | `A2D6_B5` | `FLOAT` | RW | A2DCNT_6       X > 3000 | `0..65535` |
| 935 | `A2D6_B4` | `FLOAT` | RW | A2DCNT_6 2600< X < 3000 | `0..65535` |
| 936 | `A2D6_B3` | `FLOAT` | RW | A2DCNT_6 2400< X < 2500 | `0..65535` |
| 937 | `A2D6_B2` | `FLOAT` | RW | A2DCNT_6 500 < X < 2400 | `0..65535` |
| 938 | `A2D6_B1` | `FLOAT` | RW | A2DCNT_6        X < 500 | `0..65535` |
| 939 | `READFLAM` | `ENUM` | RW | Read Flame Data? | `0:No`, `1:Yes` |
| 940 | `MODFTIMR` | `FLOAT` | RW | Mod Furn Cap Change Tmr | `0..1200` |
| 941 | `HWELMODF` | `FLOAT` | RW | Mod Furn Cap PID Output | `0..100` |
| 942 | `MF_TALLY` | `FLOAT` | RW | Mod Furn Cap PID Tally | `0..100` |
| 943 | `HW_CLAMP` | `FLOAT` | RW | Mod Furn Capacity Clamp | `0..100` |
| 944 | `MODFIFDT` | `FLOAT` | RW | Mod Furn Inducer DlayTmr | `0..255` |
| 945 | `MODFTEST` | `ENUM` | RW | Furnace Test | `0:Off`, `1:Low`, `2:50%`, `3:55%`, `4:60%`, `5:65%`, `6:70%`, `7:75%`, `8:80%`, `9:85%`, `10:90%`, `11:High` |
| 946 | `MODFTST2` | `ENUM` | RW | Furnace Test | `0:Off`, `1:Low`, `2:50%`, `3:55%`, `4:60%`, `5:65%`, `6:70%`, `7:75%`, `8:80%`, `9:85%`, `10:90%`, `11:High` |
| 947 | `FURNOKAY` | `ENUM` | RO | Furnace Available to Use | `0:No`, `1:Yes` |
| 948 | `F_ALMTMR` | `FLOAT` | RW | Furnace Alarm Timer | `0..65535` |
| 949 | `RCV_LOCK` | `FLOAT` | RW | Receive Lock Counter | `0..65535` |
| 950 | `SYSTEMID` | `RAW` | RO | System ID List | len `128` |
| 951 | `SCI6FCNT` | `FLOAT` | RW | SCI6 Error Int Counter | `0..999999` |
| 952 | `SCI6FCTX` | `FLOAT` | RW | SCI6 Error - TX Driver | `0..999999` |
| 953 | `SCI6DLAY` | `FLOAT` | RW | Transmit delay tester | `38..255` |
| 954 | `SHUTDOWN` | `ENUM` | RW | Shut down communications | `0:No`, `1:Yes` |
| 955 | `DEFAULTS` | `ENUM` | RW | Restore program defaults | `0:No`, `1:Yes` |
| 956 | `RESETDEV` | `ENUM` | RW | Reset Microcontroller? | `0:No`, `1:Yes` |
| 957 | `MAIN_CNT` | `FLOAT` | RO | Times thru main per sec. | `0..4.29497e+09` |
| 958 | `SECCOUNT` | `FLOAT` | RO | Seconds since last reset | `0..4.29497e+09` |
| 959 | `RAM__END` | `FLOAT` | RO | End Address of RAM: | `0..4.29497e+09` |
| 960 | `PRGMSTRT` | `TEXT` | RW | Program Start Address | len `10` |
| 961 | `PRGM_END` | `TEXT` | RW | Program End Address | len `10` |
| 962 | `PRGM_CRC` | `FLOAT` | RO | Program CRC | `0..4.29497e+09` |
| 963 | `PRGMSIZE` | `FLOAT` | RO | Program Size | `0..4.29497e+09` |
| 964 | `SERIAL_N` | `RAW` | RW | Micro Serial Number: | len `8` |
| 965 | `SW_VERSN` | `TEXT` | RO | Software Version Number: | len `16` |
| 966 | `POINTNUM` | `FLOAT` | RO | Point Directory Size | `0..65535` |
| 967 | `ALARMNUM` | `FLOAT` | RO | Alarm Directory Size | `0..65535` |
| 968 | `EEWTALLY` | `FLOAT` | RO | EE Write 24 hr. Tally | `0..255` |
| 969 | `EEWRITEB` | `RAW` | RW | EE Write Buckets | len `24` |
| 970 | `EEWINDEX` | `FLOAT` | RW | EE Write Index | `0..23` |
| 971 | `VACA_NET` | `ENUM` | RW | Vacation Network Command | `0:Off`, `1:Timed`, `2:Permanent` |
| 972 | `IRTCUPDT` | `ENUM` | RW | RTC Update Flag | `0:No`, `1:Yes` |
| 973 | `IRTCCTR1` | `FLOAT` | RO | IRTC Control Byte 1 | `0..255` |
| 974 | `IRTCCTR2` | `FLOAT` | RO | IRTC Control Byte 2 | `0..255` |
| 975 | `IRTCCTR3` | `FLOAT` | RO | IRTC Control Byte 3 | `0..255` |
| 976 | `IRTCCTR4` | `FLOAT` | RO | IRTC Control Byte 4 | `0..255` |
| 977 | `IRTCSECS` | `FLOAT` | RW | Internal RTC Seconds | `0..59` |
| 978 | `IRTCMINS` | `FLOAT` | RW | Internal RTC Minutes | `0..59` |
| 979 | `IRTCHOUR` | `FLOAT` | RW | Internal RTC Hour | `0..23` |
| 980 | `IRTCDAYS` | `FLOAT` | RW | Internl RTC Day of Month | `1..31` |
| 981 | `IRTCMONT` | `FLOAT` | RW | Intrnl RTC Month of Year | `1..12` |
| 982 | `IRTCYEAR` | `FLOAT` | RW | Intrnl RTC Calendar Year | `0..99` |
| 983 | `RTCRESET` | `ENUM` | RW | RTC Reset Test Flag | `0:No`, `1:Yes` |
| 984 | `RH__CODE` | `FLOAT` | RW | RH Code in registers | `0..65535` |
| 985 | `TEMPCODE` | `FLOAT` | RW | Temp Code in registers | `0..65535` |
| 986 | `T1_NOAVE` | `FLOAT` | RO | Temp 1 - not averaged | `-40..250` |
| 987 | `T2_NOAVE` | `FLOAT` | RO | Temp 2 - not averaged | `-40..250` |
| 988 | `T1__SAVE` | `FLOAT` | RO | Temp 1 - slight average | `-40..250` |
| 989 | `T2__SAVE` | `FLOAT` | RO | Temp 2 - slight average | `-40..250` |
| 990 | `T4_NOAVE` | `FLOAT` | RO | Temp 4 - not averaged | `-40..250` |
| 991 | `T4__SAVE` | `FLOAT` | RO | Temp 4 - slight average | `-40..250` |
| 992 | `T6_NOAVE` | `FLOAT` | RO | Temp 6 - not averaged | `-40..250` |
| 993 | `T6__SAVE` | `FLOAT` | RO | Temp 6 - slight average | `-40..250` |
| 994 | `RELH7005` | `FLOAT` | RW | Inside Rel.Humidity: | `0..100` |
| 995 | `RELH_RAW` | `FLOAT` | RW | Rh Raw Value from Chip | `0..999` |
| 996 | `RELH_SPT` | `FLOAT` | RW | Rh Corrected for Temp | `0..999` |
| 997 | `RAWT7005` | `FLOAT` | RW | Raw Temperature 7005 | `0..100` |
| 998 | `RELH_OUT` | `FLOAT` | RW | Outside Rel. Humidity: | `0..100` |
| 999 | `RELH_ODU` | `FLOAT` | RW | ODU Humidity: | `0..100` |
| 1000 | `MIN_7005` | `FLOAT` | RW | Min Raw 7005 Temperature | `0..100` |
| 1001 | `MAX_7005` | `FLOAT` | RW | Max Raw 7005 Temperature | `0..100` |
| 1002 | `TEMP7005` | `FLOAT` | RW | Space Temperature 7005 | `0..100` |
| 1003 | `ID__7005` | `FLOAT` | RO | ID Code from register 17 | `0..255` |
| 1004 | `SENS_CAL` | `ENUM` | RW | Sensor Calibration? | `0:No`, `1:Yes` |
| 1005 | `SENSHEAT` | `FLOAT` | RW | Sensor Heater Value | `0..15` |
| 1006 | `BUZZER` | `FLOAT` | RW | Buzzer Frequency Testing | `0..255` |
| 1007 | `TEMPTIME` | `FLOAT` | RW | Time calc.from temp offs | `0..1000000` |
| 1008 | `TEMPCALC` | `FLOAT` | RO | T1-T2 Temp Offset Calc | `-10..10` |
| 1009 | `TMPOTIME` | `FLOAT` | RW | Time Offset for TempCalc | `0..1000000` |
| 1010 | `INVSPEED` | `FLOAT` | RO | Comp. Internal Speed Cmd | `0..9999` |
| 1011 | `ISACINPV` | `FLOAT` | RW | AC Input Voltage | `0..2000` |
| 1012 | `ISACINPC` | `FLOAT` | RO | AC Input Current | `0..2000` |
| 1013 | `IS_COMPC` | `FLOAT` | RO | Compressor Current | `0..2000` |
| 1014 | `ODUBTCRC` | `FLOAT` | RW | BLE Program CRC - ODU | `0..65535` |
| 1015 | `SPT` | `FLOAT` | RW | Inside Temp: | `-40..99` |
| 1016 | `SPT_STAT` | `FLOAT` | RO | Inside Temp Stat Display | `0..99` |
| 1017 | `SPT_SAVE` | `FLOAT` | RW | Inside Temp...some avg. | `-40..99` |
| 1018 | `SPTNOAVE` | `FLOAT` | RW | Inside Temp...no avg. | `-40..99` |
| 1019 | `TMP1_RAW` | `FLOAT` | RW | Temperature 1 Raw Value | `-40..250` |
| 1020 | `TEMP__01` | `FLOAT` | RW | Temperature 1 | `-40..250` |
| 1021 | `TEMPR_01` | `FLOAT` | RW | Temperature 1 Resistance | `0..500000` |
| 1022 | `TEMP__02` | `FLOAT` | RW | Temperature 2 | `-40..250` |
| 1023 | `TEMPR_02` | `FLOAT` | RW | Temperature 2 Resistance | `0..500000` |
| 1024 | `TEMP__04` | `FLOAT` | RW | Temperature 4 | `-40..250` |
| 1025 | `TEMPR_04` | `FLOAT` | RW | Temperature 4 Resistance | `0..500000` |
| 1026 | `TEMP__06` | `FLOAT` | RW | Temperature 6 | `-40..250` |
| 1027 | `TEMPR_06` | `FLOAT` | RW | Temperature 6 Resistance | `0..500000` |
| 1028 | `A2D_TEMP` | `FLOAT` | RW | A2D Temperature | `-40..250` |
| 1029 | `A2DCHVOL` | `FLOAT` | RW | A2D Counts: Voltage Ref. | `0..4095` |
| 1030 | `A2DCHTMP` | `FLOAT` | RW | A2D Counts: Temperature | `0..4095` |
| 1031 | `A2DCH000` | `FLOAT` | RW | A2D Counts Channel A:000 | `0..4095` |
| 1032 | `A2DCH002` | `FLOAT` | RW | A2D Counts Channel C:002 | `0..4095` |
| 1033 | `A2DCH004` | `FLOAT` | RW | A2D Counts Channel C:004 | `0..4095` |
| 1034 | `A2DCH006` | `FLOAT` | RW | A2D Counts Channel C:006 | `0..4095` |
| 1035 | `X1COUNTS` | `FLOAT` | RO | A2D Counts Channel F: X1 | `0..4095` |
| 1036 | `X2COUNTS` | `FLOAT` | RO | A2D Counts Channel H: X2 | `0..4095` |
| 1037 | `Y1COUNTS` | `FLOAT` | RO | A2D Counts Channel E: Y1 | `0..4095` |
| 1038 | `Y2COUNTS` | `FLOAT` | RO | A2D Counts Channel G: Y2 | `0..4095` |
| 1039 | `X_COUNTS` | `FLOAT` | RO | X Counts Coordinate | `0..4095` |
| 1040 | `Y_COUNTS` | `FLOAT` | RO | Y Counts Coordinate | `0..4095` |
| 1041 | `ULXCOUNT` | `FLOAT` | RO | Upper Left X Counts: | `0..4095` |
| 1042 | `ULYCOUNT` | `FLOAT` | RO | Upper Left Y Counts: | `0..4095` |
| 1043 | `URXCOUNT` | `FLOAT` | RO | Upper Right X Counts: | `0..4095` |
| 1044 | `URYCOUNT` | `FLOAT` | RO | Upper Right Y Counts: | `0..4095` |
| 1045 | `LLXCOUNT` | `FLOAT` | RO | Lower Left X Counts: | `0..4095` |
| 1046 | `LLYCOUNT` | `FLOAT` | RO | Lower Left Y Counts: | `0..4095` |
| 1047 | `LRXCOUNT` | `FLOAT` | RO | Lower Right X Counts: | `0..4095` |
| 1048 | `LRYCOUNT` | `FLOAT` | RO | Lower Right Y Counts: | `0..4095` |
| 1049 | `LXCOUNTS` | `FLOAT` | RO | Left X Calibration Cnts | `0..4095` |
| 1050 | `RXCOUNTS` | `FLOAT` | RO | Right X Calibration Cnts | `0..4095` |
| 1051 | `UYCOUNTS` | `FLOAT` | RO | Upper Y Calibration Cnts | `0..4095` |
| 1052 | `LYCOUNTS` | `FLOAT` | RO | Lower Y Calibration Cnts | `0..4095` |
| 1053 | `CALSTART` | `ENUM` | RW | LCD Screen Calibrate: | `0:No`, `1:Yes` |
| 1054 | `PIXELS_X` | `FLOAT` | RO | Pixel Touch Location X: | `0..4095` |
| 1055 | `PIXELS_Y` | `FLOAT` | RO | Pixel Touch Location Y: | `0..4095` |
| 1056 | `LCD__PWM` | `FLOAT` | RW | LCD Backlight Intensity | `0..100` |
| 1057 | `LCD_ENAB` | `ENUM` | RW | LCD Backlight Enable | `0:No`, `1:Yes` |
| 1058 | `LCDBLPER` | `FLOAT` | RW | LCD Backlt. PWM Period | `0..65535` |
| 1059 | `SCREENPR` | `ENUM` | RW | Touch Screen Pressed? | `0:No`, `1:Yes` |
| 1060 | `USTAKTOP` | `FLOAT` | RO | User Stack Top Address: | `0..4.29497e+09` |
| 1061 | `USTAKEND` | `FLOAT` | RO | User Stack End Address: | `0..4.29497e+09` |
| 1062 | `ISTAKTOP` | `FLOAT` | RO | Int. Stack Top Address: | `0..4.29497e+09` |
| 1063 | `ISTAKEND` | `FLOAT` | RO | Int. Stack End Address: | `0..4.29497e+09` |
| 1064 | `TCAPREGS` | `RAW` | RW | Cap Touch Registers | len `24` |
| 1065 | `ZMODPRID` | `FLOAT` | RW | ZMOD Product ID | `0..4.29497e+09` |
| 1066 | `ZMODDATA` | `RAW` | RW | ZMOD Production Data | len `5` |
| 1067 | `ZMODCONF` | `RAW` | RW | ZMOD Config Data | len `6` |
| 1068 | `ZMODRETN` | `FLOAT` | RW | ZMOD Return Value calc | `-128..127` |
| 1069 | `ZMODRESN` | `ENUM` | RW | ZMOD Reset Line State | `0:Low`, `1: Hi` |
| 1070 | `ZMOD0XB7` | `FLOAT` | RW | ZMOD Read Address 0xB7 | `0..1` |
| 1071 | `ZMODhspf` | `FLOAT` | RW | ZMOD HSPF Calc (float) | `-1000000..1000000` |
| 1072 | `ZMODHSPF` | `FLOAT` | RW | ZMOD HSPF Calc (int) | `0..4096` |
| 1073 | `ZMDRHSPF` | `FLOAT` | RW | ZMOD HSPF Calc int-read | `0..4096` |
| 1074 | `ZMODICNF` | `RAW` | RW | ZMOD Init Configs (Read) | len `8` |
| 1075 | `ZMODSTAT` | `FLOAT` | RW | ZMOD Init Status & 0x80 |  |
| 1076 | `ZMOD_MOX` | `RAW` | RW | ZMOD MOX Data (Read) | len `4` |
| 1077 | `ZMODMEAS` | `RAW` | RW | ZMOD Meas Configs (Read) | len `9` |
| 1078 | `ZMODDONE` | `FLOAT` | RW | ZMOD setup process state | `0..255` |
| 1079 | `ZMODRMOX` | `RAW` | RW | ZMOD MOX Cont.(Read) | len `2` |
| 1080 | `ZMODREAD` | `FLOAT` | RO | ZMOD RMOX Read Count | `0..4.29497e+09` |
| 1081 | `ZMODrMOX` | `FLOAT` | RW | ZMOD MOX Averaged | `0..4.29497e+09` |
| 1082 | `ZRAWrMOX` | `FLOAT` | RW | ZMOD MOX Raw-un-averaged | `0..4.29497e+09` |
| 1083 | `ZMOD_ADC` | `FLOAT` | RO | ZMOD ADC Value Calc. | `0..65535` |
| 1084 | `ZMODCSST` | `ENUM` | RW | ZMOD Odor Control Signal | `0:Off`, `1:On` |
| 1085 | `ZMODECO2` | `FLOAT` | RO | ZMOD Calc Est. CO2 | `0..4.29497e+09` |
| 1086 | `ZMODTVOC` | `FLOAT` | RO | ZMOD Calc TVOC value | `0..4.29497e+09` |
| 1087 | `ZMOD_IAQ` | `FLOAT` | RW | ZMOD Calc IAQ Index | `0..4.29497e+09` |
| 1088 | `ZMODRCDA` | `FLOAT` | RW | ZMOD Calc Clean Dry AirR | `0..4.29497e+09` |
| 1089 | `ZMODTV_A` | `FLOAT` | RW | ZMOD tvoc_par.A | `0..4.29497e+09` |
| 1090 | `ZMODTVAL` | `FLOAT` | RW | ZMOD tvoc_par.alpha | `0..4.29497e+09` |
| 1091 | `ZMODSIAQ` | `TEXT` | RO | ZMOD IAQ Description | len `79` |
| 1092 | `POINTSTR` | `FLOAT` | RW | POINTNUM Restore start | `0..65535` |
| 1093 | `PERSTNUM` | `FLOAT` | RW | PERSISTE old number | `0..65535` |
| 1094 | `FW_STATE` | `FLOAT` | RW | Firmware Update State | `0..255` |
| 1095 | `ACTALARM` | `FLOAT` | RW | Actual Alarm Sent | `0..65535` |
| 1096 | `ALRMALRT` | `FLOAT` | RO | Current Alarms & Alerts | `0..65535` |
| 1097 | `ALARMS` | `FLOAT` | RO | Current Alarms Count | `0..65535` |
| 1098 | `ALERTS` | `FLOAT` | RO | Current Alerts Count | `0..65535` |
| 1099 | `ALRESET` | `ENUM` | RW | Current Alarms Clear? | `0:No`, `1:Yes` |
| 1100 | `ALHISCLR` | `ENUM` | RW | Alarm History Clear? | `0:No`, `1:Yes` |
| 1101 | `SP_CALC` | `FLOAT` | RW | Calculate SP from CFM | `0..2` |
| 1102 | `CFM_CALC` | `FLOAT` | RW | Enter CFM to calc SP | `0..2500` |
| 1103 | `SAMPLCLR` | `ENUM` | RW | Clear SP/CFM data pairs | `0:No`, `1:Yes` |
| 1104 | `BIOSCODE` | `RAW` | RO | BIOS Data | len `19` |
| 1105 | `RESET_PU` | `ENUM` | RW | Power Up Reset Reason | `0:IWDTRF`, `1:WDTRF`, `2:SWRF`, `3:PORF`, `4:LVD0RF`, `5:LVD1RF`, `6:LVD2RF`, `7:PIN` |
| 1106 | `LVD__MON` | `FLOAT` | RO | Low Voltage Monitor | `0..255` |
| 1107 | `ALARM_01` | `TEXT` | RO | Active Alarm | len `48` |
| 1108 | `ALARM_02` | `TEXT` | RO | Active Alarm | len `48` |
| 1109 | `ALARM_03` | `TEXT` | RO | Active Alarm | len `48` |
| 1110 | `ALARM_04` | `TEXT` | RO | Active Alarm | len `48` |
| 1111 | `ALARM_05` | `TEXT` | RO | Active Alarm | len `48` |
| 1112 | `ALARM_06` | `TEXT` | RO | Active Alarm | len `48` |
| 1113 | `ALARM_07` | `TEXT` | RO | Active Alarm | len `48` |
| 1114 | `ALARM_08` | `TEXT` | RO | Active Alarm | len `48` |
| 1115 | `ALARM_09` | `TEXT` | RO | Active Alarm | len `48` |
| 1116 | `ALARM_10` | `TEXT` | RO | Active Alarm | len `48` |
| 1117 | `ALARM_11` | `TEXT` | RO | Active Alarm | len `48` |
| 1118 | `ALARM_12` | `TEXT` | RO | Active Alarm | len `48` |
| 1119 | `ALARM_13` | `TEXT` | RO | Active Alarm | len `48` |
| 1120 | `ALARM_14` | `TEXT` | RO | Active Alarm | len `48` |
| 1121 | `ALARM_15` | `TEXT` | RO | Active Alarm | len `48` |
| 1122 | `ALARM_16` | `TEXT` | RO | Active Alarm | len `48` |
| 1123 | `ALARM_17` | `TEXT` | RO | Active Alarm | len `48` |
| 1124 | `ALARM_18` | `TEXT` | RO | Active Alarm | len `48` |
| 1125 | `ALARM_19` | `TEXT` | RO | Active Alarm | len `48` |
| 1126 | `ALARM_20` | `TEXT` | RO | Active Alarm | len `48` |
| 1127 | `ALARMH01` | `TEXT` | RO | Alarm History | len `66` |
| 1128 | `ALARMH02` | `TEXT` | RO | Alarm History | len `66` |
| 1129 | `ALARMH03` | `TEXT` | RO | Alarm History | len `66` |
| 1130 | `ALARMH04` | `TEXT` | RO | Alarm History | len `66` |
| 1131 | `ALARMH05` | `TEXT` | RO | Alarm History | len `66` |
| 1132 | `ALARMH06` | `TEXT` | RO | Alarm History | len `66` |
| 1133 | `ALARMH07` | `TEXT` | RO | Alarm History | len `66` |
| 1134 | `ALARMH08` | `TEXT` | RO | Alarm History | len `66` |
| 1135 | `ALARMH09` | `TEXT` | RO | Alarm History | len `66` |
| 1136 | `ALARMH10` | `TEXT` | RO | Alarm History | len `66` |
| 1137 | `ALARMH11` | `TEXT` | RO | Alarm History | len `66` |
| 1138 | `ALARMH12` | `TEXT` | RO | Alarm History | len `66` |
| 1139 | `ALARMH13` | `TEXT` | RO | Alarm History | len `66` |
| 1140 | `ALARMH14` | `TEXT` | RO | Alarm History | len `66` |
| 1141 | `ALARMH15` | `TEXT` | RO | Alarm History | len `66` |
| 1142 | `ALARMH16` | `TEXT` | RO | Alarm History | len `66` |
| 1143 | `ALARMH17` | `TEXT` | RO | Alarm History | len `66` |
| 1144 | `ALARMH18` | `TEXT` | RO | Alarm History | len `66` |
| 1145 | `ALARMH19` | `TEXT` | RO | Alarm History | len `66` |
| 1146 | `ALARMH20` | `TEXT` | RO | Alarm History | len `66` |
| 1147 | `ALARMH21` | `TEXT` | RO | Alarm History | len `66` |
| 1148 | `ALARMH22` | `TEXT` | RO | Alarm History | len `66` |
| 1149 | `ALARMH23` | `TEXT` | RO | Alarm History | len `66` |
| 1150 | `ALARMH24` | `TEXT` | RO | Alarm History | len `66` |
| 1151 | `ALARMH25` | `TEXT` | RO | Alarm History | len `66` |

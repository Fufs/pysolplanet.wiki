# Available Scripts:
(*reqiured)
- GET `/wlanget.cgi` - get WLAN details <br/>

  Query strings:
  - `info`* <br/>
    
    Values:
    - `1` - AP mode details for configuration <br/>
 
      JSON keys:
      - `mode` - mode for which details are given (`"mode": "AP"`)
      - `sid` - SSID
      - `psw` - Wi-Fi password (should be the same as registration key)
      - `ip` - ip of the stick
    
    - `2` - STATION (router) mode details for local access <br/>

      JSON keys:
      - `mode` - mode for which details are given (`"mode": "STATION"`)
      - `sid` - SSID
      - `shr` - Signal strength in dBm
      - `ip` - ip of the stick
      - `gtw` - gateway
      - `msk` - network mask

    - `3` - STATION (router) mode cut-down details for local access <br/>

      JSON keys:
      - `mode` - mode for which details are given (`"mode": "STATION"`)
      - `ip` - ip of the stick
      - `gtw` - gateway
      - `msk` - network mask

    - `4` - Wi-Fi networks scan

      JSON keys:
      - `num` - number of available Wi-Fi networks
      - `wif` - list of available networks. Each item in a list is a JSON string with the following keys:
      - `sid` - SSID of the network
      - `shr` - Signal strength of the network

<br/>

- GET `/getdev.cgi` - get device details

  Query strings:
  - `device`* <br/>

    Values:
    - `0` (default) - the Wi-Fi stick

      JSON keys:
      - _**TODO**_

    - `1` - TBD; request timeouts

    - `2` - Inverter information

      JSON keys:
      - `num` - Number of inverters (not verified) 
      - `inv` - List of inverters attached to the dongle
   
        JSON keys:
        - `isn` - Serial number of inverter. Used as input in subsequent requests (`getdevdata.cgi?device=2&sn=XXX`)
        - `add` - ?
        - `safety` - ?
        - `rate` - ?
        - `msw` - Master Software Version
        - `ssw` - Slave Software Version
        - `tsw` - Security Software Version
        - `pac` - Current real power (Watt)
        - `etd` - Energy today, one decimal. 309 is 30,9kWh
        - `eto` - Energy total, one decimal. 309 is 30,9kWh
        - `err` - Errors thrown by the inverter
        - `cmv` - ?
        - `mty` - ?

    - `3` - System information

      JSON keys:
      - `mod` - ?
      - `enb` - ?
      - `exp_m` - ?
      - `regulate` - ?
      - `target_PF` - target power factor the inverter will try to match.
      - `abs` - ?
      - `abs_offset` - ?
      - `total_pac` - Current total power
      - `total_fac` - Installed total power
      - `meter_pac` - ?

    - `4` - TBD

    - `5` and bigger - the Wi-Fi stick (same as 0)

<br/>

- GET `/getdevdata.cgi` - get data served by device

  Query strings:
  - sn*

    Values:
    - Value picked from `/getdev.cgi?device=2` `isn` parameter
 
 - device*

    Values:
    - `2` - inverters

      JSON keys:
      - `flg` - flag? 
      - `tim` - Time and date, (`20230316115346` is 2023-03-01 11:53:46) 
      - `tmp` - Temperature, one decimal. E.g. 268 is 26.8
      - `fac` - Current Final Acceptance Certificate value, two decimals. E.g. 4993 is 49.93W
      - `pac` - Current Provisional Acceptance Certificate value, two decimals. E.g. 4993 is 49.93W
      - `sac` - ? 
      - `qac` - ? 
      - `eto` - Energy total, one decimal. 309 is 30,9kWh
      - `etd` - Energy today, one decimal. 309 is 30,9kWh
      - `hto` - Total Running time, hours
      - `pf` - Power Factor 
      - `wan` - ? 
      - `err` - ? 
      - `vac` - List of AC voltage, 3-phases 
        - [0] - AC voltage phase 1, one decimal. E.g. 2407 is 240.7V
        - [1] - AC voltage phase 2, one decimal. E.g. 2407 is 240.7V 
        - [2] - AC voltage phase 3, one decimal. E.g. 2407 is 240.7V 
      - `iac` - List of AC current, 3-phases 
        - [0] - AC current phase 1, one decimal. E.g. 121 is 12.1A
        - [1] - AC current phase 2, one decimal. E.g. 121 is 12.1A 
        - [2] - AC current phase 3, one decimal. E.g. 121 is 12.1A
      - `vpv` - List of DC PV Voltage
        - [0] - VC Voltage PV1 string, one decimal. E.g. 5848 is 584.8V
        - [1] - VC Voltage PV2 string, one decimal. E.g. 5848 is 584.8V
      - `ipv` - List of DC PV Current 
         - [0] - VC Current PV1 string, one decimal. E.g. 1638 is 163.8A
        - [1] - VC Current PV1 string, one decimal. E.g. 1638 is 163.8A

    - `3` - ??

      JSON keys:
      - `flg` - ? 
      - `tim` - ? 
      - `pac` - ? 
      - `itd` - ? 
      - `otd` - ? 
      - `iet` - ? 
      - `oet` - ? 
      - `mod` - ? 
      - `enb` - ? 

    - `4` - ??

      JSON keys:
      - `flg` - ? 
      - `ppv` - ? 
      - `etdpv` - ? 
      - `etopv` - ? 
      - `cst` - ? 
      - `bst` - ? 
      - `eb1` - ? 
      - `wb1` - ? 
      - `vb` - ? 
      - `cb` - ? 
      - `pb` - ? 
      - `tb` - ? 
      - `soc` - ? 
      - `soh` - ? 
      - `cli` - ? 
      - `clo` - ? 
      - `ebi` - ? 
      - `ebo` - ? 
      - `eaci` - ? 
      - `eaco` - ? 
      - `vesp` - ? 
      - `cesp` - ? 
      - `fesp` - ? 
      - `pesp` - ? 
      - `rpesp` - ? 
      - `etdesp` - ? 
      - `etoesp` - ? 

<br/>

- POST `/fdbg.cgi` - Very likely Modbus read/write bridge <br/>
  Content:
  - ??

  JSON keys:
  - `data` - Modbus registers

Available Scripts:<br/>
(*reqiured)

***
`/wlanget.cgi` - get WLAN details<br/>
Query strings:
- `info`*
  Values:
  - `1` - AP mode details for configuration
    JSON keys:
    - `mode` - mode for which details are given (`"mode": "AP"`)
    - `sid` - SSID
    - `psw` - Wi-Fi password (should be the same as registration key)
    - `ip` - ip of the stick
  - `2` - STATION (router) mode details for local access
    JSON keys:
    - `mode` - mode for which details are given (`"mode": "STATION"`)
    - `sid` - SSID
    - `shr` - Signal strength in dBm
    - `ip` - ip of the stick
    - `gtw` - gateway
    - `msk` - network mask
  - `3` - STATION (router) mode cut-down details for local access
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

***

`/getdev.cgi` - get device details

Query strings:
- `device`
  Values:
  - `0` (default) - the Wi-Fi stick
  - `1` - TBD; request timeouts
  - `2` - inverters
  - `3` - TBD
  - `4` - TBD
  - `5` and bigger - the Wi-Fi stick (same as 0)

`/getdevdata.cgi` - get data served by device

Query strings:
- device*
- sn*

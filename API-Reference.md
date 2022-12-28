Available Scripts:<br/>
(*reqiured)

***
`/wlanget.cgi` - get WLAN details<br/>
Query strings:
- `info`*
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

***

`/getdev.cgi` - get device details

Query strings:
- device



`/getdevdata.cgi` - get data served by device

Query strings:
- device*
- sn*

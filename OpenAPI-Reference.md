OpenAPI 3 Specification of API. Use [Swagger.io](https://editor.swagger.io/) to view/edit.

```yaml
openapi: 3.0.3
info:
  title: Solplanet WiFi Dongel Local API
  version: 1.0.2
  description: |-
    This is an API that is used to communicate with the Solplanet WiFi dongle

paths:
  /wlanget.cgi:
    get:
      summary: WLAN information
      parameters:
        - in: query
          name: info
          required: true
          schema:
            enum: [1, 2, 4]
          description: WLAN Info Request. 
          example: 2
      responses:
        '200':
          description: Successful operation
          content:
            application/json:
              schema:
                oneOf:
                  - $ref: '#/components/schemas/wlan_1'
                  - $ref: '#/components/schemas/wlan_2'
                  - $ref: '#/components/schemas/wlan_4'
        '404':
          description: Not found
  /getdev.cgi:
    get:
      summary: Generic device information
      parameters:
        - in: query
          name: device
          required: false
          schema:
            enum: [0, 2, 3, 4]
          description: Device request. Omitting the parameter defaults the request to 0
          example: 2
      responses:
        '200':
          description: Successful operation
          content:
            application/json:
              schema:
                oneOf:
                  - $ref: '#/components/schemas/device_2'
                  - $ref: '#/components/schemas/device_3'
                  - $ref: '#/components/schemas/device_4'
        '404':
          description: Not found
  /getdevdata.cgi:
    get:
      summary: Generic device information
      parameters:
        - in: query
          name: device
          required: true
          schema:
            enum: [2]
          description: Device request. 
          example: 2
        - in: query
          name: sn
          required: true
          schema:
            type: string
          description: Device serial number, obtained from /getdec.cgi endpoint parameter isn. 
          example: SP00100000000000
      responses:
        '200':
          description: Successful operation
          content:
            application/json:
              schema:
                oneOf:
                  - $ref: '#/components/schemas/devicedata_2'
                  - $ref: '#/components/schemas/devicedata_3'
                  - $ref: '#/components/schemas/devicedata_4'
        '404':
          description: Not found
  /fdbg.cgi:
    post:
      summary: Likley a modbus request
      requestBody:
        description: Optional description in *Markdown*
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/fdbg'
      responses:
        '200':
          description: Successful operation
          content:
            application/json:
              schema:
                oneOf:
                  - $ref: '#/components/schemas/devicedata_2'
                  - $ref: '#/components/schemas/devicedata_3'
                  - $ref: '#/components/schemas/devicedata_4'
        '404':
          description: Not found

components:
  schemas:
    wlan_1:
      type: object
      properties:
        mode:
          type: string
          description: WiFi Mode
          example: STATION
        sid:
          type: string
          description: WiFi SSID
          example: KHolmOland_24GHz
        srh:
          type: integer
          example: -72
        ip:
          type: string
          description: IP Address
          example: 192.168.10.244
        gtw:
          type: string
          description: Default Gateway
          example: 192.168.10.1
        msk:
          type: string
          description: Subnet Mask
          example: 255.255.255.0
    wlan_2:
      type: object
      properties:
        mode:
          type: string
          description: WiFi Mode
        ip:
          type: string
          description: IP Address
          example: 192.168.10.244
        gtw:
          type: string
          description: Default Gateway
          example: 192.168.10.1
        msk:
          type: string
          description: Subnet Mask
          example: 255.255.255.0
    wlan_4:
      type: object
      properties:
        num:
          type: string
          description: WiFi Mode
          example: 1
        wif:
          type: array
          items:
            type: object
            properties:
              sid:
                description: SSID
                type: string
                example: TP-Link_C5E8
              srh:
                type: string
                example: 1
    device_2:
      type: object
      properties:
        isn:
          type: string
          description: Serial Number
          example: SP00100000000000
        add :
          type: integer
          description: Modubus address
          example: 3
        rate :
          description: Installed total capacity
          type: integer
          example: 12000
        msw :
          description: Master Software Version
          type: string
          example: V610-03043-05
        ssw :
          description: Slave Software Version
          type: string
          example: V610-60009-00
        tsw :
          description: Safety Software Version
          type: string
          example: V610-11009-02
        pac :
          description: Real Power AC (Watt)
          type: integer
          example: 520
        etd :
          description: M? Software Version
          type: integer
          example: 0                    
        eto :
          type: integer
          example: 27
        err :
          type: integer
          example: 0
        cmv :
          type: string
          example: V2.1.2
        mty :
          type: integer
          example: 51
    device_3:
      type: object
      properties:
        mod:
          type: integer
          example: 0
        enb:
          type: integer
          example: 0
        exp_m:
          type: integer
          example: 0
        regulate:
          type: integer
          example: 0
        enb_PF:
          type: integer
          example: 0
        target_PF:
          type: integer
          example: 0
        total_pac:
          description: Current Real power (Watt)
          type: integer
          example: 0
        total_fac:
          description: ?? Appears to contain installed power ??
          type: integer
          example: 0
        meter_pac:
          type: integer
          example: 0
    device_4:
      type: object
      properties:
        isn:
          type: string
          description: Serial Number
          example: SP00100000000000
        stu_r:
          type: integer
          example: 0
        mod_r:
          type: integer
          example: 0          
        cha:
          type: integer
          example: 0          
        muf:
          type: integer
          example: 0          
        mod:
          type: integer
          example: 0          
        num:
          type: integer
          example: 0          
        fir_r:
          type: integer
          example: 0          
    devicedata_2:
      type: object
      properties:
        flg:
          type: integer
          example: 1
        tim :
          description: Previous update time and date
          type: string
          example: 20230316064453
        tmp:
          description: Temperature of invertere, one decimal
          type: integer
          example: 105
        fac:
          description: Frequency AC, two decimals.
          type: integer
          example: 4992
        pac:
          description: Real power AC (P), two decimals.
          type: integer
          example: 1250
        sac:
          description: Apparent Power AC (S), two decimals.
          type: integer
          example: 1250
        qac:
          description: Reactive/Complex Power AC (Q), two decimals.
          type: integer
          example: 0
        eto:
          description: Energy total, one decimal.
          type: integer
          example: 29
        etd:
          description: Energy today, one decimal.
          type: integer
          example: 2
        hto:
          description: Total running time, hours
          type: integer
          example: 3
        pf:
          description: Power factor, percentages
          type: integer
          example: 100
        wan:
          type: integer
          example: 0
        err:
          type: integer
          example: 0
        vac:
          description: List of AC voltage, 3-phases
          type: array
          items:
            type: integer
            example: [2317, 2325, 2321]
        iac:
          description: List of AC current, 3-phases
          type: array
          items:
            type: integer
            example: [18, 18, 18]
        vpv:
          description: List of PV string voltage, 2 decimals
          type: array
          items:
            type: integer
            example: [5860, 0]
        ipv:
          description: List of PV string current, 2 decimals
          type: array
          items:
            type: integer
            example: [221, 0]
        str:
          type: array
          items:
            type: string
            example: []
    devicedata_3:
      type: object
      properties:
        flg:
          type: integer
          example: 1
        tim :
          description: Time and date
          type: string
          example: 20230316064453
        pac:
          type: integer
          example: 0
        itd:
          type: integer
          example: 0
        otd:
          type: integer
          example: 0
        iet:
          type: integer
          example: 0
        oet:
          type: integer
          example: 0
        mod:
          type: integer
          example: 0
        enb:
          type: integer
          example: 0
    devicedata_4:
      type: object
      properties:
        flg:
          type: integer
          example: 1
        ppv:
          type: integer
          example: 0
        etdpv:
          type: integer
          example: 0
        etopv:
          type: integer
          example: 0
        cst:
          type: integer
          example: 0
        bst:
          type: integer
          example: 0
        eb1:
          type: integer
          example: 0
        wb1:
          type: integer
          example: 0
        vb:
          type: integer
          example: 0
        cb:
          type: integer
          example: 0
        pb:
          type: integer
          example: 0
        tb:
          type: integer
          example: 0
        soc:
          type: integer
          example: 0
        soh:
          type: integer
          example: 0
        cli:
          type: integer
          example: 0
        clo:
          type: integer
          example: 0
        ebi:
          type: integer
          example: 0
        ebo:
          type: integer
          example: 0
        eaci:
          type: integer
          example: 0
        eaco:
          type: integer
          example: 0
        vesp:
          type: integer
          example: 0
        cesp:
          type: integer
          example: 0
        fesp:
          type: integer
          example: 0
        pesp:
          type: integer
          example: 0
        rpesp:
          type: integer
          example: 0
        etdesp:
          type: integer
          example: 0
        etoesp:
          type: integer
          example: 0
    fdbg:
      type: object
      properties:
        data:
          type: string
          example: 030304000bb8000adbf5
```
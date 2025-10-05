### Intro
The combination of an electricity meter with the SensoStar heat meter can be used to determine the COP of a heat pump.  
For an accurate COP, it is necessary to determine the electricity consumption and heat output simultaneously.

### Add modbus electricity meter
A modbus energy meter can be added as described in the ESPHome documentation.
For example:
```YAML
uart:    
  - id: uart_modbus
    tx_pin: GPIO20
    rx_pin: GPIO3
    flow_control_pin: GPIO46
    parity: EVEN
    baud_rate: 9600
modbus:
  - id: modbus1
    uart_id: uart_modbus
sensor:
  - platform: sdm_meter
    id: sdm_meter_id
    modbus_id: modbus1
    address: 1
    update_interval: never
    phase_a:
      active_power:
        id: 'e_power'
        name: "SDM120M Power"
    import_active_energy:
      name: "SDM120M Import Active Energy"
```
It is important to set `update_interval` to never.  
We will manually trigger an update simultaneously with the heat meter.  
We'll also set some additional id values, since we'll need to call them.

### Update SensoStar and trigger updates
Now let's also disable the SensoStar updates and trigger everything manually:
```YAML
SensoStar_MBus:
    id: sensostar_id
    uart_id: uart_mbus
    update_interval: never
interval:
  - interval: 10s
    startup_delay: 10s
    then:
      - component.update: sensostar_id
      - component.update: sdm_meter_id
```
By using the interval component, both meters will be read simultaneously.

### Add COP calculation
Now let's calculate the COP.  
Due to the SensoStar's slow communication speed, these values ​​are usually received later than from an electricity meter.  
This allows us to use this as a trigger.  


```YAML
sensor:
  - platform: SensoStar_MBus
    power:
      name: "SensoStar Power"
      id: sensostar_power
      on_value:
        then:
          - component.update: cop_id

  - platform: template
    id: cop_id
    name: "COP"
    accuracy_decimals: 2
    state_class: "measurement"
    unit_of_measurement: ""
    device_class: ""
    lambda: |-
      if (id(e_power).state > 100) {
        abs(id(sensostar_power).state) / id(e_power).state
      }
      return 0.0;
    update_interval: never
```
### Intro
Some people like LEDs, some don't.  
Here's some sample code to make an LED blink when receiving data.

### Code
```
output:
  - platform: gpio
    pin: GPIO41
    id: mbus_data_led

sensor:
  - platform: SensoStar_MBus
    power:
      on_value:
        then:
          then:
            - output.turn_on: mbus_data_led
            - delay: 200ms
            - output.turn_off: mbus_data_led

```
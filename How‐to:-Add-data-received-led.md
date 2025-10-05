### Intro
Some forks of this repo have added LED control within the component.  
However, this can also be done directly from this original repo.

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
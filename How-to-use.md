# Simple automation 


* create a new automation
<img width="1207" alt="image" src="https://github.com/peterwup/HM-OU-LED16_Replacement/assets/19516460/01ea01cb-0bff-4ba4-b9b1-04cbecfe0172">



```
alias: status_led_AZ
description: Gruppe der Fenster im Arbeitszimmer
trigger:
  - platform: state
    entity_id:
      - binary_sensor.az_fenster_group
      - input_number.dl_status_led_brightness
  - platform: time_pattern
    minutes: "0"
  - platform: numeric_state
    entity_id:
      - sensor.dl_status_anzeige_uptime
    below: 0.5
condition: []
action:
  - service: esphome.dl_status_anzeige_change_dl_led
    data:
      my_led_id: 15
      my_red: "{{ 1 if is_state('binary_sensor.az_fenster_group','on')  else 0 }}"
      my_green: 0
      my_blue: 0
      my_brightness: "{{ float(states('input_number.dl_status_led_brightness')) }}"
mode: queued
max: 3

```



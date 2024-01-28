# Simple automation 

The following automation will switch a LED on in red if a window is open

* create a new automation
* edit as YAML 
> <img width="1207" alt="image" src="https://github.com/peterwup/HM-OU-LED16_Replacement/assets/19516460/01ea01cb-0bff-4ba4-b9b1-04cbecfe0172">
* past the following code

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

I have created a helper named "dl_status_led_brightness" which can be used to select the brightness of the LEDs.
<img width="434" alt="image" src="https://github.com/peterwup/HM-OU-LED16_Replacement/assets/19516460/85e25134-d7e5-4a5f-b043-ccc3a06980f2"> 
<img width="422" alt="image" src="https://github.com/peterwup/HM-OU-LED16_Replacement/assets/19516460/05b2f6ae-8226-4401-81ab-0ed787f8302c">


"my_led_id" is the identifier 0..15 for the 16 LEDs which shall be addresses. In my case the one on the top left (depends on how you wire the LEDs)

"binary_sensor.az_fenster_group" is used to group the windows in the room to one binary signal. If at least one window is open it returns "on", otherwise "off"

"my_red" is set either to 1 if the window is open or 0 if all windows closed. "my_green" and "my_blue" are fix 0. 
Result is: LED is red if a window is open with the brightness defined by the helper "dl_status_led_brightness"
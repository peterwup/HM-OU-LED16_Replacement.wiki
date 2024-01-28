I used a Homatic HM-OU-LED16 display to show which windows in the house are open and some some other infos. 
This works since years very good, leaving the house a red LED shows that I missed to close a window or tat it is time tu put the rubbish bin to the street. 

Since some month I got more and mor trouble with wrong data shown on this display. As was not able to solve the problems, I decided to bild up sometthing new. 

Base are:
*  two NeoPixel sticks with 8 LEDs (like tis one [example NeoPixel Stick](https://www.reichelt.de/entwicklerboards-neopixel-stick-mit-8-ws2812-5050-rgb-leds-debo-led-np8-2-p240688.html?PROVID=2788&gclid=CjwKCAiAk9itBhASEiwA1my_636F7gxO4zt0xjvJLB1FWv6kJFWjSiHoEQG1IqnxNmduqMc4zZ_7BBoCOJ8QAvD_BwE)
* one ESP32 NodeMCU (like this one: [ESP32](https://www.amazon.de/AZDelivery-NodeMCU-Development-Nachfolgermodell-ESP8266/dp/B071P98VTG/ref=sr_1_1_sspa?keywords=esp32+NodeMCU&qid=1706441563&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1))


Code for ESPHome is here: [EspHome Code](https://github.com/peterwup/HM-OU-LED16_Replacement/blob/main/code/dl-status-anzeige.yaml)

The wiering is shown in this picture: 
<img width="781" alt="image" src="https://github.com/peterwup/HM-OU-LED16_Replacement/assets/19516460/97c409d8-30de-4c73-8d16-164a86591c48">
* 5V from ESP32 to NeoPixel 
* GND from ESP32 to NeoPixel
* GPIO 13 for data connection
* The 2. NeoPixel is connected 1:1 to the first one

 [How to use](https://github.com/peterwup/HM-OU-LED16_Replacement/wiki/How-to-use#simple-automation)
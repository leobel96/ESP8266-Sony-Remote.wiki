After that you have printed the enclosure, you can start wiring everything. For the more experienced, I put at the bottom of the page the complete wiring. You can skip these steps and directly look at it. The final result is illustrated in these images:

![](https://github.com/leobel96/ESP8266-Sony-Remote/blob/master/Images/photo6046510214519303252.jpg)
![](https://github.com/leobel96/ESP8266-Sony-Remote/blob/master/Images/photo6046510214519303254.jpg)

### Steps:
- First of all solder a wire to wemos' D5, D2 and 5V pins and to shield's 5V pin. 
- Put the shield on the wemos making sure that the correct pins coincide: D1 with D1, D2 with D2,... To reduce the thickness I have decided to don't use female pin headers but to directly solder male pins inside wemos' pin holes and then inside shield's pin holes; you don't need to connect all pins but only A0 to A0 and GND to GND. 
- Connect the male and female micro usb connectors in this way: 5v to 5v and GND to GND; look [this image](http://pinouts.ru/visual/micro_usb.jpg) to find 5V and GND pins in the male connector. After that insert the male connector in the shield's micro usb port ATTENTION: if you connect it to wemos' port the battery will not charge.
- Connect the buttons please as shown in this photo:

![](https://github.com/leobel96/ESP8266-Sony-Remote/blob/master/Images/photo5789421490884685376.jpg) 
As you can see, the push buttons have to be partially inserted in their grooves and glued and the switch has to be inserted in his hole and glued. For wiring, you have to connect two pushbuttons pins (one for each button) together to GND (choose to use shield's or wemos' GND pin) and then one push button pin to D2 and the other one to D5. IMPORTANT: make sure that the couple of pins you decide to connect for each button is on the same side.
- Connect the switch button in this way: the central pin to wemos' 5V and one of the other pins to shield's 5V.
- Make sure everything is wired correctly: in the next step we will connect the battery, a wrong connection could damage the wemos board and the shield.
- The battery male connector is a little bit bigger than the shield's battery hole so you have to remove part of the connector's plastic with knife, scissors or sand paper; pay a lot of attention to not damage it. Before connecting the lipo, make sure to don't reverse polarity: red wire with + and black wire with - as shown in [this picture](https://arduinodiy.files.wordpress.com/2016/12/batteryshield.png) (don't pay attention to the resistor, we don't need it).
- If everything is working as expected, glue wemos and battery to the botton of the enclosure and the female micro usb pcb on the top of the battery making it coincide with the hole on the eclosure.
- Close the top with a little bit of glue. 

### This is the complete wiring:

![](https://github.com/leobel96/ESP8266-Sony-Remote/blob/master/Images/Complete%20schematic.png)




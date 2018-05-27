You will find in this repository a .ino file that you have to edit and upload on the wemos board. If you have already used an ESP8266 board you know what you have to do, otherwise on google you can find a lot of guides on how to do it; [this](http://www.instructables.com/id/Programming-the-WeMos-Using-Arduino-SoftwareIDE/) is an example. These are the fields you have to edit according to your device:
```
//Sony action camera configuration
const char* ssid     = "";  //Your cam's SSID
const char* password = "";  //Your cam's WPA2 password
const char* host = ""; //Fixed IP of camera
const int httpPort = 10000; //Default port
```
Start putting in "ssid" your camera's SSID (this is the Access Point you connect to to control the camera with your smartphone, read your camera's documentation for information on how to find it) and in "password" your camera's password (the password you use to connect to your camera, read the camera's documentation). Find the "host" and "httpPort" is a little bit more difficult,if you have an android phone just follow these passages: 
- Install an UPnP browser for your device, for android I have used [this one](https://play.google.com/store/apps/details?id=com.dgmltn.upnpbrowser)
- Connect your device to your camera's SSID (make sure to disable all device connections except the camera's WIFI, try to open your browser and make sure you are unable to surf in internet) 
- Open the UPnP browser and find your camera's discovery response, in my case the response is [this one](https://imgur.com/PR2KHwf)
- Go the the address written in the response, it's a .xml file where [you can find the host and port](https://imgur.com/XPQu6ZT) 
Now you only need to upload the code and software part is done. I suggest you to keep "DEBUG" defined at the beginning to make sure everything works. After that you can comment it. If you want to use a led instead of the method I have suggested to control your battery level, decomment "LED" at the beginning.

# **Objectivs**
This project aims to remotely control a connected device through HTTP protocol with an Arduino microcontroller the MKR Wifi 1010 ([click here for more details](https://create.arduino.cc/projecthub/products/arduino-mkr-wifi-1010?f=1)). This device is a Smart outlet Plug, the MSS210 supplied by the manufacturer Meross ([https://www.meross.com](https://www.meross.com)).

![](https://zupimages.net/up/19/45/uclf.png)

# **Bill of materials**

    ♦ Microcontroller **MKR Wifi 1010** from Arduino
    ♦ Electrical outlet: "Smart Wi-Fi Plug" MSS210-EU/FR/UK/US from Meross
    ♦ A wifi connection, access point
    ♦ A smartphone (android/apple) with Meross application
    ♦ A computer with an Android emulator (BlueStacks) in order to install Meross and WireShark
    ♦ Some electrical component : 4 resistors 10k ohms and 2 push buttons


# **Main steps**
### 1st step : 
Get all stuff described above and plug the outlet within a wall electrical plug. The ligh will flash green/orange.

### 2nd step : 
Install the Meross application on your smartphone (play store or apple store). Create an account (mail + psw) then pairs your account with the smart plug. Follow steps here : 

### 3rd step : 
Install an android emulator like Bluestack in order to install the application Meross. Install the software Wireshark on your computer in order to monitor the traffic on your network. The Smart Plug MSS210 and also your computer both have to be connected to the same access point in order to exchange data over the wifi. Once it's done, install and launch the Meross application to your emulator and launch Wireshark in parallel. Make sure that Meross application can turns the Smart Plug MSS210 on/off.

### 4th step :
Once Wireshark is launched, click on Wifi to start a record. It will display the traffic going in/out of your computer. Now launch Meross on your computer, try to flash the Smart Plug MSS210 with it and pay attention to the Wireshark window. If you don't see HTTP green request appearing on Wireshark, try to close/open the Meross application and unplug/replug your Samrt Plug MSS210 then repeat the process until you find two HTTP request with some TCP frames around. You can use a HTTP filter on Wireshark to display only HTTP requests. 

### 5th step : 
Once it's done, you should have this : 

![](https://zupimages.net/up/19/45/b2za.png)

Click on the 1st HTTP request, this is the request sent to the Smart Plug. The 2nd one is the response, we don't need it.

At the bottom of the Wireshark window, you have a detailed description of the request. Right click on "Hypertext Transfer Protocol" -> "Copy" -> "Printable Text" and past it within a .txt document. Press the carriage return key (enter or ⏎ or ↵). Go back to Wireshark and Right click on "Javascript Object Notation: application/json" -> "Copy" -> "Printable text" and past it below what you copied before. Now you should have something like this: 

### **HTTP Request sent from the application**
    ♦ POST /config HTTP/1.1↵
    ♦ Connection: close↵
    ♦ Content-Type: application/json; charset=UTF-8↵
    ♦ Content-Length: 308↵
    ♦ Host: 192.168.1.183↵
    ♦ Accept-Encoding: gzip↵
    ♦ User-Agent: okhttp/3.6.0↵
    ♦ ↵
    ♦ {"header":{"from":"/app/339299-e1853779db9fc7866cf6dfe0b697b0b8/subscribe","messageId":"f324e87dd731bb4ff9ba6d0c7313b999","method":"SET","namespace":"Appliance.Control.ToggleX","payloadVersion":1,"sign":"33a4144f81a4100a1f2372eb861e3506","timestamp":1573045498},"payload":{"togglex":{"channel":0,"onoff":0}}}

In a String format, you have to replace ↵ by \r\n

### **HTTP Request example : **
     #include <WiFiNINA.h>
     #include <SPI.h>
     WiFiClient myClient;
     [...] // void setup/loop etc.
     if (myClient.connect(serverMSS210, portMSS210))
     {
        myClient.print(String("POST ") + "/config" + " HTTP/1.1\r\n" +
        "Connection: close\r\n" +
        "Content-Type: application/json\r\n" +
        "Content-Length: 308\r\n" +
        "\r\n" +
        "{\"header\":{\"from\":\"/app/339299-e1853779db9fc7866cf6dfe0b697b0b8/subscribe\",\"messageId\":\"f324e87dd731bb4ff9ba6d0c7313b999\",\"method\":\"SET\",\"namespace\":\"Appliance.Control.ToggleX\",\"payloadVersion\":1,\"sign\":\"33a4144f81a4100a1f2372eb861e3506\",\"timestamp\":1573045498},\"payload\":{\"togglex\":{\"channel\":0,\"onoff\":1}}}");
        while(myClient.available()==0);//wait until data reception  but you can add a counter and use break; after 5 secondes
        while(myClient.available())
          Serial.write(myClient.read());
     }
     else
        Serial.println("Connection failed !");

### 6th step :
Make this montage but you have to replace respectively the pins A1 and A2 (on the Arduino UNO) by 0 and 1 (on the Arduino MKR Wifi 1010).

     pinMode(0, INPUT); // Power OFF Button
     pinMode(1, INPUT); // Power ON  Button

![](https://zupimages.net/up/19/45/vlcz.png)
![](https://zupimages.net/up/19/45/5rld.png)

### 7th step :
Install the Arduino software (IDE) and download all libraries we need : tools -> manage libraries and find WiFiNINA and SPI libraries then click on "install". Once this is done, copy the code from here: https://github.com/isosel/meross-mkr1010/blob/master/code.ino and past it within your sketch, modifies SSID and password of your wifi acess point and serverMSS210 which is something like 192.168.x.xxx, portMSS210 is 80, then click on the upload arrow.

### 8th step :
Wait for the Arduino connects to the wifi access point, about 20 sec. Then you can press the push button you want in order to switch your Smart Plug MSS210 ON  or OFF;

### 9th step :
You have finished. If you have some questions, you're free to post an Issue.
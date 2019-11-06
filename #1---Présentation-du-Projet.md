# **Objectivs**
Control Smart Wifi Plug MSS210 from the manufacturer Meross with the board MKR Wifi 1010 from Arduino.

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
Install an emulator like Bluestack and Wireshark on your computer. The Smart Plug MSS210 and your computer have to be connected to the same access point. Once it's done, install and launch the Meross application to your emulator and Wireshark in parallel. Make sure that Meross application can turns the Smart Plug MSS210 on/off and that Wireshark is configured to monitor HTTP requests, going out from your computer.

### 4th step :
Launch Wireshark and click on Wifi to start a record. It will display the traffic going in/out of your computer. Now launch Meross on your computer, try to flash the Smart Plug MSS210 with it and pay attention to the Wireshark window. If you don't see HTTP green request appearing on Wireshark, try to close/open the Meross application and unplug/replug your Samrt Plug MSS210 then repeat the process until you find two HTTP request with some TCP frames around. You can use a HTTP filter on Wireshark to display only HTTP requests.

### 5th step : 
Once it's done, you should have this : 

![](https://zupimages.net/up/19/45/b2za.png)

Just below, you have a detailed description of the request. Right click on "Hypertext Transfer Protocol" -> "Copy" -> "Printable Text" and past it within a .txt document. Press the carriage return key (enter or ⏎ or ↵). Go back to Wireshark and Right click on "Javascript Object Notation: application/json" -> "Copy" -> "Printable text" and past it below what you copied before. Now you should have something like this: 

### **HTTP Request**
    ♦ POST /config HTTP/1.1↵
    ♦ Connection: close↵
    ♦ Content-Type: application/json; charset=UTF-8↵
    ♦ Content-Length: 308↵
    ♦ Host: 192.168.1.183↵
    ♦ Accept-Encoding: gzip↵
    ♦ User-Agent: okhttp/3.6.0↵
    ♦ ↵
    ♦ {"header":{"from":"/app/339299-e1853779db9fc7866cf6dfe0b697b0b8/subscribe","messageId":"f324e87dd731bb4ff9ba6d0c7313b999","method":"SET","namespace":"Appliance.Control.ToggleX","payloadVersion":1,"sign":"33a4144f81a4100a1f2372eb861e3506","timestamp":1573045498},"payload":{"togglex":{"channel":0,"onoff":0}}}


The HTTP request:
*     POST /config HTTP/1.1↵
*     Connection: close↵
*     Content-Type: application/json; charset=UTF-8↵
*     Content-Length: 308↵
*     Host: 192.168.1.183↵
*     Accept-Encoding: gzip↵
*     User-Agent: okhttp/3.6.0↵
*     ↵
*     {"header":{"from":"/app/339299-e1853779db9fc7866cf6dfe0b697b0b8/subscribe","messageId":"f324e87dd731bb4ff9ba6d0c7313b999","method":"SET","namespace":"Appliance.Control.ToggleX","payloadVersion":1,"sign":"33a4144f81a4100a1f2372eb861e3506","timestamp":1573045498},"payload":{"togglex":{"channel":0,"onoff":0}}}



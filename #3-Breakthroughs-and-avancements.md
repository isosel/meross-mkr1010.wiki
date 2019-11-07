The data within the body of your HTTP request have to be stringified : https://onlinetexttools.com/json-stringify-text

Below, the JSON object format : 

     {"header":{"from":"/app/339299-e1853779db9fc7866cf6dfe0b697b0b8/subscribe","messageId":"f324e87dd731bb4ff9ba6d0c7313b999","method":"SET","namespace":"Appliance.Control.ToggleX","payloadVersion":1,"sign":"33a4144f81a4100a1f2372eb861e3506","timestamp":1573045498},"payload":{"togglex":{"channel":0,"onoff":1}}}


Below, the stringified format :

     Start with a double quote ", replace each quote " by \" and finish with a double quote ".
     "{\"header\":{\"from\":\"/app/339299-e1853779db9fc7866cf6dfe0b697b0b8/subscribe\",\"messageId\":\"f324e87dd731bb4ff9ba6d0c7313b999\",\"method\":\"SET\",\"namespace\":\"Appliance.Control.ToggleX\",\"payloadVersion\":1,\"sign\":\"33a4144f81a4100a1f2372eb861e3506\",\"timestamp\":1573045498},\"payload\":{\"togglex\":{\"channel\":0,\"onoff\":1}}}"

The source code is here : https://github.com/isosel/meross-mkr1010/blob/master/code.ino

### WiFi.lowPowerMode();
This consists on activating the low power mode just after initializing wifi connection and keeping it at this state until a data transmission. This increases significantly the transfer speed from about 100ms up to 60ms.




Configurations the server Orion Context Broker - FIWARE. Enter to the configuration Cloudino **"Context Broker Orion"**, define the next fields.
<br><br>

**Active:** *True*<br><br>
**DNS:** *Orion.lab.fi-ware.org* <br><br>
**Port:** *1026*<br><br>
**User Token:** *(generate token fiware site, for example kvx0QWD8CEMd3Yl4B1Ugefnr6WcThI. That more information https://forge.fiware.org/plugins/mediawiki/wiki/fiware/index.php/Publish/Subscribe_Broker_-_Orion_Context_Broker_-_Quick_Start_for_Programmers )*<br><br>
**Entity ID:** *(Instance name, for example “MyHouse”)*<br><br>
<br><br>
![OrionContextBrokerConfiguration](http://semanticwebbuilder.org.mx/imagesCloudino/OrionContextBrokerConfiguration.png)

##Example


```
Curl https://orion.lab.fi-ware.org:1026/ngsi10/contextEntities/MyHouse -X GET -s -S --header 'Content-Type: application/json' --header 'Accept: application/json' --header "X-Auth-Token: kvx0QWD8CEMd3Yl4B1Ugefnr6WcThI" | python -mjson.tool
```
<br><br>
####The example **MyHouse** send results
<br><br>
```
#include <Cloudino.h>
#include <dht11.h>

#define DHT11PIN 8

Cloudino cdino;
dht11 DHT11;

void getSensor()
{
  int chk = DHT11.read(DHT11PIN);
  cdino.post("temperature",String((float)DHT11.temperature,2));
  cdino.post("humidity",String((float)DHT11.humidity,2));
  cdino.print("Timer done!");
}

void setup()
{
  cdino.setInterval(10000,getSensor);
  cdino.begin();
}

void loop()
{
  cdino.loop();
}
```

##References
https://forge.fiware.org/plugins/mediawiki/wiki/fiware/index.php/Publish/Subscribe_Broker_-_Orion_Context_Broker_-_User_and_Programmers_Guide#Introduction_to_Programmers_Guide


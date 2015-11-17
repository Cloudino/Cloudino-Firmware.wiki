Configurations the server Orion Context Broker - FIWARE. Enter to the configuration Cloudino **"Context Broker Orion"**, define the next fields.

**Active:** *True*<br>
**DNS:** *Orion.lab.fi-ware.org*<br>
**Port:** *1026*<br>
**User Token:** *(generate token fiware site, for example kvx0QWD8CEMd3Yl4B1Ugefnr6WcThI. That more information https://forge.fiware.org/plugins/mediawiki/wiki/fiware/index.php/Publish/Subscribe_Broker_-_Orion_Context_Broker_-_Quick_Start_for_Programmers )*<br>
**Entity ID:** *(Instance name, for example “MyHouse”)*


##Example


>Curl orion.lab.fi-ware.org:1026/ngsi10/contextEntities/MyHouse -X GET -s -S --header 'Content-Type: application/json' --header 'Accept: application/json' --header "X-Auth-Token: kvx0QWD8CEMd3Yl4B1Ugefnr6WcThI" | python -mjson.tool


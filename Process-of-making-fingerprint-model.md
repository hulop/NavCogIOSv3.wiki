As of 2017/03/24

## Fingerprint tool

1. [BeaconSampler2D](https://github.com/hulop/BeaconSampler2D)
2. [NavCogFP (under development)](https://github.com/hulop/NavCogIOSv3/tree/development-fp)  
 ** need to configure [serverlist](https://github.com/hulop/NavCogIOSv3/wiki/Server-List---Server-Config#server-list-url)

## pre-requisites
* setup finger print management server  
 ** https://github.com/hulop/BLELocalization
* setup map server (required for [NavCogFP app](https://github.com/hulop/NavCogIOSv3/tree/development-fp))  
 ** code is not available, under preparation
 ** configure server config
 ** fingerprint server host and beacon uuid should be set

1. add a floor map
 ** [`<finger print server>/LocationService/floorplans.html`]
 ** copy floormaps.json file to the map server (it is not connected)
2. open NavCogFP
3. do fingerprint  
4. plot beacon location  
5. export data  
 ** use data composer ([`<finger print server>/LocationService/data_composer.html`])
6. optimize model parameter (create serialized model)  
 ** use BasicLocalizer [a command line tool for blelocpp](https://github.com/hulop/blelocpp/tree/master/tools/BasicLocalizer)
 ** $BasicLocalizer -m model.json --train
7. upload the file to the map server and configure server_config
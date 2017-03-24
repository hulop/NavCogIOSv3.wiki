As of 2017/03/24

## Fingerprint tool

1. [BeaconSampler2D](https://github.com/hulop/BeaconSampler2D)
2. [NavCogFP (under development)](https://github.com/hulop/NavCogIOSv3/tree/development-fp)  
 ** need to configure [serverlist](https://github.com/hulop/NavCogIOSv3/wiki/Server-List---Server-Config#server-list-url)

## pre-requisites
* setup finger print management server  
 ** https://github.com/hulop/BLELocalization
* setup map server (required for [NavCogFP app](https://github.com/hulop/NavCogIOSv3/tree/development-fp))  
 ** url tbd  
 ** configure server config

1. add a floor map  
 ** [`<finger print server>/LocationService/floorplans.html`]
2. add a reference point for a map  
 ** [`<finger print server>/LocationService/sampling.html`]  
 ** automatically generated with NavCogFP app
3. do fingerprint  
4. plot beacon location  
5. export data  
 ** fingerprint data in csv ([`<finger print server>/LocationService/sampling.html`])  
 ** beacon location data in csv ([`<finger print server>/LocationService/floorplans.html`]  
 ** if there are multiple floor map that has different anchor position, all data should be converted in a one  local coordinate  
 ** use https://github.com/hulop/blelocpp/tree/master/tools/AnchorConverter  
6. compose 2d map data [`<finger print server>/LocationService/2dMapData`]  
 ** [2d map data format](2d-map-data-format)
7. optimize model parameter (create serialized model)  
 ** use [command line tool for blelocpp](https://github.com/hulop/blelocpp/tree/master/tools/BasicLocalizer)
 ** or use [NavCogIOSv3](https://github.com/hulop/NavCogIOSv3/)
8. upload the file to the map server
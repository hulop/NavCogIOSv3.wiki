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

2. add a floor map  
 ** [`<finger print server>/LocationService/floorplans.html`]
3. add a reference point for a map  
 ** [`<finger print server>/LocationService/sampling.html`]  
 ** automatically generated with NavCogFP app
4. do fingerprint  
5. plot beacon location  
6. export data  
 ** fingerprint data in csv  
 ** reference point data in csv  
 ** beacon location data in csv  
 ** (if there are multiple floor map that has different anchor position, all data should be converted in a one local coordinate)
7. compose 2d map data [`<finger print server>/LocationService/2dMapData`]
8. optimize model parameter (create serialized model)  
 ** use [command line tool for blelocpp](https://github.com/hulop/blelocpp/tree/master/tools/BasicLocalizer)
 ** or use [NavCogIOSv3](https://github.com/hulop/NavCogIOSv3/)
9. upload the file to the map server
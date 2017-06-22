# Work with Fingerprint Tools

## Pre-requisite for NavCogFingerPrint
* MapService server (see [here](MapService-help))
 * only indoor floor plans
* LocationService server (see [here](https://github.com/hulop/BLELocalization))
* Configure NavCogFingerPrint (see [here](Configure-NavCog3))
 * server config should have `finger_printing_server_host` and `finger_printing_beacon_uuid `
 
## Fingerprint tools

1. [NavCogFingerPrint](https://github.com/hulop/NavCogIOSv3/)  
 * Integrated fingerprinting tool (also beacon location)
 * You can use (X,Y) coordinates from an anchor point
 * You can also specify your location on map
 * **Require both MapService server and LocationService server**


2. [BeaconSampler2D](https://github.com/hulop/BeaconSampler2D)
 * Basic fingerprinting tool. 
 * You can specify (X,Y) coordinates from an anchor point
 * This function is already merged into NavCogFingerPrint
 * It works with LocationService server only


## Terms
|Word|Description|
|---|---|
|Fingerprint|Here we use "Fingerprint" as a set of radiowave signal strength from Bluetooth LE devices (iBeacon)|
|Anchor|A location on indoor floor plan which is projected on the global map|
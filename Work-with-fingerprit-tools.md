# Work with Fingerprint Tools

## Pre-requisite for NavCogFP
* MapService server (see [here](MapService-help))
 * only indoor floor plans
* LocationService server (see [here](https://github.com/hulop/BLELocalization))
* Configure NavCog3 (see [here](Configure-NavCog3))
 * server config should have finger print server host and beacon UUID

## Fingerprint tools

1. [NavCogFingerPrint](https://github.com/hulop/NavCogIOSv3/)  
 * Integrated fingerprinting tool
 * You can use (X,Y) coordinates from an anchor point
 * You can also specify your location on map
 * **Require both MapService server and LocationService server**


2. [BeaconSampler2D](https://github.com/hulop/BeaconSampler2D)
 * Basic fingerprinting tool. 
 * You can specify (X,Y) coordinates from an anchor point
 * This function is already merged into NavCogFP
 * It works with LocationService server only


## Terms
|Word|Description|
|---|---|
|Fingerprint|Here we use "Fingerprint" as a set of radiowave signal strength from Bluetooth LE devices (iBeacon)|
|Anchor|A location on indoor floor plan which is projected on the global map|
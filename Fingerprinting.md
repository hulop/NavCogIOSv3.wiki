## Description
**Fingerprinting** is the process to make a map of signal strength of iBeacons in the environment. This process is essential for the better accuracy of localization. 

To make localization model, the system needs sets of signal strength of iBeacons and the location where the signal is collected. The system will learn about signal strength patterns in the environment to estimate location from an observed signals.

The following description is for the manual fingerprinting process. 


## With NavCogFP app
[https://github.com/hulop/NavCogIOSv3/](https://github.com/hulop/NavCogIOSv3/)  

* Integrated fingerprinting tool
* You can use (X,Y) coordinates from an anchor point
* You can also specify your location on map
* **Require both MapService server and LocationService server**

### Pre-requisite for NavCogFP
* MapService server (see [here](MapService-help))
 * only indoor floor plans
* LocationService server (see [here](https://github.com/hulop/BLELocalization))
* Configure NavCogFP (see [here](Configure-NavCog3))
 * server config should have `finger_printing_server_host` and `finger_printing_beacon_uuid `
 

## With BeaconSampler2D app
[https://github.com/hulop/BeaconSampler2D](https://github.com/hulop/BeaconSampler2D)

 * Basic fingerprinting tool. 
 * You can specify (X,Y) coordinates from an anchor point
 * This function is already merged into NavCogFP
 * It works with LocationService server only


## Terms
|Word|Description|
|---|---|
|Fingerprint|Here we use "Fingerprint" as a set of radiowave signal strength from Bluetooth LE devices (iBeacon)|
|Anchor|A location on indoor floor plan which is projected on the global map|
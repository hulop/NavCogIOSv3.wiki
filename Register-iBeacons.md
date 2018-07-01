## Description
The system requires location and ID (UUID, major, minor) of each iBeacon you deployed in the environment. You can register iBeacons on the Web system.


## With NavCogFP app
* [https://github.com/hulop/NavCogIOSv3/](https://github.com/hulop/NavCogIOSv3/)  

### Pre-requisite for NavCogFP
* MapService server (see [here](MapService-help))
 * only indoor floor plans
* LocationService server (see [here](https://github.com/hulop/BLELocalization))
* Configure NavCogFP (see [here](Configure-NavCog3))
 * server config should have `finger_printing_server_host` and `finger_printing_beacon_uuid `
 
## With Web browser

* open `http://<location-service-host>/LocationService/floorplans.html`
* click **map** of the floorplan where you deployed beacons
* select **Beacon** of Beacons tools under **Floor Plan** section and click on the map to add beacon

### Tips for plot
* Once you specify **UUID**, **Major**, and **Minor** for a beacon, it will create next beacon with same **UUID**, **Major** and (**Minor**+1) until the page is reloaded.

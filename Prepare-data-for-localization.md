# Prepare data for localization
## Pre-requisite
* LocationService server (see [here](Set-up-servers))

## Steps
1. prepare indoor floor plan
2. deploy beacons  
3. plot beacon locations
4. do fingerprinting
5. compose model file for NavCog3
6. training the model file

## 1. Prepare indoor floor plan
* open `http://<location-service-host>/LocationService/floorplans.html`
* add a floorplan

|Item|Type|Description|
|---|---|---|
|Name|string|any text|
|Comment|string|any text|
|File|file|it will be used for display on mobile app so make it smaller than about 2000x2000 pixels in png/jpeg format|
|Group Name|string|use same name for floor plans of same building (this will be used for display)|
|Floor|integer|0 = 1st floor, 1 = 2nd floor, -1 = 1st basement floor|
|Origin X/Y|double|pixel coordinates from bottom left corner of an anchor which is used for display on global map. |
|PPM X/Y|double|pixel per meter value.|

### Tips for editing Origin and PPM
 * one a floor plan image is uploaded, you can edit origin and ppm interactive.
 * click **map** of the floorplan
 * click **Origin X** or **Origin Y** input box and then click on the map to specify the coordinates
 * click **PPM X** or **PPM Y** input box and then click twice on the map where you know the actual distance in meters. You will prompt to input distance in meter and PPM will be set based on the points where you specified and the distance

## 2. Deploy beacons
* Deploy iBeacons into the area you want to support

### deployment tips
* 7-10 meters interval may get better accuracy
* -4db/-8db (little weaker) signal power is good for accuracy
 * We have not well studied with higher power and longer interval
* 2-3.5 meters high (higher gets lower accuracy
* lower place can be affected by human bodies passing by
* beacons can be hidden if covering material makes lower signal loss (e.g. wood, ceiling panel)

## 3. Plot beacon location
* [Work with fingerprint tools](Work-with-fingerprit-tools)

<!--
* open `http://<location-service-host>/LocationService/floorplans.html`
* click **map** of the floorplan where you deployed beacons
* select **Beacon** of Beacons tools under **Floor Plan** section and click on the map to add beacon

### Tips for plot
* Once you specify **UUID**, **Major**, and **Minor** for a beacon, it will create next beacon with same **UUID**, **Major** and (**Minor**+1) until the page is reloaded.
-->

## 4. Do fingerprinting
* [Work with fingerprint tools](Work-with-fingerprit-tools)

## 5. Compose model file for NavCog3
* open `http://<location-service-host>/LocationService/data_composer.html`
* select floorplans you want to export
* select an anchor for the export
* click "Export"

### About map matching images
If you want to get more accurate localization, please consider to provide images for map matching.

* **You can get a simple map matching images based on your path network by specifying path network geojson file for the data composer** (see [prepare data for routing](Prepare-data-for-routing))
* The format of the map matching image is described [here](2d-map-data-format#image_format)
* You can edit the composed data at `http://<location-service-host>/LocationService/2dMapData/` 

## 6. Training the model file
* train model parameter by BasicLocalizer, [a command line tool of blelocpp](https://github.com/hulop/blelocpp/tree/master/tools/BasicLocalizer)

```
$ BasicLocalizer -m model.json --train
```

### Tips for training model 
* this step is required for localization
* please check the values of **stdev** in the output of the tool. Those are usually in between about 2 to 4.

```
start setModel
parse JSON: 4ms
loading
...
stdev(2017,1) = 2.20419
stdev(2017,2) = 2.58539
stdev(2017,3) = 2.25654
stdev(2017,4) = 2.70081
stdev(2017,5) = 2.78212
stdev(2017,6) = 3.00939
...
```

## 7. Upload localization model
* upload model file (see [here](MapService-help))
* specify model file in server config file (see [here](Server-List---Server-Config))
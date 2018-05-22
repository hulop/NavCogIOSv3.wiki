## Description
NavCog app will navigate users along with pre-defined routes in the environment. Here you need to draw possible routes and surrounding point of interests (POIs) on indoor floor plans. 


## Pre-requisite
* MapService server (see [here](Set-up-servers))

## Steps

1. prepare indoor floorplan
2. edit map

## 1. Prepare indoor floorplan

* open `http://<location-service-host>/LocationService/floorplans.html`
* click **Export for MapServer** to download a json file and rename as **"floormaps.json"**
* upload the following files with zip (see [here](MapService-help#upload-files))

```
map/floormaps.json
```

## 2. Edit map
* see [editor help](MapService-help#editor)
* add path network
* add POI
* add non-visual landmarks

## 3. Check navigation commands with NavCogTool
* NavCogTool is a utility tool for NavCog application. You can check navigation commands between a point to another point without moving in the actual environment. Of course, it just provides an example of a sequence of navigation commands when you walk perfectly on the planned route.
* [NavCogTool Help](NavCogTool_Help)
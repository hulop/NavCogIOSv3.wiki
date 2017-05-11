# Prepare data for routing
## Pre-requisite
* MapService server (see [here](Set-up-servers.md))

## Steps

1. prepare indoor floorplan
2. edit map

## 1. Prepare indoor floorplan

* open `http://<location-service-host>/LocationService/floorplans.html`
* click **Export for MapServer** to download a json file and rename as **"floormaps.json"**
* upload the following files with zip (see [here](MapService-help.md#upload-files))

  ```
map/floormaps.json
```

## 2. Edit map
* see [editor help](MapService-help.md#editor)
* add path network
* add POI
* add non-visual landmarks
The default cases for OSM and BDTOPO v2.2 are presented in other pages. Please make sure that the default cases are running on your computer before using the bounding box case.

In the default cases, the area of interest in specified using a city name. You also have the possibility to calculate all the GeoClimate outputs inside a given rectangle (i.e. a bounding box).

The configuration file below use this bounding box approach with OSM. A bounding box has been determined for the city of Pont-de-Veyle, with the following coordinates : 46.257330,4.870033,46.269970,4.905224

```json
{
    "description": "Processing OSM data",
    "input": {
        "osm": [46.257330,4.870033,46.269970,4.905224]
    },
    "output": {
        "folder": "/tmp"
    },
    "parameters": {
        "rsu_indicators": {
            "indicatorUse": [
                "LCZ",
                "TEB",
                "UTRF"
            ],
            "svfSimplified": true,
            "estimateHeight": true
        },
        "grid_indicators": {
            "x_size": 100,
	    "y_size": 100,
	    "rowCol": false,
	    "output" : "geojson",
	    "indicators" :[
                 "BUILDING_FRACTION", 
                 "BUILDING_HEIGHT", 
                 "WATER_FRACTION",
                 "VEGETATION_FRACTION", 
                 "ROAD_FRACTION", 
                 "IMPERVIOUS_FRACTION", 
                 "LCZ_FRACTION"
             ]
         }
    }
}
```


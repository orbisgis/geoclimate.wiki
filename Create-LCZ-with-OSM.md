This tutorial presents how to create Local Climate Zones with Open Street Maps.

Two tools are available : Command Line Interface (beginner user) and Groovy (intermediate and advanced user)

# Command Line Interface

## Get Geoclimate.jar on your computer

You will run the archive Geoclimate.jar in a Command Line Interface.

First, make sure Java is installed in your computer.

You need to download Geoclimate.jar [here](https://github.com/orbisgis/geoclimate/wiki/Download#geoclimate-for-command-line-interface).

Rename the downloaded file as "Geoclimate.jar".

Create a folder in your documents (for instance /home/username/Documents/Geoclimate) and place Geoclimate.jar in this folder.

## Create and understand a configuration file

In order to run Geoclimate, you need to write a configuration file. This file specifies inputs, methods and outputs of Geoclimate.

An example of configuration file is presented below : 

```json
{ "description" :		"Processing OSM data",
  "geoclimatedb" : 	{	
                                "folder"		: "/tmp/osm",
				"name" 			:"geoclimate_db_test;AUTO_SERVER=TRUE",
				"delete" 		:true
                        },
  "input" : 		{	
                                "osm"			: ["Pont-de-Veyle"]
                        },
  "output" :		{	
                                "folder"		: "/tmp"
                        },
  "parameters": 	{	
                                "rsu_indicators"	: {	
                                                                "indicatorUse": ["LCZ", "TEB", "URBAN_TYPOLOGY"],
								"svfSimplified": true,
								"estimateHeight" : true
                                                          },
				"grid_indicators"	: {	
                                                                "x_size": 100,
								"y_size": 100,
								"rowCol": false,
								"output" : "geojson",
								"indicators" :["BUILDING_FRACTION", "BUILDING_HEIGHT", "WATER_FRACTION",
                                                                               "VEGETATION_FRACTION", "ROAD_FRACTION", "IMPERVIOUS_FRACTION",
                                                                               "LCZ_FRACTION"]
                                                          }
                       }
}
```

You can copy this example in a notebook and name it "my_first_config_file.json" . Place this configuration file in the same folder than Geoclimate.jar .

## Run Geoclimate

Open a Command Line Interface. 

Go to the folder where Geoclimate.jar is located using this command line :

`cd /home/username/Documents/Geoclimate`

Then, you can run Geoclimate using this command line :

`java -jar Geoclimate.jar -h`

This command presents you the main options of Geoclimate.

In order to perform your first calculations with the configuration file above, use

`java -jar Geoclimate.jar -f my_first_config_file.json`

# Groovy

First, you need to install [Groovy](https://groovy-lang.org/).


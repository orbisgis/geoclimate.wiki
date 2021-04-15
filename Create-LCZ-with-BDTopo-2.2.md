This tutorial presents how to create Local Climate Zones with BD Topo 2.2 version.

Two tools are available : Command Line Interface (beginner user) and Groovy (intermediate and advanced user)

# Command Line Interface

## Get Geoclimate.jar on your computer

You will run the archive Geoclimate.jar in a Command Line Interface.

First, make sure Java (version 7.x minimum) is installed in your computer.

You need to download Geoclimate.jar [here](https://github.com/orbisgis/geoclimate/wiki/Download#geoclimate-for-command-line-interface).

Rename the downloaded file as "Geoclimate.jar".

Create a folder in your documents (for instance /home/username/Documents/Geoclimate) and place Geoclimate.jar in this folder.

## Get data from BD Topo 2.2 on your computer

Collect all your BD Topo 2.2 data in one single folder. The required folder are listed [here](https://github.com/orbisgis/geoclimate/tree/master/bdtopo_v2/src/test/resources/org/orbisgis/orbisprocess/geoclimate/bdtopo_v2/sample_12174).

Create a subfolder (for instance /home/username/Documents/Geoclimate/BD_TOPO_v2) and place your BD Topo 2.2 data in this folder.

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
                                "folder"		: "/home/username/Documents/Geoclimate/BD_TOPO_v2/"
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

Then, you can run this command line which presents you the main options of Geoclimate :

`java -jar Geoclimate.jar -h`

In order to perform your first calculations with the configuration file above, use

`java -jar Geoclimate.jar -f my_first_config_file.json`

# Groovy

First, you need to install [Groovy](https://groovy-lang.org/).

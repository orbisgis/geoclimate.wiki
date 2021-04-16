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
{ "description" :		"Processing BD Topo v2 data",
  "geoclimatedb" : 	{	
                                "folder"		: "/tmp/bd_topo_v2",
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
                                                          }
                       }
}
```

You can copy this example in a notebook and name it "my_first_config_file.json" . Place this configuration file in the same folder than Geoclimate.jar .

### Understand the configuration file

The configuration file is structured in five main parts.

* "description" is a character string that describes your process. You can name your process here.

* "geoclimatedb" manage the database that is created to run Geoclimate.

* "input" specifies the input data you will use. In this example, we specify "folder" for BD Topo 2.2 version, and we specify where the BD Topo 2.2 files are located on the computer ("/home/username/Documents/Geoclimate/BD_TOPO_v2/").

* "output" specifies the format you expect for your output (here "folder") and where you want to create your output files (here in /tmp).

* "parameters" specifies the output you want to calculate based on your reference spatial units ("rsu_indicators"). Here we calculate the LCZ, the TEB inputs and the UTRF ("indicatorUse": ["LCZ", "TEB", "URBAN_TYPOLOGY"]). We use the simplified method to calculate the sky view factor ("svfSimplified": true) and the method to estimate the height of buildings in OSM ("estimateHeight" : true).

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

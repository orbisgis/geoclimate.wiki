This tutorial presents how to create Local Climate Zones with Open Street Maps.

Two tools are available : Command Line Interface (beginner user) and Groovy (intermediate and advanced user)

# Command Line Interface

## Get Geoclimate.jar on your computer

You will run the archive Geoclimate.jar in a Command Line Interface.

First, make sure Java (version 7.x minimum) is installed in your computer.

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
                                                          }
                       }
}
```

You can copy this example in a notebook and name it "my_first_config_file.json" . Place this configuration file in the same folder than Geoclimate.jar .

### Understand the configuration file

The configuration file is structured in five main parts.

* "description" is a character string that describes your process. You can name your process here.

* "geoclimatedb" manage the database that is created to run Geoclimate.

* "input" specifies the input data you will use. In this example, we specify "osm" for Open Street Maps, and we run Geoclimate for a small village in France called Pont-de-Veyle.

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

## Get Groovy on your computer

First, make sure that OpenJDK is installed in your computer.

You need to install [Groovy](http://groovy-lang.org/install.html). The easiest way is to use the The Software Development Kit Manager (SDKMAN).

When Groovy is installed, open the Groovy console using this command line in a terminal :

`groovyConsole`

Once you loaded (or copy/pasted) your script, you can run it by using the shortcut `Ctrl + R`.


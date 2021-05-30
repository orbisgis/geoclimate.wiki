This tutorial presents how to create Local Climate Zones with OpenStreetMap data.

Two tools are available to run GeoClimate algorithms: Command Line Interface (beginner user) and Groovy (intermediate and advanced user)

# Command Line Interface

## Get Geoclimate.jar on your computer

You will run the archive Geoclimate.jar in a Command Line Interface.

First, make sure Java (version 8 minimum) is installed in your computer.

You need to download Geoclimate.jar [here](https://github.com/orbisgis/geoclimate/wiki/Download#geoclimate-for-command-line-interface).

Rename the downloaded file as "Geoclimate.jar".

Create a folder in your documents (for instance C:\mydirectory\Geoclimate) and place Geoclimate.jar in this folder.

## Create and understand the configuration file

In order to run Geoclimate, you need to write a configuration file. This file specifies inputs, methods and outputs of Geoclimate.

An example of configuration file is presented below : 

```json
{
    "description": "Processing OSM data",
    "geoclimatedb": {
        "folder": "C:\\temp",
        "name": "geoclimate_db_test;AUTO_SERVER=TRUE",
        "delete": true
    },
    "input": {
        "osm": [
            "Pont-de-Veyle"
        ]
    },
    "output": {
        "folder": "C:\\temp"
    },
    "parameters": {
        "rsu_indicators": {
            "indicatorUse": [
                "LCZ",
                "TEB",
                "URBAN_TYPOLOGY"
            ],
            "svfSimplified": true,
            "estimateHeight": true
        }
    }
}
```

You can copy this example in a notebook and name it "my_first_config_file_osm.json". Place this configuration file in the same folder than Geoclimate.jar .

### Understand the configuration file

The configuration file is structured in five main parts.

* "description" is a text that describes your process. You can name your process here.

* "geoclimatedb" is used to configure the local H2GIS database used by Geoclimate to run the processes.

* "input" specifies the input data you will use. In this example, we specify "osm" for Open Street Maps, and we run Geoclimate for a small village in France called Pont-de-Veyle.

* "output" specifies the format you expect for your output (here "folder") and where you want to create your output files (here in C:\\temp).

* "parameters" specifies the output you want to calculate based on your reference spatial units ("rsu_indicators"). Here we calculate the LCZ, the TEB inputs and the UTRF ("indicatorUse": ["LCZ", "TEB", "URBAN_TYPOLOGY"]). We use the simplified method to calculate the sky view factor ("svfSimplified": true) and the method to estimate the height of buildings in OSM ("estimateHeight" : true).

## Run Geoclimate

On your machine, open a command prompt. 

Go to the folder where Geoclimate.jar is located using this command line :

`cd mydirectory\Geoclimate`

Then, you can run this command line which presents you the main options of Geoclimate :

`java -jar Geoclimate.jar -h`

![](https://github.com/orbisgis/geoclimate/blob/master/docs/resources/images/geoclimate_cli.png)

In order to perform your first calculations with the configuration file above, use

`java -jar Geoclimate.jar -f my_first_config_file_osm.json -w OSM`

where the f option is used to set the path of the configuration file.

If everything runs well, you will obtain a message : `The OSM workflow has been successfully executed`

The results of your calculations are located in you `C:\temp` folder.

![](https://github.com/orbisgis/geoclimate/blob/master/docs/resources/images/results_osm.png)

# Groovy console

## Get Groovy on your computer

First, make sure that Java Development Kit (JDK) and Java Runtime Environment (JRE) are installed in your computer.

You need to install [Groovy](https://groovy.apache.org/download.html) 3.0.7, using for instance this [link](https://groovy.jfrog.io/artifactory/dist-release-local/groovy-windows-installer/groovy-3.0.7/).

## Run Geoclimate

When Groovy is installed, open the Groovy console using the research tool of windows :

![](https://github.com/orbisgis/geoclimate/blob/master/docs/resources/images/groovy_console_307.png)

In the Groovy console, you can copy/paste the following script :

```groovy
@GrabResolver(name='orbisgis', root='https://nexus.orbisgis.org/repository/orbisgis/')
@Grab(group='org.orbisgis.orbisprocess', module='geoclimate', version='1.0.0-SNAPSHOT')

import org.orbisgis.orbisprocess.geoclimate.Geoclimate

def process = Geoclimate.OSM.workflow
process.execute(configurationFile:'C:\\mydirectory\\Geoclimate\\my_first_config_file_osm.json')
```

This script will run Geoclimate using the configuration file `my_first_config_file_osm.json`. Please see [here](https://github.com/orbisgis/geoclimate/wiki/Default-case-with-OSM#create-and-understand-the-configuration-file) for more explanations.

![](https://github.com/orbisgis/geoclimate/blob/master/docs/resources/images/groovy_console_307_osm.png)

You can run your script by using the shortcut `Ctrl + R` or clicking on ![](https://github.com/orbisgis/geoclimate/blob/master/docs/resources/images/groovy_console_execute.png).

![](https://github.com/orbisgis/geoclimate/blob/master/docs/resources/images/groovy_console_307_osm_final.png)

The results of your calculations are located in you `C:\temp` folder.

![](https://github.com/orbisgis/geoclimate/blob/master/docs/resources/images/results_osm.png)
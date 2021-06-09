GeoClimate algorithms are implemented as functions in Groovy Scripts. 

GeoClimate are organized in 3 modules. 

- GeoIndicators is the main module. It contains all the algorithms to build the spatial units (SpatialUnits script) and then compute the morphological and topographical indicators at building, block and road scales (BuildingIndicators, BlockIndicators, RoadIndicators scripts). The indicators are aggregated with other indices (e.g fraction of vegetation, water) on RSU geometries (RSUIndicators script). This task is performed with the help of the GenericIndicators script. The sequence of scripts are managed by the GeoIndicatorsWorkflow script that chains the algorithms in the right order.
- OSM module is dedicated to extract, transform the OSM data to the GeoClimate abstract model. Those data processing are specified in the two scripts InputDataLoading and InputDataFormating.


![GeoClimate modules implementation](https://raw.githubusercontent.com/orbisgis/geoclimate/master/docs/resources/images/geoclimate_implementation.png)

Figure 1. The main GeoClimate modules
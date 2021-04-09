To compute the whole indicators and classifications, GeoClimate chains a set of spatial analysis and statistical processes organized in 3 steps (Figure 1). It's important to note that all those processes can be run individually. 

**1. Building new spatial units**

The first step of the GeoClimate chain concerns the construction of two new spatial units (block and RSU).

* a block defined as an aggregation of buildings that are in contact,
* a RSU (Reference Spatial Unit) is a continuous and homogeneous way to divide the space using topographic constraints sent as input data : road, railway, vegetation, water. 
The construction of RSUs is a major step in GeoClimate. This method consists in building a planar graph with all input geometries. The planar graph is then traversed to create new polygons. RSU are calculated in 2D and represent a partition of the ground therefore tunnels, bridges are not included. In addition, due to their climate functions, only water and vegetation geometries that have an area greater than a threshold are retained to construct RSUs. The default thresholds are 10 000 m2 for vegetation and 2 500 m2 for water.


**2. Compute spatial indicators**

The spatial indicators are computed at three scales : building, block and RSU. Building and block indicators are computed separately. These are indicators that qualify the morphology of the geometry (e.g a form factor) and/or its location in a geographical space (e.g distance  to the nearest road, average distance to other buildings...). Building and block indicators are aggregated at the RSU scale (e.g number of neighbors per building, aspect ratio, mean building height). They are completed by indices such as vegetation, water, road fractions spatially joined from the input layers.


**3. Apply classifications**

Classifications use the spatial indicators to capture urban typologies as Local Climate Zones or the characteristics of urban fabric. 
They mixed spatial measures at the three scales (building, block and RSU) and statistical models to label the RSU geometries.


![GeoClimate main processing steps](https://raw.githubusercontent.com/orbisgis/geoclimate/master/docs/resources/images/geoclimate_main_processing_steps.png)
Figure 1. Main GeoClimate processing steps


GeoClimate integrates a rasterization process that can be used in addition or without the previous chain. The rasterization process creates a  grid based on bounding box of the zone layer (Figure 2). The grid is intersected with a set of input data given to a spatial aggregating function that computes for each input the fraction at square cell.


![GeoClimate grid processing](https://raw.githubusercontent.com/orbisgis/geoclimate/master/docs/resources/images/geoclimate_processing_steps_grid.png)

Figure 2. Processing steps to aggregate indicators at grid scale 

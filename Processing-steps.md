To compute the whole indicators and classifications, GeoClimate uses the concept of Workflow to chain a set of spatial analysis and statistical processes. By default, the indicators are calculated at the TU scale (cf. subsection Default TU scale calculation) but optionally the user may aggregate indicators spatially at the scale of a grid of rectangular meshes (cf. subsection Spatial aggregation using a regular grid).

# Default TU scale calculation

The Workflow is organized in 3 steps (Figure 1). Note that each step or each process within a step can be run individually (cf. [section Coding implementation](https://github.com/orbisgis/geoclimate/wiki/Coding-implementation)). Note also that you can use the workflow even though you do not provide all input data. Partitioning and indicators calculations will be limited to the supplied data.

**1. Building new spatial units**

The first step of the GeoClimate chain concerns the construction of two new spatial units (block and RSU).
* a block is defined as an aggregation of buildings that are in contact,
* a RSU (Reference Spatial Unit), being the elementary unit to characterize all the characteristics of a piece of land (not only related to buildings but also to vegetation, water, etc.). In the default case described here, Topographical Units (TU) are used and they are defined as a continuous and homogeneous way to divide the space using topographic constraints based on road and railway center lines, vegetation, impervious and water surface boundaries, administrative boundaries. The construction of the TU is a key process in GeoClimate. First, a planar graph is built using all input geometries. The planar graph is then traversed to generate new polygons. Only 2D is considered for partitioning, therefore underground elements (such as tunnels), or overground (such as bridges) are excluded from the input. Water and vegetation surfaces are also excluded from the input data when they are smaller than a certain threshold, set by default to 2'500 m² for water and 10'000 m² for vegetation.

**2. Compute spatial indicators**

The spatial indicators are computed at three scales : building, block and RSU. Buildings are characterized by their location in a geographical space (e.g distance  to the nearest road, average distance to other buildings, number of building neighbor...), building and blocks are characterized by morphological indicators (e.g. a form factor), RSU are characterized by fraction of land type (e.g. vegetation, water, impervious fractions...) and specific climate-oriented indicators (e.g. aspect ratio, mean sky view factor...). Some of the building indicators are also aggregated at block scale (e.g. mean block height) and some of the building and block indicators are aggregated at RSU scale (e.g. mean number of neighbors per building, mean building height...). At the end, more than 100 indicators are calculated.

**3. Apply classifications**

Classifications use the spatial indicators at the three scales and specific statistical model / algorithms to set:
* the typology of a building based on an architectural approach (Urban Typology by Random Forest - UTRF) such as defined in [Bocher et al. (2017)](https://hal.archives-ouvertes.fr/hal-01730717v2) which is then aggregated at RSU scale
* the typology of a RSU based on the Local Climate Zones definition ([Stewart et Oke, 2012](https://journals.ametsoc.org/view/journals/bams/93/12/bams-d-11-00019.1.xml?tab_body=pdf))

![GeoClimate main processing steps](https://raw.githubusercontent.com/orbisgis/geoclimate/master/docs/resources/images/geoclimate_main_processing_steps.png)

Figure 1. Main GeoClimate processing steps

# Spatial aggregation using a regular grid

GeoClimate integrates a "rasterization" of the indicators and of the classifications which can be done directly from the input data sources (if the LCZ classification is not needed) or after applications of the chain defined above (if the LCZ classification is needed). The rasterization process creates a grid based on the bounding box of the zone layer. The grid is intersected with a set of input data given to a spatial aggregating function that computes the square cell fraction of each input data and the building height which is a footprint area weighted mean height (Figure 2).


![GeoClimate grid processing](https://raw.githubusercontent.com/orbisgis/geoclimate/master/docs/resources/images/geoclimate_processing_grid.png)

Figure 2. Processing steps to aggregate indicators at grid scale 



# Default road traffic calculation

GeoClimate offers a processing chain to compute road traffic data based on the table Tool 2.5 (WG-AEN method) from [Good Practice Guide for Strategic Noise Mapping and the Production of Associated Data on Noise Exposure Version 2 13th January 200](http://sicaweb.cedex.es/docs/documentacion/Good-Practice-Guide-for-Strategic-Noise-Mapping.pdf). The chain uses the GeoClimate road layer and a configuration file that contains :
* a list of relations between the WG-AEN road types and the input road layer types
* the Tool 2.5 flow data by WG-AEN road types for the 3 periods day, night, evening
* the maximum speed value according the WG-AEN road types, 
* the CNOSSOS-EU pavement codes according the surface values available in the road layer

For each road geometry, the road traffic algorithm wraps the WG-AEN road type. If a WG-AEN road type is found then 
* the maximum speed value is extracted only if its value is not available on the road layer
* the surface value is wrapped with the CNOSSOS-EU pavement codes

direction value from the road layer, WG-AEN road type and flow data from the configuration file are intersecting to compute the number of light and heavy vehicles per hour for the 3 time periods :  day (06:00-18:00), evening (ev) (18:00-22:00) and night (22:00-06:00).

The result is stored in a new layer that contains for each road  : 

* the WG-AEN road type,
* the number of light vehicles per hour for day,
* the number of heavy vehicles per hour for day,
* the light vehicles speed for day,
* the heavy vehicles speed for day,
* the number of light vehicles per hour for night,
* the number of heavy vehicles per hour for night,
* the light vehicles speed for night,
* the heavy vehicles speed for night,
* the number of light vehicles per hour for evening,
* the number of heavy vehicles per hour for evening,
* the light vehicles speed for evening,
* the number of heavy vehicles per hour for evening,
* the slope (in %) of the road section,
* the direction of the road section. 1 = one way road section and the traffic goes in the same way that the slope definition you have used, 2 = one way road section and the traffic goes in the inverse way that the slope definition you have used, 3 = bi-directional traffic flow, the flow is split into two components and correct half for uphill and half for downhill

![GeoClimate road traffic processing](https://raw.githubusercontent.com/orbisgis/geoclimate/master/docs/resources/images/geoclimate_processing_road_traffic.png )


Figure 3. Processing steps to compute a road traffic flow based on road types 

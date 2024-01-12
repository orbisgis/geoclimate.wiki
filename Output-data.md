GeoClimate output data consists both in a set of indicators and classifications.

### Building, block and reference spatial units Indicators

GeoClimate indicators are used to:
* measure morphological properties (e.g the form factor), 
* describe spatial organizations (e.g. distance measurements, patch metrics, shape index, spatial density, etc). 

They quantify the shape and pattern of urban and landscape structures.

Geoclimate indicators are calculated at 3 different scales:
1. building scale
2. block of buildings (aggregation of buildings that are in contact)
3. chosen Reference Spatial Unit (RSU)

Note that scale 2 (resp. 3) indicators need scale 1 (resp. 2) indicators to be computed.

Each indicator will be shortly described and its computation method roughly/simply defined.

### Classifications

Two classifications are available:
1. Local Climate Zones (LCZ) classification, at the RSU scale
2. Urban Typology by Random Forest (UTRF) classification, computed at the building scale and aggregated at the RSU scale

### Noise-related indicators

GeoClimate can also be used to produce spatial informations that can be used for noise-related purpose. Two main types of informations are created:
- road-traffic indicators: more detail can be found at the page of the [road indicators output](https://github.com/orbisgis/geoclimate/wiki/Road-indicators)
- ground acoustic informations: more detail can be found at the page of the [ground acoustic output](https://github.com/orbisgis/geoclimate/wiki/Ground-acoustic)

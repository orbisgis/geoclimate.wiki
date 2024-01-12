The table grid_indicators contains the grid cell identifier (id_grid) and a certain number of indicators described below. When calculating grid indicators, you can calculate only a subset of these indicators. The whole list is the following: ["BUILDING_FRACTION", "BUILDING_HEIGHT", "BUILDING_POP", "BUILDING_TYPE_FRACTION", "WATER_FRACTION", "VEGETATION_FRACTION", "ROAD_FRACTION", "IMPERVIOUS_FRACTION", "FREE_EXTERNAL_FACADE_DENSITY", "BUILDING_HEIGHT_WEIGHTED", "BUILDING_SURFACE_DENSITY", "SEA_LAND_FRACTION", "ASPECT_RATIO", "SVF",                               "HEIGHT_OF_ROUGHNESS_ELEMENTS", "TERRAIN_ROUGHNESS_CLASS", "UTRF_AREA_FRACTION", "UTRF_FLOOR_AREA_FRACTION", "LCZ_PRIMARY"].


### `BUILDING_FRACTION`

**Corresponding name in the table**: `BUILDING_FRACTION`

**Description**: Total building fraction. If superimposed with other layers, it is not counted twice. Instead, the following priorities are used: "water", "building", "high_vegetation", "low_vegetation", "road", "impervious".

**Method**:  `SUM(Bu_Area after superimposition removal) / Cell_Area`


### `HIGH_VEGETATION_FRACTION`

**Corresponding name in the table**: `HIGH_VEGETATION_FRACTION`

**Description**: Total high vegetation fraction. If superimposed with other layers, it is not counted twice. Instead, the following priorities are used: "water", "building", "high_vegetation", "low_vegetation", "road", "impervious".

**Method**:  `SUM(High_veg_Area after superimposition removal) / Cell_Area`


### `LOW_VEGETATION_FRACTION`

**Corresponding name in the table**: `LOW_VEGETATION_FRACTION`

**Description**: Total low vegetation fraction. If superimposed with other layers, it is not counted twice. Instead, the following priorities are used: "water", "building", "high_vegetation", "low_vegetation", "road", "impervious".

**Method**:  `SUM(Low_veg_Area after superimposition removal) / Cell_Area`


### `ROAD_FRACTION`

**Corresponding name in the table**: `ROAD_FRACTION`

**Description**: Total road fraction. If superimposed with other layers, it is not counted twice. Instead, the following priorities are used: "water", "building", "high_vegetation", "low_vegetation", "road", "impervious".

**Method**:  `SUM(Road_Area after superimposition removal) / Cell_Area`


### `IMPERVIOUS_FRACTION`

**Corresponding name in the table**: `IMPERVIOUS_FRACTION`

**Description**: Total impervious fraction (other than roads). If superimposed with other layers, it is not counted twice. Instead, the following priorities are used: "water", "building", "high_vegetation", "low_vegetation", "road", "impervious".

**Method**:  `SUM(Impervious_Area after superimposition removal) / Cell_Area`


### `BUILDING_HEIGHT_WEIGHTED`

Two indicators are calculated: average building height and standard deviation building height.

The first:
**Corresponding name in the table**: `AVG_HEIGHT_ROOF_AREA_WEIGHTED`

**Description**: Mean building’s roof height within the RSU (the building heights being weighted by the building areas)

**Method**: `SUM(Bu_Wall_Height * Bu_Area) / SUM(Bu_Area)`

The second:
**Corresponding name in the table**: `STD_HEIGHT_ROOF_AREA_WEIGHTED`

**Description**: Variability of the building’s roof height within the RSU (the building heights being weighted by the building areas)

**Method**: By default, the indicator of variability is the Standard Deviation (STD) defined as :

→ `SUM(Bu_Area*(Bu_Wall_Height - AVG_HEIGHT_ROOF)^2)) / SUM (Bu_Area)`



### `BUILDING_HEIGHT`

Two indicators are calculated: average building height and standard deviation building height.

The first:
**Corresponding name in the table**: `AVG_HEIGHT_ROOF`

**Description**: Mean building’s roof height within the grid cell

**Method**: `SUM(Bu_Wall_Height) / SUM(Bu_Area)`

The second:
**Corresponding name in the table**: `STD_HEIGHT_ROOF`

**Description**: Standard deviation building’s roof height within the grid cell

**Method**: `SUM(Bu_Wall_Height) / SUM(Bu_Area)`


### `BUILDING_SURFACE_DENSITY`

**Corresponding name in the table**: `BUILDING_SURFACE_DENSITY`

**Description**: All building facades (free facades and roofs) included in a grid cell divided by the cell area

**Method**: `building_fraction + free_external_facade_density`


### `FREE_EXTERNAL_FACADE_DENSITY`

**Corresponding name in the table**: `EXACT_FREE_EXTERNAL_FACADE_DENSITY`

**Description**: Sum of all building free facades (roofs are excluded) included in a grid cell, divided by the cell area.

**Method**: `SUM(Bu_TotalFacadeLength * HEIGHT_WALL) - SUM(Bu_SharedFacadeLength * MIN(height_wall_Bu1, height_wall_Bu2)) / cell_Area`


### `SEA_LAND_FRACTION`

Two indicators are calculated: the sea and the land fractions.

The first indicator is the land fraction:
**Corresponding name in the table**: `LAND_FRACTION`

**Description**: Sum all patches of land that are in a grid cell (land coming from the sea_land_mask layer) and divide by the cell area

**Method**: ``SUM(Land_Area) / Cell_Area``

The second indicator is the sea fraction:
**Corresponding name in the table**: `SEA_FRACTION`

**Description**: Sum all patches of sea that are in a grid cell (sea coming from the sea_land_mask layer) and divide by the cell area

**Method**: ``SUM(Sea_Area) / Cell_Area``






Remains the following to describe:
"ASPECT_RATIO", "SVF", "HEIGHT_OF_ROUGHNESS_ELEMENTS", "TERRAIN_ROUGHNESS_CLASS", "UTRF_AREA_FRACTION", "UTRF_FLOOR_AREA_FRACTION", "LCZ_PRIMARY"

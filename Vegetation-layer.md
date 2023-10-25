The vegetation layer represents any kind of land areas that qualify a natural feature.

|     Name     |  Type   |                       Constraints                        | Definition                                          |
| :----------: | :-----: | :------------------------------------------------------: | --------------------------------------------------- |
|   the_geom   | POLYGON |                    X Y dimensions                    | Geometry                                            |
| id_veget | INTEGER | Primary Key | Unique Identifier                                   |
|  id_source   | VARCHAR |                        *not null*                        | Identifier of the feature from the input datasource |
|     type     | VARCHAR |                        *not null*                        | Type of vegetation.                                 |
| height_class | VARCHAR |                        *not null*                        | Height class (`low` or `high`)                      |
|   zindex    |  INTEGER   |      *not null* ; &ge; 0 ; &le; 1         | Defines the position with respect to the ground. 0 indicates that the object is on the ground. 1 indicates that the object is above the ground surface. e.g on top of a building. |


### type column values

List of all possible values for `type` column.


| Term | Definition | Source |
| :-----------: | ------------- | :-------------: |
| tree | A single tree |  [1](https://wiki.openstreetmap.org/wiki/Tag:natural=tree)   |
| wood          | Tree-covered area (a 'forest' or 'wood') not managed for economic purposes |  [2](https://wiki.openstreetmap.org/wiki/Tag:natural=wood)   |
| forest        | Managed woodland or woodland plantation. Wooded area maintained by human to obtain forest products | [3](https://wiki.openstreetmap.org/wiki/Tag:landuse=forest)  |
| scrub         | Uncultivated land covered with bushes or stunted trees       |  [4](https://wiki.openstreetmap.org/wiki/Tag:natural=scrub)  |
| grassland     | Natural areas where the vegetation is dominated by grasses (Poaceae) and other herbaceous (non-woody) plants | [5](https://wiki.openstreetmap.org/wiki/Tag:natural=grassland) |
| heath         | A dwarf-shrub habitat, characterized by open, low growing woody vegetation, often dominated by plants of the Ericaceae |  [6](https://wiki.openstreetmap.org/wiki/Tag:natural=heath)  |
| tree_row      | A line of trees                                              | [7](https://wiki.openstreetmap.org/wiki/Tag:natural=tree_row) |
| hedge         | A line of closely spaced shrubs and tree species, which form a barrier or mark the boundary of an area |  [8](https://wiki.openstreetmap.org/wiki/Tag:barrier=hedge)  |
| mangrove      | It is formed by forests of salt tolerant mangrove trees in the tidal zone of tropical coasts with water temperatures above 20° C | [9](https://wiki.openstreetmap.org/wiki/Tag:wetland=mangrove) |
| orchard       | Intentional planting of trees or shrubs maintained for food production | [10](https://wiki.openstreetmap.org/wiki/Tag:landuse=orchard) |
| vineyard      | A piece of land where grapes are grown                       | [11](https://wiki.openstreetmap.org/wiki/Tag:landuse=vineyard) |
| banana_plants | A banana plantation                                          |     [12](https://wiki.openstreetmap.org/wiki/Key:trees)      |
| sugar_cane    | A piece of land where sugar cane are grown                   | [13](https://wiki.openstreetmap.org/wiki/Tag:landuse=farmland) |


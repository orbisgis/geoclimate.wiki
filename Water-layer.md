The water layer represents any kind of surface (river, sea, lake...)



|     Name     |  Type   |                       Constraints                        | Definition                                          |
| :----------: | :-----: | :------------------------------------------------------: | --------------------------------------------------- |
|   the_geom   | POLYGON |                    X Y dimensions                    | Geometry                                            |
| id_water | INTEGER |  Primary Key | Unique Identifier                                   |
|  id_source   | VARCHAR |                        *not null*                        | Identifier of the feature from the input datasource |
|  type   | VARCHAR |                        not null; in [type list](https://github.com/orbisgis/geoclimate/wiki/Water-layer/_edit#type)                        | Type of water |
| zindex | INTEGER | not null ; ≥ 0 ; ≤ 1 | Defines the position with respect to the ground. 0 indicates that the object is on the ground. 1 indicates that the object is above the ground surface.|

### type column values

List of all possible values for `type` column.







The urban areas layer qualifies the landuse functional units.



|       Name        |  Type   |                       Constraints                        | Definition                                          |
| :---------------: | :-----: | :------------------------------------------------------: | --------------------------------------------------- |
|     the_geom      | POLYGON |                    X Y dimensions                     | Geometry                                            |
| id_urban | INTEGER | Primary Key | Unique Identifier                                   |
|     id_source     | VARCHAR |                        *not null*                        | Identifier of the feature from the input datasource |
| type | VARCHAR | *not null* | Type of urban areas                                |
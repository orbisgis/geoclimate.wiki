Based on ([Tornay *et al*. 2017](https://doi.org/10.1016/j.uclim.2017.03.002)) method, GeoClimate classifies the RSU areas according urban classes.

The urban typology classes is defined in table below with a proposed color to map them.

|  Type   |            Type definition            |                       Hexa Color code                        |
| :-----: | :-----------------------------------: | :----------------------------------------------------------: |
|  `ba`   |          Industrial building          | ![#f03c15](https://placehold.it/15/8f8f8f/000000?text=+) `#8f8f8f` |
|  `bgh`  |          High-rise building           | ![#cc0200](https://placehold.it/15/000d00/000000?text=+) `#000d00` |
| `icif`  | Block of buildings on closed urban islet | ![#fc0001](https://placehold.it/15/d52623/000000?text=+) `#d52623` |
| `icio`  | Block of buildings on open urban islet  | ![#be4c03](https://placehold.it/15/f07923/000000?text=+) `#f07923` |
|  `id`   |           Detached building           | ![#ff6602](https://placehold.it/15/eccb27/000000?text=+) `#eccb27` |
| `local` |           Informal building           | ![#ff9856](https://placehold.it/15/d728ac/000000?text=+) `#d728ac` |
| `pcif`  |       Residential on closed islet       | ![#fbed08](https://placehold.it/15/2b6724/000000?text=+) `#2b6724` |
| `pcio`  |        Residential on open islet        | ![#bcbcba](https://placehold.it/15/36884a/000000?text=+) `#36884a` |
|  `pd`   |            Detached house             | ![#ffcca7](https://placehold.it/15/22be2f/000000?text=+) `#22be2f` |
|  `psc`  |          Semi-detached house          | ![#57555a](https://placehold.it/15/05ff58/000000?text=+) `#05ff58` |
|    -     |               Undefined               | ![#006700](https://placehold.it/15/ffffff/000000?text=+) `#ffffff` |

## Output urban typologies layer

| Field name                                                 | Field type       | Definition                   |
| :--------------------------------------------------------- | :--------------- | ---------------------------- |
| ID_RSU | INTEGER          | RSU's unique id              |
| THE_GEOM | GEOMETRY          | RSU'S geometry            |
| TYPO_MAJ    | VARCHAR          | Main urban typology               |
| UNIQUENESS_VALUE | DOUBLE          | The value  of the uniqueness main class for the RSU        |



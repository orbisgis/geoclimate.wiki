Based on ([Tornay *et al*. 2017](https://doi.org/10.1016/j.uclim.2017.03.002)) method, GeoClimate classifies the RSU areas according urban classes. 

The Urban Typology by Random Forest (UTRF) is defined in table below with a proposed color to map them (default .sld file format can be downloaded at [this adress](https://github.com/orbisgis/geoclimate/tree/master/geoindicators/src/main/resources/styles)).

|  Type   |            Type definition            |                       Hexa Color code                        |
| :-----: | :-----------------------------------: | :----------------------------------------------------------: |
|  `ba`   |          Industrial building          | `#8f8f8f` |
|  `bgh`  |          High-rise building           | `#000d00` |
| `icif`  | Block of buildings on closed urban islet | `#d52623` |
| `icio`  | Block of buildings on open urban islet  | `#f07923` |
|  `id`   |           Detached building           | `#eccb27` |
| `local` |           Informal building           | `#d728ac` |
| `pcif`  |       Residential on closed islet       | `#2b6724` |
| `pcio`  |        Residential on open islet        | `#36884a` |
|  `pd`   |            Detached house             | `#22be2f` |
|  `psc`  |          Semi-detached house          | `#05ff58` |
|    -     |               Undefined               | `#ffffff` |

## Output urban typologies layer

| Field name                                                 | Field type       | Definition                   |
| :--------------------------------------------------------- | :--------------- | ---------------------------- |
| ID_RSU | INTEGER          | RSU's unique id              |
| THE_GEOM | GEOMETRY          | RSU'S geometry            |
| TYPO_MAJ    | VARCHAR          | Main urban typology               |
| UNIQUENESS_VALUE | DOUBLE          | The value  of the uniqueness main class for the RSU defined as (FRACTION TYPO_MAJ - FRACTION TYPO_SECOND) / (FRACTION TYPO_MAJ + FRACTION TYPO_SECOND)      |



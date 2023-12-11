The building layer represents the footprint of the building as a set of Polygons or MultiPolygons in 2D coordinates.




|      Name       |  Type   |                        Constaints                        | Definition                                                   |
| :-------------: | :-----: | :------------------------------------------------------: | ------------------------------------------------------------ |
|    the_geom     | POLYGON |                    X Y dimensions                    | Geometry                                                     |
| id_build | INTEGER |  Primary Key | Unique Identifier                                            |
|    id_source    | VARCHAR |                        *not null*                        | Identifier of the feature from the input data source          |
|     id_zone     | VARCHAR |                        *not null*                        | Studied zone identifier                                      |
|   height_wall   |  FLOAT  |                        *not null; > 0*                        | The (corrected) height of the building in meters. Height of the building measured between the ground and the gutter (maximum altitude of the polyline describing the building). *(expressed in meters)* |
|   height_roof   |  FLOAT  |                        *not null ; > 0 ; >= height_wall*                        | The maximum height of a building is the distance between the top edge of the building (including the roof, but excluding antennas, spires and other equipment mounted on the roof) and the lowest point at the bottom where the building meets the ground. *(expressed in meters)* |
|     nb_lev      | INTEGER |                        *not null; > 0*                        | Number of levels (have to be greater than 0)                 |
|      type       | VARCHAR |                        *not null ; in type list*                        | Value allowing to distinguish the type of building according to its architecture. These values are listed in the  [BUILDING_use_and_type](#BUILDING-use-and-type) section. |
|    main_use     | VARCHAR |                   *in type list*                                         | Main use of the building. The use of a building corresponds to a de facto element, relating to what it is used for. These values are listed in the  [BUILDING_use_and_type](#BUILDING-use-and-type) section. |
|     roof_shape      | VARCHAR |             *null allowed*                                             | Defines the shape of the roof according [OSM common values](https://wiki.openstreetmap.org/wiki/Key:roof:shape). |
|     zindex      | INTEGER |             *not null ; >-4 ; 4<*                                             | Defines the position with respect to the ground. 0 indicates that the object is on the ground. 1 to 4 indicates that the objects above the ground surface. -4 to -1 value indicates that the object is underground. |
|     pop      | FLOAT |                                                          | Number of inhabitants computed from [WorldPop database](https://www.worldpop.org/). This column is optional. |

### type and main_use column values

List of all possible values for the `type` and the `main_use` attributes, in the `BUILDING` layer. We consider that a same value can be used to qualify a `type` or a `main_use`.

| Term | Definition | Source |
| :----------: | ------------------------------------------------------------ | :----------------------------------------------------------: |
| building                        | Used to qualify any kind of feature that is a building       |    [1](https://wiki.openstreetmap.org/wiki/Key:building)     |
| house                           | A single dwelling unit usually inhabited by one family       | [2](https://wiki.openstreetmap.org/wiki/Tag:building=house)  |
| detached                        | A free-standing residential building usually housing a single-family. | [3](https://wiki.openstreetmap.org/wiki/Tag:building=detached) |
| residential                     | A building used primarily for residential purposes           | [4](https://wiki.openstreetmap.org/wiki/Tag:building=residential) |
| apartments                      | A building arranged into individual dwellings, often on separate floors. May also have retail outlets on the ground floor. | [5](https://wiki.openstreetmap.org/wiki/Tag:building=apartments) |
| bungalow                        | A small, single-storey detached house in the form of a bungalow | [6](https://wiki.openstreetmap.org/wiki/Tag:building=bungalow) |
| historic                        | Any buildings of historical interest                         |    [7](https://wiki.openstreetmap.org/wiki/Key:historic)     |
| monument                        | A memorial object, which is especially large, built to remember, show respect to a person or group of people or to commemorate an event. | [8](https://wiki.openstreetmap.org/wiki/Tag:historic=monument) |
| ruins                           | House that is an abandoned (but still a building)            | [9](https://wiki.openstreetmap.org/wiki/Tag:building=ruins)  |
| castle                          | Various kinds of structures, most of which were originally built as fortified residences of a lord or noble | [10](https://wiki.openstreetmap.org/wiki/Tag:historic=castle) |
| agricultural                    | A building, machinery, facilities, related to agricultural production. |                              [11](https://www.eionet.europa.eu/gemet/en/concept/232)                              |
| farm                            | A farmhouse is the main building of a farm                   | [12](https://wiki.openstreetmap.org/wiki/Tag:building=farm)  |
| farm_auxiliary                  | A building on a farm that is not a dwelling                  | [13](https://wiki.openstreetmap.org/wiki/Tag:building=farm_auxiliary) |
| barn                            | An agricultural building used for storage and as a covered workplace | [14](https://wiki.openstreetmap.org/wiki/Tag:building=barn)  |
| greenhouse                      | A greenhouse (also called a glasshouse) is a building in which plants are grown. It typically has a roof and walls made of clear glass or plastic to allow sunlight to enter. | [15](https://wiki.openstreetmap.org/wiki/Tag:building=greenhouse) |
| silo                            | A storage container for bulk material, often grains such as corn or wheat | [16](https://wiki.openstreetmap.org/wiki/Tag:man_made=silo)  |
| commercial                      | A building where non-specific commercial activities take place | [17](https://wiki.openstreetmap.org/wiki/Tag:building=commercial) |
| industrial                      | A building where some industrial process takes place         | [18](https://wiki.openstreetmap.org/wiki/Tag:building=industrial) |
| sport                           | Buildings, constructions, installations, organized areas and equipment for indoor and outdoor sport activities. | [19](https://wiki.openstreetmap.org/wiki/Tag:building=sport) |
| sports_centre                   | Building that is designed for sports, e.g. for school sports, university or club sports | [20](https://wiki.openstreetmap.org/wiki/Tag:building=sports_centre) |
| grandstand                      | Building for the main stand, usually roofed, commanding the best view for spectators at racecourses or sports grounds | [21](https://wiki.openstreetmap.org/wiki/Tag:building=grandstand) |
| transportation                  | Buildings, constructions, installations, organized areas and equipment for transportation | [22](https://wiki.openstreetmap.org/wiki/Tag:building=transportation) |
| train_station                   | A train station building                                     | [23](https://wiki.openstreetmap.org/wiki/Tag:building=train_station) |
| toll_booth                      | Toll roads charge money for some or all traffic              | [24](https://wiki.openstreetmap.org/wiki/Tag:barrier=toll_booth) |
| terminal                        | An airport passenger building                                | [25](https://wiki.openstreetmap.org/wiki/Tag:aeroway=terminal) |
| healthcare                      | All places that provide healthcare                           |   [26](https://wiki.openstreetmap.org/wiki/Key:healthcare)   |
| education                       | All places that provide education                            | [27](https://wiki.openstreetmap.org/wiki/Map_Features#Education) |
| entertainment_arts_culture | All places that provide entertainment, arts and culture      | [28](https://wiki.openstreetmap.org/wiki/Key:amenity#Entertainment.2C_Arts_.26_Culture) |
| sustenance                      | Buildings, constructions, installations, organized areas and equipment of any food commodity or related food products. ex : bar, pub... | [29](https://wiki.openstreetmap.org/wiki/Map_Features#Sustenance) , [30](https://www.eionet.europa.eu/gemet/en/concept/3362) |
| military                        | Buildings, constructions, installations necessary to the performance of military activities, either combat or noncombat. | [31](https://www.eionet.europa.eu/gemet/en/concept/13220) , [32](https://wiki.openstreetmap.org/wiki/Map_Features#Military) , [33](https://wiki.openstreetmap.org/wiki/Key:military) |
| religious                       | Unspecific religious building                                | [34](https://wiki.openstreetmap.org/wiki/Key:building#Religious) |
| chapel                          | Religious building, often pretty small. One can enter in it to pray or meditate | [35](https://wiki.openstreetmap.org/wiki/Tag:building=chapel) |
| church                          | A building that was built as a church                        | [36](https://wiki.openstreetmap.org/wiki/Tag:building=church) |
| government                      | Building built to house government offices                   | [37](https://wiki.openstreetmap.org/wiki/Tag:building=government) |
| townhall                        | Building that may serve as an administrative center, or may be merely a community meeting place | [38](https://wiki.openstreetmap.org/wiki/Tag:amenity=townhall) |
| office                          | Office block typically houses companies, but offices may be also rented by any other kind of organization like charities, government, any NGO etc. | [39](https://wiki.openstreetmap.org/wiki/Tag:building=office) |
| dam                          | A barrier built across a river or stream to impound the water. | [40](https://wiki.openstreetmap.org/wiki/Tag:waterway=dam) |
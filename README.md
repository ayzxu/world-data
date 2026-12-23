# world-data

Built worlds for the open-world campus on [andyxu.dev](https://andyxu.dev/cmu): each city as a manifest and a file per 256 m chunk (ground, land cover, buildings, roads, trees), plus a small picture of each chunk's ground colours. The site streams them a chunk at a time.

These files are generated; don't edit them by hand. They are built by `tools/world` in [ayzxu/ayzxu.github.io](https://github.com/ayzxu/ayzxu.github.io), where the format is documented.

| World | Area | Chunks |
| --- | --- | --- |
| `pittsburgh` | 315 km² | 4,917 |
| `sanjose` | 596 km² | 9,292 |
| `sanfrancisco` | 254 km² | 4,032 |

## Sources and licences

- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/). The buildings, roads, land cover and places here are derived from it, and are offered under the same licence.
- San Francisco's map is from [Overture Maps](https://overturemaps.org/): © OpenStreetMap contributors, Overture Maps Foundation, under the same licence.
- San Francisco's shops (`z` on a building: their names, and where on the street they are) are from Overture Maps' places: data from Meta, Microsoft and others under [CDLA-Permissive-2.0](https://cdla.dev/permissive-2-0/), Foursquare OS Places under [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) (© Foursquare Labs, Inc.), and All the Places (CC0). They were picked over and their names tidied; only businesses open to the public are kept.
- San Francisco's ground, and the heights of its buildings and trees, are measured from the USGS 3D Elevation Program's 1 m elevation and lidar (public domain).
- Elevation from the [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) open dataset (sources include USGS 3DEP).
- Ground and roof colours are derived from USDA NAIP and USGS orthoimagery (public domain), through The National Map. No imagery is included: each cell is one of 64 colours.

## Aerial imagery

`<world>/aerial/<I>_<J>.jpg` (a metre a pixel, 512 m a tile) and `<world>/overview.png` are aerial photography from the USDA's National Agriculture Imagery Program and the USGS, by way of the USGS National Map's imagery base map. Public domain.

San Francisco's is the same NAIP photography as printed in the USGS's US Topo maps, which is a little softer (about 1.5 m a pixel).

Map services and data available from U.S. Geological Survey, National Geospatial Program.

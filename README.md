# world-data

Built worlds for the open-world campus on [andyxu.dev](https://andyxu.dev/cmu): each city as a manifest and a file per 256 m chunk (ground, land cover, buildings, roads, trees), plus a small picture of each chunk's ground colours. The site streams them a chunk at a time.

These files are generated; don't edit them by hand. They are built by `tools/world` in [ayzxu/ayzxu.github.io](https://github.com/ayzxu/ayzxu.github.io), where the format is documented.

| World | Area | Chunks |
| --- | --- | --- |
| `pittsburgh` | 315 km² | 4,917 |
| `sanjose` | 596 km² | 9,292 |

## Sources and licences

- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/). The buildings, roads, land cover and places here are derived from it, and are offered under the same licence.
- Elevation from the [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) open dataset (sources include USGS 3DEP).
- Ground and roof colours are derived from USDA NAIP and USGS orthoimagery (public domain), through The National Map. No imagery is included: each cell is one of 64 colours.

## Aerial imagery

`<world>/aerial/<I>_<J>.jpg` (a metre a pixel, 512 m a tile) and `<world>/overview.png` are aerial photography from the USDA's National Agriculture Imagery Program and the USGS, by way of the USGS National Map's imagery base map. Public domain.

Map services and data available from U.S. Geological Survey, National Geospatial Program.

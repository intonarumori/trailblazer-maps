# Trailblazer offline maps

Offline map data for all of Hungary, downloaded by the Trailblazer hiking app. The data files are attached to the [releases](../../releases); this repository holds no code.

Each release has `manifest.json` and three regions split into chunk files of about 32 MB:

| Region | Covers | Size |
| --- | --- | --- |
| West Hungary | Balaton, Bakony, Mecsek, Őrség, Vértes | 84 MB |
| Central Hungary | Budapest, Pilis, Gerecse, Börzsöny, Mátra | 99 MB |
| East Hungary | Bükk, Zemplén, Aggtelek, Hortobágy | 76 MB |

A chunk is a set of files laid end to end; `manifest.json` gives each chunk's SHA-256 and where every file starts and ends. `osm/<row>-<column>.deflate` is one 0.18° map cell (an Overpass-shaped JSON document, raw-DEFLATE compressed), `terrain/12-<x>-<y>.webp` a Terrarium-encoded elevation tile and `routes.json` an index of hiking route relations to the cells that hold them.

The packs are built with `Tools/build_region_packs.py` in the Trailblazer app repository from Geofabrik's Hungary extract.

## Licences and attribution

- **Map data:** © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The extract is by [Geofabrik](https://download.geofabrik.de/europe/hungary.html). The map cells are a derivative database of OpenStreetMap and are shared under the same licence.
- **Terrain:** tiles from [Mapterhorn](https://mapterhorn.com/attribution). Produced using Copernicus WorldDEM-30 © DLR e.V. 2010–2014 and © Airbus Defence and Space GmbH 2014–2018, provided under COPERNICUS by the European Union and ESA; all rights reserved.

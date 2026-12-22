# Curaçao — OpenStreetMap places and cities

The named places and the cities of **Curaçao** (CW), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 9,308 places in 1 part(s) of this repository
- 394 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 1,015 transport stops and 40 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **1 town** and 393 smaller settlements, 394 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Willemstad | town | 12.1067 | -68.9351 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.

# Sao Tome and Principe — OpenStreetMap places and cities

The named places and the cities of **Sao Tome and Principe** (ST), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 1,205 places in 1 part(s) of this repository
- 435 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 23 transport stops and 0 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **7 towns** and 427 smaller settlements, 435 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| São Tomé | city | 0.3389 | 6.7313 |
| Guadalupe | town | 0.3799 | 6.6374 |
| Neves | town | 0.3588 | 6.5525 |
| Quinta de Santo António | town | 0.3253 | 6.7298 |
| Santana | town | 0.2572 | 6.7428 |
| Santo António | town | 1.6381 | 7.4198 |
| São João dos Angolares | town | 0.1328 | 6.6493 |
| Trindade | town | 0.2969 | 6.6811 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.

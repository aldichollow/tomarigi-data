# Tomarigi open data

Generated 2026-12-04. The databases derived from OpenStreetMap that the iPhone app Tomarigi RV uses.
OpenStreetMap data as of 2026-11-30T21:26:17Z (Geofabrik extract of Japan).

## Licence

Open Database License (ODbL) 1.0: https://opendatacommons.org/licenses/odbl/1-0/
© OpenStreetMap contributors (https://www.openstreetmap.org/copyright).

If you publicly use a database adapted from these files, you must offer that adapted database under the
ODbL as well (share-alike), and keep the attribution to OpenStreetMap contributors.

## Files

- `onsen.json`: 5256 records
- `sapa.json`: 975 records
- `dumpstation.json`: 13 records
- `michinoeki-osm-locations.json`: 1139 records
- `surroundings.json`: 7544 records

## Notes

- `onsen.json`, `sapa.json`, `dumpstation.json`: places as the app reads them, derived from OpenStreetMap only.
- `michinoeki-osm-locations.json`: positions of michi-no-eki stations taken from OpenStreetMap, with the object
  each was taken from. Station names are from the Ministry of Land, Infrastructure, Transport and Tourism list
  (出典: 国土交通省「道の駅」一覧を加工して作成). Stations placed from other sources are not in this file.
- `surroundings.json`: distances (m) from each place to the nearest expressway, trunk road and railway within
  2 km, and the expressway's name within 500 m, computed from OpenStreetMap. Keyed by place ID. Positions are
  in the files above for the places derived from OpenStreetMap; stations placed from other sources have
  their distances here but no published position.

## Contact

Corrections and questions: tomarigi@kinzuka.com. Errors in the map data itself are best fixed in OpenStreetMap.

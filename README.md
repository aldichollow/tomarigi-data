# Tomarigi open data

Generated 2026-12-02. The databases derived from OpenStreetMap that the iPhone app Tomarigi RV uses.

## Licence

Open Database License (ODbL) 1.0: https://opendatacommons.org/licenses/odbl/1-0/
© OpenStreetMap contributors (https://www.openstreetmap.org/copyright).

## Files

- `onsen.json`: 5307 records
- `sapa.json`: 989 records
- `dumpstation.json`: 13 records
- `michinoeki-osm-locations.json`: 1141 records
- `surroundings.json`: 7544 records

## Notes

- `onsen.json`, `sapa.json`, `dumpstation.json`: places as the app reads them. `elevationM` is from the
  Geospatial Information Authority of Japan elevation tiles (地理院タイル(標高タイル)を加工して作成).
- `michinoeki-osm-locations.json`: positions of michi-no-eki stations taken from OpenStreetMap. Station names
  are from the Ministry of Land, Infrastructure, Transport and Tourism list (出典: 国土交通省「道の駅」一覧を加工して作成).
- `surroundings.json`: distances (m) from each place to the nearest expressway, trunk road and railway within
  2 km, and the expressway's name within 500 m, computed from OpenStreetMap. Keyed by place ID; positions
  are in the other files.

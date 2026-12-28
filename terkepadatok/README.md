# Heistfall – a játék térképadatai / map data of the game

## Magyarul

Ezek azok az adatfájlok, amelyeket a játék az OpenStreetMapből készített. Ugyanezek vannak a játékban is. A játék kitalált városának, Pearlmontnak a térképrajza ezekből a nyílt térképadatokból készült.

**Licenc:** [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/), a teljes szöveg a `LICENSE.txt`-ben. Szabadon használhatod, átalakíthatod és továbbadhatod, ha megnevezed a forrást, és a belőle készült adatbázist is ezzel a licenccel adod tovább. A licenc csak ezekre a fájlokra szól, a játék többi részére nem.

**Források**
- © OpenStreetMap közreműködők, ODbL – https://www.openstreetmap.org/copyright
- © OpenStreetMap contributors, Overture Maps Foundation; Microsoft ML Buildings (ODbL) – a hiányzó házak alaprajza
- A magasságok a Copernicus domborzati modellből valók, erre ez a megjegyzés vonatkozik: "produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved."

Az adatokat a játék kedvéért egyszerűsítettük, kiegészítettük és helyenként kitaláltuk (például a parkoló autók helyét). **Az utcák, városrészek, üzletek, bankok és más cégek neve kitalált** (angol nevek), a megállóknak kitalált angol nevük is van (`en`): a `streets`, `areas`, `names`, `places`, `interiors`, `stops` és `lines` nevei ezért eltérnek az OpenStreetMaptől, a helyük és a fajtájuk nem. Navigációra nem valók.

## In English

These are the data files the game has made from OpenStreetMap; the game contains the same ones. The plan of Pearlmont, the invented town of the game, was made from this open map data.

**Licence:** [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/), full text in `LICENSE.txt`. It covers these files only, not the rest of the game.

**Sources:** © OpenStreetMap contributors (ODbL, https://www.openstreetmap.org/copyright); © OpenStreetMap contributors, Overture Maps Foundation, Microsoft ML Buildings (ODbL). Heights: produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved.

The data was simplified, completed and in places made up for the game (parked cars, for example). **The names of streets, quarters, shops, banks and other companies are invented** and the bus stops have an invented English name as well (`en`), so the names in `streets`, `areas`, `names`, `places`, `interiors`, `stops` and `lines` differ from OpenStreetMap; their positions and kinds do not. Not for navigation.

## Formátum / format

Projection: transverse Mercator on WGS84, origin at 47.7846 N, 19.9248 E (`+proj=tmerc +lat_0=47.7846 +lon_0=19.9248 +k=1 +ellps=WGS84`). In the JSON files `p` is x (east), y (**south**), z (up) in **centimetres** from there, `yaw` is in degrees.

| File | Contents |
|---|---|
| `adatok/streets.json` | `streets`: name and centre line; `areas`: named squares |
| `adatok/traffic.json` | `drive`, `walk`: nodes of the road and footpath network (`n` = indices of the next nodes, `v` = speed in cm/s, `j` = junction); `signals`, `stops`, `lines` (buses), `slots` (parking places), `parked` |
| `adatok/life.json` | `places`: shops and other places (name, kind); `names`: districts and villages; `signs`, `spots` (benches and the like), `birds` |
| `adatok/elet.json` | `doors`, `windows`, `churches`, `stalls`, `fountains`, `awnings` |
| `adatok/grass.bin` | little-endian, metres. Header `<4s9i7f`: `GRS1`, tiles in x and y, points per tile side, width and height of the height grid, 4 numbers of the crop pattern (first x, first y, width, height), x0, y0, tile size, point distance, cell of the height grid, kerb height, radius of the centre. Then 18 floats (crop colours), the heights as floats, the crop pattern as bytes (padded to 4), and offset and length of every tile (int32). Each tile is zlib-packed, one byte per point: upper 3 bits the kind (0 none, 1 lawn, 2 pitch, 3 garden, 4 wood, 5 meadow, 6 crop, 7 earth), lower 5 bits the distance to paving, walls and water |

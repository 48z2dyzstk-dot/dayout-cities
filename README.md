# dayout-cities

City data packs for the **Dayout** iPhone app. With a city's pack, Dayout computes walking, driving and public transit routes on the iPhone itself and runs private searches, without sending anyone what you search for or where you go.

## What's here

- `catalog.json`: the list of available cities. The app reads it from
  `https://raw.githubusercontent.com/48z2dyzstk-dot/dayout-cities/main/catalog.json`.
  Each city lists its files with their size and SHA-256; the app verifies every file before installing it.
- One folder per city (`mexico-city/`), with:
  - `walk.bin`: walking street network
  - `drive.bin`: driving street network
  - `places.bin`: places and streets for private search
  - `transit.json`: public transit (when the city has open GTFS data)

| City | Files | Size | Transit |
|------|-------|------|---------|
| Mexico City (`mexico-city`) | walk, drive, places, transit | 22.1 MB | yes |

## Adding a city

1. Download the city's `.osm.pbf` extract (https://download.bbbike.org/osm/bbbike/) and, if available, its GTFS feed (https://mobilitydatabase.org).
2. In the app project, run `pip3 install osmium`, then:

   ```
   python3 tools/build_city.py madrid "Madrid" ES ~/Downloads/Madrid.osm.pbf \
       --gtfs ~/Downloads/madrid-gtfs.zip --tz Europe/Madrid --name "es=Madrid" \
       --base https://raw.githubusercontent.com/48z2dyzstk-dot/dayout-cities/main \
       --output <path to your clone of dayout-cities>
   ```
   To repackage files that were already built, use `--from-files DIR` instead of the `.osm.pbf`.
3. Commit and push the new city folder and `catalog.json`. Each file must stay under 100 MB.

## Data licenses and credits

- Street and place data © OpenStreetMap contributors, available under the Open Database License (ODbL): https://www.openstreetmap.org/copyright. The `.bin` files are derived databases of OpenStreetMap and are distributed under the same license.
- Public transit data comes from each city's open GTFS feed and keeps the license of its source; the credit is recorded in `catalog.json` (`source`) and shown in the app.
  - Mexico City: static GTFS of Mexico City, SEMOVI / Datos Abiertos CDMX (https://datos.cdmx.gob.mx/dataset/gtfs).

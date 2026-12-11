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

| City | Country | Size | Transit |
|------|---------|------|---------|
| Amsterdam (`amsterdam`) | NL | 13.5 MB | yes |
| Antalya (`antalya`) | TR | 7.6 MB | yes |
| Athens (`athens`) | GR | 17.8 MB | yes |
| Bali (`bali`) | ID | 11.8 MB | no |
| Bangkok (`bangkok`) | TH | 50.3 MB | yes |
| Barcelona (`barcelona`) | ES | 15.2 MB | yes |
| Berlin (`berlin`) | DE | 53.4 MB | yes |
| Budapest (`budapest`) | HU | 15.3 MB | yes |
| Buenos Aires (`buenos-aires`) | AR | 11.2 MB | yes |
| Cairo (`cairo`) | EG | 27.1 MB | no |
| Cancún (`cancun`) | MX | 4.6 MB | no |
| Delhi (`delhi`) | IN | 34.1 MB | yes |
| Dubai (`dubai`) | AE | 22.6 MB | yes |
| Dublin (`dublin`) | IE | 17.5 MB | yes |
| Florence (`florence`) | IT | 5.6 MB | yes |
| Ho Chi Minh City (`ho-chi-minh-city`) | VN | 20.7 MB | no |
| Hong Kong (`hong-kong`) | HK | 19.1 MB | yes |
| Istanbul (`istanbul`) | TR | 24.0 MB | no |
| Kuala Lumpur (`kuala-lumpur`) | MY | 46.0 MB | yes |
| Kyoto (`kyoto`) | JP | 12.3 MB | no |
| Las Vegas (`las-vegas`) | US | 29.4 MB | yes |
| Lisbon (`lisbon`) | PT | 17.7 MB | yes |
| London (`london`) | GB | 74.0 MB | yes |
| Los Angeles (`los-angeles`) | US | 59.7 MB | yes |
| Macau (`macau`) | MO | 1.5 MB | no |
| Madrid (`madrid`) | ES | 24.4 MB | yes |
| Mecca (`mecca`) | SA | 3.9 MB | no |
| Medina (`medina`) | SA | 5.1 MB | no |
| Mexico City (`mexico-city`) | MX | 22.1 MB | yes |
| Miami (`miami`) | US | 12.1 MB | yes |
| Milan (`milan`) | IT | 18.1 MB | yes |
| Mumbai (`mumbai`) | IN | 8.0 MB | no |
| Munich (`munich`) | DE | 20.4 MB | yes |
| New York (`new-york`) | US | 65.6 MB | yes |
| Orlando (`orlando`) | US | 23.4 MB | yes |
| Osaka (`osaka`) | JP | 32.1 MB | no |
| Paris (`paris`) | FR | 62.7 MB | yes |
| Pattaya (`pattaya`) | TH | 3.6 MB | no |
| Phuket (`phuket`) | TH | 4.4 MB | no |
| Prague (`prague`) | CZ | 19.2 MB | yes |
| Rio de Janeiro (`rio-de-janeiro`) | BR | 15.7 MB | yes |
| Rome (`rome`) | IT | 18.6 MB | yes |
| San Francisco (`san-francisco`) | US | 10.2 MB | yes |
| Seoul (`seoul`) | KR | 34.2 MB | no |
| Singapore (`singapore`) | SG | 20.1 MB | yes |
| Sydney (`sydney`) | AU | 28.8 MB | yes |
| Taipei (`taipei`) | TW | 25.9 MB | no |
| Tokyo (`tokyo`) | JP | 41.6 MB | yes |
| Toronto (`toronto`) | CA | 32.5 MB | yes |
| Venice (`venice`) | IT | 3.0 MB | yes |
| Vienna (`vienna`) | AT | 17.5 MB | yes |

51 cities, 1.19 GB in total; 36 include public transit. Every pack has `walk.bin`, `drive.bin` and `places.bin`; `transit.json` is there when the city publishes open GTFS data that can be redistributed.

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
- Public transit data comes from each city's open GTFS feed and keeps the license of its source; the credit is recorded in `catalog.json` (`source`) and shown in the app. Timetables are summarized as the lines, stops and frequencies of a typical weekday, Saturday and Sunday, so they are a guide, not a live schedule. Feeds marked "unofficial" or "community" are republished by third parties from the operator's open data.
  - Amsterdam: OVapi / NDOV Loket (CC0).
  - Antalya: KentKart Antalya, community GTFS by Egezenn (CC0).
  - Athens: OASA, Athens Urban Transport Organization (data.gov.gr).
  - Bangkok: OTP Thailand, Namtang (CC BY 4.0).
  - Barcelona: TMB, AMB, FGC, TRAM, Renfe Rodalies.
  - Berlin: VBB Verkehrsverbund Berlin-Brandenburg (CC BY 4.0).
  - Budapest: BKK Budapesti Közlekedési Központ.
  - Buenos Aires: Buenos Aires Data: Subte, Colectivos, Trenes Argentinos.
  - Delhi: Delhi Metro, Delhi buses and NCRTC via Open Transit Data Delhi.
  - Dubai: RTA Dubai (Dubai Pulse open data).
  - Dublin: Transport for Ireland / NTA (CC BY 4.0).
  - Florence: Autolinee Toscane (via BusOne).
  - Hong Kong: Transport Department, Hong Kong SAR (DATA.GOV.HK).
  - Kuala Lumpur: Prasarana and KTMB via data.gov.my (CC BY 4.0).
  - Las Vegas: RTC Southern Nevada.
  - Lisbon: Carris, Metropolitano de Lisboa, Carris Metropolitana, CP, Transtejo, Fertagus.
  - London: Bus Open Data Service, UK Department for Transport (OGL v3.0).
  - Los Angeles: LA Metro, LADOT, Big Blue Bus, Metrolink, OCTA.
  - Madrid: CRTM: Metro de Madrid, EMT, Metro Ligero, Cercanías.
  - Mexico City: static GTFS of Mexico City, SEMOVI / Datos Abiertos CDMX (https://datos.cdmx.gob.mx/dataset/gtfs).
  - Miami: Miami-Dade Transit, City of Miami Beach, Tri-Rail, Brightline.
  - Milan: ATM / Comune di Milano (CC BY 4.0), Trenord.
  - Munich: MVG, MVV München.
  - New York: MTA, PATH, NYC Ferry, Staten Island Ferry.
  - Orlando: LYNX, SunRail.
  - Paris: Île-de-France Mobilités (ODbL).
  - Prague: PID, Prague Integrated Transport (CC BY 4.0).
  - Rio de Janeiro: Secretaria Municipal de Transportes do Rio de Janeiro (dados.mobilidade.rio).
  - Rome: Roma Servizi per la Mobilità (CC BY 3.0 IT).
  - San Francisco: SFMTA Muni, BART, Caltrain, Golden Gate Transit, SF Bay Ferry.
  - Singapore: Unofficial Singapore GTFS by Vorld, from LTA DataMall data.
  - Sydney: Transport for NSW (CC BY 4.0).
  - Tokyo: Tokyo Metropolitan Bureau of Transportation, Toei (CC BY 4.0).
  - Toronto: TTC (Open Government Licence – Toronto), GO Transit, UP Express.
  - Venice: ACTV / AVM Venezia, Alilaguna.
  - Vienna: Wiener Linien (CC BY 4.0).
- Cities without transit have no open GTFS feed whose license allows redistribution (or none at all).
- In cities that do not use the Latin alphabet, places and streets carry the English name next to the local one when OpenStreetMap has both, so search works in either.

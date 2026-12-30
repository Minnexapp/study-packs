# Minnex Study Packs

This repository hosts verified offline map, historical atlas, and corpus packs for local execution in Minnex Study.

Minnex Study verifies every downloaded file against the pinned byte size and SHA-256 digest in its resource catalog before activation.

## Published Map & Historical Atlas Packs

| Pack | Release Tag | Asset | Bytes | SHA-256 | License |
| --- | --- | --- | ---: | --- | --- |
| World terrain relief (Default, z0–z6) | map-packs-2026-12-29 | world-terrain-relief-z6.pmtiles | 277936243 | 631b148e56f27c77086ad38d2d49397033004a2a56a7c01206a9776bf51e7ea0 | CC-BY-4.0 / Copernicus |
| World terrain relief — Compact (Low, z0–z5) | map-packs-2026-12-29 | world-terrain-relief-z5.pmtiles | 81600627 | d854bd7e6811b65aff2041728b0a8cccb1ea7ebc53d64b546816b94088124332 | CC-BY-4.0 / Copernicus |
| OpenHistoricalMap (offline, Tier 2, z0–z9) | map-packs-2026-12-29 | ohm-offline.pmtiles | 428671212 | d9f28e5530a3c10decadf7d3f2f678d5b0b12b7051ecfa9b1c43cb93f19f6078 | CC0-1.0 |
| OpenHistoricalMap borders (offline, Tier 1) | map-packs-2026-12-29 | ohm-boundaries.sqlite | 189267968 | 8a412cc19a49c15745417979bb3b9868834aad7c04e77430ff997dbccd74be26 | CC0-1.0 |

## Upstream Attribution and Notices

- **World terrain relief (`world-terrain-relief-z6.pmtiles` and `world-terrain-relief-z5.pmtiles`)**: Global Terrarium WebP elevation PMTiles v3 archives (zooms 0–6 with 3,534 land tiles and zooms 0–5 with 1,037 land tiles; open-ocean tiles synthesized cleanly at sea level) extracted from Mapterhorn (`https://download.mapterhorn.com/planet.pmtiles`, 29 December 2026). © Mapterhorn; contains Copernicus DEM GLO-30 data (DLR e.V. 2010–2014, Airbus Defence and Space GmbH 2014–2018, provided under the COPERNICUS full, free and open license by the European Union and ESA) and 151 open national elevation datasets documented in `ATTRIBUTION/mapterhorn-attribution.json` and at `https://mapterhorn.com/attribution/` (`LICENSES/CC-BY-4.0.txt`).
- **OpenHistoricalMap (`ohm-offline.pmtiles` and `ohm-boundaries.sqlite`)**: Global PMTiles v3 MVT vector archive (zooms 0–9, 100,578 tiles, 3.3 million historical features across 10 layers with `start_decdate` and `end_decdate` filtering) and country-level dated boundaries SQLite index built from the 28 December 2026 OpenHistoricalMap planet (`https://planet.openhistoricalmap.org/`). OpenHistoricalMap data is dedicated to the public domain under CC0 1.0 (`LICENSES/CC0-1.0.txt`); feature-level attribution tags are preserved inside the tiles and database where present. Attribution: OpenHistoricalMap contributors (`https://www.openhistoricalmap.org/`).

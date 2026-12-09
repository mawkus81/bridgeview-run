# Bridgeview Run: Surrey BC open-world prototype
Deliverable: surrey-open-world.html (single offline file; open it in any modern browser, desktop or phone).
Rebuild: python3 tools/preprocess.py && node tools/build.mjs. Test: node tools/test.mjs desktop|phone, tools/shots.mjs, tools/walk.mjs.
Area: Bridgeview, Surrey. Bbox 49.1990–49.2160 N, -122.8935 to -122.8635 W (about 2.2 x 1.9 km).
Data:
- OpenStreetMap (ODbL), via Overpass (maps.mail.ru mirror), Dec 7 2026: roads, names, rail/SkyTrain, river, parks, POIs, extra buildings. "Map data © OpenStreetMap contributors (ODbL)"
- City of Surrey Open Data (Open Government License – Surrey): Building Footprints (with LiDAR BUILDING_HEIGHT and GROUND_ELEVATION), Contours 5m. "Contains information licensed under the Open Government License – City of Surrey"
Everything else (code, art, characters, sound, business names) is original.
- Characters (pass 4): procedural skinned humans in src/people.js, original code; no external models or textures.
- Pass 5 (streetscape): all art procedural; Google Maps/Street View not used as assets (no imagery copied).

## Pass 6 — Street View–tuned neighbourhoods
Street View screenshots of Bridgeview were used only as visual reference; the game contains no Google imagery or data. Changes: lighter worn asphalt with softer cracks, solid double-yellow centre lines, curbless local streets with a sidewalk on one side only (behind a grass boulevard), muted grass colour, low-pitch grey/brown roofs, toned-down siding colours, fewer Surrey specials, tall dark cedar hedges, white picket fences, cars parked on gravel shoulders, cobra-head streetlight arms on the wood poles, smaller industrial yards (low metal-gable sheds, chain-link or dark privacy fences, racking and pallets, vans), dark green standing-seam canopies with signs over beige-stucco plazas, yellow parking stall lines.

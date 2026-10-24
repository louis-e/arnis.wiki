# Element Processors

Element processors turn OpenStreetMap elements into blocks. Each one lives in `src/element_processing/` and handles a group of tags: `buildings.rs` builds buildings, `highways.rs` builds roads and so on. This page explains how an element finds its processor and what each processor does.

The ground around and below everything (terrain, land cover, trees in forests, water from satellite data) isn't built by processors, see [Ground Generation](Ground-Generation) for that.

## How elements reach their processor

`process_element` in `src/data_processing.rs` looks at the tags of each element and hands it to **the first processor that matches**. For ways the order is roughly:

1. piers, funfair rides, petrol station canopies
2. buildings and building parts (or just their outline in blueprint mode)
3. aerial lifts, jet bridges
4. `highway=*`
5. petrol stations, `landuse=*`, `natural=*`, `amenity=*`, `leisure=*`, `barrier=*`
6. `waterway=*`, `railway=*`, roller coasters, `aeroway=*`, sidings
7. pyramids, `man_made=*`, `power=*`, `place=*`

So a way tagged `building=yes` and `amenity=school` is built by the buildings processor, and the amenity tag only matters for things like interiors and signage. Nodes and relations have their own, shorter lists. Relations are only processed as areas: buildings, water, natural areas, land use, parks and a few `man_made` areas like piers.

### Order

Before processing, all elements are sorted (`osm_parser::sort_by_priority`): entrances first, then buildings, highways, waterways, water, barriers and everything else. Masts, antennas and chimneys come after that, because they stand on the roof they're mapped on and need the building to be there first. Land use goes last of all, so broad areas like meadows or farmland only fill in around the more specific things inside them. A parking lot keeps its outline instead of the meadow around it painting over it. The CLI and the GUI use the same order.

Since a block is normally only placed where nothing is yet (see [WorldEditor](WorldEditor-System#who-wins-when-two-things-want-the-same-block)), the order decides who wins. On top of that, the ground-filling areas (land use, natural areas, parks and other leisure areas, squares) swap places among themselves so the smallest goes first. That way a small lawn inside a big square keeps its grass instead of being paved over.

### Shared lookups

A lot of processors need to know about other elements: a bench faces the nearest road, a tree must not grow inside a building, a bridge needs to know how high to go over the river below. Searching through all elements for that would be slow, so `data_processing.rs` builds shared lookups once before anything is placed, e.g.:

- the **road mask** (every block covered by a road) and the **building footprints**, as bitmaps with one bit per block column
- the **flood fill cache**, which fills each area polygon once on first use and frees it after its last reader
- bridge groups and their deck heights, tunnel portals, rail joins, highway connectivity, junction road markings
- indexes for petrol stations, building uses (for interiors), traffic signals, the car and train networks

The processors only read these, which is what allows the tiles to run in parallel. Every random choice is seeded from the element ID or the world coordinates (`deterministic_rng.rs`), so an element that's built by two neighbouring tiles comes out the same in both.

## Buildings

`buildings.rs` is by far the largest processor. In short:

- **Height** comes from `height`, `building:levels`, `min_height`, `building:min_level`, `roof:height` and `roof:levels`. Without any of them, the height is guessed from the building type and footprint. Overture Maps can fill in heights for buildings that have none (see [Data Sources](Data-Sources#overture-maps)).
- **Building parts** (`building:part`, the Simple 3D Buildings scheme) are supported. If the parts cover the outline, the outline itself isn't built. Parts of one building share their style.
- **Roofs**: `roof:shape` supports gabled, hipped, half-hipped, mansard, gambrel, skillion, pyramidal, dome, cone, onion, round and flat, and `roof:material`, `roof:colour`, `roof:direction` and `roof:angle` are read. Without a tag, the roof is picked from the building type, the region and the age of the building: pitched roofs on European houses and older town buildings, flat roofs on big modern blocks and towers, and so on. Flat roofs get a membrane and roof plant like water tanks, condensers, vents, skylights or solar panels (`rooftops.rs`).
- **Walls**: `building:material`, `building:facade:material` and `building:colour` decide the wall block when they're mapped. Otherwise the material comes from about 20 regional building traditions, the climate and the era (from `start_date` and heritage tags). Neighbouring buildings in the same district share a palette, so streets look consistent.
- **Facades**: each wall is classified as street side, back side, party wall or open (`building_facade.rs`). Windows follow one of several patterns, and street facades get details like window frames, balconies, cornices, quoins, shopfronts and awnings. Entrances come from mapped `entrance` nodes on the outline, or a door is placed on the street side.
- **Categories**: houses, apartments, offices, warehouses, schools, churches, hospitals, several kinds of skyscrapers and more each have their own style preset.
- **Special cases**: ruins and abandoned buildings, buildings under construction as a concrete frame with scaffolding (`building_construction.rs`), multi-storey car parks with ramps and parked cars (`parking_garage.rs`), roofs without walls (`building=roof`), shelters, bridge supports, pyramids, silos and tanks. Underground buildings are skipped.
- **Interiors** (`--interior`, `subprocessor/interior/`): rooms are furnished by what the building is used for, read from `amenity`, `shop`, `tourism`, `office`, `craft`, `healthcare`, the building type, shops and POIs mapped inside the building and the area around it. A building can have shops on the ground floor and flats above. Homes use hand-drawn floor plans. Loot chests (`buildings_loot.rs`) only appear with interiors.

If you're looking for a feature in `buildings.rs`, search for the function names in the list above, the file is well over 10,000 lines.

## Roads, traffic and bridges

- **`highways.rs`**: road width comes from `width`, or from `lanes` (3.5 m per lane), or from the road type. The surface comes from `surface`. Without it, roads get an asphalt mix, footways grey concrete, paths dirt and cycleways red. Roads get lane markings (yellow centre lines in North America), tunnels are dug out, `layer` raises roads onto overpasses with pillars, `tunnel=building_passage` cuts a passage through the building, and `lit=yes` and `highway=street_lamp` add lamps. A road under construction is a bare earth bed without paint or lamps, as wide as the road it's going to be, and proposed roads aren't built at all. Runways, taxiways and helipads (`aeroway=*`) are here too. Aprons and other airport areas are filled, unpaved ones with their own ground and without paint, and the airport boundary itself draws nothing.
- **`road_markings.rs`**: junction-aware paint, worked out once for the whole area: lane lines stop at crossings, stop and give way lines, zebra crossings. A crossing way without tags of its own goes by its nodes where it meets a road: one painted node is enough, and it's only left bare when all of them say unmarked.
- **`bridges.rs`** and friends: every `bridge=*` way. Bridges that belong together (both carriageways, a road and the path next to it) are grouped and get one deck. They keep the clearance the thing below needs (more over railways with catenary than over a stream). The style comes from `bridge:structure` or `bridge=*`: beam, arch, truss, suspension, cable-stayed, covered or boardwalk (`bridge_styles.rs`). Long beam bridges are built from bundled deck segments (`bridge_modules.rs`), and suspension bridges whose towers are mapped as building parts hang from the real towers (`bridge_towers.rs`).
- **`barriers.rs`**: walls, fences (by `fence_type`), hedges, bollards, guard rails and more, with gates and openings where they're mapped as nodes on the barrier. Barriers that run along a road are moved off the road surface.
- **`traffic_lights.rs`**: with `--traffic-lights`, signal heads made of block displays that the data pack switches. Without it, traffic signals are simple static poles.
- **`cars.rs`**: with `--moving-vehicles`, the lane network the moving cars drive on. See [Gameplay Extras](Gameplay-Extras).
- **`fuel_stations.rs`**: petrol stations with a canopy in the brand's colours (about 60 brands are recognised), pump islands and a kiosk. A mapped canopy (`building=roof`) is linked to its station, and a station without one gets one.

## Railways and lifts

- **`railways.rs`** and **`rail_track.rs`**: tracks for rail, light rail, subway, tram, narrow gauge, monorail, funicular and more, laid with real Minecraft rails on a gravel bed. Minecraft rails can only climb on straight track, one block at a time, so the height profile follows those rules. Subways are in tunnels by default. Electrified main lines get catenary masts. Rail bridges use the same styles as road bridges. Roller coasters are here too. Stations, platforms and signals aren't built.
- **`trains.rs`** and **`train_bodies.rs`**: with `--moving-vehicles`, the routes, stops and timetables for trains, S-Bahns, metros and trams, and what their carriages look like.
- **`aerialways.rs`**: cable cars, gondolas, chair lifts, T-bars, rope tows, zip lines and more, with pylons, terminals, ropes and the chairs or cabins on them. They don't move.

## Water

- **`water_areas.rs`**: water relations and `waterway=dock|riverbank` areas, with islands in holes. Each lake gets one water level and a real depth. Lakes mapped as simple ways (`natural=water`) go through `natural.rs`.
- **`waterways.rs`**: rivers, canals, streams, ditches and drains as channels with a width per type (river 8 blocks, canal 6, stream 3 and so on) or from `width`. Culverts and underground waterways are skipped.
- **`waterfront.rs`**: piers on piles (wood or stone by `surface`/`material`, with railings and lanterns), breakwaters, groynes and mooring dolphins.

The sea isn't drawn from `natural=coastline`, it comes from the land cover data.

## Land use, nature and leisure

- **`landuse.rs`**: farmland with crops, forests, meadows, cemeteries with tombstones, construction sites, quarries, military areas, railway land and more. `landuse=residential` and `commercial` paint nothing on purpose, the land cover handles built-up areas. Construction sites get a fence, plots with heaps, materials, cabins and containers, and on bigger sites a crane and excavators (`construction_site.rs`).
- **`natural.rs`**: sand, beaches, bare rock, glaciers, wetlands (with puddles, reeds and moss), scrub, heath and more. Also single trees and tree rows. Values that only name a landform, like `natural=peninsula`, `valley` or `mountain_range`, paint nothing, because such an area takes in towns and fields alike.
- **`tree.rs`** (with `src/trees/`): mapped trees use `genus`, `species`, `leaf_type` and `height` to pick a fitting model. See [Ground Generation](Ground-Generation#trees) for the tree packs.
- **`bush.rs`**: bushes in a few shapes with regional species.
- **`leisure.rs`**: parks, gardens, playgrounds (with playground props), pitches, swimming pools, marinas, ice rinks and more. **`sport_pitches.rs`** paints the lines for soccer, basketball, tennis and other sports.
- **`attractions.rs`**: funfair and theme park rides from `attraction=*`: carousels, chain swings, star flyers, Ferris wheels, drop towers, pirate ships, bumper cars and teacups. A ride mapped as a building would otherwise just be a box.

## Everything else

| Processor | What it builds |
| --- | --- |
| `amenities.rs` | benches facing the road, waste baskets, drinking water, vending machines and ATMs, recycling containers with matching loot, bicycle parking, shelters, fountains, parking lots with bays, lamps and parked cars |
| `street_furniture.rs` | bus shelters, huts, pavilions and picnic tables, covered bicycle parking |
| `man_made.rs` | masts and antennas (also on roofs), chimneys, water towers, silos, storage tanks, wells, lighthouses, cranes, summit crosses |
| `power.rs` | power lines with sag, pylons, poles, wind turbines and solar farms |
| `historic.rs` | memorials (statues, plaques, obelisks, stolpersteine and more), monuments, wayside crosses, pyramids |
| `emergency.rs` | fire hydrants |
| `advertising.rs` | billboards, advertising columns, flags and poster boxes |
| `tourisms.rs` | information boards |
| `doors.rs` | a door at `door`/`entrance` nodes on the ground floor (`buildings.rs` also plans the entrances on its outlines) |
| `blueprint.rs` | building outlines in blueprint mode |
| `signage.rs` | readable signs, see below |

`connected_blocks.rs`, `structure_kit.rs` and `surfaces.rs` are helpers: walls and fences with their connections set, structures laid out along any heading, and `surface=*` to block mapping.

Plenty of tags still don't build anything, e.g. most `tourism=*` values (hotels, museums, viewpoints), most `amenity=*` values on their own, railway stations and platforms, and substations. That's a good place to start if you want to contribute.

## Bundled props

`src/structures/` stamps hand-built Sponge `.schem` models into the world: parked cars, boats on open water, tower cranes and excavators on construction sites, fountains, a lighthouse, wind turbines, playground equipment, tombstones, tractors on fields, helicopters on helipads, jet bridges and planes at airports, and the SpaceX Starship on its launch pad in Starbase. All of them are placed by world coordinates, so they come out the same in every tile. *3D Models & Props* (`--no-3d` to turn off) switches all of them off together with the 3D models.

## 3D models and landmarks

Some objects are better as a real 3D model than built from their OSM outline. `src/models_3d/` runs three pipelines in this order, and the element (plus the buildings inside its footprint) is skipped by the normal processors when a model replaces it:

1. **3DMR**: elements with a `3dmr=*` tag get their model from the [3D Model Repository](https://3dmr.eu).
2. **Wikidata**: elements whose `wikidata=*` ID is in a bundled index of about 150 landmarks with a 3D model, mostly from Wikimedia Commons plus a few curated ones hosted by Arnis (Statue of Liberty, Christ the Redeemer, Big Ben and many more). Only permissively licensed models are used.
3. **Archetypes**: generic models hosted by Arnis, e.g. for big stadiums.

The models (glTF or STL) are voxelized into blocks and sized from a curated height, the OSM `height` or the footprint. Tall landmarks also tell the terrain to leave room at the top of the world.

`src/landmarks.rs` holds a few hand-built schematics for landmarks whose OSM geometry is too rough, matched by Wikidata ID. So far these are in Munich's Olympic Park.

## Signage

`signage.rs` decides which element gets which sign, and `src/decals/` draws them. A sign is an image drawn into a locked map and hung in an invisible item frame, so it's readable in game. That's Java only.

- **Basic**: street name signs at junctions of named streets, speed limit signs and route shields, no entry, stop and give way signs, station, tram and bus stop signs, metro entrances, billboards and advertising posters, information boards (some with a rendered map of the area), memorial plaques and small pictograms on ATMs, hydrants and the like.
- **Full** adds shop and business name plates, house numbers and crossing signs.

The look follows the region of the area: blue street signs in Germany, Austria and Switzerland, green ones in North America with "SPEED LIMIT" plates in the US and "MAXIMUM" plates in Canada, mph in the UK and the US, and so on. A world can hold up to 30,000 sign maps. If an area needs more, house numbers and name plates are dropped first.

## Adding a new processor

1. Check that the tag is used at least 1,000 times (see [Contributing](Contributing-to-the-codebase#adding-new-osm-elements-and-tags)).
2. If it fits an existing processor, add it there. Otherwise create a new file in `src/element_processing/` and add it to `mod.rs`.
3. Add a branch in `process_element` at the right place in the first-match order, and check it doesn't steal elements from an earlier branch.
4. Use ground-relative placement (`set_block`) or `get_ground_level`, so it works on terrain. Use the shared lookups instead of searching other elements. Keep random choices seeded.
5. If it applies to blueprint or terrain-only mode, check `mode_filter.rs`, which decides what each mode keeps.
6. Add the tags to `taginfo.json`.

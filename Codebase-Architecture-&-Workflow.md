# Codebase Architecture & Workflow

This page follows one generation from the click on *Start Generation* to the finished world, and gives an overview of where things live in `src/`. The other technical pages go into the details of each part.

## Overview

```mermaid
flowchart TD
    A["GUI: gui_start_generation<br/>CLI: run_cli"] --> B["Settings (Args) and area"]
    B --> C["OSM data<br/>tile archive, Overpass or file"]
    B --> D["Overture buildings"]
    B --> E["Land cover, canopy height, elevation"]
    B --> F["Mapillary facades (optional)"]
    C --> G["Parse OSM data"]
    G --> H["Add Overture buildings and heights"]
    D --> H
    H --> I["Sort by priority"]
    I --> J["Correct land cover with OSM"]
    E --> J
    J --> K["Mode filter, transformations, rotation"]
    K --> L["Tiles in parallel:<br/>element processors, ground pass, caves, water"]
    F --> L
    L --> M["Merge tiles, style regions, stream to disk"]
    M --> N["3D models, planes, landmarks"]
    N --> O["Save: map item, data packs, resource pack, preview"]
```

The console output follows the same steps: `[1/7] Fetching data`, `[2/7] Parsing data`, `[3/7] Fetching elevation`, `[4/7] Transforming map` and `Processing data`, `[5/7] Generating area`, `[6/7] Generating ground` and `[7/7] Saving world`. Steps 1 and 3 actually run at the same time, and with tiles, 5 and 6 happen inside each tile.

## Where it starts

`main.rs` decides between the two modes: without arguments the GUI starts, with arguments the command line mode (`run_cli`) runs. The GUI is a [Tauri 2](https://tauri.app) app. The frontend is plain HTML, CSS and JavaScript in `src/gui/`, and it talks to Rust through the `gui_*` commands in `gui.rs`. `gui_start_generation` builds the same `Args` struct the command line parses and runs the same pipeline on a worker thread, so both modes behave the same.

`args.rs` holds every setting. `apply_body_defaults` (Moon and Mars, blueprint mode) is shared by the CLI and the GUI, so they agree on what those modes turn off. `validate_args` checks the command line flags, and the GUI checks the scale and terrain height itself, since it builds `Args` directly. Progress is reported through `progress.rs`, which sends events to the GUI. In a CLI build it's replaced by functions that do nothing.

Before anything is downloaded, Arnis checks the area size and the free disk space, creates the world folder (or prepares the [One World](One-World)) and sets the build height for the run.

## 1. Downloading data

The downloads only need the area, so they run in parallel:

- **OSM data** on the main thread: from the Arnis tile archive, from Overpass as a fallback, or from a local file (`retrieve_data.rs`, `osm_tiles.rs`)
- **Overture buildings** on their own thread (`overture/`)
- **Ground data** on their own thread: land cover first, the canopy height alongside it, then the elevation (`ground.rs`, `land_cover/`, `canopy/`, `elevation/`)
- **Mapillary facades** start even earlier, since they take the longest, and are only collected right before the buildings are built (`mapillary/`)

One dependency goes across: the elevation thread waits for the OSM data before it fits the terrain into the build height, because mapped summits and tall 3D landmarks affect that fit. All sources are described on the [Data Sources](Data-Sources) page.

## 2. Parsing

`osm_parser.rs` turns the raw OSM data into `ProcessedNode`, `ProcessedWay` and `ProcessedRelation` elements in block coordinates. The conversion from latitude and longitude goes through the run's projection (see [Coordinate System](Coordinate-System)).

- Duplicates are dropped, and tags Arnis never reads (notes, sources, names in other languages, most address tags) are filtered out to save memory.
- Only tagged nodes inside the area become elements of their own.
- Ways are clipped to the area.
- Only multipolygon and building relations are kept. Members get their role (outer, inner, part). Blank roles are worked out from the geometry. Multipolygon areas made of open ways are assembled into closed rings. Water and building multipolygons keep their members unclipped, since their processors merge the rings themselves. Closed outer ways that carry no tags of their own are removed, so they don't fill the holes back in.
- Building parts: if the parts of a building cover at least half of its outline, the outline itself isn't built. Parts of one building share a style seed, so they match.

## 3. Merging, sorting and filtering

1. Overture heights are applied to OSM buildings that have none, then the Overture footprints that don't overlap an OSM building are added.
2. All elements are sorted by `sort_by_priority`, which decides who wins a contested block (see [Element Processors](Element-Processors#order)).
3. The OSM data corrects the land cover: OSM water becomes water, roads and buildings on the shore become land, bridges stop being land in the middle of rivers.
4. The mode filter (`mode_filter.rs`) drops what the generation mode doesn't want, e.g. buildings and roads in *Terrain only*.
5. Map transformations and the rotation are applied, and the spawn point is converted to block coordinates.

## 4. Generating the world

Everything from here on happens in `generate_world_with_options` in `data_processing.rs`.

**Preparation.** The `WorldEditor` is created for the output format, and the optional parts are set up: the facade photos, the signage registry, the map preview, the Voxy writer, the tree pack and the water depth field. Then the shared lookups are built: road mask, building footprints, flood fill cache, bridge and tunnel maps, highway connectivity, road markings, building uses, signals, the car and train networks and so on. The 3D models, landmarks and planes are found in a prescan, so their elements are skipped by the normal processors.

**Tiles.** For Java worlds of at least three regions, the area is split into tiles of 512 × 512 blocks, one Minecraft region each. Several tiles are generated at the same time, each in its own `WorldEditor` with a 64 block halo. How many run at once depends on your free memory (about 20% of it is budgeted for tiles). Each tile:

1. runs `process_element` for every element that touches it, in priority order (see [Element Processors](Element-Processors))
2. runs the ground pass over its own area (see [Ground Generation](Ground-Generation))
3. carves caves or places ores, and carves the depth of land cover water
4. carves tunnels and seals floating water if the region is about to be written

The finished tiles are merged into the main editor in a fixed order, so the result doesn't depend on which thread was faster. Inside its own bounds a tile's blocks win, in the halo they only fill empty space.

**Streaming to disk.** Once a region's tile and its eight neighbours are merged, nothing can write into it anymore. The world style is applied (winter, ruins), the facade panels in it are hung, and it's written to disk on a background thread and removed from memory. That's why memory use follows the tiles in flight instead of the whole area. 3D models, planes and landmarks are placed as soon as all regions they touch are complete. See [WorldEditor System](WorldEditor-System#streaming-to-disk).

Small areas, Bedrock and Luanti use the sequential path instead: all elements are processed on one editor, then the ground pass runs over the whole area.

**After the tiles.** Railway tunnels are carved through the filled ground, floating water from caves is sealed, the remaining placements go in, and the regions still in memory get their style.

## 5. Saving

- **Java**: the remaining regions are written, followed by `level.dat` with the game mode, time, world type and spawn point, the map item and the sign maps, the facade panels and their resource pack, the data packs (gameplay extras, extended build height), the map preview PNG, the Voxy database and `metadata.json` with the area's coordinates. A One World also records the new area in its manifest.
- **Bedrock**: the LevelDB world is packed into a `.mcworld` file, which the GUI then opens to import it.
- **Luanti**: `map.sqlite`, `world.mt` and `map_meta.txt` are written.

The GUI then shows the world preview on the map.

## Where things live

| Area | Files |
| --- | --- |
| Entry, settings, GUI | `main.rs`, `args.rs`, `gui.rs`, `src/gui/`, `progress.rs`, `telemetry.rs`, `version_check.rs`, `preview_3d.rs` (3D terrain preview) |
| Downloading and parsing | `retrieve_data.rs`, `osm_tiles.rs`, `osm_parser.rs`, `overture/`, `mapillary/`, `net.rs` |
| Terrain and nature | `ground.rs`, `elevation/`, `land_cover/`, `canopy/`, `climate.rs`, `ecoregion.rs`, `geo_grid.rs`, `celestial.rs`, `ground_generation.rs`, `ground_decoration.rs`, `terrain_surface.rs`, `water_depth.rs`, `biome.rs`, `ore_generation.rs`, `caves/`, `trees/` |
| Coordinates | `coordinate_system/`, `projection/`, `map_transformation/`, `clipping.rs`, `one_world.rs` |
| Generation | `data_processing.rs`, `tile.rs`, `deferred_placement.rs`, `floodfill.rs`, `floodfill_cache.rs`, `deterministic_rng.rs`, `mode_filter.rs` |
| Objects | `element_processing/`, `structures/`, `models_3d/`, `landmarks.rs`, `decals/`, `building_facades/`, `datapack/` |
| Writing worlds | `world_editor/`, `block_definitions.rs`, `block_palette.rs`, `bedrock_block_map.rs`, `luanti_block_map.rs`, `world_utils.rs`, `map_item.rs`, `map_renderer.rs`, `map_preview.rs`, `voxy/` |

Bundled assets (tree packs, props, the facade set, data packs, climate grids, fonts and pictograms) are in `assets/` and compiled into the executable, so a release is a single file.

## Useful for debugging

- `--debug` writes the parsed OSM elements to `parsed_osm_data.txt` and the elevation, land cover and canopy grids as PNGs into the working directory.
- `--benchmark` (hidden) prints how long each phase took.
- `ARNIS_STREAM_TO_DISK=0` keeps the whole world in memory instead of streaming regions to disk.
- `RAYON_NUM_THREADS` overrides the number of worker threads (Arnis uses 90% of your cores by default, so your computer stays usable).
- `ARNIS_BLOCK_HASH` prints a hash of every block in the world, handy for checking that a change didn't alter the output.

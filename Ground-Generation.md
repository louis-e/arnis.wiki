# Ground Generation

This page is about everything that isn't an OpenStreetMap object: the terrain height, the land cover that decides what the ground is made of, biomes, trees, plants, water depth and what's underground. Most of it lives in `src/ground.rs`, `src/elevation/`, `src/land_cover/` and `src/ground_generation.rs`.

The rough order in one run:

1. The land cover and elevation are downloaded and processed while the OSM data is still downloading (in parallel).
2. After the OSM data is parsed, OSM corrects the land cover: OSM water becomes water, OSM land becomes land.
3. The OSM elements are built on top of the terrain (buildings, roads, OSM water areas and so on).
4. The ground pass fills in everything else, column by column: surface blocks, rock, snow, water, trees, plants and what's below.
5. Optional caves or ores, then the depth of land cover water is carved.
6. The world style (winter, ruins) is applied to each finished region before it's written.

## Elevation

### Where the heights come from

On Earth the elevation comes from [Mapterhorn](https://mapterhorn.com), which combines the global Copernicus GLO-30 model with high resolution national LiDAR data where it exists. If Mapterhorn fails or returns mostly holes, Arnis falls back to the older AWS Terrain Tiles (about 30 m). *Legacy terrain* (`--aws-only-elevation`) uses AWS only. The Moon and Mars use NASA PDS data. More about the sources is on the [Data Sources](Data-Sources) page.

The elevation grid has one sample per block, so it matches the world exactly. Only for huge areas it gets coarser, at 16384 samples per side at most.

### Cleaning up the raw data

Raw elevation data has errors, and they look terrible in Minecraft where every metre is a block. In this order:

1. **Impossible values** below -500 m or above 9000 m are thrown away. This is a fixed range on purpose: a statistical filter would flatten real islands and single mountains.
2. **Spikes and pits** are repaired with a 5 × 5 median filter. A sample is only replaced if it's far off from its neighbours in absolute terms *and* compared to how rough the surrounding terrain is, so real cliffs stay.
3. **Holes** are filled from their neighbours.
4. **Land cover repair** (when land cover is available):
   - Water patches on steep slopes that are really just shadows in the satellite data are removed.
   - Every lake gets one flat water level. Rivers are levelled along their course and keep flowing downhill. Where water lies at a clearly different level next to a lake (below or above a waterfall or a dam), it's split off and levelled on its own.
   - Built-up areas are smoothed (Gaussian, 30 m), because towns are rarely as bumpy as the elevation data suggests. Natural terrain is **not** smoothed, mountains keep their detail.
   - Land close to the water is pulled down a bit towards the water level, so the shore doesn't end in a step. Real cliffs more than 15 m above the water are left alone.
5. **Summits** from OSM: a 30 m elevation model smears a sharp peak into the slopes around it. Where a `natural=peak` has a surveyed `ele` and the terrain is clearly lower, the summit is lifted back up with a bump that fades into the surrounding terrain.
6. **Room for tall landmarks**: if a tall 3D landmark (from Wikidata) stands in the area, some room is reserved at the top so it still fits under the build height.

### Fitting it into the build height

At scale 1.0 one metre of height is one block, the same as horizontally. In general the vertical blocks per metre are `scale × height multiplier`.

If the area's relief doesn't fit between the base level and the top of the world, it's compressed linearly until it fits exactly. The top 15 blocks are always kept free for buildings and trees. You can see in the log which case happened ("Realistic elevation: ... fits" or "Elevation compressed: ...").

The base is normally the ground level (-62). Two things can move it:

- With the **extended build height** on Java, the base sinks into the lower half of the world, but only as far as the terrain actually needs. A flat town stays at -62, the Alps go deep.
- If the area has larger water bodies from the land cover, the base is raised by a few blocks (up to -56) so the water can be carved deep enough without hitting bedrock.

### Build height

| Format | Normal | With extended build height |
| --- | --- | --- |
| Java | Y -64 to 319 | Y -2032 to 2031 (data pack, 1.21.4+) |
| Bedrock | Y -64 to 319 | Y -64 to 511 (behaviour pack, 1.21.40+) |
| Luanti | Y -64 to 319 | no effect |

Without the extended height a lot of real terrain still fits (the usable range is about -62 to 304), so it's mostly worth it for mountains at a scale of 1.0 or more. One World always uses it, so any place on Earth fits later on.

### Reading the height

`Ground::level(XZPoint)` returns the terrain height at a block, with bilinear interpolation between the grid samples. Processors normally don't call it directly, but go through the [WorldEditor](WorldEditor-System) (`get_ground_level`, or ground-relative `set_block`). There are a few more lookups for the ground pass and the processors:

- `slope()` and `slope_and_gradient()`: how steep the terrain is, corrected for scale and compression so it always reflects the real incline
- `convexity()`: whether a spot is in a hollow or on a ridge
- `water_level()`: the level water should sit at, snapped to the lowest point nearby so lakes don't climb up the banks
- `cover_class()` and `water_distance()`: the land cover class at a block and how far it is from the shore

## Land cover

The land cover comes from [ESA WorldCover 2021](https://esa-worldcover.org), a satellite classification at 10 m resolution with these classes: tree cover, shrubland, grassland, cropland, built-up, bare/sparse vegetation, snow and ice, water, wetland, mangroves and moss/lichen. Arnis adds a beach class itself.

It decides what the ground is made of wherever OSM doesn't say anything: forests get trees, fields become farmland, built-up areas get stone, bare ground gets rock and gravel and so on. It's also what fills in water that OSM doesn't have (or that's outside the downloaded OSM data).

Processing:

- **Shoreline straightening.** Sampled to blocks, a 10 m shoreline is a staircase with 10-block steps. The water outline is traced, simplified against straight lines and drawn back to the block grid, so a straight coast is straight at any angle.
- **Smoothing.** Class borders are smoothed with a weighted vote, so the patchwork looks natural.
- **Beaches.** Bare ground that reaches the water within 50 m becomes beach.
- **OSM water override.** Inside OSM water areas and along rivers and canals, the land cover is forced to water, so OSM decides where the shore is. This is guarded so it can't flood larger pieces of land or water that would sit above the terrain.
- **OSM land override.** The other way round: a half-water 10 m pixel counts as water, which puts promenades, quays and the first row of houses under water. Near the shore, water goes back to land where OSM has a road, rail line or building on it.
- **Bridge repair.** The satellite sees a bridge as built-up land in the middle of the river. Under OSM bridges, built-up cells are given back to the classes around them, water first.
- **Naturalize** (only in *Terrain only* and *Blueprint* mode): towns and fields turn into the natural cover around them, and bridges and piers turn back into the water they cross.

## Climate and ecoregions

Two bundled world grids add regional character:

- **Köppen climate** (sampled once at the centre of the area): hot deserts get sand and sandstone, boreal forests podzol and coarse dirt, tundra moss and gravel, ice caps snow and packed ice. Temperate areas keep the normal look. The climate also sets biomes and how dense the undergrowth is.
- **RESOLVE Ecoregions 2017**: picks the biome, which plants grow (prairie, maquis, savanna and so on), which tree species are used, whether palms belong there and that cacti only grow in the Americas.

## The ground pass

`ground_generation.rs` runs after all OSM elements are placed, chunk by chunk and column by column. Since it only places blocks where nothing is yet, everything OSM put there wins. For each column:

- **Water**: land cover water is placed at its water level, with sand and sandstone below.
- **Steep terrain** gets rock instead of grass, from about 27 degrees. Very steep faces show layered rock (andesite, stone, tuff, deepslate and so on), and below cliffs there are fans of gravel and loose rock (talus).
- **The surface** comes from the climate and the land cover class: grass, farmland, stone bricks in built-up areas, rock and coarse dirt on bare ground, sand on beaches, mud in wetlands.
- **Shore sand** on flat ground next to water.
- **Snow** above the snow line, which depends on latitude (about 4500 m at the equator, 3000 m in the Alps, 0 at the poles). It isn't a hard line: shady, flat and hollow spots keep more snow than steep, sunny ridges, and there's a band from a few layers of snow to full cover.
- **Below the surface**: a few blocks of dirt or rock, down to the lowest neighbour, so cliffs never show holes.
- **Trees** where the canopy height map has them (see below), or in tree cover areas.
- **Plants** by class: tall grass and ferns in forests, crops on farmland, grass on meadows, dead bushes on bare ground and so on.
- **Bedrock** at the bottom of the world.

After that, `ground_decoration.rs` scatters plant patches the way Minecraft decorates its own terrain: a few origins per chunk, each picks a feature from its habitat (flowers, mushrooms, sugar cane, berries, lily pads and so on) and spreads it in a patch that's dense in the middle.

### Water depth

All water gets its depth from `water_depth.rs`, OSM water too, because the OSM water override (see above) puts it into the land cover first. The depth follows the distance from the shore, up to 6 blocks for wide water, with a sandy shallow zone, a bed of gravel, clay and sand, small dunes, and seagrass and kelp in deeper water. OSM water areas are dug out by their [element processor](Element-Processors), which also sets the water level, and a last pass carves the water that only comes from the land cover.

### Biomes

For Java, each chunk gets biomes in 4 × 4 cells from the land cover, climate, ecoregion and height: mountain biomes near and above the snow line, then the ecoregion, then the land cover class. Rivers and oceans are told apart by their distance from the shore. With *Winter* every biome turns into its snowy version.

## Trees

By default trees come from bundled tree packs: more than 3,500 hand-built tree models (Sponge `.schem` files) grouped by region, e.g. Europe, eastern and western North America, South America, Africa, Asia and Australia. The pack is picked from the ecoregion of the area. In mountains, lowland species turn into conifers more than 450 m above the lowest point of the area.

- **Real Tree Cover** (`--canopy-height`, on by default) uses the Meta/WRI global canopy height map. It decides where trees stand, and the tree that's picked is about as tall as the measured canopy. A `height` tag in OSM always wins.
- **Max Tree Size** limits the height of the models. A tree that's too big is swapped for a smaller species from the same region.
- **Legacy Trees** (`--legacy-trees`) uses the old procedural trees.
- Below scale 0.35 trees become small blobs, since a real tree would be out of proportion.

Single trees mapped in OSM (`natural=tree`, tree rows) are placed where they're mapped.

## Underground

Without *Fill Ground* the world is only filled a few blocks below the surface, and below that it's empty down to the bedrock.

- **Fill Ground** (`--fillground`) fills every column with stone down to the bedrock, with ore veins (coal, iron, lapis, gold, redstone, diamond) for survival mining.
- **Caves** (`--caves`) is a from-scratch Rust port of Minecraft 1.21.8 cave generation. The noise math is bit-identical to vanilla (checked against Java), but it's carved into Arnis' terrain instead of Minecraft's. It brings cheese, spaghetti and noodle caves, tunnels and ravines, pool caves and underground rivers, a lava sea at the bottom, vanilla ores and eight decoration themes (lush, dripstone, deep dark, mushroom, ice, amethyst, volcanic and coral), plus glow lichen and geodes. With a cave asset pack, curated formations like ice spikes and dripstone columns are stamped in as well. Caves keep a few blocks of rock below the surface and need rock to carve into, so at the default ground level they only appear under terrain that's higher than the lowest point of the area.

`--cave-zone-map` renders where each cave theme ends up as two PNGs without generating a world, which is handy for tuning `--cave-biomes`.

## Moon and Mars

The Moon and Mars use NASA's elevation archives (LRO LOLA and MGS MOLA) at a fixed scale: one block is 200 m on the Moon and 500 m on Mars. At 1:1 height, craters would be faint dents, so the relief is exaggerated 4 times. There's no land cover, no trees and no OSM data. The Moon is grey regolith with gravel and andesite, Mars is red and orange terracotta with banded cliffs and white polar caps.

## Debugging

With `--debug`, Arnis writes the processed grids as images into the working directory: `elevation_debug.png`, `landcover_debug.png`, `canopy_debug.png`, and the land cover after the OSM water override and after the bridge repair. The log also says how many bad elevation samples were filtered and repaired, and whether the relief was compressed.

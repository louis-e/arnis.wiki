# WorldEditor System

The `WorldEditor` (`src/world_editor/`) sits between the element processors and the world files. Processors tell it where to put which block, it keeps everything in memory in a compact form and writes it out as a Java, Bedrock or Luanti world at the end (or region by region while generating, see [streaming](#streaming-to-disk)).

```
src/world_editor/
├── mod.rs      WorldEditor itself: the API processors use
├── common.rs   in-memory world storage (regions, chunks, sections)
├── java.rs     Java Edition Anvil writer (.mca region files)
├── bedrock.rs  Bedrock Edition writer (.mcworld)
├── luanti.rs   Luanti writer (map.sqlite)
└── style.rs    winter and post-apocalyptic styles, applied per region before writing
```

## Placing blocks

All coordinates are world block coordinates. X runs east and Z runs south, like in Minecraft. For Y there are two kinds of functions:

- **Ground-relative**: `y` is an offset from the terrain surface at that column. `set_block(STONE, x, 1, z, ...)` puts stone one block above the ground, wherever the ground is. This is what most processors use, so they work on real terrain without thinking about it.
- **Absolute**: `absolute_y` is a real Minecraft Y level. Used when something has to be level across uneven ground, like a building floor, a bridge deck or a road that is cut into a slope.

The most used functions:

```rust
// ground-relative
pub fn set_block(&mut self, block: Block, x: i32, y: i32, z: i32,
                 override_whitelist: Option<&[Block]>, override_blacklist: Option<&[Block]>)
pub fn check_for_block(&self, x: i32, y: i32, z: i32, whitelist: Option<&[Block]>) -> bool
pub fn block_at(&self, x: i32, y: i32, z: i32) -> bool

// absolute
pub fn set_block_absolute(&mut self, block: Block, x: i32, absolute_y: i32, z: i32,
                          override_whitelist: Option<&[Block]>, override_blacklist: Option<&[Block]>)
pub fn set_block_with_properties_absolute(&mut self, block: BlockWithProperties, x: i32, absolute_y: i32, z: i32,
                                          override_whitelist: Option<&[Block]>, override_blacklist: Option<&[Block]>)
pub fn fill_blocks_absolute(&mut self, block: Block, x1: i32, y1: i32, z1: i32, x2: i32, y2: i32, z2: i32,
                            override_whitelist: Option<&[Block]>, override_blacklist: Option<&[Block]>)
pub fn fill_column_absolute(...)
pub fn get_block_absolute(&self, x: i32, absolute_y: i32, z: i32) -> Option<Block>
pub fn check_for_block_absolute(...) -> bool

// terrain
pub fn get_ground_level(&self, x: i32, z: i32) -> i32
pub fn get_absolute_y(&self, x: i32, y_offset: i32, z: i32) -> i32
pub fn terrain_level(&self, x: i32, z: i32) -> Option<i32>
```

### Who wins when two things want the same block

By default a block is **only placed where there is nothing yet**. The first element to claim a block keeps it. That's why the processing order matters so much (see [Element Processors](Element-Processors#order)), and why e.g. smaller land use areas are processed before larger ones that surround them.

The two optional lists change that for a single call:

- `override_whitelist`: an occupied block is replaced if it's in this list.
- `override_blacklist`: an occupied block is replaced unless it's in this list.
- Both `None`: occupied blocks are never replaced.

Empty cells are always written.

### Ground level and roads

`get_ground_level` normally reads the terrain from the [Ground](Ground-Generation). There's one exception: roads that flatten their cross-section register the Y they picked with `register_road_surface_y`. The ground pass then builds the terrain up or cuts it down to that level, so a road on a slope gets a natural embankment instead of floating in the air with a cliff on one side.

### More than blocks

The editor also handles everything that isn't a plain block:

- **Block entities**: signs (`set_sign`, `place_wall_sign`), chests and barrels with loot (`set_chest_with_items_absolute`), banners, beds.
- **Entities**: `add_entity`, plus item displays and block displays (`add_item_display`, `add_block_display`) for the photo facades, signal heads, moving vehicles and thin details like cables. Java only.
- **Map decals**: readable signs are images drawn into locked filled maps and hung in invisible item frames (`place_map_decal_ex`, `place_decal_panel`). Java only.
- **Fluid ticks**: `schedule_fluid_tick` so water and lava placed in the air actually flow.

The editor also carries a lot of shared, read-only context that the processors look up while they build: the tree pack, land cover class and ecoregion per column, the sealed surface mask (roads, pitches, parking, where no plants should grow), the canopy height, the signage context and so on.

## How the world is stored in memory

The storage mirrors Minecraft's own structure:

```
WorldToModify       regions by (region_x, region_z)
└── RegionToModify  32 × 32 chunks, in a fixed grid
    └── ChunkToModify   one column of sections, indexed by section Y
        └── SectionToModify  16 × 16 × 16 blocks
```

A `Block` is just a `u16` ID. The roughly 500 block types are defined in `block_definitions.rs`, together with their Java names and default properties. Blocks that need properties (stairs facing, slab type, leaves persistence and so on) are stored as `BlockWithProperties`, and identical property sets share one allocation.

Each section picks the cheapest storage for what's in it:

| Storage | When |
| --- | --- |
| `Uniform` | every block in the section is the same, usually air |
| `Dense` | mixed blocks whose IDs fit into one byte |
| `Paletted` | mixed blocks with a small per-section palette and one-byte indices |
| `Direct` | the rare section with more than 256 different blocks |

Sections that are never touched don't exist at all, so empty sky and untouched underground cost nothing.

## World formats

The format is chosen once with `WorldFormat::JavaAnvil`, `BedrockMcWorld` or `LuantiWorld`. Everything above the writer is the same for all three.

### Java Edition

`java.rs` writes Anvil region files (`region/r.X.Z.mca`) with [fastanvil](https://github.com/owengage/fastnbt) and [fastnbt](https://github.com/owengage/fastnbt). Chunks are written in the 1.21.1 format and the bundled `level.dat` is a 1.21.4 one, so 1.21.4 is the oldest version an Arnis world opens in. Newer versions upgrade the chunks when they load them, and the writer also understands the layout Minecraft 26.1 and later use (dimensions under `dimensions/`, the player in its own file), which matters when [One World](One-World) adds to a world that was already opened in a newer version.

Around the area, a *void* world leaves every chunk outside unwritten, while a *flat* world starts each region from a flat grass template. Biomes are set per chunk from the land cover and climate.

Optional extras written next to the regions:

- the extended build height data pack (`--disable-height-limit`, from `assets/minecraft/datapack_tall`)
- the gameplay extras data pack (`arnis_extras`, see [Gameplay Extras](Gameplay-Extras))
- a resource pack with the facade photos
- the locked map item in the player's inventory (the same map also hangs in a frame next to the spawn) and the map files behind it
- the [Voxy](https://github.com/MCRcortex/voxy) LOD database (`src/voxy/`), built from the same chunk sections while the regions are written
- baked chunk lighting (`--bake-lighting`)

### Bedrock Edition

`bedrock.rs` writes a LevelDB world (with [rusty-leveldb](https://github.com/dermesser/leveldb-rs) and parts of [bedrock-rs](https://github.com/bedrock-crustaceans/bedrock-rs)) and packs it into a `.mcworld` file, which Minecraft imports when you open it. Block names and states are translated in `bedrock_block_map.rs`. The world requires Bedrock 1.21.0, or 1.21.40 with the extended build height (which uses the behaviour pack in `assets/minecraft/bp_tall`).

### Luanti

`luanti.rs` writes a `map.sqlite` with mapblocks (16 × 16 × 16 nodes, format version 29 with zstd compression) plus `world.mt` and `map_meta.txt`. Blocks are mapped to the [Mineclonia](https://content.luanti.org/packages/ryvnf/mineclonia/) game in `luanti_block_map.rs`, which is based on [MC2MT](https://github.com/rollerozxa/MC2MT). Luanti support is still experimental.

## Tiles and merging

Large Java areas aren't built in one editor. The area is split into tiles of 512 × 512 blocks (one Minecraft region each), and every tile gets its own `WorldEditor` with a 64 block halo around it, so a building whose centre is in the tile can still be built completely even if it sticks out a bit. After a tile is done, its blocks are merged into the main editor:

- inside the tile's own bounds, the tile's blocks always win
- in the halo, they're only written where the target is still air

Bedrock and Luanti use the sequential path for now. The details are on the [Codebase Architecture & Workflow](Codebase-Architecture-&-Workflow#4-generating-the-world) page.

## Streaming to disk

Holding a whole city in memory doesn't scale, so finished regions are written as early as possible. A region is flushed once its own tile and its eight neighbours are merged, since nothing can write into it after that. The world style (winter, ruins) is applied to it, it's saved, fed to the map preview and the Voxy builder, and then evicted from memory. Writes to an evicted region are dropped, so nothing can bring it back half empty.

Regions that a later step still needs stay in memory until that step is done, e.g. a region a 3D model is placed into after the tile loop, or the region with the spawn point (for the map item). Setting the environment variable `ARNIS_STREAM_TO_DISK=0` keeps the whole world in memory instead, which is mostly useful for debugging.

## World styles

`style.rs` applies *winter* and *post-apocalyptic* to each finished region just before it's written. Because they work on the final blocks, they reach everything that was placed before: trees, roofs, landmarks and 3D models. Winter puts snow on everything snow can rest on and freezes water from the shores. Post-apocalyptic breaks buildings open from the footprints it gets, throws rubble into the streets, lets moss and vines climb the walls and turns the lights off.

## Bounds

The editor ignores every write outside the area's bounding box. The vertical limits are process-wide and set once per run with `set_world_bounds`: Y -64 to 319 for a normal Java world, and much more with the extended build height. See [Ground Generation](Ground-Generation#build-height) for how the terrain is fitted into that range.

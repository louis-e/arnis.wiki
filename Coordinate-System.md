# Coordinate System

Arnis works with two kinds of coordinates: geographic ones (latitude and longitude) for everything that comes from the map data, and block coordinates (X and Z) for everything in the Minecraft world. This page explains both, how one is turned into the other, and what rotation and One World change about that.

## Directions

Arnis follows Minecraft's conventions:

- **X** increases towards the **east**
- **Z** increases towards the **south**, so north is negative Z
- **Y** is the height

## The types

```
src/coordinate_system/
├── geographic/
│   ├── llpoint.rs       LLPoint: a latitude/longitude pair
│   └── llbbox.rs        LLBBox: a geographic bounding box
├── cartesian/
│   ├── xzpoint.rs       XZPoint: a block position (i32 x, z)
│   ├── xzvector.rs      XZVector: a displacement (i32 dx, dz)
│   └── xzbbox/          XZBBox: a block bounding box
└── transformation.rs    CoordTransformer: LLPoint to XZPoint
src/projection/          the Web Mercator projection
src/map_transformation/  operations on the finished XZ data (translate, rotate)
```

**`LLPoint`** and **`LLBBox`** are validated on creation, so an invalid latitude, a NaN or a box with min and max swapped can't get any further. `LLBBox::from_str` parses the `min_lat,min_lng,max_lat,max_lng` format of `--bbox` (spaces work as separators too). `area_km2()` gives the rough size of the area, which is used for the size warnings.

**`XZPoint`** and **`XZVector`** are small `i32` pairs with the usual arithmetic: point plus vector gives a point, point minus point gives a vector.

**`XZBBox`** is an enum with a single variant for now, `XZBBox::Rect(XZBBoxRect)`, so other shapes could be added later. The useful parts are `contains(&XZPoint)`, `min_x()`, `max_x()`, `min_z()` and `max_z()`, and moving it with `+`/`-` and an `XZVector`. It's created with `rect_from_xz_lengths` (a box starting at 0,0) or `rect_from_min_max`.

## From latitude and longitude to blocks

`CoordTransformer` in `transformation.rs` does the conversion. There are two modes, picked with `--projection`.

### Local (default)

The north-west corner of the area is placed at block 0,0 and the area extends towards positive X (east) and Z (south).

1. The real size of the area is measured with the haversine formula: the north-south distance between the min and max latitude, and the east-west distance between the min and max longitude at the average latitude.
2. Both are multiplied by the world scale. At scale 1.0 one block is one metre. This gives the size of the `XZBBox`.
3. Every point is then placed by linear interpolation within the box: its longitude decides X, its latitude decides Z (flipped, because north is negative Z).

This is simple and exact enough for the area sizes Arnis is used for. Every generation starts at 0,0, so two separate worlds don't line up with each other.

### Web Mercator

With `--projection web_mercator` the world is placed in a Web Mercator frame (`src/projection/web_mercator.rs`) centred on the area, so the centre of the area is at block 0,0. Both axes use the scale at the origin latitude, so a block is exactly `1 / scale` metres at that latitude. Further north or south the real size drifts slowly, by about 2% per 100 km at mid-latitudes. Area edges are snapped to whole blocks.

[One World](One-World) always uses this mode, with the frame stored in the world. Its origin is the centre of the first area and every later area is snapped outwards to whole chunks in the same frame, which is why separate generations line up exactly.

### Scale

The world scale is the number of blocks per real metre: 1.0 is real size, 0.5 makes everything half as wide. The CLI accepts 0.05 to 4.0. Below 0.3, buildings and roads can't be represented anymore (a road would be at least 10 m wide, a building a 1 × 1 pillar), so OSM objects are skipped and only terrain and land cover are generated.

The Moon and Mars use their own fixed scale (one block is 200 m on the Moon and 500 m on Mars). The distance formula always uses Earth's radius, but since that error is the same factor on both axes, it's simply folded into the scale and the rest of the code doesn't need to know which planet it's on.

Height is a separate story, see [Ground Generation](Ground-Generation).

## Map transformations

After parsing, the elements and the bounding box can be changed by a list of operations in `src/map_transformation/`. They're defined as JSON, with two kinds so far:

- **translate**: move everything by a vector (`"type": "vector"`) or drag one point onto another (`"type": "startend"`)
- **rotate**: turn everything around the centre of the area

The list that's compiled in (`tests/map_transformation/example_transformations.json`) moves the map by 2000,2000 and drags it back to 0,0, so it does nothing by default. It's mainly there as a framework and for tests. If you want to use it, keep in mind that the translate operations only move nodes and ways so far, not relations.

### Rotation

`--rotation` (or the rotation tool in the GUI) turns the world clockwise by up to 90 degrees in either direction, e.g. so a city's main street grid lines up with the block grid. `rotate_world` rotates the elements, the bounding box and the elevation and land cover grids around the centre of the area. The rotated grids are smoothed a little to hide the jagged edges the rotation causes, and the ground pass skips everything outside the original area, so the rotated area doesn't get filled up to a larger rectangle. Tags that hold a compass bearing, like `roof:direction`, are turned with the map. The spawn point is rotated with `rotate_xz_point` so it stays where you put it.

Rotation is off in One World, since that world has to stay aligned with real coordinates.

## From block coordinates to region files

When the world is written, block coordinates are split up the way Minecraft stores them:

| Unit | Size | From block X |
| --- | --- | --- |
| Region | 512 × 512 blocks (32 × 32 chunks) | `x >> 9` |
| Chunk | 16 × 16 blocks | `x >> 4` |
| Block within chunk | | `x & 15` |
| Section | 16 blocks high | `y >> 4` |

The same works for Z. The parallel tiles are aligned to region borders for this reason, see [WorldEditor System](WorldEditor-System#tiles-and-merging).

## Where to find your area again

Arnis writes a small `metadata.json` into the world (the world folder for Java, inside the `.mcworld` for Bedrock) with the area's block bounds, its latitude and longitude bounds, the projection and the scale. The GUI uses it to lay the world preview over the map. If you ever need to map a block position back to a real place, that file has everything you need.

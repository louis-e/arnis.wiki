# Advanced Features

The Advanced features are extra settings for very large worlds and for finer control over what Arnis builds. They were ported from [Meld](https://github.com/Teddy563/meld), a project by Teddy563 that runs Arnis at a much bigger scale. Most worlds never need them, so they stay hidden until you turn them on.

They're part of Arnis from the release after v3.4.0 on.

## Turning them on

Open the settings and turn on *Advanced features* under *Advanced*. Four more sections then show up in the sidebar: *Projects*, *Large Worlds*, *Data Sources* and *Fine Tuning*. If you turn the switch off again, the sections are hidden and none of their settings are used, so Arnis behaves exactly as it did before.

On the command line there's no switch, every flag on this page works on its own.

A few of the settings are marked as experimental in the app. They work, but they've seen less testing than the rest.

## Large worlds in cells

Normally Arnis builds your whole selection in one run. That's the fastest way for a town or a city district, but the memory it needs grows with the area: 200 km² of Berlin take about 5 GB of RAM.

With *Parallel cells* the selection is cut into cells instead. A cell is a square of up to 8 × 8 region files (4096 blocks per side, almost 17 km² at scale 1). Every cell is built by its own Arnis process, and a few of them run at the same time. Only the cells that are being built take up memory, so your RAM no longer limits how big the world can get. (*Region Download* is the exception for now: every cell reads the extract of the whole selection.) A job that gets interrupted also isn't lost, it continues with the cells that are still missing.

Cells always go into a [One World](One-World). That makes them Java only and Earth only, and the limitations listed on the One World page apply here too.

### In the GUI

1. **Select your area.** From 100 km² on, the size hint offers *Use Advanced features to build it in cells*. Clicking it turns on the Advanced features, One World and Parallel cells for you. You can also turn on *Settings > Large Worlds > Parallel cells* yourself, for an area of any size.
2. **Check the plan.** The map now shows the cells, and the line under the Start button says how many there are and how many are built at once.
3. **Click *Start Generation*.** A build like this can run for a long time and uses most of your CPU and memory until it's done, so Arnis shows the plan once more and asks you to hold the button to start.

While the job is running, every cell on the map shows its state. *Pause* lets the running cells finish and holds the rest, *Stop* ends the job right away. Either way the finished cells are kept, and generating the same area again picks the job up where it stopped. If a cell failed, *Retry cells* builds it again.

The *Select cells* tool in the map toolbar lets you pick single cells. Click one or drag a box, then right-click for the actions:

- **Skip** leaves the cell out of the job, **Include again** takes it back in.
- **Build next** moves it to the front of the queue.
- **Pause now** stops a cell that's being built and puts it back into the queue.
- **Remove from world** deletes a cell that was already built.

If you draw a shape instead of a rectangle, only the cells the shape touches are built. A cell that's touched is always built in full.

### On the command line

```
arnis --one-world --one-world-workers auto --output-dir="C:/YOUR_PATH/.minecraft/saves" --world-name="My Country" --bbox="min_lat,min_lng,max_lat,max_lng"
```

The command line calls the cells "pieces". If the job gets interrupted, run the same command again and it continues. `--only-pieces 3,7` builds just those pieces, e.g. the ones that failed.

### Is it faster?

That depends on the area and on your computer. Small areas are faster in one run, because every cell has to start its own process and also builds a strip of its neighbours (32 blocks on each side), so that roads and buildings on the seams fit together. From about 100 km² on, cells are at least as fast and need a lot less memory. On a laptop with 10 cores, 200 km² of Berlin took about 85 seconds and 5.2 GB of RAM in one run, and about 80 seconds and 3 GB in cells.

That's why *Auto* for both the workers and the cell size builds anything under 100 km² in one run, unless your computer doesn't have the memory for that. If you pick a number for either of them, you always get cells. The same goes for *Snap*, *Margin Regions*, *Build Order*, *Skip Built Cells*, *Stitch Map* and a drawn outline: they only make sense with cells, so they keep them.

### Settings

These are under *Settings > Large Worlds*.

| Setting | What it does | CLI |
| --- | --- | --- |
| Parallel cells | Builds the selection in cells, this many at a time. *Auto* picks up to 6 from your free RAM and CPU cores, and just one on a small machine. | `--one-world-workers auto\|N` |
| Cell Size | Largest cell, in regions per side: 2, 4 or 8 (default). *Auto* also uses 12 or 16 if there's enough memory, and smaller ones if there isn't. | `--unit-regions auto\|N` |
| Snap to Cells | How the selection meets the cell grid. *Off* builds it as drawn. *Cover* grows it to whole cells, *Fit* shrinks it to the whole cells inside. *Merge* keeps the edges, but folds a strip thinner than a quarter region into the cell next to it. | `--snap-regions cover\|fit\|merge` |
| Margin Regions | A ring of 0 to 4 extra regions (512 blocks each) around the selection. | `--margin-regions` |
| Build Order | Which cells are built first: from the centre outwards (default) or from one side. | `--piece-order centre\|west\|east\|north\|south` |
| Skip Built Cells | Leaves out the cells that are already completely in the world, e.g. from an earlier job that covered part of this one. | `--skip-built` |
| Stitch Map Item | Redraws the map in your hotbar over all cells once the job is done. Without it, the map only shows the first cell. | `--stitch-map` |
| Memory budget | How much memory the job may plan with, in MB. Left empty, Arnis goes by the RAM of your computer. With *Cell Size* on *Auto* a smaller budget also means smaller cells. | `--ram-budget-mb` |
| Threads | Number of worker threads. Left empty, Arnis uses 90% of the cores. With cells that's per cell. | `--threads` |
| World Origin | Latitude and longitude of block 0,0 for a One World that's created by this run, instead of the centre of the selection. | `--origin LAT,LON` |
| Show Map Stretch | Shows how much the map is stretched at your selection compared to the world's origin. A One World uses one Web Mercator frame, so far north or south of the origin the ground gets wider than it's tall. Up to 5% is fine. | GUI only |

## Projects

*Settings > Projects* lists every One World in your save folder, with the number of areas and its scale. From there you can open a world on the map, rename it, expand it around the land that's already built, or resume a job in cells that didn't finish.

## Data Sources

Where the map data comes from, and a way to download everything before a run. More about the sources themselves is on the [Data Sources](Data-Sources) page.

| Setting | What it does | CLI |
| --- | --- | --- |
| Download Plan | Shows which data the selected area needs with the current settings and how much of it is already on your disk. *Download now* fetches the rest without generating a world. | `--prewarm` |
| Offline Mode | Never uses the network. If something is missing from the caches, the run stops and lists what it needs. | `--offline` |
| Overpass Server | Your own Overpass instance. The tile archive is still read first. This server takes over when the archive can't be read or is turned off. | `--overpass-url` |
| OSM Data Source | *Default* reads the Arnis tile archive. *Region Download* (experimental) downloads the smallest [Geofabrik](https://download.geofabrik.de) extract that holds your area and cuts the area out of it on your computer. *Local Archive* (experimental) reads a folder of tiles that were baked on your computer. | `--osm-pbf geofabrik`, `--osm-tiles-url` |
| Extract URL | Picks the Geofabrik extract for *Region Download* yourself. | `--osm-pbf-url` |

*Local Archive*, *Archive Folder* and *Prepare Countries* belong together: they bake the countries your area covers into a tile archive on your own computer. This is experimental and needs the `arnis-tiles` tool, which doesn't come with Arnis.

*Download now* and *Offline Mode* together let you generate without an internet connection. Download the data while you're online, then turn on Offline Mode.

## Fine Tuning

Smaller options for the look of the world. All of them are off or on their default unless you change them, so a world without them looks the same as before.

### World

| Setting | What it does | CLI |
| --- | --- | --- |
| World Seed | Mixed into the random choices for trees, rocks, flowers and building variety, so you can rebuild the same area with a different look and get that look again later. A One World keeps the seed of its first area. Experimental. | `--seed` |
| World Border | Puts Minecraft's world border around the generated area. In a One World it goes around all areas. Java only. | `--world-border` |
| Lowest Y, Highest Y | Bottom and top of a world with the extended build height, if you don't need all of -2032 to 2031. Only for a new Java world that isn't a One World. | `--min-y`, `--max-y` |
| Region Format | *Anvil* (default) is what Minecraft reads. *B_Linear* writes the compressed region format of [Leaf](https://github.com/Winds-Studio/Leaf) servers (1.21.11+). Experimental, and not available with One World or the LOD options. | `--region-format mca\|blinear` |
| B_Linear Level | Compression level of B_Linear regions, from 1 to 22. | `--blinear-level` |

### Buildings & Roads

| Setting | What it does | CLI |
| --- | --- | --- |
| Road Detail | *Max* (default) builds every marking and way as mapped. *Clean* leaves out most lane dividers and the lines on small roads. *Compact* also leaves out footways, paths, cycleways, steps, tracks and small service roads like driveways. | `--road-detail max\|clean\|compact` |
| Surface Patches | Lays asphalt, concrete and paving in patches a few blocks across instead of mixing single blocks. | `--surface-patches` |
| Buildings | Turn it off to leave out every building. Roads, rails, water and terrain are built as usual. | `--no-buildings` |
| Props Override | *Auto* follows the *3D Models & Props* setting. *All* and *None* overrule it. | `--props all\|none` or a list like `--props car,boat` |

### Vegetation

| Setting | What it does | CLI |
| --- | --- | --- |
| Rock Density, Bush Density | Share of chunks that get a rock or a bush, from 0 to 1. Only with *Rocks* or *Bushes* turned on (see below). | `--rock-density`, `--bush-density` |
| Tree Realm | Uses the trees of one part of the world everywhere, instead of picking them by where your area is. | `--tree-realm` |
| Custom Tree Folder | A folder with your own tree schematics, laid out like the bundled tree packs. `--export-tree-packs FOLDER` writes the bundled ones out as a starting point. Experimental. | `--tree-pack-dir` |
| Custom Trees | *Add* mixes your trees in with the built-in ones, *Replace* uses only yours wherever the folder has any. | `--tree-pack-mode add\|replace` |

*Rocks* and *Bushes* themselves aren't behind the Advanced switch. They're regular settings under *Terrain & Nature* and are on by default. They scatter small rocks and bushes over open grassland and fields, and stay away from built-up land, so towns keep their lawns and gardens clear. Turn them off in the settings or with `--rocks false` and `--bushes false`.

### Caves

Both need *Caves* to be on.

| Setting | What it does | CLI |
| --- | --- | --- |
| Cave Style | How much of the underground is taken by the themed cave biomes, from *Vanilla* (plain caves only) to *More mix* (almost everything themed). | `--cave-style vanilla\|more-vanilla\|all-mix\|more-mix` |
| Cave Ores | *Normal* is Minecraft's ore table, *More* doubles the veins of every metal and gem ore. | `--cave-ores normal\|more` |

### Water & Climate

| Setting | What it does | CLI |
| --- | --- | --- |
| River Bed | *Smooth* gives rivers, canals and streams a U-shaped bed that gets deeper the wider they are. Lakes and the sea keep their bed. | `--river-bed v1` |
| Water Detail | *Scaled* rounds the depth of water beds instead of cutting it off. At a small world scale it also makes streams narrower. | `--water-detail scaled` |
| Climate | *Origin* (default) reads the climate once, at the centre of the area. *Per position* reads it at every block, so a very large world crosses climate zones. Experimental, and not available with rotation. | `--climate-mode origin\|per-position` |

## Only on the command line

A few more flags came over from Meld that have no setting in the app. Most of them are meant for scripts and tools that drive Arnis.

| Flag | Description |
| --- | --- |
| `--progress json` | Also prints the progress as JSON lines. |
| `--capabilities` | Prints the flags this build supports as one JSON line and exits. |
| `--plan-units auto\|N` | Prints how a One World job would be cut into pieces and exits. |
| `--plan-mask FILE` | Keeps only the pieces that touch a polygon from a GeoJSON or `.poly` file. This is what a drawn shape does in the GUI. |
| `--prewarm-first` | Downloads the data for every piece before the first one starts building. |
| `--max-downloads` | How many downloads run at the same time (default 16). |
| `--map-item-only`, `--dh-lod-only` | Redraw the map item or write the Distant Horizons LODs of an existing One World and exit. |
| `--tree-size-weights` | How often each tree size is picked, e.g. `big=150,tall=50,giant=0`. |
| `--cave-seed`, `--cave-datum-y` | A different cave layout for the same area, and a fixed depth reference so caves continue across separate runs. |
| `--props-min-scale` | Leaves out all props below this world scale, where they'd tower over the buildings. |
| `--loot-table FILE`, `--dump-loot-table FILE` | Use your own chest loot for `--interior`, or write the built-in table out to start from. |
| `--climate-map PREFIX` | Renders the climate layout of `--bbox` as a PNG and exits. |
| `--no-update-check`, `--no-cache-sweep` | Skip the update check and the cleanup of old cache files at startup. |

`arnis --help` has the full description of each.

## How a job in cells is stored

A One World that was built in cells has a folder `arnis_one_world/jobs` in its world folder. It holds the plan of each job, which cells are done and the log of every cell, and it's what lets a job continue after an interruption. Once every cell of a job is built, its folder is removed.

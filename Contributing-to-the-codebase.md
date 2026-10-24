# Contributing to the codebase

Arnis is open source and contributions of every size are welcome, whether it's a bug fix, a new OSM tag, better performance, a translation or documentation. Fork the repository, make your changes on a branch and open a pull request. After your pull request is merged, I take care of creating the releases that include your changes.

If you plan something bigger, open an issue or ask on [Discord](https://discord.gg/mA2g69Fhxq) first, so we can talk about it.

## What we care about

Please keep these in mind when you contribute:

- **Modularity**: data fetching, processing and world generation stay cleanly separated into their own modules.
- **Performance**: generation should stay fast and memory friendly. Large areas are processed in parallel tiles and streamed to disk, so new code must not undo that.
- **Documentation**: the code explains itself with clear names and comments that say *why* something is done.
- **User friendliness**: the app should be easy to use for people who just want their hometown in Minecraft.
- **Cross-platform**: Windows, macOS and Linux all need to work.

## Building Arnis

You need the stable Rust toolchain from [rustup.rs](https://rustup.rs).

```
git clone https://github.com/louis-e/arnis.git
cd arnis
cargo run --release
```

That builds and starts the GUI. To build only the command line version, without Tauri and the GUI dependencies:

```
cargo run --release --no-default-features -- --bbox="min_lat,min_lng,max_lat,max_lng" --output-dir="PATH/TO/.minecraft/saves"
```

Always use `--release` when you actually generate something. Debug builds are a lot slower.

Platform notes:

- **Linux**: the GUI needs the GTK and WebKit development packages. On Ubuntu/Debian that's `libgtk-3-dev libwebkit2gtk-4.1-dev libsoup-3.0-dev libglib2.0-dev build-essential pkg-config`. The CLI build doesn't need them.
- **Windows**: you need the MSVC build tools (they come with Visual Studio or the "Build Tools for Visual Studio") and the WebView2 runtime, which Windows 10 and 11 already have.
- **macOS**: the Xcode command line tools are enough.
- **Nix**: `nix run github:louis-e/arnis -- ...` or build with the flake in the repo.

## Before you open a pull request

The CI runs these on every pull request, so it saves time to run them locally first:

```
cargo fmt -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
```

Clippy warnings fail the build. A benchmark workflow also generates a fixed area of Munich for every pull request and comments the time and memory usage on it, so you can see if a change makes things slower. Comment `retrigger-benchmark` to run it again.

In the pull request description, please say what you changed and why. If you added support for new OSM tags, list them. Screenshots of the result in Minecraft help a lot for anything visual.

## Adding new OSM elements and tags

Most contributions are about turning more OpenStreetMap data into blocks. The [Element Processors](Element-Processors) page explains how that works and where things live.

- **The tag needs to be used at least 1,000 times** in OpenStreetMap. This keeps the codebase from filling up with niche tags that hardly appear anywhere. You can check it on [taginfo](https://taginfo.openstreetmap.org/) or the [OSM wiki](https://wiki.openstreetmap.org/).
- **Add the tag to `taginfo.json`** in the repo root. That file is Arnis' entry on taginfo, which shows mappers which tags we read.
- **Check the tag in different places.** The same tag can be mapped very differently in different countries, and a building that looks right in one city can look odd somewhere else.

## Things to keep in mind in the code

A few rules that aren't obvious at first but matter a lot:

- **Stay deterministic.** Large areas are split into tiles that are generated in parallel, and an element that crosses a tile border is processed once per tile it touches. Both tiles have to make exactly the same decisions. So never use an unseeded random generator, the clock or processing order for a choice. Use `deterministic_rng` (seeded from the element ID) or derive choices from world coordinates. Reading back blocks from the world is also risky, since the neighbouring tile might not have placed them yet.
- **Use the precomputed indexes.** Before any tile starts, `data_processing.rs` builds shared lookups like the road mask, building footprints and flood fill cache. If your feature needs to know about other elements, add to these instead of searching through all elements per block.
- **Think about memory.** One bit per block column is already a lot on a city-sized area. Prefer bitmaps and compact types, and free things once they're not needed anymore.
- **Keep Java, Bedrock and Luanti in mind.** Blocks are defined once in `block_definitions.rs` and mapped to Bedrock and Luanti names in `bedrock_block_map.rs` and `luanti_block_map.rs`. If you add a block, add the mappings too. Features that need Java only things (item frames, display entities, data packs) should say so and skip the other formats cleanly.
- **Respect the 3D models and terrain.** Use the ground-relative placement functions of the [WorldEditor](WorldEditor-System) so your feature works on real terrain and not just on flat ground.

## Translations

The GUI texts live in `src/gui/locales/`, one JSON file per language. `en-US.json` is the reference with every key. To add a language, copy it, translate the values and open a pull request. Please only submit languages you speak, half translated files are hard to review.

## Testing your changes in a world

Unit tests cover a lot, but for anything visual you'll want to generate a small area and look at it in Minecraft. Pick an area where the feature you're working on is actually mapped, keep it small so you can iterate quickly, and check it with terrain on and off.

`tools/building_lab` contains Python tools to render any Java world to PNG from any camera angle and to compare Arnis buildings against a reference world. See its README if you want to use it.

## Looking for something to work on?

Check the [open issues](https://github.com/louis-e/arnis/issues), especially the ones labeled `bug` or `feature`. If you have your own idea, that's very welcome too.

## Code of conduct

Please be respectful to each other. The full [code of conduct](https://github.com/louis-e/arnis/blob/main/CODE_OF_CONDUCT.md) is in the repository.

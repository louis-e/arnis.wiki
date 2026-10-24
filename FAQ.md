# FAQ

If your question isn't answered here, feel free to [open an issue](https://github.com/louis-e/arnis/issues) or ask on [Discord](https://discord.gg/mA2g69Fhxq).

## General

### Where does the name come from?

The project is named after [Arnis](https://en.wikipedia.org/wiki/Arnis,_Germany), the smallest town in Germany. Its small size made it a good test case during early development.

### Is Arnis free?

Yes. Arnis is free and open source under the Apache 2.0 license. If you want to generate worlds on your phone or need larger maps than your computer can handle, there's also [MapSmith](https://arnismc.com/mapsmith/), which generates worlds in your browser.

### Where can I download it safely?

Only from the [GitHub releases](https://github.com/louis-e/arnis/releases) or [arnismc.com](https://arnismc.com). Every other website that offers a download and claims to be affiliated with the project is unofficial and may be malicious.

### Wasn't this written in Python before?

Yes. Arnis started out in Python and was later ported to Rust for performance and scalability. The old Python version is still available in the [`python-legacy`](https://github.com/louis-e/arnis/tree/python-legacy) branch, but it isn't maintained anymore.

### Where does the data come from?

Buildings, roads and most other objects come from [OpenStreetMap](https://www.openstreetmap.org), a free map that anyone can edit. On top of that Arnis uses elevation data, satellite land cover, a global tree canopy height map, Overture Maps buildings and a few more sources. They're all listed on the [Data Sources](Data-Sources) page.

Services like Google Maps don't offer their data openly like this, which is why OpenStreetMap is the base for everything.

### How does the world generation work?

The short version: Arnis downloads the map and terrain data for your area, turns every map object into blocks, generates the ground below and around it and writes the result as Minecraft region files (or a Bedrock or Luanti world). The [Codebase Architecture & Workflow](Codebase-Architecture-&-Workflow) page explains every step.

## Minecraft

### Which Minecraft versions are supported?

Java Edition 1.21.4 and newer. I recommend the newest version for the best results. The Arnis pause menu and the zombie outbreak from the [Gameplay Extras](Gameplay-Extras) need 1.21.6 or newer.

Bedrock Edition needs 1.21.0 or newer, or 1.21.40 with the extended build height. Luanti worlds use the Mineclonia game and are still experimental.

### Can I use an Arnis world on a server?

Yes. Generate a Java world and copy the world folder to your server, then point `level-name` in `server.properties` to it.

### I don't have Minecraft installed but want to generate a world for someone else. How?

Set the Java save path under *Settings > Application* to any folder you like. The world is created there and you can copy it over later.

### Can I build one big world bit by bit?

Yes, that's what [One World](One-World) is for. Every area you generate is added to the same world at its real position.

## Troubleshooting

### Arnis instantly closes again or the window is empty

- **Windows**: install the [Evergreen Bootstrapper from Microsoft](https://developer.microsoft.com/en-us/microsoft-edge/webview2/), which adds the WebView2 runtime the window needs.
- **Linux**: install `webkit2gtk-4.1` with your package manager, or use the AppImage. If the window fails with an EGL error, Arnis retries once on its own with a workaround (zink).

If it still doesn't start, try the command line mode, e.g. `arnis-windows.exe --bbox 52.51,13.39,52.52,13.40 --output-dir C:\temp\arnis-test`. If that works, the problem is with the window and not the generation.

### Why does Windows warn me about an unrecognized app?

Releases up to v3.3.0 aren't code signed, and Windows SmartScreen warns about unsigned apps it doesn't know yet. From the next release on, the Windows executable is signed for free through the [SignPath Foundation](https://signpath.org/). You can safely click *More info* and *Run anyway* if you downloaded Arnis from GitHub or arnismc.com.

### macOS says the app can't be verified

That's expected. The macOS build isn't notarized by Apple (that needs a paid Apple Developer account), so Gatekeeper shows this for any app it can't verify. It doesn't mean anything was detected.

1. Extract the `.tar.gz` with a double click.
2. Try to open `arnis-mac-universal` once and close the warning. Then go to *System Settings > Privacy & Security*, scroll down and click *Open Anyway*.

Or run `xattr -d com.apple.quarantine ~/Downloads/arnis-mac-universal` in the terminal, then start it.

### The generation gets stuck at around 10%

At that point Arnis downloads the elevation and land cover data. The default elevation source (Mapterhorn) is served via Cloudflare, which is throttled by some internet providers, so the download can stall instead of failing. Turn on *Legacy terrain* under *Settings > Advanced*, which uses the AWS elevation source instead. If that doesn't help either, try a VPN.

### The generation finished, but there's nothing in the world

- Make sure you opened the right world. Java worlds are called "Arnis World N", and the number goes up with every generation.
- You spawn at the corner of the area (or at your spawn point). The area extends from there towards positive X and Z.
- Check that your Minecraft version is new enough (see above).
- If you only see terrain and no buildings, check the generation mode and the world scale. Below a scale of 0.3 buildings and roads are skipped.

### Minecraft freezes or loads forever when I join

The first time you join a large world, Minecraft has to load and light a lot of chunks, which can take a while. Lowering the render distance and giving Minecraft more RAM usually helps.

### A building is missing or looks wrong

Most of the time this comes from the map data. If a building has no height or roof shape mapped, Arnis has to guess, and if something isn't mapped at all, it can't be generated. You can fix it yourself on [openstreetmap.org](https://www.openstreetmap.org), and that helps everyone who uses the map. Some complex structures also don't generate correctly yet, which is a known issue we're working on.

### Where do I find the log file?

- Windows: `C:\Users\USERNAME\AppData\Local\com.louisdev.arnis\logs`
- macOS: `~/Library/Logs/com.louisdev.arnis`
- Linux: `~/.local/share/com.louisdev.arnis/logs`

Please attach it when you report a bug.

### The cache takes up a lot of space

Arnis caches downloaded tiles so the same area is faster the next time. You can delete the cache with *Clear Cache* under *Settings > Application*. See [Data Sources](Data-Sources#caching) for details.

## Privacy

### Does Arnis collect any data?

Only if you agree. On the first start Arnis asks whether it may send anonymous crash reports. If you say yes, it sends crash and error messages with your platform and the Arnis version, and a count of how often generation is started. File paths and the coordinates in URLs are removed from the messages before they're sent. You can change your choice any time under *Settings > Application*.

The privacy policy is at [arnismc.com/privacypolicy.html](https://arnismc.com/privacypolicy.html).

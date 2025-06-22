## Arnis Contribution Guide

This document outlines guidelines for contributing to the Arnis project. Arnis is a tool designed to convert OpenStreetMap (OSM) data into Minecraft worlds. Adhering to these guidelines helps maintain project quality and facilitates efficient collaboration.

### Contributing to Element Processing

Element processing involves the translation of OpenStreetMap tags and elements into Minecraft blocks and features. This is a core component of Arnis functionality.

* **Adding New Elements and Tags:** Contributions that extend Arnis's ability to process new OpenStreetMap elements and tags are welcome.
* **Tag Usage Requirement:** Before implementing processing for a new OSM tag, verify its global usage. The tag must be used at least **1,000 times** within OpenStreetMap to be considered for inclusion. This prevents the codebase from becoming burdened by niche tags with minimal global presence. Tag usage statistics can be verified on the [OSM Wiki](https://wiki.openstreetmap.org/wiki/Main_Page) or via [OSM Taginfo](https://taginfo.openstreetmap.org/).
* **Pull Request Submission:** All changes should be submitted via a Pull Request (PR). The PR description should clearly document the additions, specifying which new elements have been implemented and which OpenStreetMap tags are now supported.


### Known Issues and ToDos

Not sure what to work on? Here's a list of open issues - pick any item from below or implement your own idea!

- [ ] Fix compilation for Mac
- [ ] Fix coastal cities generation duration time (`water_areas.rs`)
- [ ] Support OSM files as data input
- [ ] Rotate maps ([#97](https://github.com/louis-e/arnis/issues/97))
- [ ] Add support for older Minecraft versions (<= 1.16.5) ([#124](https://github.com/louis-e/arnis/issues/124), [#137](https://github.com/louis-e/arnis/issues/137))
- [ ] Mapping real coordinates to Minecraft coordinates ([#29](https://github.com/louis-e/arnis/issues/29))
- [ ] Add street names as signs
- [ ] Support `inner` attribute in multipolygons and non-building multipolygons
- [ ] Refactor bridges implementation
- [ ] Improve code documentation
- [ ] Refactor fountain structure implementation
- [ ] Minecraft Bedrock Edition Support - maybe world conversion? ([#148](https://github.com/louis-e/arnis/issues/148))

## Completed

- [x] Evaluate and implement elevation ([#66](https://github.com/louis-e/arnis/issues/66))
- [x] Add interior to buildings
- [x] Implement house roof types
- [x] Refactor railway implementation
- [x] Faster region saving
- [x] Support multipolygons ([#112](https://github.com/louis-e/arnis/issues/112), [#114](https://github.com/louis-e/arnis/issues/114))
- [x] Memory optimization
- [x] Fix GitHub Action workflow for MacOS release
- [x] Design and implement GUI
- [x] Automatic new world creation
- [x] Fix faulty empty chunks ([fastnbt #120](https://github.com/owengage/fastnbt/issues/120)) (workaround found)
- [x] Setup fork of [bboxfinder.com](https://github.com/aaronr/bboxfinder.com)


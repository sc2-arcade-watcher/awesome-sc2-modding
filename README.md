# Awesome SC2 Modding

A curated list of resources for making StarCraft II maps, mods, Arcade games and related tools.

This is a community-curated directory maintained under the [sc2-arcade-watcher](https://github.com/sc2-arcade-watcher) organization. It is not an official Blizzard Entertainment resource and is not affiliated with Blizzard. Listing a resource does not grant permission to use its content or assets; check each creator's license and terms.

## Contents

- [Scope](#scope)
- [Status labels](#status-labels)
- [Getting started](#getting-started)
- [Galaxy scripting and editor tooling](#galaxy-scripting-and-editor-tooling)
- [Game data, UI, layouts, and localization](#game-data-ui-layouts-and-localization)
- [Map, mod, archive, and asset tools](#map-mod-archive-and-asset-tools)
- [Art, models, audio, and cinematics](#art-models-audio-and-cinematics)
- [Examples, templates, and reusable projects](#examples-templates-and-reusable-projects)
- [Documentation and technical references](#documentation-and-technical-references)
- [Publishing and testing](#publishing-and-testing)
- [Communities and help](#communities-and-help)
- [Contributing](#contributing)
- [License](#license)

## Scope

In scope: resources that help creators build, debug, publish or maintain StarCraft II custom content.

Out of scope:

- SC2 AI bot development. See [Awesome SC2 AI](https://github.com/aiarena/awesome-sc2-ai).
- Competitive play, unless a resource directly helps map or mod creators.

## Status labels

- **Alpha / WIP**: the author describes it as alpha or work in progress.
- **Archived**: read-only or marked obsolete by its author. Listed for reference only.
- **Community-maintained**: maintained by community volunteers, not the original publisher.

Entries without a label have no known caveat. That does not mean they are actively maintained.

## Getting started

- [SC2Mapster Wiki](https://sc2mapster.wiki.gg/) - Community wiki covering terrain, triggers, data and UI. Content licensed CC BY-NC-SA 4.0 unless noted. Pages created before January 2025 were adapted from the older [Fandom wiki](https://sc2mapster.fandom.com/wiki/SC2Mapster_Wiki) (legacy).
- [StarCraft II Editor Guides](https://s2editor-guides.readthedocs.io/) - Editor introduction tutorials previously hosted on the official StarCraft II site, plus a full editor guide. **Community-maintained** by SC2Mapster.

## Galaxy scripting and editor tooling

- [Modkit — StarCraft II Modding](https://marketplace.visualstudio.com/items?itemName=talv.sc2galaxy) - VS Code extension for GameData XML, Galaxy script, SC2Layout UI and localization, with model, texture, map and archive viewers. **Alpha.** Source is not published; [issue tracker](https://github.com/sc2-arcade-watcher/sc2-modkit).
- [sc2-galaxy-toolkit](https://github.com/sc2-arcade-watcher/sc2-galaxy-toolkit) - Monorepo of language servers for Galaxy script and SC2Layout XML, plus a VS Code extension. **WIP.**

## Game data, UI, layouts, and localization

_No entries yet. See [Contributing](#contributing)._

## Map, mod, archive, and asset tools

- [StormLib](https://github.com/ladislav-zezula/StormLib) - Open-source library for working with Blizzard MPQ archives, the container format of `.SC2Map` and `.SC2Mod` files. MIT.
- [CascLib](https://github.com/ladislav-zezula/CascLib) - Open-source C++ library for reading CASC storage, the format of installed Blizzard game data. MIT.

## Art, models, audio, and cinematics

- [M3Studio](https://github.com/Solstice245/m3studio) - Blender add-on for importing and exporting `.m3` models and `.m3a` animations. By John Wharton (Solstice245). GPL-2.0. **WIP.**
- [m3addon](https://github.com/SC2Mapster/m3addon) - Predecessor of M3Studio. Its README says it does not work with Blender versions newer than 3.6. GPL-2.0. **Archived.**

## Examples, templates, and reusable projects

_No entries yet. See [Contributing](#contributing)._

## Documentation and technical references

- [SC2 file format docs](https://github.com/sc2-arcade-watcher/sc2-file-format-docs) - Partial, reverse-engineered documentation of SC2 file and archive formats (MPQ, CASC, map and replay components). Docs CC BY 4.0, code and schemas MIT.
- [s2protocol](https://github.com/Blizzard/s2protocol) - Blizzard's Python library for decoding replay files, useful for checking map and replay metadata. MIT.

## Publishing and testing

- [StarCraft II Editor Map Publishing](https://us.forums.blizzard.com/en/sc2/t/starcraft-ii-editor-map-publishing-update-feb-24-2026/30688) - Official Blizzard forum post on the 2025–2026 publishing outage. Map publishing was re-enabled on February 24, 2026.
- [SC2Arcade](https://sc2arcade.com/) - Community-run browser for Arcade maps and lobbies, useful for checking how a published map appears and is played. Not affiliated with Blizzard.

## Communities and help

- [SC2 Mapster Discord](https://discord.com/servers/sc2-mapster-271701880885870594) - Long-running Discord server for developing and discussing StarCraft II custom content.
- [Editor Discussion forum](https://us.forums.blizzard.com/en/sc2/c/editor-discussion/12) - Official Blizzard forum category for editor questions.

## Contributing

Suggestions and corrections are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

The list itself is dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Linked resources keep their own licenses.

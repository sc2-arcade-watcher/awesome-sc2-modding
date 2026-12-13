# Awesome SC2 Modding

A curated list of resources for making StarCraft II maps, mods, Arcade games and related tools.

This is a community directory hosted under the [sc2-arcade-watcher](https://github.com/sc2-arcade-watcher) organization. It is not an official Blizzard Entertainment resource and is not affiliated with or endorsed by Blizzard. A few entries are maintained by the same people who maintain this list; they are marked "By the list maintainers" and held to the same criteria as every other entry. The list maintainers also take part in the SC2Mapster community.

Listing a resource is not an endorsement and does not grant permission to use its code, content or assets. Check each resource's license and terms, and Blizzard's own terms for anything derived from game assets.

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
- **Unmaintained**: not archived, but the author states it is no longer updated.
- **Archived / historical**: read-only or declared obsolete by its author. Listed for reference only.
- **Community-maintained**: maintained by community volunteers, not the original publisher.

An entry without a label has not been checked for maintenance status. Labels are applied only where the author or a dated source says so.

Entry format: `Description. Platform limits. License or "Source not published". **Label.**`

Links and labels last checked: 2026-12-13.

## Getting started

- [SC2Mapster Wiki](https://sc2mapster.wiki.gg/) - Community wiki covering terrain, triggers, data and UI. Content CC BY-NC-SA 4.0 unless noted. Pages created before January 2025 were adapted from the older [Fandom wiki](https://sc2mapster.fandom.com/wiki/SC2Mapster_Wiki) (legacy).
- [StarCraft II Editor Guides](https://s2editor-guides.readthedocs.io/) - Editor introduction tutorials previously hosted on the official StarCraft II site, plus a longer editor guide. **Community-maintained.**

## Galaxy scripting and editor tooling

- [Modkit — StarCraft II Modding](https://marketplace.visualstudio.com/items?itemName=talv.sc2galaxy) - VS Code extension for GameData XML, Galaxy script, SC2Layout UI and localization, with model, texture, map and archive viewers. Version 2.1.0 as of December 2026. Source not published; [issue tracker](https://github.com/sc2-arcade-watcher/sc2-modkit). By the list maintainers. **Alpha.**
- [sc2-galaxy-toolkit](https://github.com/sc2-arcade-watcher/sc2-galaxy-toolkit) - Monorepo of language servers for Galaxy script and SC2Layout XML, plus a VS Code extension. No root license; the VS Code extension package is MIT. By the list maintainers. **WIP.**

## Game data, UI, layouts, and localization

_No entries yet. See [Contributing](#contributing)._

## Map, mod, archive, and asset tools

- [CascLib](https://github.com/ladislav-zezula/CascLib) - Open-source C++ library for reading CASC storage, the format of installed Blizzard game data. MIT.
- [StormLib](https://github.com/ladislav-zezula/StormLib) - Open-source library for working with Blizzard MPQ archives, the container format of `.SC2Map` and `.SC2Mod` files. MIT.

## Art, models, audio, and cinematics

- [m3addon](https://github.com/SC2Mapster/m3addon) - Predecessor of M3Studio. Its README says it does not work with Blender versions newer than 3.6. GPL-2.0. **Archived / historical.**
- [M3Studio](https://github.com/Solstice245/m3studio) - Blender add-on for importing and exporting `.m3` models and `.m3a` animations. Its add-on metadata requires Blender 3.0 or newer; no tagged releases. By John Wharton (Solstice245). GPL-2.0. **WIP** per the repository description.

## Examples, templates, and reusable projects

_No entries yet. See [Contributing](#contributing)._

## Documentation and technical references

- [s2protocol](https://github.com/Blizzard/s2protocol) - Blizzard's Python library for decoding replay files, including the map and game details recorded in a replay. MIT.
- [SC2 file format docs](https://github.com/sc2-arcade-watcher/sc2-file-format-docs) - Partial, reverse-engineered documentation of SC2 file and archive formats (MPQ, CASC, map and replay components). Docs CC BY 4.0, code and schemas MIT. By the list maintainers.

## Publishing and testing

- [Blizzard End User License Agreement](https://www.blizzard.com/en-us/legal/fba4d00f-c7e4-4883-b8b9-1b4500a402ea/blizzard-end-user-license-agreement) - Governs use of the game editors; see the Game Editors section. Last revised March 21, 2024.
- [Custom Game Acceptable Use Policy](https://www.blizzard.com/en-us/legal/bd8d986a-7084-45bb-b19e-112adf878b84/custom-game-acceptable-use-policy) - Blizzard's rules for published custom games. Last updated January 21, 2020.
- [SC2Arcade](https://sc2arcade.com/) - Browser for published Arcade maps and open lobbies, useful for checking how a published map is listed. Operated by the list maintainers; not affiliated with Blizzard.
- [StarCraft II Editor Map Publishing](https://us.forums.blizzard.com/en/sc2/t/starcraft-ii-editor-map-publishing-update-feb-24-2026/30688) - Official Blizzard forum post on Editor map publishing; publishing was re-enabled on February 24, 2026.

## Communities and help

- [Editor Discussion forum](https://us.forums.blizzard.com/en/sc2/c/editor-discussion/12) - Official Blizzard forum category for editor questions.
- [SC2 Mapster Discord](https://discord.com/servers/sc2-mapster-271701880885870594) - Long-running Discord server for developing and discussing StarCraft II custom content.

## Contributing

Suggestions and corrections are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

The list itself is dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Linked resources keep their own licenses.

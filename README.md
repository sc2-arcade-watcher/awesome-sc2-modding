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

- SC2 AI bot development. See the [AI Arena](https://github.com/aiarena) organization.
- Competitive play, unless a resource directly helps map or mod creators. For ranked ladder statistics, see the [SC2 Pulse](https://github.com/sc2-pulse) organization.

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
- [SC2 Adjutant](https://github.com/TeamAntioch/sc2-adjutant) - Compiles single-player campaign missions from design inputs into unpacked map packages, with an MCP server and co-design skills for Claude Code. Published on npm (0.4.0, December 2026). The core compiler is file-based; Editor and game automation needs an optional host adapter, and the authors report Windows testing only with the 32-bit Editor on build 98310. Node.js 22.18 or newer; uses an AI assistant client. MIT.
- [sc2-galaxy-toolkit](https://github.com/sc2-arcade-watcher/sc2-galaxy-toolkit) - Monorepo of language servers for Galaxy script and SC2Layout XML, plus a VS Code extension. Public source history of the earlier sc2galaxy extension that Modkit replaced on the Marketplace; not confirmed to match Modkit's current code. No root license; the VS Code extension package is MIT. By the list maintainers. **WIP.**
- [SC2Editor AI Button](https://github.com/VoVanRusLvSC2/SC2Editor-AI-Button) - Adds an AI chat window to the StarCraft II Editor, backed by Codex or Claude; the Claude option needs a separately billed Anthropic API key. Loads a DLL into the running Editor; built for Editor 5.0.17.98310. Windows x64. By VoVanRusLvSC2. Custom license, not OSI-approved. **Alpha.**
- [SC2EditorToolkit](https://github.com/VoVanRusLvSC2/SC2EditorToolkit) - Native map generator, compiler and renderer that drives a hidden Editor instance through a DLL, exposed over an HTTP API and MCP. Its complete offset profile targets Editor 5.0.17.98310. Latest release is a release candidate (1.2.0-rc.1, November 2026). Windows x64. By VoVanRusLvSC2. Custom attribution license, not OSI-approved.

## Game data, UI, layouts, and localization

- [Galaxy Observer UI](https://github.com/Ahli/Galaxy-Observer-UI) - Toolset for building observer interface files for StarCraft II and Heroes of the Storm. [Documentation](https://ahli.github.io/Galaxy-Observer-UI/#/). Windows; Java 21 or newer. MIT.
- [Localization Editor SC2 KSP](https://github.com/VoVanRusLvSC2/Localization-Editor-SC2-KSP) - Editor for map and mod `GameStrings.txt` files: compares language columns and translates missing text, optionally through external translation services. Windows. MIT.
- [SC2 Galaxy, UI and Data reference](https://mapster.talv.space/) - Browsable reference for Galaxy natives, SC2Layout frame types and classes, and catalog data. The data section credits [chansey97's documentation](https://github.com/chansey97/sc2-gamedata-documentation), whose source is organized under game build 2.0.6.25180, so newer fields may be missing. By the list maintainers.
- [SC2GameData](https://github.com/SC2Mapster/SC2GameData) - Snapshot of game data, UI and Galaxy files extracted from the game, useful for looking up default catalog and layout definitions. Its README says it no longer receives active updates. No license file. **Unmaintained.**
- [SC2UserDataConverter](https://github.com/Cristall/SC2UserDataConverter) - Python script that converts User Data tables between XML and CSV. Unlicense.
- [StarCraft II Data Helper](https://github.com/VoVanRusLvSC2/StarCraft-II-Data-Helper) - Desktop tool for analyzing, cleaning and optimizing catalog data in maps, mods and XML; its main workflow converts placed decor and units to Galaxy and back. Latest release is a beta (4.0.0-beta.4, December 2026). Windows. Apache-2.0; some bundled components have separate terms.

## Map, mod, archive, and asset tools

- [CascLib](https://github.com/ladislav-zezula/CascLib) - Open-source C++ library for reading CASC storage, the format of installed Blizzard game data. MIT.
- [StormLib](https://github.com/ladislav-zezula/StormLib) - Open-source library for working with Blizzard MPQ archives, the container format of `.SC2Map` and `.SC2Mod` files. MIT.
- [WhiteoutLib](https://github.com/FernandoS27/WhiteoutLib) - Library for building tools that work with Blizzard model, texture and storage formats, including M3 and DDS read/write and StarCraft II CASC reading. C++20 internals with C++11-compatible headers; Rust crate on crates.io (0.3.0). Its README says it is in beta. By FernandoS27. BSD-3-Clause, plus an AI-derived works notice.

## Art, models, audio, and cinematics

- [m3addon](https://github.com/SC2Mapster/m3addon) - Predecessor of M3Studio. Its README says it does not work with Blender versions newer than 3.6. GPL-2.0. **Archived / historical.**
- [M3Studio](https://github.com/Solstice245/m3studio) - Blender add-on for importing and exporting `.m3` models and `.m3a` animations. Its add-on metadata requires Blender 3.0 or newer; no tagged releases. By John Wharton (Solstice245). GPL-2.0. **WIP** per the repository description.
- [SC2 Asset Catalog](https://github.com/TeamAntioch/sc2-asset-catalog) - Searchable catalogs of doodads, music and cinematic sets, including a "Doodad Finder" that takes plain-language queries. Node.js 22.18 or newer. Code MIT, catalog data CC BY 4.0.
- [StarMods.space gallery](https://starmods.space/gallery) - Community site with model screenshots and unit stats, top-down map screenshots, and a [glossary](https://starmods.space/glossary) of units and upgrades for selected mods. Operated by Vise; stated continuation of the retired Asset Explorer. Not affiliated with Blizzard.
- [WhiteoutFlakes](https://github.com/FernandoS27/WhiteoutFlakes) - Desktop viewer and model editor for Blizzard game assets, including StarCraft II `.m3`/`.m3a` models and `.dds` textures. It reads models from installed games, converts between `.m3` and Warcraft III `.mdx`, and can commit a model with its dependencies into a StarCraft II map or mod. Releases for Windows, Linux and macOS (3.2.3, December 2026). By FernandoS27. BSD-3-Clause, plus an AI-derived works notice.

## Examples, templates, and reusable projects

- [SC Evo Complete](https://github.com/TeamKoprulu/SCEvoComplete) - Open-source mod that adds Brood War units to StarCraft II; successor of SC2plusSCBW. Launcher releases are Windows executables. MIT for the project's own files.
- [SC2 Mapping Reference](https://github.com/TeamAntioch/sc2-mapping-reference) - Gallery of terrain scenes and doodads with 165 downloadable sample maps, most from the Weekly Terraining Exercises. [Live site](https://sc2-mapping-reference.vercel.app/). MIT covers the code only; sample maps belong to their individual authors.
- [Undead Assault 3](https://github.com/DrSuperGood/SC2-UA3) - Source of a complete custom map and its assets mod, published for others to continue. Its README says maintenance has been largely discontinued. GPL-2.0. **Unmaintained.**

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

Suggestions and corrections are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Resources close to qualifying are tracked in the [Watchlist](WATCHLIST.md).

## License

The list itself is dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Linked resources keep their own licenses.

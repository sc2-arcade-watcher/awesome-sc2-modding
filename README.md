# Awesome SC2 Modding

A curated list of resources for making StarCraft II maps, mods, Arcade games and related tools.

This is a community directory hosted under the [sc2-arcade-watcher](https://github.com/sc2-arcade-watcher) organization. It is not an official Blizzard Entertainment resource and is not affiliated with or endorsed by Blizzard. A few entries are maintained by the same people who maintain this list; they are marked "By the list maintainers" and held to the same criteria as every other entry. The list maintainers have also contributed to SC2Mapster projects listed here, including the editor guides, m3addon and SC2GameData.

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

- **Alpha** or **WIP**: the author's own term for an early release or work in progress.
- **Unmaintained**: not archived, but its maintainers state it is no longer updated.
- **Archived / historical**: read-only or marked obsolete by its maintainers. Listed for reference only.
- **Community-maintained**: maintained by community volunteers, not the original publisher.

An entry without a label has not been checked for maintenance status. Labels are applied only where the author or a dated source says so; the entry names that source. Beta and release-candidate status is stated in the description.

Entry format: `Description. Platform limits. License or "Source not published". Source of the label. **Label.**`

Links and labels last checked: 2026-12-13. Live game build at last check: 5.0.17.98745 (US, EU, KR, TW); 5.0.17.98370 (CN). Entries that name an older build have not been confirmed on it.

## Getting started

- [SC2Mapster Wiki](https://sc2mapster.wiki.gg/) - Community wiki covering terrain, triggers, data and UI. Content CC BY-NC-SA 4.0 unless noted. Pages created before January 2025 were adapted from the legacy [Fandom wiki](https://sc2mapster.fandom.com/wiki/SC2Mapster_Wiki).
- [StarCraft II Editor Guides](https://s2editor-guides.readthedocs.io/) - Editor introduction tutorials previously hosted on the official StarCraft II site, plus a longer editor guide. Its repository says it is maintained by the SC2Mapster community. **Community-maintained.**

## Galaxy scripting and editor tooling

- [Modkit — StarCraft II Modding](https://marketplace.visualstudio.com/items?itemName=talv.sc2galaxy) - VS Code extension for GameData XML, Galaxy script, SC2Layout UI and localization, with model, texture, map and archive viewers. Source not published; no license stated. Earlier source history: [sc2-galaxy-toolkit](https://github.com/sc2-arcade-watcher/sc2-galaxy-toolkit) (extension package MIT). [Issue tracker](https://github.com/sc2-arcade-watcher/sc2-modkit). By the list maintainers. Its Marketplace page says "Alpha". **Alpha.**
- [SC2 Adjutant](https://github.com/TeamAntioch/sc2-adjutant) - Compiles single-player campaign missions from design inputs into map packages, with an MCP server for AI assistants. Published on npm. Editor automation is optional and reported tested only on Windows with the 32-bit Editor, build 98310. Node.js 22.18 or newer. MIT.
- [SC2Editor AI Button](https://github.com/VoVanRusLvSC2/SC2Editor-AI-Button) - Adds an AI chat window to the Editor, backed by Codex or Claude; the Claude option needs a separately billed Anthropic API key. Loads a DLL into the running Editor; built for Editor build 98310. Windows x64. By VoVanRusLvSC2. Custom license, not OSI-approved. Released as an alpha. **Alpha.**
- [SC2EditorToolkit](https://github.com/VoVanRusLvSC2/SC2EditorToolkit) - Native map generator, compiler and renderer that drives a hidden Editor instance through a DLL, with HTTP and MCP interfaces. Targets Editor build 98310; latest release is a release candidate (1.2.0-rc.1, 2026-11). Windows x64. Custom attribution license, not OSI-approved.

## Game data, UI, layouts, and localization

- [Galaxy Observer UI](https://github.com/Ahli/Galaxy-Observer-UI) - Toolset for building observer interface files for StarCraft II and Heroes of the Storm. [Documentation](https://ahli.github.io/Galaxy-Observer-UI/#/). Windows; Java 21 or newer. MIT.
- [Localization Editor SC2 KSP](https://github.com/VoVanRusLvSC2/Localization-Editor-SC2-KSP) - Editor for map and mod `GameStrings.txt` files: compares language columns and translates missing text, optionally through external translation services. Windows. MIT.
- [SC2 Galaxy, UI and Data reference](https://mapster.talv.space/) - Browsable reference for Galaxy natives, SC2Layout frame types and classes, and catalog data. The data section credits [chansey97's documentation](https://github.com/chansey97/sc2-gamedata-documentation), whose source is organized under game build 2.0.6.25180, so newer fields may be missing. By the list maintainers.
- [SC2GameData](https://github.com/SC2Mapster/SC2GameData) - Snapshot of game data, UI and Galaxy files extracted from the game, useful for looking up default catalog and layout definitions. Its README says it no longer receives active updates. No license file. **Unmaintained.**
- [SC2UserDataConverter](https://github.com/Cristall/SC2UserDataConverter) - Python script that converts User Data tables between XML and CSV. Unlicense.
- [StarCraft II Data Helper](https://github.com/VoVanRusLvSC2/StarCraft-II-Data-Helper) - Desktop tool for analyzing, cleaning and optimizing catalog data in maps, mods and XML; its main workflow converts placed decor and units to Galaxy and back. Latest release is a beta (4.0.0-beta.4, 2026-12). Windows. Apache-2.0; some bundled components have separate terms.

## Map, mod, archive, and asset tools

- [CascLib](https://github.com/ladislav-zezula/CascLib) - C++ library for reading CASC storage, the format of installed Blizzard game data. MIT.
- [s2repdump](https://github.com/sc2-arcade-watcher/sc2-repdump) - Python command-line tool and library that prints JSON from custom-game replays: the map and dependency versions the game loaded, game attributes, chat, and player banks rebuilt as `SC2Bank` XML. Python 3.14. MIT. By the list maintainers. Its README describes it as a slow reference implementation for prototyping, not recommended for production use on large replay sets.
- [Sc2Depot.NET](https://github.com/ipax77/Sc2Depot.NET) - Offline library and command-line tool for reading Battle.net depot files and exporting game summaries (`.s2gs`), map headers (`.s2mh`), map information (`.s2mi`) and matchmaker headers (`.s2qh`) to JSON. .NET 10. MIT.
- [StormLib](https://github.com/ladislav-zezula/StormLib) - Library for working with Blizzard MPQ archives, the container format of `.SC2Map` and `.SC2Mod` files. MIT.
- [WhiteoutLib](https://github.com/FernandoS27/WhiteoutLib) - Library for building tools that handle Blizzard model, texture and storage formats, including M3 and DDS read/write and StarCraft II CASC reading. C++, with a Rust crate. Its README says it is in beta. BSD-3-Clause, plus an AI-derived works notice.

## Art, models, audio, and cinematics

- [m3addon](https://github.com/SC2Mapster/m3addon) - Blender add-on for `.m3` models; predecessor of M3Studio. Its README marks it obsolete and says it does not work with Blender newer than 3.6. GPL-2.0. **Archived / historical.**
- [M3Studio](https://github.com/Solstice245/m3studio) - Blender add-on for importing and exporting `.m3` models and `.m3a` animations. Its add-on metadata requires Blender 3.0 or newer; no tagged releases. By John Wharton (Solstice245). GPL-2.0. Its repository description says WIP. **WIP.**
- [SC2 Asset Catalog](https://github.com/TeamAntioch/sc2-asset-catalog) - Searchable catalogs of doodads, music and cinematic sets, including a "Doodad Finder" that takes plain-language queries. Node.js 22.18 or newer. Code MIT, catalog data CC BY 4.0.
- [StarMods.space gallery](https://starmods.space/gallery) - Community site with model screenshots and unit stats, top-down map screenshots, and a [glossary](https://starmods.space/glossary) of units and upgrades for selected mods. Operated by Vise; stated continuation of the retired Asset Explorer.
- [WhiteoutFlakes](https://github.com/FernandoS27/WhiteoutFlakes) - Desktop viewer and model editor for Blizzard game assets, including StarCraft II `.m3`/`.m3a` models and `.dds` textures; converts between `.m3` and Warcraft III `.mdx` and can commit a model into a StarCraft II map or mod. Windows, Linux and macOS releases. BSD-3-Clause, plus an AI-derived works notice.

## Examples, templates, and reusable projects

- [SC Evo Complete](https://github.com/TeamKoprulu/SCEvoComplete) - Mod that adds Brood War units to StarCraft II; successor of SC2plusSCBW. Launcher releases are Windows executables. MIT for the project's own files. By the list maintainers.
- [SC2 Mapping Reference](https://github.com/TeamAntioch/sc2-mapping-reference) - Gallery of terrain scenes and doodads with downloadable sample maps, most from the Weekly Terraining Exercises. [Live site](https://sc2-mapping-reference.vercel.app/). MIT covers the code only; sample maps belong to their individual authors.
- [Undead Assault 3](https://github.com/DrSuperGood/SC2-UA3) - Source of a complete custom map and its assets mod, published for others to continue. Its README says maintenance has been largely discontinued. GPL-2.0. **Unmaintained.**

## Documentation and technical references

- [s2protocol](https://github.com/Blizzard/s2protocol) - Blizzard's Python library for decoding replay files, including the map and game details recorded in a replay. MIT.
- [SC2 file format docs](https://github.com/sc2-arcade-watcher/sc2-file-format-docs) - Partial, reverse-engineered documentation of SC2 file and archive formats (MPQ, CASC, map and replay components). Docs CC BY 4.0, code and schemas MIT. By the list maintainers.

## Publishing and testing

- [Arcade Watcher](https://discord.com/discovery/applications/672155669633171488) - Discord app that posts a message when a lobby opens for an Arcade map you follow, in a server channel or by direct message. Operated by Vise as part of StarMods.space on a best-effort basis; it continues the retired sc2arcade.com bot of the same name. See its [terms](https://starmods.space/terms.html). Discord only. Source not published.
- [Blizzard End User License Agreement](https://www.blizzard.com/en-us/legal/fba4d00f-c7e4-4883-b8b9-1b4500a402ea/blizzard-end-user-license-agreement) - Governs use of the game editors; see the Game Editors section. Last revised 2024-03-21.
- [Custom Game Acceptable Use Policy](https://www.blizzard.com/en-us/legal/bd8d986a-7084-45bb-b19e-112adf878b84/custom-game-acceptable-use-policy) - Blizzard's rules for published custom games. Last updated 2020-01-21.
- [SC2Arcade](https://sc2arcade.com/) - Browser for published Arcade maps and open lobbies, useful for checking how a published map is listed. Operated by the list maintainers.
- [SCNexus](https://scnexus.net/en) - Desktop manager and Workshop for distributing, installing and updating custom campaigns, maps and mods, with packaging documentation for creators. Workshop downloads require sign-in; publishing requires creator approval. Windows 10/11 x64; the English site is partly translated. Desktop app BSD-3-Clause. By the list maintainers.
- [StarCraft II Editor Map Publishing](https://us.forums.blizzard.com/en/sc2/t/starcraft-ii-editor-map-publishing-update-feb-24-2026/30688) - Official Blizzard forum post on Editor map publishing; publishing was re-enabled on 2026-02-24.

## Communities and help

- [Editor Discussion forum](https://us.forums.blizzard.com/en/sc2/c/editor-discussion/12) - Official Blizzard forum category for editor questions.
- [SC2 Mapster Discord](https://discord.com/servers/sc2-mapster-271701880885870594) - Long-running Discord server for developing and discussing StarCraft II custom content.

## Contributing

Suggestions and corrections are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Resources close to qualifying are tracked in the [Watchlist](WATCHLIST.md).

## License

The list itself is dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Linked resources keep their own licenses.

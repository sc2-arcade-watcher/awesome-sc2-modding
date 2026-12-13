# Contributing

Suggestions, additions and corrections are welcome. Open an issue or a pull request.

## Inclusion criteria

An entry should:

- Help people make StarCraft II maps, mods, Arcade games or related tooling. SC2 AI bot development is covered by the [AI Arena](https://github.com/aiarena) organization. Competitive-play resources are out of scope unless they directly help creators.
- Be publicly available at a stable, canonical URL: the project's own page or repository, not a mirror or a reupload, unless the original is gone. Closed-source tools are accepted if they are distributed through the author's own channel and the entry says the source is not published. Private or unreleased projects are not listed.
- Be useful today, or be clearly labelled as unmaintained, archived or historical.
- Be usable as published. A project whose author describes it as pre-release or not yet published goes to the [Watchlist](#watchlist).
- If it is software people install or run: include a license file for its own code, or be closed source and say so. A license named only in a README does not count. Custom and non-OSI licenses are accepted and described as such. References, data snapshots and services are listed with their license status stated.
- Tools that load code into the Editor process are accepted when the entry says so and names the Editor build they target. Tools that read or modify the running game client are not listed.

Every entry meets the same bar regardless of who maintains it, including projects by the list maintainers.

## What to include in a suggestion

- **Canonical URL**
- **Short description**: one factual sentence on what it is and why a creator would use it.
- **Current status**: for example active, work in progress, unmaintained, archived, community-maintained, or specific to a game build or region. A status label needs a dated source (release notes, last commit, a maintainer statement). A README statement is acceptable if the entry attributes it.
- **License and attribution**: the license, if any, and who made it. Listing a resource does not grant permission to use its assets. Check the creator's terms.
- **Section**: where it fits in the [README](README.md#contents).
- **Affiliation**: if you maintain or operate the resource you are suggesting, say so. Entries by the list maintainers are marked in the README.

## Corrections and removals

If a link is broken, a status is out of date or a description is inaccurate, open an issue or PR with the correct information and a source.

Entries are removed when the link is dead and no canonical replacement exists, or when they no longer meet the criteria. They are relabelled when the author declares the project archived or unmaintained.

## Watchlist

The [Watchlist](WATCHLIST.md) tracks in-scope resources blocked by one issue their author can fix, such as no release, no license file, or a licensing question the author documents publicly. When someone shows, in an issue or pull request, that the blocker is fixed (a release link, a license file), the entry is reviewed against the full criteria above. Entries are removed when the project disappears or is archived, or when a second blocker appears. The Watchlist is not rechecked on a schedule.

## Maintenance

After each StarCraft II patch, and otherwise when convenient, a maintainer runs the link check manually, rechecks entries that name a game build and every status label, and updates the dates in the README. Each check is recorded in the [verification log](https://github.com/sc2-arcade-watcher/awesome-sc2-modding/issues/1). The README's dates cover the main list only.

## Style

- Format: `- [Name](url) - Description. Platform limits. License or "Source not published". Source of the label. **Label.**` Omit parts that don't apply.
- Dates use `YYYY-MM-DD`, or `YYYY-MM` next to a version. Give a version only when it signals status (beta, release candidate).
- Name the author only when the URL doesn't show it or the license requires credit.
- Keep descriptions neutral; no marketing language.
- One entry per resource, in the most relevant section. Sort entries alphabetically within a section.

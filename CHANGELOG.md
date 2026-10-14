# Changelog

This repository hosts documentation and issue tracking, not the plugin source, so it isn't the system of record for release history. Each plugin's marketplace listing maintains its own authoritative version history:

- [JetBrains Marketplace — Versions](https://plugins.jetbrains.com/plugin/29570-justclock/versions)
- [VS Code Marketplace — Version History](https://marketplace.visualstudio.com/items?itemName=Radeal.radeal-projecttimer)
- [Open VSX Registry — Versions](https://open-vsx.org/extension/Radeal/radeal-projecttimer)
- [Visual Studio Marketplace — Version History](https://marketplace.visualstudio.com/items?itemName=Radeal.ProjectTimer)

Notable changes that affect all three plugins at once (API/sync behavior, account-level features, breaking changes), as well as changes to the web panel, will be summarized here going forward, in [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.

## [Unreleased]

_Nothing to report yet - this section collects changes that have not shipped._

## 2026-10-14

### Web panel

#### Added

- **Project aliases** ([#1](../../issues/1)) - a per-account setting (Account > Project Aliases) that maps one project name onto another, e.g. `GenialProject` -> `Genial`, so time reported under different names from different IDEs is counted as one project. Aliases apply from the moment they are created and are not retroactive; records created through an alias keep the originally reported name, shown under the project name in the records list. No plugin update is required - plugins keep sending the name they always sent.

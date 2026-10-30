# FolderView Plus Wiki

<p align="center"><img src="https://raw.githubusercontent.com/wiki/alexphillips-dev/FolderView-Plus/images/banner.png" alt="FolderView Plus banner"></p>

FolderView Plus is a folder-first organization and management plugin for Unraid. It groups Docker containers, virtual machines, and Dashboard items into readable nested folders while adding guided setup, automation, runtime actions, backups, privacy controls, diagnostics, and recovery tools.

> **Documentation scope:** this Wiki documents **2026.10.30.02**, including the Docker detail-refresh correction for repeated autostart animations with or without Aurora, NeoRaid host-theme recognition, Aurora Settings control sizing and icon alignment, safer rules/import/recovery/icon handling, and corrected support-bundle privacy checks. Existing update cleanup, folder, backup, migration, and privacy workflows remain covered. Update and hard-refresh before troubleshooting. See [theme compatibility](Compatibility-and-Performance#optional-integrations) and [Docker troubleshooting](Troubleshooting#docker-autostart-switches-keep-animating-or-the-list-rebuilds-while-idle).

This wiki is written for users first. Start with the path that matches what you are trying to do:

| I want to… | Start here |
| --- | --- |
| Install the plugin safely | [Installation and Upgrades](Installation-and-Upgrades) |
| Set it up for the first time | [Getting Started](Getting-Started) |
| Understand every Settings area | [Settings Reference](Settings-Reference) |
| Create, nest, and order folders | [Folder Management](Folder-Management) |
| Customize a folder | [Folder Editor](Folder-Editor) |
| Organize many items automatically | [Automation, Rules, and Templates](Automation-Rules-and-Templates) |
| Protect or move my configuration | [Backup, Recovery, and Migration](Backup-Recovery-and-Migration) |
| Move from FolderView3 | [FolderView3 Migration](FolderView3-Migration) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Prepare a useful support request | [Logs, Diagnostics, and Support](Activity-Diagnostics-and-Support) |
| Contribute code or translations | [Development and Architecture](Development-and-Architecture) |

## What FolderView Plus can organize

- **Docker:** FolderView, Host list, and Command views; folder-level actions; health summaries; privacy masking; Docker start order.
- **Virtual machines:** nested organization, actions, health/resource summaries, autostart visibility, and Dashboard grouping.
- **Dashboard:** saved Docker and VM folders rendered as cards with multiple layouts, previews, expansion memory, and quick controls.
- **Settings:** Basic folder management plus grouped Advanced Operations, Bulk assignment, Rules, Docker start order, Themes, Appearance, Recovery, Diagnostics, and Logs workspaces.

## Recommended first session

1. [Install the stable release](Installation-and-Upgrades#install-the-stable-release).
2. Open `Settings -> FolderView Plus`.
3. Run the [Setup Assistant](Setup-Assistant), or create two or three folders manually.
4. Check the layout on Docker, VMs, and Dashboard.
5. Create a [manual recovery snapshot](Backup-Recovery-and-Migration#create-and-manage-snapshots).
6. Add rules or bulk assignments only after the manual layout behaves as expected.

## Important safety notes

> **Uninstall warning:** uninstalling deletes `/boot/config/plugins/folderview.plus`, including FolderView Plus configuration, local backups, saved templates, uploaded icons, and overrides. An environment export does not contain every file in that directory. For complete preservation, copy the entire directory off-server before uninstalling. Normal updates preserve it.

> **Public support warning:** review every diagnostic preview before sharing it. Use a sanitized support bundle for public reports and never post credentials, tokens, cookies, private URLs, or raw configuration exports.

## Requirements and support

- Unraid 7.0.0 or newer.
- A current major Chrome, Edge, Firefox, or Safari browser.
- Stable releases come from `main`; `dev` is for directed prerelease testing.
- [GitHub issue forms](https://github.com/alexphillips-dev/FolderView-Plus/issues/new/choose)
- [Unraid community support thread](https://forums.unraid.net/topic/197631-plugin-folderview-plus/)
- [Latest releases](https://github.com/alexphillips-dev/FolderView-Plus/releases)

## Project and license

FolderView Plus is released under the [MIT License](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/LICENSE.md). Development is hosted at [alexphillips-dev/FolderView-Plus](https://github.com/alexphillips-dev/FolderView-Plus). If the plugin is useful to you, optional project support is available through [Buy Me a Coffee](https://buymeacoffee.com/alexphillipsdev).

The wiki describes the latest current behavior. The source repository remains authoritative for technical contracts, while [GitHub releases](https://github.com/alexphillips-dev/FolderView-Plus/releases) record version-specific changes.

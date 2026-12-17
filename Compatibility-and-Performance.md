# Compatibility and Performance

## Supported platform

Settings, Docker, VMs, and Dashboard can initialize and save server preferences when browser storage is blocked. Browser-local expansion, picker history, offline preference replay, and local diagnostic captures need browser storage to survive reload. If Docker, VM, or Dashboard capture reports that it could not save, allow storage for the Unraid site and capture again.

- Unraid 7.0.0 or newer.
- Current major Chrome, Edge, Firefox, and Safari/WebKit.
- Latest stable FolderView Plus release is supported; `dev` is best-effort prerelease testing.

## Runtime surfaces

### Docker

FolderView Plus supports the current legacy Docker-table surface and protects unknown/future native surfaces with safe mode. FolderView, Host list, and Command are the supported plugin views on compatible pages.

Docker runtime reads use capability detection instead of assuming a particular Unraid version or schema. On a compatible legacy page, the preferred path is GraphQL state enrichment over the existing native/PHP inventory. The PHP snapshot remains the automatic fallback and native Unraid controls remain authoritative for actions.

| Detected condition | FolderView Plus behavior |
| --- | --- |
| Compatible API and full container query | Uses API-first runtime-state reads. |
| Compatible targeted container query | Uses a targeted read after lifecycle actions when an ID is available. |
| API endpoint absent or legacy host | Uses the PHP snapshot path without requiring configuration. |
| Introspection denied but supported operations work | Uses operation probing and only enables confirmed capabilities. |
| Permission denied or required query unavailable | Disables the unsupported API read path for the page lifecycle and falls back. |
| Partial data, rate limit, or service outage | Preserves known metadata, applies a bounded retry cooldown, and uses fallback. |
| Schema drift or API identity mismatch | Keeps native/PHP inventory authoritative. Conflicting IDs or ambiguous shortened IDs leave enrichment unapplied. Genuine native inventory changes trigger normal reconciliation. |
| Unknown/future native Docker surface | Leaves the host UI untouched and reports safe-mode compatibility evidence. |

### Virtual machines

VM grouping depends on recognizable native VM rows and host actions. VM UUIDs distinguish same-name replacements. If Unraid cannot verify a VM's state, the VM page, Quick finder, and Dashboard show **Unknown**. FolderView Plus waits for a known state before offering or confirming its power actions.

### Dashboard

Dashboard cards use the saved Docker and VM folder maps and update runtime details only for matching native identities. Layout and visibility choices apply to the affected widget. If an individual folder cannot render, unrelated widgets and native controls remain available.

## Upstream compatibility monitoring

Upstream compatibility review is manual. The scheduled compatibility monitor and workflow-health watchdog have been retired and no longer create or update GitHub issues. Explicit review tools remain available for public Unraid OS/PHP, Docker/VM/Dashboard webGUI, Docker API/native-page, Community Applications, and plugin-manager contracts.

The reviewed Docker API reference baseline acknowledges Unraid API `v4.37.3`. This is a reference for manual review, not a runtime version requirement: the plugin discovers supported operations and permissions locally. Consult the repository's current baseline before comparing upstream changes.

Maintainers inspect upstream differences, update isolated fixtures where needed, and complete prerelease qualification. Review tools never approve or rewrite the baseline automatically. PHP profile checks are run explicitly in isolated environments; no live Unraid server or stored server credentials are used. Weekly isolated browser fixtures and scheduled security scans continue, and their results are reviewed directly in GitHub Actions.

## Optional integrations

- **Compose Manager:** supported where compatible metadata/markup exists; report versions and install order for conflicts.
- **Custom themes:** use Auto/Host to follow supported host palette variables; Safe/High contrast provide recovery palettes. Imported themes and saved profile customizations are separate layers.
- **Custom CSS/JS:** legacy roots remain compatible, but third-party code is outside normal support boundaries until reproduced without overrides.
- **User Scripts:** custom folder actions can invoke installed scripts; script behavior itself belongs to that plugin/script.

### Aurora Theme

FolderView Plus inherits supported Aurora colors, surfaces, borders, fonts, and button shapes in Auto and Host modes. Docker folder toolbar buttons match the native Aurora action-button sizing. **Advanced -> Themes** recognizes Aurora's enabled colors stylesheet separately from imported managed themes, including with Aurora's Page enhancements disabled.

Aurora **2026.10.27.1922** recognizes `folderview.plus`. Its [reviewed implementation](https://github.com/Tunefish92/Aurora-Theme/blob/c9e9063da644530fd5aa69921723e12a498c001c/plugin/src/scripts/enhance.js) skips its competing Docker renderer and selected Dashboard handlers when Plus owns those surfaces. Use current versions of both plugins and hard-refresh after updating. This source review is not certification of every host, theme option, or viewport.

Older Aurora builds without Plus recognition can move stored rows or apply compact layouts to folder rows. Disabling **Page enhancements**, applying, and hard-refreshing remains a temporary comparison or workaround for those builds; colours, fonts, and navigation can remain enabled. Current builds do not require that blanket workaround solely because Plus is installed.

Plus **2026.10.27.05** also fixes an independent idle Docker refresh loop caused by equivalent runtime responses arriving in different entry orders. Update Plus before attributing column movement to Aurora. If movement remains, record the exact Basic/Advanced view and theme settings, leave Docker visible for 60–90 seconds, then export a sanitized support bundle from Settings. See [idle column movement](Troubleshooting#docker-columns-shift-left-and-right-while-idle).

Theme authors should use the repository's [layout ownership contract](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/THEME_API_CONTRACT.md#layout-ownership-for-theme-integrations). Test Docker, VMs, Dashboard, and Settings separately before enabling a new integration.

Stable **2026.10.30.05** fixes another idle Docker refresh loop caused by incomplete or conflicting deferred container details. Repeated autostart animations can occur without Aurora and in multiple browsers. Update Plus and hard-refresh before retesting; the corrected merge preserves accepted identities, membership facts, and newer state. Aurora Settings buttons also ignore unsuitable icon-only header controls when adapting size, with centered icons and readable caption spacing.

In **2026.11.13.05**, Aurora's extra Docker page heading/description/support beta chip and extra folder-editor heading are hidden from startup. The editor's own title remains visible, and other themes retain their headers. Docker status labels use the Application column's available width while narrow-column overflow handling stays active. These adjustments do not require disabling Aurora colors or Page enhancements.

### NeoRaid

FolderView Plus recognizes an active same-origin NeoRaid color stylesheet separately from the native Unraid base and imported managed themes. It follows light/dark changes and retains readable Update Available badges, usable native Sort controls, and larger touch controls. Sanitized bundles include only bounded mode, density, corner, and font options.

Compatibility fixtures use [NeoRaid 2026.10.27c](https://github.com/veaceslavmafteiaevoluta/neoraid/tree/0b9dded5ce781e20170b912938a0bb4b7ab48eb0). These synthetic checks do not certify every future theme release or server setup. After updating, hard-refresh and check Settings, Docker, VMs, Dashboard, and theme switching with your chosen NeoRaid options.

## Legacy Folder View compatibility

Eligible imports, labels, regex, icons, and override roots from `folder.view`, `folder.view2`, and `folder.view3` remain supported. Stable selector contracts receive at least a two-stable-release deprecation window before removal after notice.

Active Folder View 2/3 runtimes must not co-own the same Unraid pages. FolderView Plus detects either install order, pauses its Docker/VM/Dashboard injection, preserves saved data, and keeps Settings available. Keep FolderView Plus installed, migrate/back up old data, remove only the detected legacy plugin, and refresh. A resolved banner confirms that FolderView Plus can reactivate.

This legacy-conflict pause is distinct from native-Docker safe mode. Legacy conflict is caused by a known co-installed plugin; native safe mode is caused by an unknown or future host surface.

## Performance profiles

| Profile | Recommended for | Behavior |
| --- | --- | --- |
| Standard | Small/normal layouts | Normal motion/refresh behavior; no profile-specific expansion cap. |
| Adaptive | Most medium/large servers | Adds safeguards based on size and measured render cost. |
| Maximum performance | Very large or constrained clients | Reduced motion, deferred preview work, smallest restore limit, longest minimum refresh interval. |

Profiles do not remove members or folder data.

## Deferred previews

Open **Settings → FolderView Plus → Basic → Docker** or **VMs**, then **Filters and view settings → Runtime**. Turn on **Defer large previews** and choose a **Preview threshold**. The default is 30 members per folder. You can set it from 10 to 200. **Maximum performance** enables deferral automatically. **Adaptive** can enable it for a large library or a slow render.

With deferral active, a folder that starts collapsed and meets the threshold can wait to build its preview while it is far offscreen. Scroll toward the folder, move the pointer over its row, focus a control in it or tap the row to load the preview. Folder counts and actions remain available. The preview uses the latest member state, and multi-row previews adjust when their available width changes. To compare with immediate loading, choose **Standard** and turn off **Defer large previews**.

## Startup loading

The folder editor loads the member list alongside saved preferences and cancels unfinished reads when you leave. Settings loads [Setup Assistant, Bulk assignment and migration tools](Settings-Reference#settings-modes) when needed. A failed download can be retried without restarting the whole page. Docker prepares its scripts while checking compatibility and waits for custom scripts before grouping rows. Dashboard loads the graph libraries the first time a preview needs them.

Settings prepares the saved folder lists first. Initial inventory updates wait for the page to finish starting and for translations to load or reach their timeout. Manual and diagnostic refreshes still wait for current runtime data. Docker can apply several status changes together. With **Live auto-refresh** on, VMs and Dashboard can use changed data returned by the first check and skip a second request.

Configuration-only editor reads and saves avoid unnecessary Docker/VM service initialization. An unchanged existing-folder Submit leaves without writing; actual changes still wait for confirmed persistence and required Docker order synchronization. These changes reduce avoidable startup/save work without promising a fixed time on every server. See [Folder Editor](Folder-Editor#editor-actions-and-inheritance) and [slow-editor troubleshooting](Troubleshooting#folder-editor-submit-is-slow).

## Scale model

Deterministic performance fixtures cover:

| Scenario | Folders | Members |
| --- | ---: | ---: |
| Small | 25 | 50 |
| Normal | 100 | 500 |
| Extreme | 250 | 2,000 |

Benchmarks measure native-row visibility, grouping, Settings bootstrap, editor opening, lifecycle reconciliation, Update All, DOM size, observer callbacks, retained heap after navigation, and bootstrap requests.

Full production-script startup fixtures also cover Settings and Docker cold/warm loads, German/Arabic, zero missing translation keys, rendering completeness, and a representative 23-folder/51-container library alongside small/normal/extreme cases. Docker centers the completed tree once to reduce repeated measurements. Normal editor opens use cached versioned scripts; explicit recovery retries request fresh scripts. Support bundles expose aggregate startup timings without workload identities. Synthetic results do not measure a real server's PHP or network latency.

Separate [desktop and phone profiles](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/runtime-performance-budgets.md) cover Settings, Docker, VMs and Dashboard with 100 folders and 500 members. The phone profile uses a narrow, touch-enabled Chromium window. It measures layout and interaction on the test machine and cannot predict the speed of a physical phone.

Routine component and production benchmark inventories are capped at **500 resources**. The retained 2,000-resource extreme scenario is excluded and recorded in reports; its timing qualification remains unresolved. A maintainer can explicitly request a larger investigation. Keeping an extreme fixture does not mean every release ran or passed it.

Hosted validation selects benchmarks for performance-sensitive changes. Settings-only or Docker-only changes select that production surface; shared changes select both. VM/Dashboard changes retain component and functional coverage. Exhaustive theme checks are scheduled or explicitly requested, while releases retain focused light/dark desktop/mobile checks. Workspace performance checks follow the owner's explicit instructions separately from hosted CI. Timing failures require investigation and a focused retry, not an automatic budget increase.

## Tune a large installation

1. Select Adaptive.
2. Enable **Defer large previews** and choose a **Preview threshold** appropriate for your larger folders.
3. If **Live auto-refresh** is enabled, try a longer interval than the 20-second default.
4. Reduce collapsed preview depth and graph work.
5. Use Compact Matrix only when density helps readability.
6. Remove broad custom CSS and long-running custom JS.
7. Run Diagnostics performance retest after each major change.

## Browser and responsive checks

Check Docker WebUI profile menus with the native or Aurora theme at wide and narrow widths. At wider widths, compare the first profile's alignment with its parent menu row. At narrow widths, check the above-or-below position, scrolling, and keyboard focus. On touch-capable devices, check that Command View member actions remain easy to tap as they wrap.

When reporting rendering problems, test:

- 100%, 125%, and 150% zoom.
- Desktop and smartphone widths.
- Light and dark themes.
- Reduced motion.
- A second supported browser.
- A clean session without custom overrides.

> **Screenshot placeholder — responsive comparison**
>
> Capture the same fictional Docker folder at desktop and smartphone widths with Privacy enabled. Include the WebUI profiles submenu and Command View touch controls.

Synthetic Chromium, Firefox, and WebKit fixtures model supported pages and representative viewport and theme combinations. Check the affected workflow on your own Unraid host after updating, especially with optional themes, overrides, or a reverse proxy.

## Support boundaries

Unraid core defects, third-party theme/plugin code, browser extensions, and custom scripts are not maintained by FolderView Plus. Reports are still useful when they identify a reproducible integration conflict and include versions plus diagnostics.

Authoritative technical references: [Compatibility](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/COMPATIBILITY.md) · [Docker API integration](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/unraid-docker-api-integration.md) · [Performance budgets](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/runtime-performance-budgets.md)

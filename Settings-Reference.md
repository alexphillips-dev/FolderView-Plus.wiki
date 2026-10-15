# Settings Reference

Open `Settings -> FolderView Plus`. Settings search matches visible labels and common aliases; change search scope to include all Advanced workspaces when needed.

## Settings modes

| Mode | Purpose |
| --- | --- |
| Basic | Everyday Docker/VM folder lists, search, filters, sorting, add, import, export, clear, folder defaults, view/display preferences, and Setup Assistant. |
| Advanced | Workflows: Operations, Bulk assignment, Rules, Docker start order. Appearance: Appearance. Support: Recovery, Diagnostics, Logs. |

Preferences save automatically. Operations that can replace or delete configuration use a separate preview, confirmation, safety backup, or progress flow.

On desktop, select a section from the grouped left navigation rail. On a phone, use the section picker above the content. Sections show their full contents; old Compact/Expand section controls are removed.

> **Screenshot placeholder — current Advanced navigation:** capture the grouped rail and mobile picker in stable 2026.10.05.03 with fictional configuration. The previous Advanced image no longer represents this layout.

## Basic Docker and VM controls

Each type has its own folder map and preferences.

- **Search folders:** filters the visible Settings table without deleting anything.
- **Filters/View settings:** opens layout, badges, runtime, defaults, Dashboard, health, privacy, and column controls.
- **Add folder/group:** creates one folder, preconfigured groups, or your own saved group of folder names and icons. Open a created folder's editor for its hierarchy, membership, and other settings. See [Create a folder](Folder-Management#create-a-folder).
- **Setup Assistant:** starts guided setup or migration.
- **Export all:** downloads the selected type's configuration.
- **Import:** validates and previews an import.
- **Clear:** creates a safety point and removes the selected folder configuration after confirmation.
- **Sort:** Created order, Created newest, Created oldest, Last updated, Manual, Name A–Z, or Name Z–A.
- **Quick filters:** Pinned, Stopped, Empty, No rules, and Has updates where supported. These filter Settings temporarily; they do not delete or reorder folders.
- **Order controls:** desktop drag handles/arrows in Manual mode plus Mobile reorder for touch/small screens.
- **Hierarchy controls:** Tree scan, Tree repair, and inline tree undo/redo.
- **Folder defaults:** Edit folder defaults opens the saved Docker/VM starting profile directly. Save as defaults changes future folders; Apply to all explicitly updates existing folders; Clear removes the saved starting profile.

Each Basic source has a responsive toolbar with search, sort, Add Folder Group, Export all, Import, Restore, and Clear. Folder names include direct-member and immediate-child counts. The former Path bar and redundant Filters button are removed; **Filters and view settings** remains available from its heading.

**Advanced -> Logs** records recent operations. **What Changed** displays categorized notes for the installed version and can be dismissed without changing settings or update state.

## Shared view settings

| Group | Setting | Default / choices | What it changes |
| --- | --- | --- | --- |
| Layout | Application/name width | Compact, Standard, Wide | Space reserved for names on runtime pages. |
| Layout | Hide empty folders | Off | In Manage Folders, hides a folder only when it and every descendant have no effective containers or VMs. Populated child branches keep their ancestors visible. |
| Status | Calculation | Summary or Dominant | How member state becomes a folder state. |
| Status | Display detail | Simple, Balanced, Detailed | Amount of status information shown. |
| Status | Trend and attention accent | On | Adds state-change context and visual attention. |
| Status | Stopped warning threshold | 60%, range 0–100 | Warning point for stopped-member summaries. |
| Badges | Running | On | Shows running counts. |
| Badges | Stopped | Off | Shows stopped counts. |
| Badges | Updates | Docker only, on | Shows update availability. |
| Runtime | Live refresh | Off | Periodically reconciles runtime state. |
| Runtime | Refresh interval | 20 seconds, range 10–300 | Frequency when live refresh is enabled. |
| Runtime | Performance profile | Standard, Adaptive, Maximum | Motion, preview, refresh, and restoration safeguards. |
| Runtime | Lazy preview | Off | Defers heavier preview work beyond a threshold. |
| Runtime | Lazy threshold | 30, range 10–200 | Folder/member scale at which lazy preview begins. |
| Runtime | Theme compatibility | Auto, Host, Safe, High contrast | How runtime colors/tokens are resolved. |

Docker also provides `FolderView`, `Host list`, and `Command` page-view modes.

## Dashboard settings

Docker and VM widgets support Classic, Legacy, Full Width, Accordion, Inset, Compact Matrix, and Embossed layouts. Controls also cover expand toggle, dimmed collapsed cards, folder labels, and privacy masks. Docker additionally supports native or advanced preview context, click or hover trigger, graph selection, and graph time window.

## Health settings

- Health cards are enabled by default.
- Runtime summary badges are optional.
- Docker offers strict, balanced, and lenient scoring presets, stopped thresholds, update handling, and all-stopped handling.
- VM health uses warning/critical vCPU and memory thresholds. Defaults are 16/32 vCPU and 32/64 GiB.

The centered Docker **Alerts** group shows the update button only when the folder has available updates. **Health details** opens readable member/update/score cards with an inline score such as 85/100, policy thresholds, and reasons. Status color supplements the written health label. The footer includes the matching health filter and Close; long details scroll inside the dialog.

## Privacy settings

Docker can mask names/icons, LAN IPs, ports, volume paths, image registries, public IPs, network interfaces, and external URLs. VM privacy can mask names/icons, disk paths, MAC addresses, public IPs, network interfaces, and external URLs. See [Privacy](Privacy).

## Settings-table columns

Required columns include Order, Name, and Actions. Optional Docker columns include Members, Status, Rules, Last changed, Pinned, and Alerts. Optional VM columns include Members, Status, Rules, Last changed, Pinned, Autostart, and Resources. Column visibility and widths are presentation preferences; they do not alter folder data.

## Advanced workspace map

| Workspace | Contains |
| --- | --- |
| Bulk assignment | Docker/VM destination, member table, folder/status filters, move preview, confirmation, and retry/undo. |
| Rules | Ordered auto-assignment rules, simulator, conflicts, and troubleshooting. |
| Recovery | Readiness summary, manual/scheduled snapshots, chooser-based compare, restore, download/delete, environment import/export, and Undo latest change. Additional tools offers installed/full-export FolderView3 migration with replacement preview; server-recorded outcomes appear in Logs. |
| Operations | Folder runtime actions and reusable templates. |
| Docker start order | Docker autostart order from folders or custom batches. |
| Appearance | Named profiles with Global/Docker/VM/Dashboard scopes, managed themes, token editing, imports/updates, preview, and custom CSS. |
| Diagnostics | Health, recommended repairs, performance retest, runtime captures, integrity, update check, issue report, and support bundle preview/export. |
| Logs | Up to 100 browser-local actions and selected server-recorded events for 30 days, with clear and refresh controls. |

Appearance also provides color preset previews, **Undo preset preview**, and **Save as new profile**. Preview changes are not persisted until saved. See [Appearance profiles](Appearance-Icons-and-Themes#appearance-profiles).

## Recovery schedule reference

New Docker and VM schedules are enabled every hour with retention of 25 snapshots. Existing saved schedules keep their enabled state and interval. Interval accepts 1–168 hours and retention accepts 1–200. The five-minute cron poll only checks whether a type is due. **Run scheduler now** runs that due-check; it does not override the configured interval. Routine moves, reorders, preference changes, and pins do not create one snapshot per action.

Restore Latest skips zero-folder snapshots. Direct restore remains available when an empty selected snapshot is intentionally required. See [Backup, Recovery, and Migration](Backup-Recovery-and-Migration).

## When a setting seems not to save

1. Wait for the operation or progress surface to finish.
2. Reload Settings and confirm the normalized value.
3. Check Advanced Logs for a failure.
4. Look for a stale-page or conflict banner.
5. Run Diagnostics before retrying destructive operations.

Next: [Folder Management](Folder-Management) · [Compatibility and Performance](Compatibility-and-Performance)

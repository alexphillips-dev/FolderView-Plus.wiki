# Backup, Recovery, and Migration

FolderView Plus provides Docker/VM snapshots, portable environment exports, import previews, comparisons, restore, undo, and migration tools. These tools have different scopes. Use the matrix below before assuming one file protects everything.

> **Screenshot placeholder — current Recovery:** capture readiness, restore and backup actions, selectable snapshot history, and backup policy on the current stable release. The older Recovery screenshot is retained only as a historical asset.

## Choose the right protection

| Method | Includes | Does not include | Best use |
| --- | --- | --- | --- |
| Docker or VM snapshot | Selected type’s folders and saved preferences. Some safety snapshots also include that type’s saved templates. | Other type, Theme Workspace, custom-icon files, and recovery history. | Fast rollback for one type. |
| Environment export | Docker folders/preferences, VM folders/preferences, and Theme Workspace data. | Saved folder templates, custom-icon binaries, snapshot/history files, request token, diagnostics/security history, legacy override roots outside Theme Workspace, and the reinstallable icon-pack archive. | Portable configuration migration. |
| Full plugin-directory copy | Everything currently stored under `/boot/config/plugins/folderview.plus`. | Docker/VM application data, which FolderView Plus never owns. | Uninstall, flash-device replacement, and complete disaster recovery. |

An environment export is a portable configuration export, not a byte-for-byte backup. For complete preservation, copy `/boot/config/plugins/folderview.plus` to another system or storage device.

> **Security:** snapshots and exports contain real names, settings, paths, URLs, and other private configuration. They are not sanitized support bundles. Store and share them as secrets.

## Create and manage snapshots

Open `Advanced -> Recovery`, choose Docker or VM, and use **Create Backup Now**. Readiness and policy are shown above a history table separating date, reason, folder count, and filename. Select a row for restore/download/delete, or show all history. Snapshot history supports:

- Restore a selected snapshot.
- Restore Latest.
- Download.
- Compare with current state or another snapshot.
- Delete one snapshot or delete all snapshots for the selected type.
- Include and restore that type's preferences.

Before deleting one or all backups, check the selected type and history. If the list changes while you are confirming, deletion stops. Refresh the list and review it again.

Manual and scheduled snapshot requests normally skip an empty folder map. Safety reasons used by transactional operations may retain an empty snapshot when that state is important to rollback.

Snapshots created within the same second remain separate and sort by their recorded creation time. Rapid manual backups must not overwrite an earlier recovery point.

**Restore Latest** ignores snapshots containing zero folders so an empty history entry does not unexpectedly erase a working layout. A zero-folder snapshot remains visible, and direct restore is available when you deliberately select it and confirm that an empty configuration is the intended result.

## Scheduled backups

Schedules are stored separately for Docker and VMs.

| Setting | Default | Allowed range |
| --- | ---: | ---: |
| Enabled | Yes for a new setup | On/off |
| Interval | 1 hour for a new setup | 1–168 hours |
| Retention | 25 snapshots | 1–200 snapshots |

The installer registers a cron poll that runs every five minutes. That poll does not create a snapshot every five minutes; it checks whether the selected type's configured interval is due. **Run scheduler now** invokes the same due-check immediately. Retention is applied per type after a new snapshot is written. Scheduled runs and **Run scheduler now** run only when the installation is available. If an update or removal is in progress, a backup run can be skipped or report that the installation is busy. Retry after Plugin Manager finishes.

At each due-check, folders and saved preferences are compared with the latest usable backup. If they match, the check is **Skipped** and the existing snapshot remains the recovery point. Empty configurations are skipped too. Missing or invalid recovery points are not treated as a valid unchanged backup. Skipping does not prune older backups, write a duplicate snapshot, or change configuration revisions. **Create Backup Now** and transactional safety snapshots retain their explicit behavior.

**Advanced -> Logs** explains the skip reason, configured interval, and retained backup time when available. Check timestamps and routine server check history stay in RAM to reduce USB writes and reset at restart; saved backup files remain. Backup readiness recognizes recent unchanged checks without concealing a stopped scheduler.

History uses readable **Latest** and **Empty** badges. Selecting a snapshot keeps Restore, Download, and Delete together, including on smaller screens.

Existing saved schedules retain their enabled state and interval. Change or disable scheduling deliberately in Recovery. Switching Docker/VM loads that source's values. Scheduling runs independently of opening Settings or reading folders.

Scheduled backups stop when plugin removal begins. Export a copy of any recovery data you want to keep before uninstalling.

## Safety snapshots, checkpoints, and undo

Supported imports, restores, bulk assignments, template applications, repairs, deletes, and other destructive operations create the appropriate safety point before commit. The exact recovery mechanism depends on the operation:

- A type snapshot can undo a Docker-only or VM-only mutation.
- A global rollback checkpoint protects coordinated operations such as environment import and Setup Assistant in Auto or Strict mode. The assistant’s immediate [Undo setup](Setup-Assistant#after-apply) also checks the native Docker startup files that setup changed.
- Recent-change undo selects an eligible `before-*`, `pre-*`, `undo-*`, or transaction snapshot.

Undo is not unlimited history. If retention pruning or manual deletion removed the required snapshot—or the entire plugin directory was lost—use an external export or full directory copy.

Routine folder moves, reorders, preference changes, and pins do not create a separate snapshot. Tree move/reorder **Undo/Redo** uses the current browser session's history. **Undo latest change** beside Recovery's restore controls uses an eligible safety snapshot and is a separate recovery mechanism. Review server-recorded changes in [Logs](Activity-Diagnostics-and-Support#logs).

### Review the restore scope

- **For one type**, check the Docker or VM label, timestamp and folder count when restoring a selected backup, the latest backup or using **Undo latest change**. **Preferences** means saved preferences will be restored too. If the confirmation lists a template count, that type’s saved templates will be replaced. A count of zero clears the list. When no template count appears, current templates stay in place.
- **For both types**, open **Advanced → Recovery → Additional tools → Rollback checkpoint**. Select the checkpoint by timestamp and filename, then choose **Restore**. Review both folder counts, preferences, Theme Workspace and any native Docker autostart replacement shown before choosing **Rollback now**.

Recovery skips damaged snapshots, including those with malformed preferences, when choosing a usable backup. If a backup or the reviewed configuration changed, refresh and check the new selection before confirming again.

If the restore completed but the page could not refresh, reload Settings and verify the saved result. Do not repeat the restore to refresh the display. If Docker startup synchronization is queued or failed, choose **Retry** to repeat only the synchronization. Choose **Close** to [review the startup plan](Docker-Start-Order#preview-synchronize-and-verify) first.

## Recover unavailable configuration

When Settings reports **Saved configuration is unavailable**, open **Advanced → Diagnostics** to identify the affected Docker or VM configuration. FolderView Plus can recover from a readable last-good copy. When neither copy is usable, it keeps the existing files and blocks ordinary configuration writes for that type. Recovery can still list existing snapshots.

1. Copy the persistent plugin directory off-server before attempting repairs.
2. Open **Advanced → Recovery**, choose the affected type, and review a known-good snapshot. If saved preferences are unavailable, choose a snapshot that includes preferences.
3. Restore the reviewed snapshot. Recovery may be unable to create a fresh safety snapshot from the unreadable state.
4. Reload Settings and verify the restored folders, preferences, and native Docker startup settings where applicable.

See [Troubleshooting](Troubleshooting#saved-configuration-is-unavailable) if recovery stays blocked or no suitable snapshot is available.

## Compare before restoring

Choose **Compare Snapshots** to open a dialog for the current Docker/VM source. Select **From snapshot**, then **Compare with** another snapshot or **Current live folders**. Enable **Include preference changes** when preferences matter, then compare.

Results describe changes from the first source to the second: **Added**, **Changed**, **Removed**, and **Unchanged**, with source cards and folder totals. Folder and preference differences have separate sections. Expand **View changed values** for before/after values. **Compare again** reopens the chooser with the same selections. No-difference messages mean those sources match, not that a restore occurred.

Rule preference comparisons include the complete rule list, including changes beyond its first five entries. Review rule order and destinations as well as ordinary folder fields before restoring. Explicit rule-preview assignment changes create a recovery backup when they change configuration; rejected stale previews and no-op plans do not create one.

Comparison never writes configuration. Escape, Cancel, or Close dismisses the dialog; delayed responses from cancelled comparisons are ignored. Titles and footer actions remain reachable while long results scroll, including mobile and RTL layouts.

Preference comparisons cover every preference that the selected snapshot can restore. Review the full preference result rather than assuming equal folder counts mean an identical restore.

Restore selects the intended snapshot before making a fresh safety backup, waits for pending preference saves, and restores preferences alongside folders when present. Old folder-only snapshots keep current preferences. Retention after a successful restore preserves the new safety snapshot, even at a limit of one. Failed writes attempt rollback. **Restore Latest Backup** stays unavailable until a restorable non-empty snapshot exists.

> **Screenshot placeholder — snapshot chooser and results:** capture a fictional changed-folder example with source cards, counts, expanded values, and mobile footer controls.

## Import modes

| Mode | Behavior | Best use |
| --- | --- | --- |
| Merge safely | Adds missing folders and updates matches; does not delete destination-only folders. | Most migrations and routine imports. |
| Add new only | Creates missing folders and leaves existing folders unchanged. | Preserve the destination as authoritative. |
| Replace exactly | Makes destination match the export and may delete absent folders. | Controlled replacement with a verified complete source. |

Changing mode recalculates the preview. **Preview only** performs no write. The importer rejects a missing or malformed folder map, including a file with a mix of valid and invalid folder records, before planning changes. A correctly formatted empty export remains valid. In **Replace exactly**, confirm any planned removals before applying it. Apply validates the plan, creates a transaction backup, and verifies the saved result.

> **Screenshot placeholder — import preview**
>
> Capture mode choices, change totals, and fictional create/update/delete rows. Exclude local filenames and real workload names.

## Environment export and import

Environment export moves both folder types and Theme Workspace customization in one JSON file. Preview displays counts, source/current plugin versions, active managed-theme information, and warnings before import. It intentionally does not package arbitrary persistent files.

The complete environment must validate before a preview or apply is accepted. Identity resolution is shared between review and apply, including unavailable preview members and ambiguous aliases; resolve reported conflicts rather than editing IDs to force an import.

A failed import must not roll back a newer concurrent change. If the environment import completes but its follow-up refresh fails, the result reports a completed import with a refresh warning. Reload and inspect the saved state before deciding whether another apply is needed; do not treat the warning alone as proof that the import was undone.

Downloads hand the file to the browser. Check the browser downloads list and inspect the saved JSON before relying on it. A calm download-started notice is dismissible and provides **File missing? Get help**; it does not certify a completed save. Downloading a snapshot does not restore or delete it.

If you depend on uploaded icons or saved folder templates, copy these with the full plugin directory:

- Custom icons: `/boot/config/plugins/folderview.plus/images/custom`
- Docker templates: `/boot/config/plugins/folderview.plus/docker.templates.json`
- VM templates: `/boot/config/plugins/folderview.plus/vm.templates.json`

## Legacy migration

FolderView Plus accepts eligible data from `folder.view`, `folder.view2`, and `folder.view3`, including legacy labels, nested identities, regex values, and supported custom override roots. Simple type imports use the normal import preview and mode choices.

For complete installed FolderView3 conversion, read [current migration paths and limitations](FolderView3-Migration#current-release-paths-and-limitation). In Recovery **Additional tools**, choose **Detect installed FolderView3** or **Preview FolderView3 export**. Complete backups use the dedicated replacement preview; per-type imports retain their scoped Merge/Add/Replace behavior. Back up both configurations, review all warnings, and retain the original until verification is complete.

Recommended general migration:

1. Export Docker and VM data from the old plugin.
2. Copy the old plugin configuration and overrides off-server.
3. Install FolderView Plus without deleting the old data.
4. Detect or preview migration read-only.
5. Use Merge safely unless exact replacement is intentional.
6. Resolve hierarchy/path conflicts instead of guessing.
7. Apply and verify Settings, Docker, VMs, and Dashboard.
8. Keep the external old-data copy until the new layout is proven.

Legacy Docker labels include `folder.view`, `folder.view2`, `folder.view3`, and `folderview.plus`.

## Folder identity

Current exports carry schema and folder identity metadata. Older exports may rely on names and hierarchy paths. A folder named `Media/TV` is distinct from a folder named `TV` under `Media`. A backslash in a name is also literal. Review the parent and member list in the preview, especially for long legacy member names. Parents are processed before their children. Resolve ambiguous matches before applying and keep the original export intact. Do not change IDs to bypass a conflict.

## Restore after flash-device loss

If `/boot/config/plugins/folderview.plus` was restored, reinstall the matching manifest and run Diagnostics. If it was not restored, install cleanly and import external configuration files. Local snapshots were stored inside the lost directory and cannot be recovered by the plugin.

Custom icons and saved folder templates can only be restored from a full plugin-directory copy unless they were separately preserved.

## Recovery checklist

Imports, restores, migrations, and appearance changes stop before mutation when required rollback files cannot be captured safely. Failed writes attempt to restore captured configuration, revision metadata, and file permissions. An incomplete rollback keeps the original failure and reports recovery problems; preserve the directory and available recovery evidence before another destructive operation. These safeguards keep the existing export/configuration formats.

If a protected configuration operation is interrupted before it completes, FolderView Plus attempts to restore the prior state on the next request that takes the configuration lock. Coordinated recovery can restore the saved configuration, last-good copies, and generated theme files. If a later native Docker startup edit has replaced what the interrupted operation wrote, recovery preserves that edit. Check Diagnostics and the saved state before retrying. Keep the relevant checkpoint until you have verified the result. Restoring a selected checkpoint protects it while Recovery creates the new safety point.

- [ ] Stop making further destructive changes.
- [ ] Record the plugin version and exact error.
- [ ] Export current readable configuration.
- [ ] Copy the full persistent directory before manual intervention.
- [ ] Compare snapshots before restore.
- [ ] Restore the narrowest correct Docker/VM snapshot.
- [ ] Verify Settings, Docker, VMs, Dashboard, and Diagnostics.
- [ ] Keep the pre-restore safety point until satisfied.

See also: [Installation and Upgrades](Installation-and-Upgrades) · [FolderView3 Migration](FolderView3-Migration) · [Troubleshooting](Troubleshooting)

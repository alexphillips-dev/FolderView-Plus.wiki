# Logs, Diagnostics, and Support

FolderView Plus provides three complementary evidence surfaces: Advanced Logs for recent user-visible events, focused runtime/editor banners for local failures, and Advanced Diagnostics for system-wide checks and support exports.

> **Screenshot placeholder — current Logs:** capture neutral compact rows with colored status icons/labels and fictional recovery change counts. The old Activity Center image no longer represents the Settings feed.

## Logs

Open **Advanced -> Logs** for recent imports, exports, backups, restores, deletes, clears, undo operations, diagnostics exports, and related success/warning/failure events. Selected server-recorded Docker/VM recovery events join the browser feed, newest first, with change counts and partial outcomes where available. Larger text and localized dates plus times identify when events occurred. Status labels and icons distinguish Complete, Skipped, Attention, Issue, and Information; rows stay neutral. A skipped scheduled backup explains whether configuration was unchanged or empty, the configured interval, and the retained backup time when available. An unchanged check retains its recovery snapshot and does not mean a backup failed. Routine informational notices and successful background diagnostics are omitted.

The current browser retains up to 100 entries for 30 days across navigation and refresh. History is not shared between browsers/devices and clearing browser site data removes it. **Refresh** loads current server events; **Clear** removes the saved feed and prevents cleared events from reappearing. Clearing the feed does not erase server recovery history or undo configuration changes. Captured browser event details avoid raw names and paths.

An export event confirms that a browser download was requested; it cannot prove the user completed the browser save dialog. Clearing the visible activity feed does not undo configuration changes.

FolderView3 preview/apply attempts also report localized validation, stale-preview, rollback capture, writing, verification, and restoration outcomes. A verified apply and an attempted restoration are distinct results; inspect the outcome before retrying.

## Diagnostics workspace

Open `Advanced -> Diagnostics` to:

- Run a combined health check.
- Retest the runtime performance profile.
- Inspect Docker, VM, storage, custom icon, update, localization, theme, and runtime-integrity results.
- Preview and export a sanitized support bundle.
- Open the GitHub issue forms with **Report issue on GitHub** beside **Export support bundle**.

The GitHub shortcut uses a subtle theme-aware burgundy accent matching the Export button's treatment. It opens a separate tab and leaves Diagnostics available. Review the sanitized preview and export a bundle before attaching it to a report; the shortcut does not submit an issue or upload diagnostics automatically. Include the reproduction steps, installed version/channel, browser, and a privacy-reviewed screenshot for visual defects. Clear identifying Quick finder query text before capturing a screenshot.

Routine server scheduler check timestamps and history stay in memory and reset at server restart; actual backup files remain saved. The browser feed has its own 30-day retention and may retain previously loaded events.

Check the overall status and timestamp before acting on a card. During **Health check in progress** you may still see the last complete results. **Not checked** or **Check failed** means a fresh result is unavailable. Run the check again before relying on a previous healthy status.

**Backup readiness** summarizes Docker/VM snapshot metadata and age. It recognizes a recent successful unchanged check without hiding a stopped scheduler. Missing, unreadable, empty, and overdue backups can require attention; the check does not perform a test restore. **Live runtime connectivity** reflects the latest health check of enabled services. Disabled services or insufficient evidence are informational. These cards complement the existing checks rather than certifying an entire server backup.

If neither the saved Docker or VM configuration nor its last-good copy is readable, System Health reports that configuration as unavailable. Recovery still lists readable backups. The sanitized bundle carries the unavailable status and omits folder and preference summaries for that type. Review the available snapshots in [Backup, Recovery, and Migration](Backup-Recovery-and-Migration).

An unavailable Docker or VM inventory can mean Unraid returned an incomplete list or inconsistent details. Confirm the service is enabled and the native page lists the expected members, then run the health check again before considering an orphan repair. For an install failure, include Plugin Manager’s stage and exit code after checking for identifying details.

The **Storage and paths** card includes installed runtime integrity and security audit verification. A critical failure contributes to both the System Health and sanitized bundle issue counts. Review the finding details before taking action. See [runtime findings](Troubleshooting#storage-and-paths-reports-an-installed-runtime-finding).

### Recommended repairs

System Health shows affected folder names and missing Docker/VM member references in **Technical details** on initial load and after a health check. Details list up to 30 missing members per folder and report any additional references. History refreshes preserve newer health-check or repair results. Named on-screen findings are separate from sanitized support previews and exports.

Diagnostics may attach a narrowly scoped repair to a finding:

| Repair | Purpose |
| --- | --- |
| Synchronize Docker order | Reconcile saved FolderView order with the supported Docker order path. |
| Normalize preferences | Rewrite supported preferences into their normalized schema. |
| Repair configuration metadata | Restore missing/inconsistent revision metadata. |
| Repair paths | Correct supported plugin storage/runtime path problems. |
| Repair missing custom-icon references | Remove or replace saved references to unavailable uploaded icons. |
| Remove missing Docker references / Remove missing VM references | Remove unresolved saved references only from the selected type, backing up changed configuration first; containers and VMs themselves are not deleted. |

Run a repair only when Diagnostics recommends it and its reason matches the problem. Every repair requires confirmation. Missing-icon and orphaned-member repairs create a configuration backup before changing references; do not assume every diagnostic action creates one. Re-run the health check after repair and review the Logs event.

For an invalid folder rule or icon value, check **Technical details** and review the affected folder's saved settings.

Saved-member repair verifies a fresh, complete Docker or VM inventory before removing references. Unavailable services and incomplete responses leave membership unchanged; recognized renamed members remain protected while normal reconciliation completes. If repair is refused, check the service, refresh inventory, and review the result before retrying.

> **Screenshot placeholder — recommended diagnostic repair**
>
> Capture one fictional warning card, its reason, confirmation, and post-repair healthy result.

Docker support bundles include aggregate startup-stage timings for provider preparation, runtime loading, data preparation, folder rendering, and deferred details. Container/folder identities are excluded. Cold/warm classification reflects the actual runtime load; synthetic performance benchmarks do not measure the server's PHP/network latency.

### Aurora and idle Docker column evidence

Stable **2026.10.30.05** also records bounded counts for missing, conflicting, and rejected deferred Docker details and preserved current state. Compare these with refresh-source/session evidence and actual column movement: repeated switch animations can reflect list rebuilding even when column positions stay steady. Reproduce on the installed release before collecting a fresh session. See [repeated Docker rebuilds](Troubleshooting#docker-autostart-switches-keep-animating-or-the-list-rebuilds-while-idle).

After updating and hard-refreshing Docker, leave the affected page visible for 60–90 seconds with the same Basic/Advanced view and theme settings. Column recording starts after five seconds and keeps a bounded history of widths, relative positions, direction reversals, alignment, and nearby host-refresh/plugin-width events. It distinguishes movement of the whole table from columns resizing. Sampling suspends when the page is hidden and resumes when appropriate.

Then open Settings Diagnostics in the same browser and access origin, confirm the retained capture time, and export a sanitized support bundle. The bundle can report Aurora color/enhancement/navigation flags and renderer ownership alongside movement evidence. It omits raw theme asset URLs, page content, workload names, and arbitrary event text. A capture describes the observed session, not every possible theme configuration. See [idle movement](Troubleshooting#docker-columns-shift-left-and-right-while-idle).

> **Screenshot placeholder — Diagnostics health summary**
>
> Capture a healthy test installation showing core and advisory sections plus the support-bundle preview. Redact server identity.

## Sanitized support bundles

**Export support bundle** downloads v3. Start with `incidentSummary` for the installed build, health counts, and latest server operation. `incidentTimeline` shows up to 60 recent events. Shared correlation IDs link recorded requests, server results, and browser confirmations. `captureStatus` records when evidence was collected and whether it was missing, stale, or truncated. If browser evidence fails its privacy check, the export can keep the verified server capture and omit browser evidence. If the final sanitized bundle still fails validation, the download stops.

Docker autostart reports `ready`, `empty`, `missing`, or `unreadable`, plus an entry count when available. Up to 20 recent FolderView Plus toggle, cleanup, and order-sync outcomes record aggregate counts, including verified, skipped, and failed operations. A verified write inside a larger operation can still be rolled back. Native changes made directly in Unraid may appear in the current state without a matching FolderView Plus event.

In `runtimeState.docker` or `runtimeState.vm`, `runtimeSnapshotAvailable: false` means the server could not provide a usable snapshot for that type. Saved configuration may still be readable. Check the corresponding service and Diagnostics before drawing conclusions about missing members or zero running guests.

Docker manager labels appear as fixed categories in the sanitized bundle. VM summaries include **Unknown** when the host does not report a recognized lifecycle state. See [Privacy](Privacy#sanitized-support-bundles) for the export boundary.

Docker template lookup evidence reports aggregate results and whether a container Edit action was available. Folder icon menu evidence records whether the most recent Docker or VM click created a visible menu. Reproduce in the same browser and Unraid address before opening Diagnostics.

The [bundle comparison instructions](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/TROUBLESHOOTING.md#support-bundles) cover sanitized v2 and v3 files. Under `uiTelemetry.requestActivity`, the comparison treats the older `requests` field and newer `count` field as the same request total. It also compares retry counts when available.

## Runtime and editor diagnostics

The sanitized UI privacy self-check reports aggregate categories and counts without the offending values. In **2026.10.30.05**, complete valid private IPv4 tokens are checked instead of version-number fragments, and diagnostic messages retain their version evidence. Nested missing-icon references and unexpected history fields also retain redaction. Export a new bundle after updating and hard-refreshing.

When Docker, VMs, Dashboard, Settings, or the folder editor displays an error banner, copy its diagnostic text before refreshing. The local banner often contains the exact failed step, module, or host surface that the later page reload would erase.

Copied startup/editor reports redact identifying details rather than forwarding raw debug strings, runtime URLs, or private paths. Sanitized bundle fallbacks omit unavailable UI telemetry instead of copying unchecked raw browser state.

Use **Capture page diagnostics** on Docker or in the VM folder icon menu. On Dashboard, use **View options → Capture layout diagnostics**. These captures contain allowlisted aggregate counts, viewport buckets, loading/error indicators, and overflow state. Each surface keeps a limited history. Capture the problem before leaving the page.

Dashboard **Capture layout diagnostics** closes View options and shows a dismissible success notice in the affected Docker/VM widget. If a warning says the capture could not be saved, allow browser storage for the Unraid site and retry before navigating away. Capture after reproducing the defect; dismissing the success notice keeps the evidence.

### Recent UI evidence

Reproduce a Settings, Bulk assignment, or snapshot-comparison problem before exporting. Support bundles now include normalized browser family/numeric version plus a short history of counts and geometry:

| Surface | Evidence recorded |
| --- | --- |
| Manage Folders | Total/displayed folders, runtime readiness, the first filter hiding each row, retained populated parents, and rendered visibility/clipping. |
| Dashboard | Header and tile heights, spacing, preview sizes, expected and displayed columns per expanded panel, intentional scrolling, and movement of the expanded header and neighboring cards. |
| Bulk assignment | Available/displayed/selected/hidden-selected/planned-change counts, confirmation/application state, and aggregate outcomes. |
| Snapshot comparison | Snapshot/current-state target kinds, preference inclusion, difference totals, elapsed time, cancellation/discarded responses, and dialog/button measurements. |

New UI histories retain at most three records per feature and Docker/VM type for 30 minutes, exclude expired entries, and mark another plugin version. Storage restrictions may prevent navigation persistence without preventing normal operation. No names, identifiers, filenames, search text, paths, URLs, or raw user-agent strings enter these new records. Include a reviewed screenshot too: aggregate evidence cannot reconstruct the exact appearance.

Folder-editor evidence has a separate limit: up to eight recent snapshots per Docker/VM type for 30 minutes, sampling at most 32 icon cards. Reproduce icon staging/Use icon/Cancel, uploads, disabled-setting/help, or clipping problems, then return to Settings to export. Records contain bounded outcome/count/geometry fields and omit names, filenames, URLs, search text, form values, and tooltip contents. Storage restrictions can prevent retention without blocking editing.

Folder Submit evidence also survives navigation and retains numeric preparation, request, synchronization, and total durations, plus bounded backend bootstrap, request-guard, and save-stage durations when returned. It records success and whether the editor was unchanged without recording submitted values. For a slow save, note whether the editor stayed visible or closed before the Docker/VM page loaded, then export a fresh sanitized bundle in the same browser/origin. Blocked storage can prevent retaining this evidence without blocking the save.

Docker captures can also report an aggregate API provider mode, supported capability booleans, retry/cooldown state, and whether reconciliation was targeted, full, or structural. This evidence helps distinguish healthy API-first reads from automatic PHP fallback without exposing container names, IDs, response payloads, credentials, or raw server errors.

For a collapsed Docker preview whose Default or Advanced context menu does not open, the sanitized bundle can include `uiTelemetry.dockerDiagnostics.previewContextBridge`. This short-lived record distinguishes Preview Rows `1`, `2`, `3`, `4`, and `Unlimited`, numeric row-position buckets, bridge binding and post-layout handler integrity, mouse or keyboard input, icon/name/status/card activation, native-menu dispatch outcomes, and bounded failure reasons. It persists briefly so you can move from Docker to Settings to export the bundle. It excludes folder and container identities, selectors, URLs, and pointer coordinates. `available: false` means no current preview-context record was available; reproduce once on Docker after updating and hard-refreshing, then export again.

Docker lifecycle evidence records bounded counts for single-row and multi-row preview surfaces, pending status icons, restored status icons, action categories, and reconciliation outcomes. It is intended to distinguish missing visual feedback from a lifecycle request that never settled; container names and IDs are not exported.

Hidden-folder diagnostics report hashed configured preference entries, explicit/effective/revealed counts, and stale preferences that no longer match a folder. They do not expose folder names or raw folder identifiers. Custom WebUI-profile diagnostics similarly report profile, selected-reference, unavailable-reference, duplicate-ID, and invalid-profile counts without profile names, container names, saved selections, or WebUI addresses.

Folder-integrity diagnostics report status-text behavior as `textMode: theme` or `textMode: custom`. Theme mode omits a color value because the browser resolves it from the active Unraid theme. Custom mode includes only the normalized custom color; folder names and identities remain excluded from this privacy-safe summary.

For protected-action failures, the sanitized bundle's `system.requestSecurity` section reports whether direct or validated forwarded authority was evaluated and whether Origin/Referer checks matched. It records only bounded status/reason categories; hostnames, addresses, ports, URLs, and raw forwarded-header values are excluded.

Protected-save errors now distinguish missing page security information, nonce preparation failures, Unraid session rejection, and proxy origin mismatches. Follow the localized recovery guidance and include the copyable support code. A bounded sanitized request-failure history survives navigation to Diagnostics in the same browser tab; it reports the failure phase and reason without submitted values, raw responses, addresses, or credentials.

Individual folder rendering failures produce a localized warning with links to review the affected folders. Other folders and native controls remain available. Saved configuration and expansion preferences are preserved; reload after correcting the problem to clear the warning.

Recommended visual-issue workflow:

1. Reproduce on the same browser, device, zoom, layout, and theme.
2. Capture page/layout diagnostics while the defect is visible.
3. Copy any local banner before refreshing.
4. Open `Settings -> FolderView Plus -> Advanced -> Diagnostics`.
5. Confirm the capture surface and timestamp are current.
6. Preview the sanitized bundle and export it.

## Build a good support report

Include:

- Unraid version.
- FolderView Plus version from `/boot/config/plugins/folderview.plus/version` or Plugins.
- Stable (`main`) or development (`dev`) channel.
- Browser and version.
- A numbered reproduction beginning from page navigation.
- Expected versus actual result.
- Whether the issue affects Docker, VMs, Dashboard, Settings, or editor.
- Screenshot/video for visual issues after enabling Privacy.
- Sanitized support bundle and copied local diagnostics when available.

Use the [GitHub issue chooser](https://github.com/alexphillips-dev/FolderView-Plus/issues/new/choose) or the [Unraid forum thread](https://forums.unraid.net/topic/197631-plugin-folderview-plus/).

## Do not post publicly

- Authentication cookies, tokens, CSRF values, or GitHub credentials.
- Environment/configuration exports.
- Container/VM names when they reveal personal or business information.
- Private paths, IP addresses, URLs, MAC addresses, or screenshots of unrelated Unraid panels.

## Security reports

Do not open a public issue for an unpatched vulnerability. Use the repository Security tab. See [Security and Package Trust](Security-and-Package-Trust).

## Before asking for help

1. Update to the latest stable release unless testing a requested dev build.
2. Hard-refresh the affected page.
3. Disable custom overrides.
4. Compare the native/Host list surface.
5. Run Diagnostics and review Advanced Logs.
6. Search existing issues.

Next: [Troubleshooting](Troubleshooting) · [Privacy](Privacy)

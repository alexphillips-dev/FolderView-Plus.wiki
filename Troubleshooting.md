# Troubleshooting

Start with the least destructive check. Copy visible diagnostics before refreshing, and do not edit persistent JSON by hand unless a maintainer specifically directs it.

## Settings page is blank

1. Hard-refresh with `Ctrl+F5`.
2. Confirm the installed version and branch.
3. Open browser developer tools and record the first FolderView Plus error.
4. Disable custom CSS/JS overrides.
5. Reinstall the same verified package if Diagnostics reports missing/modified runtime files.
6. Preserve `/boot/config/plugins/folderview.plus` before deeper recovery.

Settings has a fatal diagnostic surface and an empty-surface recovery path. Copy its report before navigating away.

Stable 2026.10.02.01 includes the correction for host overflow clipping, including the reported Firefox/Unraid 7.1.4 layout. Startup checks distinguish blank or clipped content from a visible loading screen. A loading screen stalled for 60 seconds produces its own message. Keep the first error and diagnostic report if hard-refresh does not recover the page.

## A Settings tool will not load

Setup Assistant, Bulk Assignment and FolderView3 migration load when you open them. If a download fails, choose **Retry** in the affected tool. When the message offers **Reload page**, preserve any unsaved edits before reloading. If the problem continues, record which tool failed and the message shown.

## Saved configuration is unavailable

In Settings, read the message for the affected Docker or VM type and open **Advanced → Diagnostics**. If a last-good copy is usable, FolderView Plus can recover from it. Otherwise, saved files are preserved and ordinary editing for that type is blocked. Copy the plugin configuration directory off-server and review the [available snapshots in Recovery](Backup-Recovery-and-Migration#recover-unavailable-configuration). Avoid recreating folders or resetting preferences while investigating.

If a save, restore, or migration was interrupted, reload once so an ordinary configuration request can attempt recovery. Inspect the saved state before retrying. Export a sanitized support bundle if recovery stays blocked. If the warning names **Theme Workspace**, preserve the current configuration and generated styles, then collect the Diagnostics report.

## An update fails during rollback preparation

Wait for Plugin Manager to finish any active installation or removal. Verify the installed version and channel, then retry from the intended stable or development feed. The updated installer checks the package actually deployed on the host, including when Unraid has old package records from earlier upgrades.

If Settings is blank or Docker folders still fail to load after installing the current version and hard-refreshing, capture the first browser error and the plugin version. In **Advanced → Diagnostics**, check **Storage and paths** when Settings is available. For upgrade failures preserve the exact stage and exit code. Keep an off-server configuration backup before attempting recovery.

## Persistent installation warnings

Record the exact warning and whether it comes from Apps, Plugins, Fix Common Problems, or FolderView Plus. Compare the installed manifest URL and version with the stable CA listing. A dev/main difference needs investigation; it does not prove every warning harmless. Use the [channel-switching guide](Installation-and-Upgrades#move-from-manualdev-installation-to-community-applications), preserve external backups, and do not uninstall or edit version files just to clear a warning. After a successful channel change, rerun the original check. Healthy FolderView Plus diagnostics do not clear another application's warning.

## Storage and paths reports an installed runtime finding

This card combines path and permission health with installed runtime integrity, including the language files the plugin executes. Read Technical details and the support bundle's `system.runtimeIntegrity` counts to distinguish missing, modified, unexpected, and mode-changed files. Healthy readable/writable configuration paths can coexist with an extra installed script.

For the known `scripts/docker.runtime.layout-geometry.js` leftover from the diagnostics update, install stable **2026.10.27.05** or newer, refresh Settings, and rerun Diagnostics. The installer removes that exact retired script automatically when present; no terminal deletion or configuration reset is needed. Repeated updates are safe when it is already absent. Current diagnostics, saved folders, backups, icons, and overrides remain intact.

For any other finding, preserve its kind and the exact installed version/channel and export a sanitized bundle. Review the cause before reinstalling a verified package or taking another repair action. Do not suppress the integrity checker or delete unrelated files to make the card green.

## Backup download or export is missing

After selecting **Download** or **Export**, check the browser’s downloads list and verify that the saved JSON file opens. A download notice confirms only that the browser received the request. Leave the original page open. Where available, choose **File missing? Get help**, then **Retry download**. The current page keeps retry details in memory even when browser storage is blocked or full. If the page has reloaded or the attempt expired, start a fresh download.

Keep backups and configuration exports private. For support, share the error and a reviewed [sanitized support bundle](Activity-Diagnostics-and-Support#sanitized-support-bundles). Avoid restoring or deleting a snapshot to resolve a download problem.

## Backup readiness or runtime connectivity needs attention

Check **Advanced -> Diagnostics** and **Recovery** for the selected source. Review readable/non-empty snapshots, their age, and whether the saved schedule is enabled and due. Readiness examines metadata without a test restore. For connectivity, confirm the relevant Docker/VM service is enabled, rerun health, and compare the native host page. Disabled services and insufficient evidence are informational. Export a sanitized bundle for persistent failures.

## Quick finder has no results or a disabled action

Confirm the installed version and hard-refresh after updating. Click the magnifying glass left of Basic/Advanced or press Ctrl+K (Command+K on macOS), then type a name or folder path. An empty query intentionally shows no results. Check All/Folders/member filters and remember Docker and VM inventories are separate. At most 40 matches are displayed, so refine a broad query.

The keyboard shortcut preserves an open dialog's focus and does not interrupt input-method composition. Stopped Docker containers cannot use WebUI/console; logs require the host terminal handler. VM Actions and logs depend on native controls and metadata. A folder suppressed by visibility settings can offer editing without a visible row to reveal.

If a problem persists, record the tab, browser, theme, viewport, and exact interaction sequence, capture page diagnostics while it is visible, and export a sanitized support bundle. Include a reviewed screenshot and clear identifying query text first. **Report issue on GitHub** in Advanced Diagnostics opens the issue forms without uploading your bundle automatically.

## Runtime banner on Docker or VMs

Copy the banner diagnostics before refreshing. Compare Docker Host list or the native VM page to confirm Unraid inventory exists. A runtime error does not necessarily mean saved folders are gone.

## Docker API is unavailable or in fallback

FolderView Plus automatically prefers supported local GraphQL reads and falls back to its PHP snapshot path. You do not need to create an API key, configure a URL, or enable a repository secret.

- **Unavailable/legacy:** the endpoint or required query is absent; PHP fallback is expected.
- **Permission/capability:** the host declined the read or does not provide its shape; the API path stays disabled for that page lifecycle.
- **Cooldown:** a partial response, rate limit, or service error triggered a bounded retry delay; fallback remains active.
- **Identity mismatch:** API identities no longer match the native inventory; native/PHP structure remains authoritative. The mismatch alone does not create rows or request a host reload. A genuine native structural change is handled through the normal host reconciliation path.

If native rows and folders remain current, no repair is required. If state is stale, capture page diagnostics before refreshing, confirm Host list still shows the containers, hard-refresh once, and include the sanitized aggregate provider state in a report. Never paste tokens, cookies, raw GraphQL responses, or private container identifiers into a public issue.

## Folder editor opens blank

Copy the editor bootstrap diagnostics, then check the browser console and network request for the folder. Confirm the folder still appears in Basic Settings. Do not repeatedly submit when a stale-revision conflict is reported; reload current state first.

Update to **2026.11.13.05** or newer and hard-refresh the editor. Packages validate the Unraid page-template format to prevent an empty page body caused by invalid line endings. If the page contains no editor controls or diagnostic surface, preserve the installed version and failed page request/status for support; unrelated browser-extension or Unraid Connect errors alone do not identify a FolderView Plus startup failure. Do not recreate folders or reset configuration to recover a page-rendering problem.

## Folder editor Submit is slow

An unchanged existing folder should leave immediately on **Submit** without a save request. Real edits still wait for confirmed persistence and any required Docker order synchronization; a failed request keeps the editor open. Save as copy and folder defaults still require their own writes.

If a delay remains, record whether the editor stays visible or closes before Docker/VM finishes loading. Repeat once after updating and hard-refreshing, then export a fresh sanitized support bundle from Settings in the same browser/origin. The retained numeric Submit and backend phase timings help distinguish preparation, protected request/save, and synchronization work without exposing folder values. Storage restrictions can prevent retention. Do not disable request or revision guards to shorten a save.

## A dependent editor control stays gray or Docker Health is empty

Turning on a prerequisite should immediately enable its dependent controls and remove disabled styling, without submitting. These are unsaved edits: **Cancel** discards them, and reopening restores saved state. Information help remains available beside a disabled control. Docker Health fields populate during initialization and remain hidden for VM folders. A nested-folder panel is completely hidden when the edited folder has no children; that does not remove the normal member list.

Hard-refresh after updating. If the expected controls remain disabled or a Docker Health panel stays empty, record the exact prerequisite and editor type, check the first FolderView Plus console error, and reproduce before exporting a sanitized support bundle.

## One folder fails to display

A failed folder render should leave other folders and native container/VM controls usable. Read the localized warning and follow its link to the affected folder's settings. Saved configuration and expansion preferences are retained. On Dashboard, healthy children can appear at the top level while their parent cannot render. Reload after correcting the problem; do not recreate every folder or clear the configuration.

## Safe-mode banner

Safe mode means FolderView Plus did not recognize a host surface strongly enough to modify it safely. Preserve the native page, collect diagnostics, record the Unraid version, and check compatibility. Do not force legacy selectors with custom JavaScript.

## Folder View 2 or Folder View 3 conflict banner

This is different from native safe mode. FolderView Plus detected a known legacy plugin that could also inject Docker, VM, or Dashboard folders, so it paused those runtime surfaces.

1. Keep FolderView Plus installed.
2. Back up and migrate the legacy plugin data.
3. Remove only the named Folder View 2/3 plugin.
4. Refresh the webGUI.
5. Confirm the resolved banner and verify all three runtime surfaces.

Settings stays available during the pause. See [FolderView3 Migration](FolderView3-Migration) for a coordinated conversion.

## Updates do not appear

- Run `Plugins -> Check for Updates`.
- Confirm the installed manifest tracks `main` or `dev` as intended.
- Without Force Install, Unraid refuses the same or an older plugin version. A refusal leaves the installed update channel unchanged, even if the popup says Finished. For an intentional channel switch or reinstall, follow [Install a same or older version](Installation-and-Upgrades#install-a-same-or-older-version), including external backups and version/URL verification.
- Hard-refresh after a successful update.
- Do not manually edit the installed version file.
- Run a health check in **Advanced → Diagnostics**. If **Update check** fails, review **Technical details**.
- If the update check reports a missing or invalid version, keep the installed manifest and cached packages intact. Retry later and include the installed version, channel and error in a support request if the check keeps failing.

## Reverse proxy actions say `Blocked by request guard`

If FolderView Plus pages load through SWAG or another TLS-terminating proxy but create, save, backup, restore, or other protected actions return HTTP 403, first repeat one action through the normal Unraid address. If direct access works, keep the request guard enabled and verify the proxy authority headers.

For SWAG, include its standard proxy configuration in the Unraid location:

```nginx
include /config/nginx/proxy.conf;
proxy_pass http://<unraid-address>:<unraid-port>;
```

A custom proxy location must provide one value for each header:

```nginx
proxy_set_header Host              $host;
proxy_set_header X-Forwarded-Host  $host;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-Forwarded-Port  $server_port;
```

Do not add `X-FV-Request` at the proxy, remove `Origin` or `Referer`, or disable the FolderView Plus guard. After changing SWAG, reload Nginx, hard-refresh Unraid, and retry one protected action.

If it still fails, export a sanitized support bundle while using the failing proxy URL. `system.requestSecurity` reports bounded authority, Origin, and Referer reason codes without recording hostnames, IP addresses, ports, or raw header values. Include that sanitized bundle with the Unraid version, FolderView Plus version, and whether direct access worked.

## A protected save fails

Copy the support code and follow the message for missing page security information, nonce preparation, rejected Unraid session checks, or proxy origin mismatches. Refresh and sign back into Unraid if needed. For proxy-only failures, use the header checks above; never disable request protections. Reproduce once, then open Diagnostics in the same browser tab to retain the bounded sanitized request-failure history.

## Import fails validation

Confirm the file is a FolderView Plus or eligible legacy export and matches Docker versus VM. A malformed folder map or invalid record blocks the entire plan. Re-export from the source when possible, then reopen the preview and resolve reported hierarchy or identity conflicts. Keep schema and type fields intact. If you deliberately exported an empty configuration, review any removals shown by **Replace exactly**.

## Icons are missing

1. Run Diagnostics and inspect icon-pack state.
2. Confirm the persistent icon archive exists.
3. Confirm the runtime link resolves to the active cache.
4. Reinstall the verified package to reactivate the pack.
5. For uploaded icons, confirm they remain under persistent plugin configuration.
6. Open Custom Icon Manager and check quota, usage, rename/replacement, and the selected filename.
7. If Diagnostics recommends **Repair missing custom-icon references**, review the backup notice and run it once.

See [Installation and Upgrades](Installation-and-Upgrades#icon-asset-pack) for paths.

## Custom icon upload returns empty JSON

Update to stable 2026.10.13.06 or newer and hard-refresh. Custom icons use ordinary form requests instead of multipart, with a 16 MiB file cap and small authorized parts for larger files. No PHP or Nginx limit change is needed. Empty responses, timeouts, and authorization failures stop without automatically replaying the upload. Test a small PNG and the original image, then save and refresh. If it still fails, record the exact message and HTTP status, excluding cookies and authentication headers, and export a sanitized bundle. Storage health alone does not prove an upload succeeded.

Deleting an unused icon selected in the editor resets the field and all previews to the default icon. Failed or cancelled deletion preserves the selection. Renaming requires clearing references from saved folders, defaults, saved groups, and the current editor first. See [Custom Icon Manager](Appearance-Icons-and-Themes#custom-icon-manager).

## Collapsed folders are blank

Large Docker and VM previews can wait until the folder approaches the visible area. Scroll the folder into view and interact with it. If the preview stays blank, check these items.

- Expand the folder to confirm actual members.
- Check Preview-tab inclusion separately from membership.
- Check child-folder preview depth.
- Clear temporary runtime filters.
- Disable lazy preview temporarily for diagnosis.
- Compare Host list/native rows.

An explanatory empty preview can be correct when every member is intentionally excluded.

## A preview container menu does not open

1. Confirm the folder's Preview **Context** is **Default** or **Advanced**, then record which mode fails.
2. Hard-refresh after updating FolderView Plus.
3. In **Default** context, test the icon, status, and remaining card surface in the first visible preview row and any affected later row. Press Enter or Space on the focused menu control. Click an editable name or focus it and press Enter to open **Update Container**. Containers without a native Edit action have plain-text names.
4. In **Advanced** context, use the configured popup trigger. In a one-row parent preview with a separate icon, use the icon to open the popup. Click an editable name or focus it and press Enter to open **Update Container**.
5. Confirm WebUI, logs, and console quick actions still perform only their own action.
6. Repeat with Unraid Basic View and Advanced View, and note whether the affected folder has child folders.
7. Leave Preview Rows set to the failing value (`1`, `2`, `3`, `4`, or `Unlimited`) while reproducing.
8. Navigate to Settings and export a sanitized support bundle.

For **Default** context, inspect `uiTelemetry.dockerDiagnostics.previewContextBridge`. A successful record shows the row mode/position, binding and handler-integrity counts, activation category, input method, and dispatch outcome. If it reports `available: false`, return to Docker, reproduce once after the hard refresh, and export again without changing the Unraid hostname or access method.

## Defaults, hover, grayscale, and mixed ordering

- **Defaults:** open **Edit folder defaults** under Docker or VMs in Settings, save the profile, and create a new folder to verify inheritance. Existing folders change only through the separate **Apply to all** action.
- **Advanced hover:** select **Preview Context -> Advanced** and **Activation mode -> Hover**. Mouse hover works on computers with a touchscreen and a fine pointer; touch-only devices use tap/click. **Show preview only on hover** is a separate visibility option.
- **Stopped icons:** set **Preview status -> Grayscale stopped icons** and turn **Preview icon grayscale** off to keep running members colored. Verify both **Icon and label** and **Only icon (clean)**.
- **Standalone Docker order:** **Folders first** is the default. If folders move above saved standalone containers after refresh, choose **Saved Docker order** under Docker **Filters and view settings → Layout → Docker row placement**. Turn off **Group unassigned items** if you want those containers in separate rows. [Docker row placement](Docker#docker-row-placement)

## Native rows briefly appear

FolderView Plus preserves native content during bootstrap rather than hiding the page indefinitely. A short transition can be normal. Repeated flashing or a page that never settles is not; collect console/runtime diagnostics and test without overrides.

## Folder status text is invisible or has the wrong theme color

1. Update FolderView Plus and hard-refresh the affected Dashboard, Docker, or VM page.
2. Edit the folder, open **Status**, and enable **Theme default** beside Text. Resetting the status palette also restores this mode.
3. Verify that a light Unraid theme produces dark status text and a dark theme produces light status text.
4. If a fixed color is intentional, choose it with the Text picker and verify contrast in every theme you use. **Lock status colors** preserves that explicit override.
5. If the problem remains, reproduce it on the affected page and export a sanitized support bundle. In folder-integrity diagnostics, `textMode: theme` means no custom text color is active; `textMode: custom` confirms an explicit override.

## Aurora compresses folders or moves containers to the bottom

An unassigned container below the folder tree is expected with **Folders first**. With **Group unassigned items** enabled, look inside the **Unassigned items** group. If an assigned container leaves its folder, inspect the [assignment reason](Folder-Editor#members) and compare Host list before changing theme options.

Update FolderView Plus and Aurora, then hard-refresh. Aurora **2026.10.27.1922** recognizes Plus and skips its competing Docker renderer; current source no longer justifies disabling enhancements on every Plus installation. Auto and Host palette adaptation remains separate from renderer ownership.

If an older/conflicting theme build moves stored rows, temporarily disable **Page enhancements**, Apply, and hard-refresh as a comparison while retaining colours/fonts if desired. Record the theme version and navigation/enhancement settings. Do not recreate folders or clear configuration. See [Aurora compatibility](Compatibility-and-Performance#aurora-theme).

## Docker autostart switches keep animating or the list rebuilds while idle

Update to stable **2026.10.30.05** or newer and hard-refresh Docker. In affected builds, deferred container details could replace accepted runtime facts and repeatedly trigger list rebuilds, recreating the native switches. The corrected merge preserves accepted identity, image/label membership inputs, and newer state while ignoring stale details. Aurora is not required for this issue.

Leave Docker visible and idle for 60–90 seconds in the affected Basic/Advanced and Privacy settings. Check that switches stop repeating their animations, then try a normal Start/Stop and WebUI shortcut. No configuration reset or folder removal is required. If the problem persists, capture Docker page diagnostics before refreshing, then export a fresh sanitized bundle from Settings in the same browser/origin. Include the exact installed version, browser, view, and theme. Old retained sessions may describe an earlier version, so capture freshness matters.

## VM folders jump sideways while idle

If the folder names, previews and Autostart switches keep moving after the last VM is assigned to a folder, [update FolderView Plus](Installation-and-Upgrades#normal-updates) and hard-refresh **VMs** with **Ctrl+F5**. Keep the existing assignments and width setting. Collapse all folders and watch the page for 30 seconds. Expand one folder and collapse it again. The columns should settle and stay aligned.

If movement continues, open a VM folder’s icon menu and choose **Capture page diagnostics** while it is happening. Note your browser, zoom, theme and whether opening a folder stops the movement. Include the **Application width** setting under **VMs → Filters and view settings → Layout**. In **Settings → FolderView Plus → Advanced → Diagnostics**, confirm the capture time and export a [sanitized support bundle](Activity-Diagnostics-and-Support#sanitized-support-bundles). Review any short recording for names, addresses and server details before sharing.

## Docker columns shift left and right while idle

Update to stable **2026.10.30.05** or newer and hard-refresh Docker. It includes the order-only response comparison fix introduced in 2026.10.27.05 and the later deferred-detail merge correction described above. Both prevent unnecessary list rebuilds through their respective paths. These issues can occur independently of Aurora; disabling live refresh or the theme is not the correction for these causes.

Leave Docker visible for 60–90 seconds in the affected Basic/Advanced view and theme configuration. Column recording begins after five seconds. If movement persists, note browser, zoom, listing-height choice, navigation layout, and whether the page is idle or containers are updating. Then navigate to Settings in the same browser/origin, confirm capture freshness, and export a sanitized bundle. Retained movement and refresh-source evidence helps separate whole-table motion, column resizing, native busy polling, and repeated plugin rebuilds.

## Aurora Settings buttons are cramped or their icons sit too high

Stable **2026.10.30.05** excludes unsuitable icon-only Aurora header buttons when sampling ordinary action sizes and centers toolbar icons beside their captions. The icon correction also applies without Aurora and accounts for browser font differences on Windows and Linux. Update and hard-refresh Settings. Compare Sort, Add folder/group, Edit folder defaults, Export, Import, Restore, and the Basic/Advanced/Wizard controls. Check native Sort selection and keyboard access. If the problem remains, include the operating system, browser, plugin/theme versions, and a privacy-reviewed screenshot with sanitized theme diagnostics; do not delete appearance profiles to reset button sizing.

## Settings shows repeated FolderView Plus headings

Stable **2026.10.30.05** retains the FolderView Plus Settings heading and suppresses redundant Aurora/native title text on that page. Native actions and real tab navigation remain available. Update and hard-refresh Settings; compare once with Aurora enabled and disabled. If repetition remains, include both versions and a privacy-reviewed screenshot of the complete heading area.

## Support bundle flags version numbers as private IP addresses

Older UI privacy checks could interpret part of a date-based plugin version as a private address. Stable **2026.10.30.05** checks complete valid private IPv4 tokens and uses the same rule for diagnostic-message masking. Update, hard-refresh Settings, and export a new sanitized bundle; an existing downloaded bundle is not rewritten. Review any remaining self-check category before sharing. A passed aggregate check is not a substitute for reviewing the file.

## Folder menus are clipped near the screen edge

Stable **2026.10.27.05** keeps top-level folder menus within the viewport and scrolls tall menus. Nested Clone/Copy/Paste menus and right-edge submenu arrows are supported in native and Aurora themes. Hard-refresh, open a menu near the bottom after scrolling, and test the same submenu at phone width. If clipping remains, preserve the menu/theme/viewport details and a privacy-reviewed screenshot before changing settings.

## Aurora is missing from theme status or saved colors revert

In **Advanced -> Themes**, compare **Active theme** with **Active managed theme**. Aurora is detected only while its enabled color stylesheet is loaded; an enhancer alone, disabled colors, or a browser-level Aurora-off choice does not count. A zero managed-theme count is normal when no themes have been imported into FolderView Plus. Host themes remain managed through Unraid.

Use **Appearance -> Customization layer** to preview and save profile/scope colors. Auto and Host retain saved colors through theme refreshes. Safe and High contrast deliberately use recovery colors; remove a saved override to restore inheritance. If feedback or values are stale, confirm stable 2026.10.22.06 or newer, hard-refresh both Settings and the runtime page, and check the selected profile/scope. Capture page diagnostics and export a sanitized bundle if the problem persists.

## Folder rows refresh repeatedly

Update and hard-refresh first; **2026.10.27.05** fixes order-only runtime replies triggering repeated idle Docker rebuilds. If it continues, capture refresh-source and column-movement evidence before navigating to Diagnostics. Native busy polling during real container work is different from an idle configuration-revision loop. Compare without custom scripts or conflicting theme rendering only after preserving the original evidence; tune live-refresh intervals separately.

## Rule preview says its inputs changed

Reopen the preview after changing rules, folders, inventory identities, images, or relevant labels. Apply rechecks the reviewed input digest on the server before a backup or assignment transaction. Do not reuse an old preview or bypass its freshness check. Correct invalid/unsupported automatic regex patterns; legacy folder regex follows its compatibility path.

Preview itself writes nothing. Explicit assignment Apply can move existing manual assignments to the reviewed rule targets, including migrated FolderView3 owners. Review those moves and the resulting Recovery backup, then verify Docker/VM/Dashboard membership and Docker startup order. See [simulator and conflicts](Automation-Rules-and-Templates#simulator-and-conflicts).

## Host list or view switching looks wrong

Use **Reset view**, clear filters, return zoom to 100%, and hard-refresh. Host list should display native Docker rows without FolderView grouping; changing view must not delete configuration.

## A Docker folder disappeared after using Hide

Hide is reversible and does not delete folder configuration or change container assignments. Open **View -> Hidden folders** on the Docker page. Revealed rows are dimmed and labeled **Hidden**; restore the affected folder from its menu or choose **Restore all hidden folders**. Immediately after hiding, the 10-second **Undo** notice provides the fastest recovery. Host list continues to show native container rows even while a FolderView row is hidden.

If recovery controls do not appear, confirm the installed version/branch, hard-refresh, switch back to FolderView, and clear temporary filters. Do not recreate the folder or edit JSON by hand.

## A custom WebUI profile opens no tabs or fewer tabs than expected

Open the folder menu and review the profile's ready count. A selected container opens only when it is a current direct member, running, not paused, and exposes a safe WebUI. Stopped, paused, removed, or unavailable members are skipped without being removed from the saved profile.

Edit the folder and open **WebUI Profiles** to inspect unavailable selections. If the ready count is nonzero but no tabs open, allow popups for the Unraid host and retry from the same user gesture. Do not copy private WebUI URLs into a public report; a sanitized support bundle exports profile health counts without profile names, container names, or addresses.

## Docker members disappeared after an image update

Wait for Docker to finish loading, then hard-refresh Docker and Dashboard. Compare the editor with both pages before removing or re-adding anything. Check the [recovery conditions](Docker#docker-actions) and review the folder action preview without running the action. If a member is still missing or an unexpected container appears, capture a fresh sanitized support bundle and a redacted screenshot.

## The editor preview moves but the saved folder stays still

Confirm **Preview → Hover animation** is set to an effect and hard-refresh the page. Move the pointer off the folder, then over its icon or name. Check your browser and operating system’s reduced-motion settings. If you changed them recently, restart the browser and test again. The runtime honors reduced motion even when the editor can preview the effect.

## Dashboard cards or names are clipped

Try Classic layout, reset density/view controls, test 100% zoom and a supported browser, then disable custom CSS. Compare desktop and mobile widths. While the defect is visible, use Dashboard View options -> Capture layout diagnostics. The menu closes and the widget confirms a saved capture; a storage warning requires allowing browser storage and retrying. Navigate to Settings Diagnostics, confirm freshness, and export a sanitized bundle with a Privacy-reviewed screenshot. Dismissing the notice does not delete the capture.

Fullwidth, Accordion, Inset, and Embossed cards should fill the widget's available width; Compact Matrix cards should fill their grid slot. Classic and Legacy retain native tile styling. Space outside the Docker/VM widget belongs to Unraid's Dashboard layout and is not evidence of a narrow folder card.

## Populated parent disappears with Hide Empty Folders

Stable **2026.10.05.03** corrected this behavior in Settings Manage Folders; stable **2026.10.05.06** also corrects Docker runtime grouping, including deeper descendants and regex matches. Update from main, confirm **2026.10.05.06** or newer, hard-refresh, and repeat the original hierarchy with Hide Empty Folders enabled. Populated ancestors should remain visible and entirely empty branches should remain hidden. Toggle the setting, refresh folder state, and reload to verify persistence; do not recreate folders or reset configuration. If it persists, capture Docker page diagnostics before refreshing and include the selected filters, screenshot, plugin/browser versions, and a fresh sanitized bundle.

## Move to root saves but the Docker view does not update

Stable **2026.10.05.06** corrects stale Docker hierarchy rendering after **Move to root**. Update from main, confirm the installed version, and hard-refresh. Expand a nested branch, choose Move to root, then collapse its former parent. The moved folder should appear at root immediately and remain visible; its descendants and expanded state should stay with it. Repeat with Hide Empty Folders enabled and disabled, then navigate away and return to verify persistence. If it still needs a refresh, capture Docker page diagnostics before refreshing and attach a fresh sanitized bundle plus a privacy-reviewed screenshot. No folder recreation or configuration reset is required.

## Dashboard folder drops to a new row when expanded

In Classic, Fullwidth, Inset, and Embossed, an expanded folder header should remain in its original row/column while its member preview opens across the width below that row. Classic, Fullwidth, and Inset should also have matching collapsed folder/native-tile spacing. Update, hard-refresh, and expand a folder in the second or third column. If it still moves, capture layout diagnostics on the affected Dashboard after reproducing it, before navigating away. Include a screenshot and describe layout, density, widget width, and whether a resize changes the result.

## Settings, Bulk assignment, or comparison layout looks wrong

Reproduce in the affected browser, then export a fresh sanitized bundle from Advanced -> Diagnostics. Recent UI evidence records visibility/filter counts, selected and planned-change counts, and snapshot comparison state/geometry without raw names or selections. Histories retain at most three records per feature/type for 30 minutes. Report the workflow, browser's full version, theme, filters, and whether navigation/refresh changes it; a screenshot is still needed to show appearance. See [Logs, Diagnostics, and Support](Activity-Diagnostics-and-Support#recent-ui-evidence).

## Hierarchy scan reports problems

- Self-parent, orphan-parent, and cycle findings are link errors that Tree repair can reset to root.
- Depth beyond six and empty branches are advisory; reorganize them manually.
- Repair requires current revision state, confirmation, and a verified backup.
- Use the offered undo if the repaired root placement is not what you intended.
- Do not hand-edit parent IDs in JSON to silence a finding.

## Privacy choice is not applied

Confirm Privacy is enabled for the correct Docker/VM type and the individual mask is selected. Close/reopen previews and menus, then trigger a runtime refresh. Remember that FolderView Plus cannot mask browser developer tools or unrelated Unraid/plugin surfaces.

## Settings or runtime is slow

- Switch from Standard to Adaptive or Maximum performance.
- Enable lazy preview with a sensible threshold.
- Increase live-refresh interval.
- Reduce collapsed preview depth/contents.
- Disable custom scripts.
- Run Diagnostics performance retest.
- Capture folder/member counts without exposing names.

## Backup or restore fails

If you see **Restore complete** with a refresh warning, reload Settings and check the restored folders, preferences and any templates included in the review. The restore already succeeded. Avoid applying it again.

If the selected backup changed before confirmation, refresh the history and review the timestamp and contents again before continuing.

For a failed restore, stop further changes. Record the error and Activity entry. Confirm flash-device free space and permissions, inspect Diagnostics storage health, and compare available non-empty snapshots. Preserve the current persistent directory before manual intervention.

Remember that Restore Latest skips zero-folder snapshots. Direct restore can still apply an explicitly selected empty snapshot, so confirm the selected snapshot count before proceeding.

## Start order does not match

Refresh the preview and confirm unmanaged, Follow Docker page, or Custom batch mode. Review the remaining-container policy, per-container waits, batch delays, native autostart switches, and missing or duplicate identities. Synchronization preserves entries missing from the current inventory. Use **Review unused autostart entries** to confirm a separate removal, or restore a known-good copy if the file is unexpectedly missing, empty, or damaged. See [Docker start order](Docker-Start-Order#safety-and-recovery).

## Capture a visual problem correctly

Runtime support bundles cannot reconstruct the layout you saw earlier. Reproduce the issue, capture page/layout diagnostics on the affected Docker, VM, or Dashboard surface before leaving it, then confirm freshness in Settings Diagnostics. Captures are bounded and sanitized, but still preview the final bundle before sharing.

## Paths for diagnosis

| Purpose | Path |
| --- | --- |
| Persistent configuration | `/boot/config/plugins/folderview.plus` |
| Installed runtime | `/usr/local/emhttp/plugins/folderview.plus` |
| Icon RAM cache | `/tmp/folderview.plus-assets` |
| Disposable plugin cache | `/tmp/folderview.plus-cache` |
| Ephemeral security state | `/var/run/folderview.plus` |
| Installed version | `/boot/config/plugins/folderview.plus/version` |

Do not publish directory contents without reviewing them.

## Legacy CSS/JS overrides

Compatibility roots for `folder.view`, `folder.view2`, and `folder.view3` can still load. Temporarily rename/disable overrides when diagnosing. If the issue disappears, migrate to documented tokens and stable selectors rather than re-enabling broad legacy rules unchanged.

## Escalate with evidence

If the issue remains, use [Activity, Diagnostics, and Support](Activity-Diagnostics-and-Support) to build a sanitized report.

## Current editor and migration checks

Hard-refresh all affected pages after updating. Find migration controls under **Advanced → Recovery → Additional tools**. A full FolderView3 backup uses the dedicated replacement preview. Per-type files use normal import. Reopen the preview after changing source or destination. After an interrupted Apply, inspect Logs and the recovered configuration before retrying or restoring the pre-migration checkpoint. See [FolderView3 Migration](FolderView3-Migration#preview-digest-and-apply).

For icon selection, a thumbnail stages a preview, Use icon updates the editor, and folder Save persists it. Picker Cancel can restore the previous applied icon; it does not delete uploaded files. Reproduce editor problems before returning to Settings Diagnostics for a sanitized bundle. Information icons work by hover, focus, or touch even beside disabled controls.

# Docker

FolderView Plus enhances the Unraid Docker page without replacing container configuration or application data. Saved folders organize native rows and expose eligible actions through folder-aware controls.

## View modes

| View | Purpose |
| --- | --- |
| FolderView | Groups native container rows into the saved hierarchy. |
| Host list | Restores the normal Unraid Docker table without FolderView grouping. |
| Command | Presents a folder-oriented command surface while retaining native container actions. |

Changing views does not delete folder configuration. **Reset view** clears temporary toolbar filters and returns to the normal unfiltered state.

Use Arrow Down to open a focused View or Tools menu, arrow keys to move, Enter to activate, and Escape to close it. Escape restores focus to the menu trigger. Background status and preference refreshes preserve focus on the matching enabled toolbar control, including open menu items.

> **Screenshot placeholder — Docker view menu**
>
> Capture the View menu with FolderView, Host list, and Command choices. Use test container names and enable Privacy before capture.

## Custom Docker page title

Open **Settings -> FolderView Plus -> Basic -> Docker -> Filters and view settings -> Layout** and enable the Docker page title. It is disabled by default; enabling it starts with **Change Me!**. Set the text, font, size, color, and any combination of **Bold**, **Italic**, **Underline**, and **Strikethrough**. Changes save automatically and the live preview shows the appearance. **Reset appearance** restores the title formatting defaults.

The title appears at the far left above the Docker containers while the existing right-side controls keep their position. On narrow screens it sits above the controls. Disabling the title retains the saved text and formatting. Privacy with **Mask names and icons** hides the title.

The font picker offers 22 choices, including 18 bundled fonts, and displays each font name in its typeface. Fonts are served from your Unraid host. Use arrows to navigate, type a font name to find it, Enter to select, or Escape to cancel. Text supports up to 100 characters; size accepts 14–48 px and defaults to 28 px.

> **Screenshot placeholder — Docker title:** capture the Layout controls, compact font previews, all four formatting options, and the left-aligned Docker heading on desktop and phone using fictional text.

## Quick finder

Click the borderless magnifying glass to the left of Basic/Advanced, or press **Ctrl+K** (**Command+K** on macOS). The search field expands with the toolbar; results appear only after you type. Clearing the query hides the results, and closing search clears the query. Escape or clicking outside closes it. If native view controls are unavailable, search appears above the table.

Docker searches Docker folders and containers by name or containing folder path, including collapsed nested branches. Use **All**, **Folders**, or **Containers** to narrow the counted, collapsible sections. Up to 40 matches are shown at once; refine broad queries. Results use configured icons with safe fallback images and compact cards consistent with folder previews.

- Click a result's name or icon, or select it with arrow keys and press Enter, to reveal its native row. This clears temporary folder focus and Docker filters, returns to FolderView when needed, expands the containing branch, and highlights the row. A temporarily revealed hidden branch keeps its saved hidden state.
- Folder cards offer **Focus folder** and **Edit folder**. A folder suppressed by visibility settings can offer editing without a reveal target. Three-dot **Actions** controls open the existing folder or container menu when available.
- Container cards show running/stopped/paused state and the familiar globe, terminal, and list icons for **Open WebUI**, **Open console**, and **View logs**. WebUI requires a running container with a safe available address; console requires a running container and the host terminal handler. Unavailable shortcuts are disabled. Logs can remain available for stopped containers when Unraid supplies the handler.

Typing and navigating search do not change assignments or start/stop members. **Mask names and icons** masks result names, identifying icons, and folder paths, including selected and fallback icons. The typed query remains readable and is not saved or included in diagnostics; clear identifying text before sharing a screenshot. Search respects keyboard navigation, reduced motion, RTL text, and smartphone layouts; the panel opens above the field when needed and follows scrolling/resizing. Ctrl+K preserves focus in open dialogs and text composition does not trigger result actions.

> **Screenshot placeholder — Docker Quick finder**
>
> Capture the compact grouped results, configured test icons, folder actions, container shortcuts, and Privacy masking in light/dark desktop and smartphone layouts. Use fictional queries or clear the field before publishing.

## Folder rendering

FolderView leaves native rows available during startup, obtains a coherent inventory snapshot, and then groups visible rows. Later start/stop/update changes reconcile incrementally when structural configuration has not changed.

- Expand a folder to show native container rows.
- Collapse it to show the configured preview.
- Direct members and child folders remain distinct.
- Host list is the fastest comparison when investigating grouping behavior.

Large collapsed previews can load as you scroll toward them, move the pointer over the row or focus a control in it. The row, member count and folder actions remain available while the preview waits. Multi-row previews adjust to the available width. [Configure deferred previews](Compatibility-and-Performance#deferred-previews)

By default, **Folders first** puts individual unassigned containers below the complete folder tree. Assigned containers remain in their folders. Use **Host list** to compare against Unraid’s native view.

When Aurora is detected, FolderView Plus suppresses Aurora's extra Docker heading, description, and support beta chip from initial bootstrap, including headings inserted later. This does not disable Aurora colors or suppress other themes' headers. Folder running/paused/stopped labels can use the available Application-column width; genuinely narrow columns can still truncate text.

### Docker row placement

Open **Settings → FolderView Plus → Basic → Docker → Filters and view settings → Layout**. Choose **Saved Docker order** under **Docker row placement** to use saved folder and standalone-container positions on refresh. New containers without a saved position are appended. **Folders first** is the default. This setting changes the FolderView display. To write the displayed order to Unraid, use [Save current order to Unraid](#save-current-order-to-unraid).

### Group unassigned containers

In the same **Layout** card, enable **Group unassigned items** to place containers with no effective folder assignment in one collapsible **Unassigned items** group. The matching Dashboard tile follows the setting. A container assigned to a hidden folder still belongs to that folder. The group appears only when there are eligible containers and keeps their native controls. Turn it off to show standalone containers as separate rows.

### Move a folder to root

Open the nested folder's menu and choose **Move to root**. The folder and its descendants move together; indentation, visibility, previews, and the former parent's totals update immediately. Expanded branches remain open. Collapsing the former parent must not hide the moved root. A rejected save restores the previous on-screen hierarchy and expansion state.

When you move an expanded branch, its native rows follow it in the saved child order. Standalone containers keep their place according to **Docker row placement**. The move leaves running containers and application data untouched.

> **Screenshot placeholder — immediate Docker folder move**
>
> Capture a populated nested branch before and after Move to root, including the former parent's updated preview. Use fictional workloads and enable Privacy.

### Runtime details in an advanced preview

With **Preview Context → Advanced** enabled in the [folder editor](Folder-Editor#preview), open a container’s preview and expand **Runtime details**. The panel loads when opened and can show Docker Compose project and service labels, restart policy, network mode, and environment variable names with override indicators. Environment values stay on the server. The panel is hidden while Docker Privacy is active.

## API-first runtime state

Stable **2026.10.30.05** merges deferred details without replacing accepted container identities, inventory, image/label membership facts, or newer state. Missing or stale details do not cause repeated list rebuilds or autostart-switch animations. A real inventory or rule-input change still refreshes membership. Native switch controls, lifecycle actions, and WebUI shortcuts retain their existing roles; no new setting is required. See [idle rebuild troubleshooting](Troubleshooting#docker-autostart-switches-keep-animating-or-the-list-rebuilds-while-idle).

On a compatible Unraid host, FolderView Plus prefers the local Unraid GraphQL API for Docker runtime-state reads. This requires no FolderView Plus setting, API key, remote connection, or GitHub secret. Capability detection happens locally each time the runtime is prepared.

The ownership boundary is intentionally conservative:

- Native Unraid/PHP inventory remains authoritative for which rows exist and for configuration metadata.
- GraphQL enriches those known rows after verifying their container IDs. If a container returns with the same name and a different ID, its state and WebUI details remain separate from the previous container until the native inventory refreshes.
- A lifecycle action first requests the affected container when the host supports targeted reads; periodic refresh uses the supported full-container query.
- Native Unraid controls remain the action owner on the legacy Docker page. API availability does not replace host menus or create duplicate container rows.

When the endpoint, permission, query shape, or requested capability is unavailable, FolderView Plus automatically uses its established PHP snapshot path. Temporary rate limits and service failures use bounded cooldowns before another API attempt. Existing folders and native rows stay usable during fallback.

Diagnostics expose only an aggregate provider state such as ready, fallback, cooldown, or unavailable. They do not export GraphQL results, container identities, query text, tokens, cookies, or server error details.

## Docker actions

Review the folder action preview before starting or stopping a group. A renamed container keeps its assignment when its ID still identifies it, even if a replacement takes its old name. Preview actions check the current inventory, including when adjacent members are hidden.

After an image update, FolderView Plus can recognize a recreated container by its name and verified dockerMan template or matching Compose project and service. For older records, it also checks the image repository and requires enough information to distinguish the container from other candidates.

- **Older dockerMan records** can recover with a saved 12-character container ID and a verified current user template.
- **Compose records saved with only a project** can recover within that project. FolderView Plus saves the new container ID and the service label when available. This also covers Nextcloud AIO children that still have no service label.

Wait for Docker to finish loading and compare the folder with its editor before removing members. Incomplete inventory or conflicting ownership blocks automatic recovery. Review [unavailable members](Folder-Management#membership-and-display-ownership) before deliberately assigning a replacement. Older records may lack the details to distinguish two containers that share a name, repository and owner.

Overlapping actions on different containers keep their own pending and completion state, including when responses finish out of order. A settled older action must not clear another container's pending indication. Capture page diagnostics while a stuck indicator is visible before refreshing.

### Stable refresh and folder menus

Stable **2026.10.27.05** preserves folder rows when lightweight and detailed replies contain equivalent container facts in different orders. Order-only differences no longer trigger repeated list rebuilds while idle. Real identity, image, relevant label, and membership changes still refresh grouping, while saved member and folder order remain authoritative.

Folder menus stay within the viewport near the bottom of a page and can scroll when taller than the available space. Nested Clone/Copy/Paste menus remain usable, and submenu arrows stay at the right edge in native and Aurora themes. Test an open menu after scrolling and at phone widths when reporting clipping.

Version **2026.10.15.07** reconciles native and API-prefixed container identities after Start, Stop, Pause, Resume, and Restart. Standalone containers and folder members refresh their native status in place and clear settled loading indicators while retaining native menus and grouping. Ambiguous shortened identities are not assigned to an arbitrary container. Hard-refresh Docker and Dashboard after updating, then test the original action through the native menu and the folder flow.

Start, Stop, Pause, Resume, and Restart show a blue loading icon at the right of the affected folder's name cell. It disappears after success; partial failures or unconfirmed state leave a warning icon. Click it, or use Enter/Space while focused, to open progress or failure details. Dismiss a warning from its details; closing pending details leaves the action running. Duplicate actions on the same containers are blocked while pending. Start/Stop/Pause/Resume are confirmed against refreshed state; Restart reports accepted requests.

Hover, focus, or tap a folder's running-count label for running, stopped, paused, and update counts, including whether descendants are included. Opening these details preserves expansion. Privacy masking applies to workload names.

Activating a nested folder preview opens the regular folder menu without expanding its parent. Focus, Pin, Lock, and Hide show their active states; **Expand to folder** expands and scrolls only when selected. Applicable management actions, including Move to root, use the same guarded flow as other folder menus. Escape closes the menu and restores focus.

> **Screenshot placeholder — Docker folder feedback**
>
> Capture an active folder shortcut, nested-folder menu, pending row indicator, and dismissible failure details with fictional workloads.

Eligible folder actions may start, stop, pause, resume, restart, or update members. Eligibility is calculated from current state and supported host actions; unsupported operations are hidden or disabled. Folder locks prevent accidental branch-level operations.

Always review the selected scope. A folder action may operate on several containers. The Docker menu's **Delete branch folders** action reviews the root and its descendants and saves a checkpoint before deleting the reviewed branch. [Delete a Docker folder branch](Folder-Management#delete-a-docker-folder-branch)

Collapsed preview cards can expose quick icons for **Open WebUI**, **View logs**, and **Open Console** when the container and host support them. These controls act on the selected member, not the complete folder.

The folder editor's **Context** setting controls what happens when the rest of a collapsed preview card is activated:

- **None** leaves the preview without a container context action.
- **Default** keeps native container actions separate. An editable preview name opens the original Unraid container editor; Enter activates its link. The icon, status, and remaining card surface open the original native menu, with Enter/Space on its focused menu control. Containers without a native Edit action, such as unsupported Compose/no-template rows, retain a non-editable name. The bridge uses Unraid's current original controls and does not copy host IDs or inline handlers into the preview.
- **Advanced** uses the popup trigger configured in the folder editor. In a one-row parent preview with a separate icon, the icon opens the popup. Click an editable container name or focus it and press Enter to open Unraid’s **Update Container** page.

With **Default** context, Preview Rows `2`, `3`, `4`, and `Unlimited` preserve separate name and menu actions in every visible row, including Expand/Scroll overflow and nested-folder previews.

## Clone and copy folder settings

On Docker, open a folder's **Clone** menu:

- **Clone folder** uses the existing full-folder clone workflow and suggests an unused copy name.
- **Clone settings only** creates an empty folder with the source appearance, layout/previews, and behavior. It omits members, matching rules, custom actions, and member-specific WebUI profiles.
- **Copy Folder Settings** copies all portable settings or only **Appearance**, **Layout and previews**, **Behavior**, or **Custom actions**.
- **Paste settings from…** lets you apply all copied categories or one available category. Choices that were not copied explain why they are unavailable.
- **View copied settings…** shows the source, copy date/time, included categories, and counts. **Clear copied settings** removes that copied profile.

Copy uses a brief notification. Before a real paste, review the changed categories and source, then confirm. Other categories, membership, matching rules, WebUI profiles, and child order stay intact. Portable custom actions exclude actions tied to specific members. An identical paste reports that no change is needed and creates no backup; a real paste creates a safety snapshot. If the destination or clipboard changes during review, refresh and preview again.

> **Screenshot placeholder — selective settings transfer:** capture Clone, Copy/Paste category submenus, clipboard details, and the confirmation with fictional folders.

## Custom WebUI profiles

Custom WebUI profiles let one Docker folder keep multiple named launch sets such as **Media Admin**, **Monitoring**, or **Daily Tools**. The original **Open all WebUIs** action remains available; a profile opens only the direct folder members selected for that profile.

To use one, edit the Docker folder, open **WebUI Profiles**, add a uniquely named profile, select at least one direct member, and save. The folder menu then shows **Open WebUI profile** with a ready count for each profile. **Manage WebUI profiles** returns directly to the editor section.

At launch time FolderView Plus resolves current runtime state and safe WebUI addresses instead of storing URLs in the profile. Only selected containers that are running, not paused, and currently expose a safe WebUI are opened. Stopped, paused, removed, or unavailable members stay selected for later but are skipped. If the browser blocks tabs, allow popups for the Unraid host and retry.

Profiles can be duplicated, reordered, searched, or deleted. A Docker folder supports up to 100 profiles and each profile supports up to 250 selected members. A verified rename updates the saved selection. An unresolved selection remains unavailable for review in the editor.

When the submenu opens to the side, its first profile aligns with the **Open WebUI profile** row where the viewport allows. On narrow screens it can open above or below that row and scroll within the available space. Use Arrow Right to enter the submenu from its focused parent item.

Profiles follow folder clone, full export/import, backup, and restore. Generic settings copy/paste, templates, smart defaults, and saved folder defaults intentionally omit them because their member selections belong to one specific folder.

> **Screenshot placeholder — Docker WebUI profile menu**
>
> Capture Open all WebUIs, Open WebUI profile with fictional names and ready counts, and Manage WebUI profiles. Include the desktop side submenu and the phone layout in a native theme or Aurora. Use test containers and enable Privacy.

## Hide and restore folder rows

The folder menu's four quick actions are **Focus**, **Pin**, **Lock**, and **Hide**. Hide removes the folder row from FolderView without deleting the folder, changing assignments, or stopping containers. Hiding a parent also hides its complete nested branch and member rows.

Use the 10-second **Undo** notice immediately after hiding. For later recovery, open **View -> Hidden folders**. Revealed hidden rows are dimmed and labeled **Hidden**; restore one from its folder menu or choose **Restore all hidden folders**. Host list still shows native rows because that mode intentionally bypasses FolderView grouping.

> **Screenshot placeholder — hidden-folder recovery**
>
> Capture the Hide quick action, Undo notice, and View -> Hidden folders recovery controls using fictional folders.

## FolderView Action Bar

The responsive Action Bar provides:

- Add Folder, Expand All, and Collapse All.
- Temporary Unassigned, Updates, Empty, and Health Issues filters with live counts.
- Manage Folders and the View menu.
- Show/hide empty folders, clear folder focus, refresh folder state, Bulk Assignment, Rules, Reset view, and Capture page diagnostics under Tools.

Unassigned/update/health filters are temporary and do not rewrite saved folder order or visibility. **Show/Hide empty folders** changes the persisted `hideEmptyFolders` preference. Reset view clears the temporary filter/focus state and returns all eligible rows.

The toolbar can inherit usable host colors and native button metrics without relying on a theme name. Folder actions and filters have clearer separation, and the floating scroll control stays clear of Manage Folders, View, and Tools as controls wrap. Current Aurora builds recognize Plus; see [Aurora compatibility](Compatibility-and-Performance#aurora-theme) before applying an older workaround.

With **Hide Empty Folders** enabled, a parent remains visible when a child or deeper descendant contains an effectively grouped container, including regex matches. Entirely empty branches remain hidden. Toggles, folder-state refreshes, page reloads, and folder moves preserve that rule; a parent that loses its last populated child becomes hidden. Temporary filters and explicitly hidden folders still apply separately.

> **Screenshot placeholder — Docker Action Bar**
>
> Capture live filter counts plus View and Tools menus using fictional containers and Privacy.

### Folder autostart and Edit actions

A folder's autostart change applies to the eligible containers in that folder. A preview-menu autostart action applies to the selected container. After saving, check Unraid's native switches and wait times. Use [Docker start order](Docker-Start-Order) to preview synchronization or review unused entries.

Click a folder icon to open its menu. In a Docker container preview, **Edit** is available when the container has a matching Unraid Docker Manager template. If a folder icon menu or container Edit action is missing, reproduce it before exporting a [sanitized support bundle](Activity-Diagnostics-and-Support#sanitized-support-bundles).

### Save current order to Unraid

In **FolderView**, open **Tools → Save current order to Unraid**. Review the flattened container list, including members of nested folders, then confirm. Unraid can also sort its native autostart list by this order. In a managed startup mode, FolderView Plus queues a separate synchronization. Reopen the startup plan afterward to verify the native sequence and waits. [Preview and verify startup order](Docker-Start-Order#preview-synchronize-and-verify)

With Privacy and **Mask names and icons** enabled, the preview uses numbered labels. If you need to verify names, cancel and reopen the preview privately with masking off.

The save requires a complete, unchanged container list and Unraid order between preview and confirmation. FolderView Plus checks the stored order before confirming success. If it cannot verify the result, inspect Unraid’s order before trying again.

## Command View

Command View is a FolderView-owned operational surface. Each folder card summarizes direct/descendant counts and eligible states, then offers branch-aware commands:

- **Start branch** and **Stop branch**.
- **Update branch** when updates are known.
- **Force update** when no normal update branch is available; use only when you intentionally want Unraid's force-update behavior for the branch.
- **Open WebUIs** for eligible members.
- **Edit** the folder.

Command View keeps the current container list if optional Docker details fail to load. If an entry looks incomplete, compare it with **Host list** before taking action.

Branch commands include descendants. Review displayed eligible counts before continuing. Locked or ineligible members remain excluded or disabled. On touch-capable devices, branch buttons, member cards, and member WebUI, console, and log controls have at least 44 px touch targets. Member actions wrap when space is limited.

> **Screenshot placeholder — Docker Command View**
>
> Capture a branch card with state counts and commands, plus the member shortcuts wrapping at smartphone width. Use disposable test containers.

## Status, health, and alerts

Running, Stopped, and Updates badges are enabled by default. The one-time migration introduced in 2026.10.20.11 enables Stopped for older Docker and VM settings when preferences first load. It does not repeat on every update; you may disable Stopped afterward, and existing Running and Updates choices remain saved. These choices control the matching status indicators through initial rendering, nested aggregation, and live status changes.

Badge visibility, empty-folder visibility, and page-view changes also refresh an already-open Docker page, including changes from another browser tab. Folder expansion and native rows are preserved. Each child folder keeps its own update controls when its parent’s status changes.

Folder summaries can show running/stopped/update badges, state details, trends, attention accents, and a runtime health badge. Docker health presets control how stopped percentages, updates, and all-stopped conditions affect severity. These are presentation and operator-awareness tools; they do not change container state.

In the **Docker API** health summary, **Unknown** means a count is unavailable. For example, the port conflict total needs both container and LAN counts. If either is missing, check Docker directly before assuming there are no conflicts.

## Privacy

The Docker-page Privacy control can mask names/icons, LAN IPs, ports, volume paths, registries, public IPs, interfaces, and external URLs. It changes rendered text, copied text, labels, tooltips, links, and new rows observed while enabled. It does not modify Docker configuration. See [Privacy](Privacy).

## Compose Manager

Compose Manager is an optional integration. FolderView Plus detects compatible labels and metadata where supported, but behavior depends on installed versions and available host markup. If rows are missing or duplicated, compare Host list, disable conflicting custom overrides, and include plugin versions in the report.

## Native Docker safe mode

When FolderView Plus detects an unsupported or future native Docker surface, it preserves Unraid's page and avoids injecting a second folder hierarchy. A safe-mode banner is a compatibility protection, not proof that saved folder data was deleted.

Do not force legacy selectors onto a native page. Capture diagnostics and check [Compatibility and Performance](Compatibility-and-Performance).

## Troubleshooting sequence

1. Switch to Host list and confirm native rows exist.
2. Reset temporary view filters.
3. Expand the affected folder and compare direct members.
4. Hard-refresh after plugin updates.
5. Disable custom CSS/JS temporarily.
6. Use Tools -> Capture page diagnostics before leaving the affected layout.
7. Copy runtime-banner diagnostics before refreshing if an error is present.
8. Open Settings Diagnostics and confirm the capture timestamp before exporting a sanitized bundle. If the browser could not save the snapshot, allow storage for the Unraid site and take a fresh capture.

An API fallback by itself is not data loss and normally requires no action. If runtime state appears stale, capture diagnostics before refreshing and include the aggregate API provider state in the report.

See also: [Docker Start Order](Docker-Start-Order) · [Folder Management](Folder-Management)

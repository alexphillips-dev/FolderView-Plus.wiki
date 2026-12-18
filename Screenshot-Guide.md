# Screenshot Guide

The wiki uses current screenshots where they exist and explicit placeholders where a visual would materially improve a task. This page is the capture checklist for replacing placeholders over time.

## Privacy rules for every capture

- Use an isolated test Unraid system and fictional workloads.
- Enable FolderView Plus Privacy where applicable.
- Quick finder query text remains readable under Privacy; use a fictional query or clear it before publishing.
- Remove server names, usernames, IP/MAC addresses, paths, URLs, serials, license details, terminal history, notifications, and unrelated widgets.
- Never include tokens, cookies, CSRF values, credentials, private repositories, or raw bundles.
- Capture the latest implemented interface documented by this Wiki and record the plugin version used.
- Use PNG at readable native resolution; avoid aggressive compression.
- Capture light and dark variants when color/theme is the subject.
- Capture desktop and smartphone variants when layout is the subject.

## Existing screenshots

The Wiki retains the banner and representative Setup Assistant and Docker runtime images. The old dark-theme Settings image showed retired Activity Center/navigation controls and is now historical, with an explicit current-theme placeholder. The older folder-editor General image and the image of its former Advanced Rules panel are historical. Use the current capture targets for the editor, its inline picker, and the Settings Rules workspace. Redesigned Advanced navigation, Recovery, and Logs have placeholders for current captures. The older Docker/VM Basic images and Start Order enable-checkbox image show historical layouts.

## Placeholder inventory

| Priority | Page | Needed capture |
| --- | --- | --- |
| High | Installation and Upgrades | Successful final installation report. |
| High | Dashboard | Classic with a second/third-column folder expanded while its header remains in the row, then Accordion and Compact Matrix comparison. |
| High | Privacy | Privacy option menu plus masked test row. |
| High | Logs, Diagnostics, and Support | Healthy Diagnostics summary and sanitized bundle preview. |
| High | Docker / Virtual Machines | Compact Quick finder grouped cards, configured test icons, available shortcuts, and privacy masks in desktop/mobile light/dark views. |
| Medium | Logs, Diagnostics, and Support | Report issue on GitHub beside Export support bundle, plus the issue chooser in its separate tab. |
| High | Backup, Recovery, and Migration | Import mode and row-diff preview. |
| Medium | Docker | View menu with FolderView, Host list, and Command. |
| Medium | Folder Editor | Preview tab with member/child inclusion. |
| Medium | Folder Editor | Custom folder action configuration. |
| Medium | Appearance, Icons, and Themes | Third-party icon picker with the read-only Duplicates scope. |
| Medium | Appearance, Icons, and Themes | Themes with host and managed status, plus the separate Appearance Customization layer with tokens and preview. |
| Medium | Setup Assistant | Review the proposed member moves, uncertain matches and safety mode before applying. |
| High | Backup, Recovery, and Migration | Compare a single-type restore confirmation showing templates with a full rollback checkpoint showing any native startup changes. |
| Medium | Automation, Rules, and Templates | Bulk assignment plan/review. |
| Medium | Docker Start Order | Custom startup batches. |
| Medium | Virtual Machines | Three collapsed folders containing all five fictional guests, with the name, preview and Autostart columns visible on desktop and mobile. |
| Medium | Virtual Machines | Capture page diagnostics action and success state. |
| Low | Compatibility and Performance | Desktop/mobile comparison. |
| High | Docker Start Order | Three-mode selector, remaining policy, sequence waits, and enabled switches. |
| High | Docker Start Order | Autostart-disabled disclosure. |
| High | FolderView3 Migration | Migration preview, digest, optional native autostart, and verification. |
| High | Installation and Upgrades | Folder View 2/3 conflict pause and resolved banner. |
| High | Logs, Diagnostics, and Support | Recommended repair confirmation and healthy recheck. |
| High | Dashboard | Capture layout diagnostics control, closed-menu success notice, and storage-unavailable warning on desktop and mobile. |
| Medium | Docker | Responsive Action Bar filters and Tools menu. |
| Medium | Docker | Command View branch card, toolbar, and member controls at desktop and touch widths. |
| Medium | Settings Reference | Advanced rail or phone picker, plus a search showing **No settings found** with the query still visible. |
| High | Docker | Custom WebUI profile submenu with ready counts and Manage WebUI profiles. |
| High | Folder Editor | WebUI Profiles editor with fictional selected and unavailable members. |
| Medium | Docker | Hide quick action, immediate Undo notice, and hidden-folder recovery controls. |
| Medium | Docker | Populated ancestors with Hide Empty Folders enabled, plus Move to root before/after without a refresh. |
| Medium | Folder Management | Tree scan with repairable/advisory findings. |
| Medium | Folder Editor | Chevron/Status composite showing Started, Paused, Stopped, the Text picker, and **Theme default**, plus light/dark examples demonstrating automatic readable text and one explicit custom override. |
| Medium | Appearance, Icons, and Themes | Named appearance profile and scope layers. |
| Medium | Appearance, Icons, and Themes | Custom Icon Manager quota and usage. |
| Medium | Appearance, Icons, and Themes | One Settings page heading, centered Order-column tree controls, Aurora toolbar caption/icon centering, and NeoRaid light/dark host recognition in 2026.10.30.05 or newer, including native Sort and touch controls. |

## Current release captures

Use the current stable build for new captures. Open capture tasks include the General and Status editor layouts, dependent controls, nested-folder layout, native edit links in Docker previews, and Aurora-specific heading behavior. For current workflows, prioritize the Settings search empty state, read-only icon duplicates, Appearance page scrolling, and a reviewed Recovery restore. The existing representative runtime images cover earlier layouts. Current live Unraid captures remain pending.

For 2026.12.18.07, capture the [new hover choices](Folder-Editor#preview), a [Dashboard](Dashboard#layout-choices) panel with two and three members aligned at 560 pixels, and the [quick actions menu](Settings-Reference#basic-docker-and-vm-controls) after releasing a long press. Use fictional names and icons.

The placeholder inventory also remains open for theme identity/adaptation and control sizing, idle Docker diagnostics, rule-preview freshness and assignment review, icon management, folder moves, Dashboard layouts, Setup Assistant, Recovery, and Logs. Use fictional resources for the [Members assignment column](Folder-Editor#members), the [Docker order preview](Docker#save-current-order-to-unraid), and a runtime view with the [Unassigned group](Docker#group-unassigned-containers). Existing written instructions cover these tasks.

## Replacement procedure

1. Capture and privacy-review the image.
2. Add it under `docs/images/screenshots/` in the source repository through a normal reviewed change.
3. Update the corresponding wiki placeholder to the stable raw image URL.
4. Add descriptive alt text that explains the task, not visual decoration.
5. Verify the wiki at normal and mobile widths.

Placeholders are intentional documentation tasks, not claims that a feature is unfinished.

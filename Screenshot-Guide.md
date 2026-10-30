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

The Wiki retains the banner and representative Setup Assistant and Docker runtime images. The old dark-theme Settings image showed retired Activity Center/navigation controls and is now historical, with an explicit current-theme placeholder. The older folder-editor General image is historical too; a placeholder describes the inline picker. Redesigned Advanced navigation, Recovery, and Logs replace obsolete screenshots with placeholders. Docker/VM Basic images that showed runtime rows and the older Start Order enable-checkbox image remain historical assets rather than current UI references.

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
| Medium | Appearance, Icons, and Themes | Third-party icon picker. |
| Medium | Appearance, Icons, and Themes | Themes with host/managed status and imports; separate Appearance Customization layer with tokens and preview. |
| Medium | Setup Assistant | Review step with impact/safety mode. |
| Medium | Automation, Rules, and Templates | Bulk assignment plan/review. |
| Medium | Docker Start Order | Custom startup batches. |
| Medium | Virtual Machines | VM runtime nested folders. |
| Medium | Virtual Machines | Capture page diagnostics action and success state. |
| Low | Compatibility and Performance | Desktop/mobile comparison. |
| High | Docker Start Order | Three-mode selector, remaining policy, sequence waits, and enabled switches. |
| High | Docker Start Order | Autostart-disabled disclosure. |
| High | FolderView3 Migration | Migration preview, digest, optional native autostart, and verification. |
| High | Installation and Upgrades | Folder View 2/3 conflict pause and resolved banner. |
| High | Logs, Diagnostics, and Support | Recommended repair confirmation and healthy recheck. |
| High | Dashboard | Capture layout diagnostics control, closed-menu success notice, and storage-unavailable warning on desktop and mobile. |
| Medium | Docker | Responsive Action Bar filters and Tools menu. |
| Medium | Docker | Command View branch card and commands. |
| High | Docker | Custom WebUI profile submenu with ready counts and Manage WebUI profiles. |
| High | Folder Editor | WebUI Profiles editor with fictional selected and unavailable members. |
| Medium | Docker | Hide quick action, immediate Undo notice, and hidden-folder recovery controls. |
| Medium | Docker | Populated ancestors with Hide Empty Folders enabled, plus Move to root before/after without a refresh. |
| Medium | Folder Management | Tree scan with repairable/advisory findings. |
| Medium | Folder Editor | Chevron/Status composite showing Started, Paused, Stopped, the Text picker, and **Theme default**, plus light/dark examples demonstrating automatic readable text and one explicit custom override. |
| Medium | Appearance, Icons, and Themes | Named appearance profile and scope layers. |
| Medium | Appearance, Icons, and Themes | Custom Icon Manager quota and usage. |
| Medium | Appearance, Icons, and Themes | One Settings page heading, centered Order-column tree controls, Aurora toolbar caption/icon centering, and NeoRaid light/dark host recognition in 2026.10.30.03 or newer, including native Sort and touch controls. |

## Current release captures

For **2026.10.27.05**, privacy-reviewed live Unraid captures remain pending for host identity/adaptation/control-sizing details, stable idle Docker columns and retained movement diagnostics, automatic cleanup's healthy Storage and paths result, rule-preview freshness/assignment confirmation, and bottom-edge/nested menus in native and Aurora themes. Existing Themes/Appearance desktop/mobile captures remain pending too. Written guidance distinguishes current Aurora ownership support from older-build workarounds; no image is presented as universal compatibility or live-host acceptance.

For 2026.10.20.11, additional privacy-reviewed captures remain pending for the optional Docker title and font/formatting controls, selective Clone/Copy/Paste menus and clipboard review, enabled badge defaults, the readable Latest backup badge, and dated Logs with a Skipped scheduled-check reason. Existing written instructions cover these controls. Earlier current privacy-reviewed captures remain pending for the inline icon browser and upload cards, information tooltips and disabled controls, nested Basic rows, restored full FolderView3 preview/apply outcomes, and sanitized editor evidence. Written instructions describe the released behavior; no screenshot is presented as live-host validation.

## Replacement procedure

Additional captures for stable 2026.10.13.06 are pending for Add folder/group and saved groups, the guided Rules builder/table, Docker nested-folder menus and row action feedback, and the Custom Icon Manager's 16 MiB cap and deletion fallback. Outdated Rules markup is replaced by a clearly labeled placeholder until a current privacy-reviewed capture is available.

Additional captures for stable 2026.10.05.06 remain explicitly pending: immediate Docker folder moves and populated Docker ancestors with Hide Empty Folders, Dashboard header-preserving expansion and capture feedback, recent diagnostic evidence, grouped Advanced navigation/mobile picker, compact Basic Alerts and Health details, Recovery summary/history, snapshot chooser/results, Bulk assignment desktop/mobile, Operations, Logs, defaults editor, appearance preset/undo/save-copy controls, and type-specific missing-reference repairs. Written task instructions describe the released controls; placeholders identify images still needed.

1. Capture and privacy-review the image.
2. Add it under `docs/images/screenshots/` in the source repository through a normal reviewed change.
3. Update the corresponding wiki placeholder to the stable raw image URL.
4. Add descriptive alt text that explains the task, not visual decoration.
5. Verify the wiki at normal and mobile widths.

Placeholders are intentional documentation tasks, not claims that a feature is unfinished.

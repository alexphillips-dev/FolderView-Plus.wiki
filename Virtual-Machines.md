# Virtual Machines

FolderView Plus applies the same folder model to Unraid VMs while respecting VM-specific actions, autostart state, and resource information.

> **Screenshot placeholder — current VM Basic settings**
>
> Capture the VM folder list and Edit folder defaults link using fictional folders. The previous image illustrated a runtime row rather than Basic Settings.

## What is shared with Docker

- Nested folders, parent/child ordering, pinning, and manual/automatic sort.
- Modern folder editor and collapsed previews.
- Basic search, filters, import/export, folder defaults, and clear workflow.
- Dashboard grouping and layout preferences.
- Live refresh, performance profiles, lazy preview, theme compatibility, and status presentation.
- Auto-Rules, bulk assignment, templates, backups, restore, and diagnostics.

Docker and VM data remain separate. A Docker export cannot be applied to VMs and a VM export cannot be applied to Docker.

## Quick finder

The magnifying glass immediately left of Basic/Advanced searches **VM folders and virtual machines only**. Click it or press Ctrl+K (Command+K on macOS), then type a VM name or containing folder path. Empty queries show no results. **All**, **Folders**, and **Virtual machines** filters, counted collapsible sections, configured icons, keyboard selection, and compact mobile layouts follow the [Docker Quick finder workflow](Docker#quick-finder).

Click a result or select it with arrow keys and press Enter to expand the containing branch and reveal its native row. Folder cards offer Focus folder and Edit folder. VM results offer **View logs** when Unraid provides a log location and **Actions** when the native VM menu is available. Unraid owns its native console and power controls. Quick finder and the VM page both show **Unknown** when the current state cannot be verified.

Names, icons, and containing paths follow the VM **Mask names and icons** choice. The typed query remains readable, temporary, and absent from diagnostics. Clear identifying text before sharing a screenshot. Escape or clicking outside closes search, and the keyboard shortcut preserves open-dialog focus and input-method composition.

> **Screenshot placeholder — VM Quick finder**
>
> Capture VM-only results and native Actions/log availability using fictional names, in desktop and smartphone layouts.

## Status badges and live view settings

Running and Stopped badges are enabled by default. The one-time migration introduced in 2026.10.20.11 enables Stopped for older VM settings when preferences first load. It does not repeat on every update; turn it off again if desired, and the choice stays saved. Existing Running choices remain unchanged. The matching indicators remain consistent during initial rendering and live updates. Changes to badge or empty-folder visibility update an already-open VM page, including changes from another browser tab, without deleting folders or native rows.

A paused guest does not increase the **Running** count. For example, a folder with one running VM and one paused VM shows one out of two running. Both guests can still appear under [Started Only on the Dashboard](Dashboard#layout-choices).

### Folder width and previews

Under **Settings → FolderView Plus → Basic → VMs → Filters and view settings → Layout**, choose **Application width**. **Standard** is the default. **Compact** reserves less space and **Wide** reserves more. The name column can grow to fit longer names or status labels, then shrink when the extra space is no longer needed.

You can leave every VM in a collapsed folder. The previews and Autostart switches should stay in place while the page is idle. If they still jump sideways after an update, hard-refresh the VMs page and try expanding and collapsing a folder. If the movement returns, click the folder icon and choose **Capture page diagnostics** before leaving the page. See [VM folders jump sideways while idle](Troubleshooting#vm-folders-jump-sideways-while-idle).

For large folders, [deferred previews](Compatibility-and-Performance#deferred-previews) can load as you scroll. Expand a parent to see the latest state of its child folders.

### Group unassigned VMs

Open **Settings → FolderView Plus → Basic → VMs → Filters and view settings → Layout** and enable **Group unassigned items**. VMs with no effective folder assignment move into an expandable **Unassigned items** group on the VM page and the VM Dashboard tile. Existing groups, membership, and VM controls stay available. The Docker setting is independent.

## VM-specific information

The Settings table can show Autostart and Resources columns. VM health uses configurable warning and critical thresholds for vCPU and memory. These summaries flag unusual allocations; they do not change VM definitions.

Default thresholds are:

| Resource | Warning | Critical |
| --- | ---: | ---: |
| vCPU | 16 | 32 |
| Memory | 32 GiB | 64 GiB |

Adjust thresholds for your host capacity and workload norms.

## Runtime actions

Folder actions use current VM state and the VM's UUID. A rename can keep the assignment if the UUID matches. When a VM with the same name has a different UUID, review its assignment in the folder editor before including it in saved actions. [Folder Management](Folder-Management#membership-and-display-ownership)

Open the folder menu and choose **Clone → Clone folder** to copy the saved assignments. Cloning a folder does not duplicate a VM. If a guest matches both folders, review [which folder displays its native row](Folder-Management#membership-and-display-ownership).

An **Unknown** state can be temporary, for example during shutdown. It does not qualify the VM for FolderView Plus power actions or confirm the result of an earlier action. Once Unraid reports a known state, options update. **Resume** resumes a paused VM and requests a wake for a VM in power-management suspension. Verify the guest reports its expected state after the action.

Use **Capture page diagnostics** while a missing-row, overflow, or layout problem is visible. The capture stores aggregate counts and layout information for the VM viewport. It omits names, UUIDs, disk paths, URLs, selectors, and raw DOM. Open Settings Diagnostics and confirm the capture timestamp before exporting a sanitized bundle. If the browser cannot save the snapshot, allow storage for the Unraid site and take a fresh capture.

Folder autostart changes also account for native VM detail rows. Navigation and late refresh replies must not restore stale rows or earlier expansion choices. If a discrepancy remains, compare native Unraid state, record whether details were expanded, and capture diagnostics before refreshing.

## VM privacy

VM privacy can mask names/icons, disk paths, MAC addresses, public IPs, network interfaces, and external URLs. Privacy is presentation-only and does not alter libvirt or VM configuration.

> **Screenshot placeholder — VM runtime folders**
>
> Capture nested VM folders and the **Unknown** state in both the VM row and Quick finder. Use test VM names and mask disk paths and MAC addresses.

Click a folder icon to open its menu. If the menu fails to appear, reproduce before exporting a [sanitized support bundle](Activity-Diagnostics-and-Support#sanitized-support-bundles).

## Common VM checks

- If the page is empty, confirm the native VM page contains rows before diagnosing FolderView Plus.
- If resource badges look wrong, verify current VM definitions and the configured thresholds.
- If autostart state differs, refresh inventory and compare native Unraid state.
- If Dashboard differs from the VM page, reset Dashboard filters and confirm both use the same saved VM folder map.
- For a visual defect, capture page diagnostics before navigating away; a later support bundle cannot reconstruct the previous viewport.

Next: [Dashboard](Dashboard) · [Troubleshooting](Troubleshooting)

# Docker Start Order

`Advanced -> Docker start order` previews and manages Unraid's native Docker autostart sequence. It is separate from starting or stopping containers on the current Docker page: saved changes take effect the next time the Docker service starts, such as during a server reboot.

> **Screenshot placeholder — current Start Order workspace**
>
> Capture the current three-mode selector and sequence preview. The previous screenshot used an older enable-checkbox interface and has been retired from this guide.

## Start-order modes

| Mode | Ownership and behavior |
| --- | --- |
| Leave Unraid order unmanaged | Read-only preview of Unraid's current sequence. FolderView Plus does not rewrite the autostart file, and **Sync now** is disabled. |
| Follow Docker page order | Flattens the effective Docker page order, including containers inside folders, into Unraid's autostart sequence. |
| Custom batch order | Builds explicit phases from folders and individual containers. Only containers with native Docker autostart enabled are written into the sequence. |

Changing mode edits the plan; use **Preview order** to inspect the resolved sequence before writing it.

> **Screenshot placeholder — start-order mode and sequence**
>
> Capture the three-mode selector, Remaining autostart containers policy, sequence table, wait controls, and enabled switches with fictional containers.

## Remaining autostart containers

Custom batches may not mention every autostart-enabled container. Choose how those remaining containers are placed:

- **Start after custom batches**
- **Start before custom batches**
- **Keep their current relative order**

The policy changes placement, not membership. Native autostart still determines whether a container participates.

## Custom batches

Each batch can contain folder references and individual containers. You can:

- Name and reorder batches.
- Add, remove, and reorder batch items.
- Use the folder's saved member order or the explicit item order.
- Set a delay after the batch from 0–3600 seconds.
- Mark the batch with the parallel note used by the planner.

Folder references are resolved against the current folder hierarchy and inventory at preview time. Folders imported through full FolderView3 migration retain the same explicit-member, label, and source-order regex precedence as the runtime pages. A container added individually to a batch is resolved by its current name. Review those entries after replacing a container, even if you reuse its name. The preview flags missing folder and container entries and shows which resolved containers have native autostart disabled.

The planner uses the same primary folder ownership as the Docker page and separately checks native autostart and waits. A same-name replacement without verified identity does not inherit a saved manual assignment into a startup batch. If identity, image, labels, or matching rules change, open a fresh preview and check how the remaining-container policy places each enabled workload. [Saved membership and identity](Folder-Management#membership-and-display-ownership)

> **Screenshot placeholder — custom startup batches**
>
> Capture two test batches, one folder item, one individual container, member-order selection, and a short delay. Do not expose production service names.

## Wait times and precedence

The preview table exposes a 0–3600 second wait for each participating container. A custom per-container wait is the most direct control. Batch delay is applied to the final autostart container resolved for that batch. Review the displayed sequence after changing either value; it is the authoritative plan that will be synchronized.

If a container appears more than once in the native autostart file, synchronization keeps the extra records and their individual waits. Check duplicates before relying on the startup sequence.

Waits are elapsed-time delays. FolderView Plus does not probe HTTP endpoints, Docker health checks, databases, or application readiness.

## Autostart switches

The sequence table includes an **Enabled** switch backed by Unraid's native Docker autostart setting. Turning it off removes that container from future autostart sequences. The **Autostart disabled** disclosure lists disabled containers and lets you enable one so it can enter the plan.

Changing autostart is a real host configuration change, not a display-only filter. Review the container and confirmation carefully.

> **Screenshot placeholder — autostart disabled disclosure**
>
> Capture the collapsed and expanded disclosure using fictional stopped containers. Do not include production names.

## Preview, synchronize, and verify

1. Confirm native autostart for every intended container.
2. Select a mode and remaining-container policy.
3. Build custom batches when applicable.
4. Click **Preview order**.
5. Review every sequence row, wait, enabled switch, warning, disabled item, and stale entry.
6. Resolve missing or duplicate identities.
7. Click **Sync now** only in a managed mode.
8. Reopen and preview again to confirm the saved host sequence.
9. Verify actual startup during a controlled maintenance-window reboot or Docker-service restart.

Managed synchronization preserves native entries whose containers are absent from the current inventory, along with their saved waits. In a managed mode, use **Review unused autostart entries** when it appears in the preview. Confirm **Remove entries** only for containers you no longer want to autostart. Removing an entry also removes its wait. If the file or reviewed entries change before confirmation, reopen the preview and review the current list.

> **Screenshot placeholder — unused autostart entry review**
>
> Capture the warning, review list and confirmation with fictional entries.

Inventory refreshes, runtime snapshots, and diagnostics preserve native entries and waits. Cleanup requires a fresh, available Docker inventory. **Leave Unraid order unmanaged** leaves the native file under Unraid ownership.

The Docker page's **Save current order to Unraid** writes the reviewed Docker row sequence to Unraid and can change native autostart order. **Docker row placement** controls the display. A **Manual** folder reorder in Settings saves FolderView Plus preferences and reports any managed startup synchronization separately. If the folder order saves but native synchronization fails, review **Preview order** and compare Unraid's waits before trying **Sync now**. [Save current order to Unraid](Docker#save-current-order-to-unraid)

In **Leave Unraid order unmanaged**, the startup preview shows native waits and stays read-only. Saved managed waits are available again when you return to a managed mode.

## Safety and recovery

- Record or export the previous order before a large change.
- **Undo setup** in [Setup Assistant](Setup-Assistant#after-apply) can restore the native order and waits changed by its final synchronization. A conflicting later edit stops the undo. Reopen **Preview order** and check the saved values before making further changes.
- If the preview reports a missing or empty autostart file and you expect enabled containers, restore a known-good copy to recover the saved switches, order, and waits. If the file is unreadable, check Docker storage and restore a known-good copy if the file is damaged. Reopen **Preview order** and compare it with the native Docker page before synchronizing.
- Keep critical dependencies in small, understandable phases.
- Do not use long delays to conceal an unresolved dependency problem.
- If FolderView order and host order disagree, confirm the selected mode and rebuild the preview.
- Switch to unmanaged mode when Unraid should remain the sole owner.
- After interrupted configuration work, automatic recovery can preserve newer edits made to Unraid's native startup order or waits. Compare the current native settings and preview before synchronizing again.

## Boundaries

- This controls Docker autostart only, not VM autostart.
- It does not start or stop containers immediately.
- It does not wait for application health or replace Compose dependency management.
- It cannot safely order a container missing from current inventory.

See also: [Docker](Docker) · [Backup, Recovery, and Migration](Backup-Recovery-and-Migration) · [Troubleshooting](Troubleshooting#start-order-does-not-match)

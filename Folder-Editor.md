# Folder Editor

The modern editor creates and updates Docker and VM folders. Its live preview is a design aid; save and verify the actual Docker, VM, and Dashboard surfaces before considering a change complete.

> **Screenshot placeholder — current General tab**
>
> Capture the inline Icon browser beside Parent Folder, compact cards, source buttons, Use icon/Cancel, and information icons in desktop/mobile light/dark layouts. The older General screenshot is retained only as a historical asset.

## Editor actions and inheritance

- **Restore Saved Values** discards unsaved edits and reloads the saved folder.
- **Apply plugin defaults** asks for confirmation. It resets preview, chevron, status, rules and advanced overrides while keeping the name, icon, members and custom actions. Cancelling the prompt leaves your current edits intact.
- **Suggest Defaults** derives a conservative starting point from the folder type and current content.
- Fields that say “Use global” or remain blank inherit the relevant global setting.
- Docker and VM can have different available controls; Docker-only fields are hidden for VM folders.

Saving checks the current configuration revision. If another tab or operation changed the folder, reload the current folder and review your edits before submitting again.

**Submit** saves the current edits and then leaves the editor. An unchanged existing folder leaves immediately without an unnecessary save. Real edits still wait for confirmed persistence and any required Docker order synchronization; a failed save keeps the editor open with its error. **Cancel** discards unsaved changes, so reopening uses the saved values and dependent-control state. Save as copy and folder-default edits retain their own save paths.

When Aurora is detected, its extra page heading is hidden during startup while the editor's own title remains visible. This heading suppression is scoped to Aurora.

## General

To edit a starting profile instead of a folder, open **Edit folder defaults** under Docker or VMs in Settings. The editor shows the saved defaults and **Save as defaults**, while hiding folder identity and membership controls. Saving affects future folders only; see [Folder defaults](Folder-Management#folder-defaults).

| Control | Behavior |
| --- | --- |
| Name | Must be valid and unique among siblings. Control characters are rejected. |
| Parent folder | Moves this folder and its descendants without flattening the branch. Maximum hierarchy depth is six. |
| Icon | Uses built-in, third-party, uploaded, URL/data-image, member, or fallback icons. |
| Folder WebUI | Adds a folder-level WebUI action. |
| WebUI URL | Optional explicit URL; blank inherits the normal folder WebUI behavior. |

Name, Folder WebUI, and WebUI URL share a desktop identity row. The WebUI toggle stays left-aligned with its On/Off label beside it, and the URL input fills its card. Smaller screens stack the fields.

The inline Icon module opens on **Built-in icons**, with **Icon Packs** and **My uploads** alongside **Use default icon**. Select a thumbnail to preview it, choose **Use icon** to update the editor, then save the folder. Picker **Cancel** discards a pending choice and can undo the most recent applied icon while leaving the picker open. Manual URL/default-icon changes remain authoritative; a renamed or deleted uploaded file is not restored. **Icon URL or path** stays beneath the current-icon preview. Upload is available only in **My uploads**; completed uploads are previewed and require **Use icon**, then folder Save. Cancelling selection retains uploaded files. Deleting that unused selected icon returns all editor previews to the default icon, while preserving a different choice made during deletion. Files can be up to 16 MiB; see [Custom Icon Manager](Appearance-Icons-and-Themes#custom-icon-manager) for upload, deduplication, replacement, and reference safeguards.

### Information and unavailable settings

Hover or focus an information icon for setting help; tap to keep it open on touch screens. Escape or an outside tap dismisses it. Help remains available when a setting is disabled. Dependent controls stay visible and grayed out until their controlling option permits them, and retain their saved values. Turning on the required setting immediately enables its dependent controls and removes disabled styling without submitting first. These are still unsaved edits until **Submit**; **Cancel** discards them. Docker-only controls remain hidden in VM editors. Panel headings carry shared help without duplicate inner headings.

## Members

Members are direct containers or VMs. Child folders are separate hierarchy nodes. Search, select, and manually order eligible members in this tab. A member normally has one effective folder after manual membership, labels, and ordered rules are evaluated.

Preview selections do not change membership. You can hide a member added by a rule from the preview while keeping the rule assignment. The visibility choice survives saving and reopening the folder. If a member is unavailable, check inventory, rule conflicts, and whether another folder owns it.

The nested-folder panel appears only when the edited folder has child folders. Drag those rows or use their reorder controls to change child order; icons, names, and counts align with the controls. A folder without children hides the complete nested-folder panel while retaining its normal container or VM member list. Temporarily unavailable saved members remain selected until you deliberately remove them. The editor verifies identity as well as name. If a new container or VM reuses a saved name without matching the saved identity, the old entry remains unavailable and keeps its reference. To assign the replacement, remove the unavailable entry, submit the folder, then reopen it and select the new resource.

The **Assignment reason** column next to each member name shows whether the item was assigned manually or matched by a label, regex, or rule. If several folders match, the reason can identify the winning folder and other matches. Expand **Assigned to other folders** below the member table when it is available to inspect assignments for items outside the table. A **Preview** prefix marks reasons calculated from unsaved edits. Use it to review how membership will change before **Submit**.

> **Screenshot placeholder — Members assignment reasons**
>
> Capture the Members tab with a fictional manual assignment, a rule match, and an unsaved edit labeled Preview.

In **Members**, changes to child-folder order are reflected before Submit. You can correct an invalid member-search filter independently of saving the folder.

## Preview

The saved effect plays once when the pointer enters the Docker folder icon or name, VM folder row or Dashboard header. Move away and return to replay it. Crossing Docker’s preview column leaves the animation ready. Runtime effects respect reduced motion. The Advanced preview’s hover trigger controls when its popup opens independently.

VM previews use live VM state.

| Control group | Choices and effect |
| --- | --- |
| Preview mode | None, Icon and label, Only icon, Only label, or List. |
| Visibility | Always visible or hover-only. |
| Docker update emphasis | Orange member text and/or separate folder-title highlighting when an update is available. |
| Text width | Optional CSS length; blank means automatic/unlimited width. |
| Rows | 1, 2, 3, 4, or Unlimited. |
| Overflow | Use row limit, expand the row to show all, or horizontal scroll. |
| Icon styling | Optional grayscale. |
| Hover animation | Choose None, Lift, Bounce, Pop, Glow, Flip, Wiggle, Slide, Swing, Jelly, Orbit, Heartbeat or Nod. Hover over the live preview before saving. |
| Docker preview status | Status symbol, grayscale stopped icons, or hidden status. |
| Child folders | Show child-folder chips and choose direct children, 2 levels, 3 levels, or all nested folders. |
| Quick actions | WebUI, logs, and Docker console where supported. |
| Dividers | Vertical bars with color and 1–4 px thickness. |
| Row separators | Optional horizontal separators with color. |
| Border | On/off, color, thickness, and glow. |
| Context | None, Default, or Advanced. Advanced supports click/hover trigger. |
| Advanced graph | None, Combined, Split, CPU only, or memory only, with time window in seconds. |

Preview WebUI and console are Docker-only where the host supports them. Logs remain subject to current runtime capability.

To open the Advanced Docker popup on hover, select **Preview Context -> Advanced** and **Activation mode -> Hover**, then hover the preview’s popup trigger. In a one-row parent preview with a separate icon, hover the icon to open the popup. Click an editable name or focus it and press Enter to open **Update Container**.

Mouse hover works on computers with a touchscreen and a fine pointer. Touch-only devices open the popup with a tap. **Show preview only on hover** controls when the preview is visible.

**Preview status -> Grayscale stopped icons** works in both **Icon and label** and **Only icon (clean)** modes. Keep **Preview icon grayscale** off to leave running members colored; that separate switch makes every preview icon gray. These controls apply to member preview icons, not the folder icon itself.

> **Screenshot placeholder — Preview tab**
>
> Capture preview mode, rows/overflow, child-folder depth, border/divider settings, and Advanced context using fictional members.

## Chevron

Choose Minimal, Boxed, Ghost, Pill, or Filled. Set the primary and hover colors or reset them to the defaults. With the default hover color, Docker and VM hover and keyboard focus follow the primary color. Verify the result in light, dark, high-contrast, keyboard-focus, and touch layouts.

## Status

| Control | Behavior |
| --- | --- |
| Accent | Optional left-side accent bar and color across runtime, Dashboard, and editor preview. |
| Started/Paused/Stopped colors | Per-folder indicator palette. The default Started indicator uses Unraid's native green. |
| Text color | Sets the status-label text independently from the Started, Paused, and Stopped indicators when a custom override is wanted. |
| Theme default | On by default. Uses readable text from the active Unraid theme; choosing a Text color turns this off, and resetting the palette turns it back on. |
| Lock status colors | Keeps explicitly selected colors authoritative against theme/host styling without forcing a custom Text color while Theme default is active. |
| Health warning/critical | Optional 0–100% stopped-member thresholds; blank inherits global/profile values. |
| Health profile | Inherit global, Strict, Balanced, or Lenient. |
| Updates policy | Inherit global, Maintenance, Warn, or Ignore. |
| All-stopped policy | Inherit global, Critical, or Warn. |
| Status warning | Optional per-folder stopped percentage for status-chip attention. |

Status and health controls summarize state; they do not start, stop, or update a workload. Existing folders that still carry the old unmodified white Started default are normalized to green. Unmarked white Text values from the previous default migrate to **Theme default**, while existing non-white custom Text colors remain custom. If white was intentionally selected before the explicit-override marker existed, select white once in the updated editor to preserve it as a deliberate override.

Accent On/Off text sits beside its toggle, with the Bar color picker following it. Status colors and Lock status colors share the wider desktop panel. Docker Health controls and their information help populate when editor initialization completes; this panel is hidden in VM editors. A warning threshold of **0%** is valid and remains saved. Narrow screens wrap or stack controls.

> **Screenshot placeholder — Chevron and Status tabs**
>
> Capture one chevron style, the Text picker with **Theme default**, accessible status colors, accent control, and inherited versus overridden thresholds. Include a light-theme example with automatic dark text and a dark-theme example with automatic light text.

## Rules

The Rules tab manages folder-targeted auto-assignment rules and legacy-regex conversion. Rule templates can build common matchers without hand-writing regular expressions. Preview shows matched, newly assigned, already controlled, and manually assigned members; manual members are not silently replaced by a preview.

Using **Restore saved** or **Plugin defaults** in the Rules section refreshes the editor’s automatic membership when the legacy regex changes. Review the Members list and preview before submitting. Existing manual selections stay in place.

Template previews use the same rule order and matching contract as runtime membership. Previewing remains read-only; explicitly applying an assignment plan can move existing manual assignments. Reopen a preview after changing its configuration or matching resources, and correct unsupported automatic regex patterns before saving/applying. See [simulator and conflicts](Automation-Rules-and-Templates#simulator-and-conflicts).

See [Automation, Rules, and Templates](Automation-Rules-and-Templates) for matcher types, priority, and the four separate reusable systems.

## Actions

Folder-menu actions are ordered and type-aware. A folder supports up to 200 custom actions. At the limit the editor disables the add button. If an import exceeds the limit, reduce the list in a copy before retrying. FolderView Plus rejects the oversized list without dropping actions.

**Standard actions** can Cycle between two states, Set a selected state, or Restart eligible targets. Select the member targets and optional Font Awesome icon. Current member state, folder lock, type, and host capability determine whether an action is enabled.

**User Script actions** run an installed task from the separate User Scripts plugin. Enter the task name exactly as it appears there—names are case-sensitive and spaces matter. Configure arguments, foreground/background selection, and icon.

> **Security:** a User Script action executes automation already installed on the server. Expose only trusted tasks and arguments through a folder menu, and test the task directly in User Scripts before delegating it to a multi-user UI.

Unavailable member targets or missing User Scripts tasks are not guessed. Repair the reference or remove the action.

Action names support Unicode and remain saved with their targets. Removing or adding a neighboring action preserves the remaining actions' names and targets; reopen after saving to verify a changed action set.

> **Screenshot placeholder — folder actions**
>
> Capture Standard and User Script action editors with fictional targets. Do not expose script bodies, paths, tokens, or production arguments.

## WebUI Profiles

The Docker-only **WebUI Profiles** section creates reusable named subsets for opening selected container WebUIs from the folder menu. It is not shown for VM folders.

1. Select **Add profile** and enter a unique name.
2. Choose one or more direct folder members. Use search, **Select all with WebUI**, or **Clear selection** for larger folders.
3. Duplicate or reorder profiles when useful, then save the folder.
4. Launch the saved profile from **Open WebUI profile** in the Docker folder menu.

Every profile must have a unique non-empty name and at least one selected member. The editor keeps stopped members and members whose WebUI is temporarily unavailable visible so selections can be prepared or repaired. A folder supports up to 100 profiles and a profile supports up to 250 selected members.

Profiles store member selections, not URLs. Current safe WebUI addresses and running state are resolved when the profile is launched. Profiles are preserved by clone, full export/import, backup, and restore, but they are excluded from generic settings transfer, templates, smart defaults, and saved folder defaults.

> **Screenshot placeholder — WebUI Profiles editor**
>
> Capture two fictional named profiles, search, WebUI-aware selection controls, available/unavailable members, and the shared theme-aware action buttons. Do not expose production container names or URLs.

## Advanced

| Control | Behavior |
| --- | --- |
| Hide update column | Removes the Docker update column within this folder presentation. |
| Override default actions | Replaces the normal folder menu actions with configured custom actions. |
| Hide default action button | Removes the normal start/stop/restart shortcut from the folder menu. |
| Expanded on Docker/VM tab | Initial expansion preference for the corresponding runtime page. |
| Expanded on Dashboard | Initial Dashboard expansion preference. |
| Dashboard overflow | Default follows the layout. Expand row shows all members. Scrollable panel lets you scroll vertically within a tall folder. This is separate from horizontal preview scrolling. |

On desktop, each pair under **Action Behavior** and **Expansion** shares a row. On/Off labels sit directly beside their toggles; narrow screens stack the fields.

> **Screenshot placeholder — Advanced tab**
>
> Capture action overrides, initial expansion, and Dashboard overflow with their warnings visible.

## Legacy regex conversion

Legacy folder regex remains readable for compatibility. Conversion creates an Advanced Include/Name-regex rule, creates a backup, and preserves the priority of existing higher rules. Invalid patterns must be repaired before conversion.

## Troubleshooting the editor

- **Blank or timed-out editor:** copy bootstrap diagnostics if available, then reload the page. **Try loading again** can resume some failed asset requests. A script timeout requires a fresh page load.
- **Missing members:** verify type, inventory, effective assignment, and rule priority.
- **Preview differs from runtime:** save, close, and verify the actual page.
- **Clipped controls:** test 100% zoom and disable conflicting custom CSS.
- **Save conflict:** reload current state; do not resubmit stale data.
- **Missing icon/action target:** run Diagnostics and repair or reselect the reference.

See [Troubleshooting](Troubleshooting#folder-editor-opens-blank) for recovery steps.

# Automation, Rules, and Templates

Use automation after a small manual layout works. Preview every large change and create a Recovery snapshot first.

## Know the four reusable systems

| Name | Where | What it stores | Persistence |
| --- | --- | --- | --- |
| Starter folder templates | Setup Assistant | Suggested starter folders and optional starter rules. | Applied into normal FolderView Plus configuration. |
| Rule templates | Folder Editor / Rules | A new ordered Include/Exclude matcher targeting a saved folder. | Stored in Docker or VM preferences. |
| Saved folder templates | Advanced Operations | Reusable folder appearance, preview, status, and action settings. | Separate `docker.templates.json` / `vm.templates.json` files. |
| Setup Assistant presets | Setup Assistant | Wizard choices such as route, detail, safety, and selected options. | Browser/profile storage only. |

These systems are not interchangeable. Saved folder templates and browser presets are not included in an environment export; preserve saved templates with a full plugin-directory copy.

## Bulk assignment

`Advanced -> Bulk assignment` builds a one-time Docker or VM move plan in a compact workspace.

Settings loads this tool on first use. If the download fails, reopen Bulk assignment to retry.

1. Select **Docker** or **VM**, then choose the destination folder in the sidebar.
2. Search by name, filter by current folder/status, and sort the member table. Both search fields stay synchronized. **Select all**, **Clear**, and **Invert** affect displayed rows.
3. Review selected and planned counts in the footer. Hidden selections remain selected and are counted; clear filters to see them. Members already in the destination do not add a move. **Unknown** means no runtime inventory entry is available for that saved member.
4. Expand **Review planned changes** when needed, then choose **Move containers** or **Move VMs** and confirm.

Destination and selection are retained independently for Docker and VMs during this page visit. Confirmation and saving lock the controls to prevent a changed target or duplicate submission. On phones, destination/filters sit above the table and the move button spans the footer.

The full batch is validated before commit. An invalid target blocks the operation instead of intentionally leaving a partial layout. Supported live changes create a safety backup, and failed items remain visible for review or retry.

> **Screenshot placeholder — bulk assignment review**
>
> Capture selection, plan, and review stages with fictional members and no server identifiers.

## Ordered auto-assignment rules

`Advanced -> Rules` contains independent Docker and VM rule lists. The first enabled matching Include or Exclude decision wins.

Normal workflow:

1. Select Docker or VMs. Summary cards show total rules, active rules, exclude rules, and targeted folders.
2. In **Create rule**, choose the target folder, Include or Exclude, match field, and Contains, Starts with, Ends with, or Exact. Review the live match count before saving.
3. Open **Advanced options** for raw regular expressions or Docker label keys. Label rules support Contains, Starts with, and Exact; an empty Exact value matches any value for that key.
4. Use **Scan suggestions** to find patterns, review them, and save only the checked suggestions.
5. Search the table, select rules for bulk enable/disable/delete/export, or use the row Actions menu to edit and move. Drag the handle or focus it and press Up/Down to reorder. Failed drafts remain available for correction.
6. Open **Rule Tester** to inspect one item, conflicts, and assignment previews. Preview is read-only. An explicit assignment Apply can move existing manual assignments to the previewed destinations. Review those moves before confirming.

An open row Actions menu stays available through routine refreshes when its rule list is unchanged. If that list changes and the menu closes, reopen it on the refreshed row. If a rule changes while you are editing it, reopen the rule and review the current values before saving.

> **Screenshot placeholder — current Rules workspace**
>
> Capture Docker/VM source controls, summary cards, the guided builder, smart suggestions, and the searchable table. The older Rules image shows the editor’s former Advanced Rules panel.

### Rule templates

The Folder Editor offers safe builders for common rules:

| Template | Docker | VM | Generated match |
| --- | :---: | :---: | --- |
| Name starts with | Yes | Yes | Escaped name-prefix regular expression. |
| Name contains | Yes | Yes | Escaped name-contains regular expression. |
| Image repository contains | Yes | No | Docker image repository match. |
| Compose project equals | Yes | No | Exact Compose project match. |
| Docker label equals | Yes | No | Exact `key=value` label match. |
| Catch-all | Yes | Yes | Explicit final broad name rule. |

Generated rules are enabled and can be Include or Exclude. New specific rules are inserted before an explicit catch-all so the broad rule remains last. Template previews and Setup Assistant suggestions use the same saved priority as runtime evaluation.

Preview separates:

- Matched items.
- Newly assigned items.
- Items already controlled by an earlier rule.
- Manually assigned members.

A preview never silently removes a manual member. Review and apply are separate operations.

### Priority example

If `Exclude name regex ^test-` is above `Include label media=true -> Media`, a container named `test-player` with that label is excluded because the first enabled decision wins.

### Simulator and conflicts

The simulator evaluates the current rules without changing folders. Use the conflict inspector when overlapping rules, labels, or existing membership can affect an item. Export rules before a major rewrite.

The reviewed plan is bound to the current configuration and matching resource facts. Changing rules, folders, resource identity, images, or relevant labels requires a fresh preview. Apply rechecks those inputs on the server under the configuration lock, creates a recovery backup for a real change, and commits the assignment batch through one guarded transaction. A no-op creates no backup. Do not bypass a stale-preview message.

Applying assignments is deliberate authoring: it can move a manual member, including a migrated FolderView3 explicit or label owner, to the previewed rule target. Ordinary rendering and folder actions continue to honor effective FolderView3 ownership. Native label/legacy-regex membership remains additive, so materializing a rule does not promise exclusive effective membership.

### Matching and membership

Automatic rules use Unicode code-point matching consistently in the browser and PHP evaluator. Supported regex syntax is their shared subset, not all ECMAScript or PCRE syntax. Invalid or unsupported patterns must be corrected before applying a preview or saving an edited rule. Existing folder-level regex keeps its legacy escape behavior across the browser, Diagnostics, Docker Startup, and folder actions. You can retry rule validation after a temporary failure without changing the pattern.

An enabled Include targeting a deleted folder is skipped so the next valid rule can match; an Exclude remains a global automatic-rule decision even if its old target is missing. For native Plus folders, Exclude suppresses the rule contribution, not existing manual, legacy-regex, or label membership. Relevant label/image/Compose changes refresh automatic membership, including removed labels. See [membership concepts](Folder-Management#membership-and-display-ownership).

## Legacy regex

Existing folder-level regex continues to run, import, export, and back up. New automation should use ordered Auto-Rules. Valid legacy values can be converted through the editor; conversion appends a compatible Include/Name-regex rule while preserving existing higher priority. Invalid regex remains visible for repair.

Conversion and template previews use the same supported evaluator as saved rules. A legacy expression outside that shared subset is rejected before conversion changes configuration; retain the original rule and correct it rather than expecting every valid legacy expression to be convertible.

If an item appears in a different folder than expected, open that folder’s [Members tab](Folder-Editor#members) and read **Assignment reason**. Converted legacy regexes preserve their original matching until edited. Correct predicates flagged as invalid or unsupported before applying an assignment plan.

## Saved folder templates

`Advanced -> Operations` can save reusable settings for Docker or VM folders of the matching type. They are useful for consistent preview, status, icon, and action behavior.

1. Find the saved template and select a destination in **Apply to folder**. The target stays selected when the list redraws.
2. Choose **Apply to folder** and check the folder name in the confirmation. Applying replaces the icon, transferable settings, actions and legacy regex. If the target is wrong, cancel and select it again.
3. Confirm **Apply**. FolderView Plus creates a safety backup and saves the folder settings and order together. If another edit changed the folder configuration, refresh and review the target again.
4. Check the target folder and any actions that depend on specific members. If Docker startup synchronization is pending or failed, review the [startup preview](Docker-Start-Order#preview-synchronize-and-verify) before retrying synchronization.

Export templates you want to keep before deleting them, especially when deleting several at once.

## Starter folders and Setup Assistant presets

Starter folder templates are proposed during guided setup and can include starter rules or smart-detected suggestions. They become ordinary folders/rules only after the Review plan is applied.

Balanced, Minimal, Power, and Media Stack are Setup Assistant quick presets. User-saved wizard presets remain in the current browser profile. They coordinate assistant choices but contain neither complete server configuration nor recovery history.

## Operations workspace

`Advanced -> Operations` combines deliberate folder runtime actions with saved folder templates. Runtime eligibility remains authoritative: a template can describe an action, but current host state decides whether it can run.

Choose a source, folder, and action in the folder-action card, then **Preview**. **Apply action** is visible but requires a current preview with eligible items. Changing the folder or action, or receiving an updated action plan, requires another preview. Items with unverified identity or unknown runtime state are skipped when the action requires a verified identity and eligible state. Check the preview before applying. The separate template card supports name search, a visible save-from-folder form, and automatic selection of a newly saved template.

> **Screenshot placeholder — current Operations:** capture the folder-action preview and searchable template library using fictional data.

## Safe automation checklist

- [ ] Manual layout is correct.
- [ ] Current snapshot/export exists.
- [ ] Rule and template type match Docker versus VM.
- [ ] Excludes precede broader includes when intended.
- [ ] Simulator result and manual-member list are understood.
- [ ] Catch-all is last.
- [ ] Apply preview has no surprising deletes or moves.
- [ ] Runtime pages are verified afterward.

Next: [Backup, Recovery, and Migration](Backup-Recovery-and-Migration) · [Folder Editor](Folder-Editor) · [Setup Assistant](Setup-Assistant)

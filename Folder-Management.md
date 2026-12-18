# Folder Management

Docker and VM configurations are separate, but their folder concepts are intentionally consistent.

## Create a folder

1. Open Basic Settings and choose Docker or VMs.
2. Select **Add folder/group**, then **Single folder**.
3. Enter the name, choose an icon or keep the default, and select **Create folder**.
4. Open the folder editor to choose a parent, assign members, review the preview, and save.

Use **Preconfigured groups** for the setup wizard's categories and Smart suggestions. Select the desired folders and choose **Create folders**; matching existing folder names are skipped.

Use **My groups** to save your own named collection of folder names and icons. **Save group** stores the template without creating folders. Reopen it under **Saved groups** to edit or deploy it. Deleting a saved group leaves deployed folders intact. Docker and VM groups are stored separately on the server, with up to 30 groups per type and 50 folders per group. Groups create root folders using the existing creation defaults and do not copy member assignments.

Use a unique group name and distinct folder names within the group. Changing only the letter case can still count as a duplicate. Group names allow up to 64 UTF-8 bytes and folder names up to 160. Some characters use several bytes, so shorten the name if the editor flags its length.

> **Screenshot placeholder — current Basic folder management**
>
> Capture the Docker and VM folder list, direct-member and child counts, compact toolbar, Add folder/group popup, and Edit folder defaults link. Include a parent with no direct members and a populated child while Hide Empty Folders is enabled.

## Hierarchy and membership

- A folder may be placed beneath another folder using the parent picker.
- The Members tab contains direct container or VM assignments; child folders are separate hierarchy nodes.
- A member should normally have one effective folder.
- Moving a parent keeps its branch together.
- Names must be unique among siblings; the same name may be meaningful in separate branches when no collision exists.
- The maximum hierarchy depth is six levels. Shallow, purpose-driven branches are easier to operate.

## Membership and display ownership

Saved manual references, effective membership, currently available members, and primary display ownership serve different purposes. A temporarily unavailable saved member is retained for later recovery. A renderer places a live member under its first eligible owner in the selected display order; changing display order does not rewrite matching rules or manual assignments.

Native Plus folders combine manual, legacy-regex, label, and managed-rule contributions. Migrated FolderView3 folders retain their legacy ownership precedence. Settings previews, Docker/VM/Dashboard grouping, diagnostics, folder actions, and Docker startup order use the shared membership rules while retaining their page-specific presentation and eligibility checks. Review [rule Apply behavior](Automation-Rules-and-Templates#simulator-and-conflicts) before materializing automatic matches into manual assignments.

Hierarchy moves preserve assignments, including unavailable members. Older name-only records can acquire an identity when the member is found. After that, a rename requires the same verified Docker container ID or VM UUID. A short Docker ID must be unique. If a renamed container still exists, folder actions follow its ID even when another container takes its old name.

After an image update, open Docker and compare it with the editor before changing any assignments. A same-name recreation can retain membership through its dockerMan template or Compose project and service. [Older Docker assignments](Docker#docker-actions) can also recover automatically when enough information is available.

A member that cannot be verified remains saved and appears as **Unavailable** in the editor. Check that the host inventory has finished loading before making changes. To deliberately assign a replacement, remove the unavailable entry and save. Reopen the editor, add the current workload, and review member-specific custom actions, profiles and preview visibility before saving again. A current workload can also qualify independently through an existing rule or label.

## Ordering

The compact drag and tree-move controls in Basic Settings keep their icon geometry when host themes change ordinary button padding. Tree move remains available by pointer and keyboard; mobile reorder retains its larger targets. Hard-refresh after updating if an icon appears below its drag handle.

Basic Docker/VM nested rows use curved branches with circular endpoints and inset name panels. Drag and folder-action controls have separate spacing and a divider; branch guides follow the visible collapsed/filtered list. Mobile reorder remains available.

### Hide empty folders

In Manage Folders, **Hide Empty Folders** includes effective members in child folders and deeper descendants. A parent with no directly assigned containers or VMs remains visible whenever a descendant contains members, including regex or rule matches. An entirely empty branch remains hidden. While runtime membership is still loading, Settings preserves the configured rows rather than temporarily hiding a valid branch. The setting changes visibility without removing folders or assignments.

The Docker runtime page follows the same populated-ancestor rule in stable **2026.10.05.06** or newer, using containers actually grouped into the branch. If a populated parent disappears, update to that version or newer and hard-refresh. Toggle Hide Empty Folders off/on, refresh folder state, and verify the parent/child arrangement in both Settings and Docker. See [Troubleshooting](Troubleshooting#populated-parent-disappears-with-hide-empty-folders).

### Sort and move folders

Manual order uses the six-dot handles and one-step arrow controls. Name and timestamp modes calculate order automatically. Pinned folders take priority. Open **View & Organization → Order** and choose **Use current visible order** to save the displayed folder sequence and switch to Manual.

Folder order saves verify the current folder and preference revisions. If another tab changed either one, refresh and repeat the move. Docker reports startup synchronization separately. If the message says the folder order was saved and startup sync is queued or failed, your folder order is already saved. Review the startup preview before trying to synchronize again. [Docker Start Order](Docker-Start-Order#preview-synchronize-and-verify)

Nested pinning promotes the root branch when visible order is calculated; it does not detach the nested folder from its parent.

Available sort modes are Created order, Created newest, Created oldest, Last updated, Manual, Name A–Z, and Name Z–A. Quick filters such as Pinned, Stopped, Empty, No rules, and Has updates change the current Settings view without deleting or reordering data.

On small/touch screens, use **Mobile reorder** instead of relying on desktop drag behavior. Inline hierarchy undo/redo can reverse recent local tree moves before a broader restore is needed.

Use highlighted **Before**, **Inside**, and **After** targets to move a branch immediately, or choose **Move folder** for keyboard use. Before/After sets Manual sorting; Inside/root keeps the current sort mode. Parent and position save together with revision protection. A failed save restores the previous row position; successful saves do not scroll back to it.

Routine moves/reorders and pin/preference changes no longer create a backup for every adjustment. Tree **Undo/Redo** is current-session history; Recovery's safety-snapshot undo is separate. Create a manual snapshot before a large reorganization if you need recovery after closing this session.

On the Docker runtime page, **Folders first** shows standalone containers after the full folder tree. Choose **Saved Docker order** to use saved folder and standalone positions. Assigned containers remain in their folders, and new folders without saved slots appear at the top. To change the native order, use the separate Docker Tools action. [Docker row placement](Docker#docker-row-placement) · [Save current order to Unraid](Docker#save-current-order-to-unraid)

The Docker folder menu's **Move to root** action updates the hierarchy immediately and keeps an expanded branch open. The former parent's member totals and preview update at the same time; collapsing it no longer hides the moved root. A failed save restores the previous on-screen hierarchy. See [Docker folder moves](Docker#move-a-folder-to-root).

## Collapsed previews

Collapsed previews can include selected direct members and child-folder summaries without changing actual membership. You can control preview depth, member inclusion, icon/label/status/action visibility, and child folder inclusion.

Large Docker and VM previews outside the visible area can wait until you scroll near the folder or interact with it. The member count and folder actions remain available.

If every member is excluded from preview, the UI shows an explanatory empty state. Expanding the folder still reveals native rows.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/alexphillips-dev/FolderView-Plus/images/screenshots/docker-folders.png" alt="Folders on the Docker runtime page"></p>

## Folder action sheet

The action sheet is context-sensitive. Depending on type, state, lock, hierarchy, and member eligibility, it can offer:

- Edit, focus, pin/unpin, lock/unlock, expand, or collapse.
- Start, stop, pause, resume, restart, or update eligible members.
- Move within the current level, move under a parent, or return to root.
- Clone, export branch, import into branch, scan, repair, or delete.
- Copy folder ID for diagnostics or advanced integrations.

Review destructive confirmations and check the full branch scope before running a folder action. If the folder changed while you were reviewing a deletion, refresh the list and review the current folder again before confirming.

### Delete a Docker folder branch

1. Open the parent folder's menu and choose **Delete branch folders**. Unlock any locked folders in the branch before proceeding.
2. Review the folder count and the names shown in the confirmation. The operation includes the parent and all descendants.
3. Confirm to save a Recovery checkpoint and delete the branch together. If the folder configuration changed after you opened the review, the deletion stops. Refresh and review the branch again.
4. If you need the hierarchy back, open **Advanced → Recovery** and review the pre-delete snapshot.

Deleting folders leaves their containers and application data in Unraid. To remove only the selected folder and keep its children, use its single-folder removal action. [Backup, Recovery, and Migration](Backup-Recovery-and-Migration)

> **Screenshot placeholder — Docker branch deletion**
>
> Capture the review with a fictional root and nested folders, then show the checkpoint in Recovery.

## Clone and copy folder settings

On the VMs page, choose **Clone → Clone folder** to keep the source folder’s saved assignments. Check **Members** in the clone. A VM assigned to both folders still appears as a native row under one [display owner](#membership-and-display-ownership).

The Docker **Clone** menu offers these choices.

- **Clone folder** uses the existing full-folder clone workflow and suggests an unused copy name. A full clone preserves saved member references, including temporarily unavailable members, and child-folder order.
- **Clone settings only** creates an empty folder with the source appearance, layout/previews, and behavior. It omits members, matching rules, custom actions, and member-specific WebUI profiles.
- **Copy Folder Settings** copies all portable settings or only **Appearance**, **Layout and previews**, **Behavior**, or **Custom actions**.
- **Paste settings from…** lets you apply all copied categories or one available category. Choices that were not copied explain why they are unavailable.
- **View copied settings…** shows the source, copy date/time, included categories, and counts. **Clear copied settings** removes that copied profile.

Copy uses a brief notification. Before a real paste, review the changed categories and source, then confirm. Other categories, membership, matching rules, WebUI profiles, and child order stay intact. Portable custom actions exclude actions tied to specific members. An identical paste reports that no change is needed and creates no backup; a real paste creates a safety snapshot. If the destination or clipboard changes during review, refresh and preview again.

> **Screenshot placeholder — selective settings transfer:** capture Clone, Copy/Paste category submenus, clipboard details, and the confirmation with fictional folders.

## Folder defaults

Docker and VM view settings can save defaults for newly created folders. **Save as defaults** changes the starting values for future folders and does not rewrite existing folders. **Apply to all** is a separate explicit bulk operation that intentionally applies supported defaults to existing folders after review. **Clear defaults** removes the complete saved starting profile and returns future folders to the normal plugin baseline. Saving another profile replaces the previous one, including removing omitted settings/actions. **Apply to all** reports separate Updated, Unchanged, and Skipped counts; matching folders are not falsely reported as updated.

Use **Edit folder defaults** directly below the Docker or VM summary in Settings to open the saved profile, including imported FolderView3 defaults. Change its icon, appearance, preview, or transferable actions and choose **Save as defaults**. The defaults editor does not create a folder, assign members, or change existing folders. Docker and VM defaults remain separate. Name, parent, membership, and member-specific WebUI profiles are not part of the saved default profile.

> **Screenshot placeholder — defaults editor**
>
> Capture the Edit folder defaults link and the defaults editor with Save as defaults visible, using a fictional profile.

## Scan and repair hierarchy integrity

Basic Settings provides **Tree scan** and **Tree repair** for Docker and VMs.

The scan is read-only and reports:

- A folder referencing itself as parent.
- A parent ID that no longer exists.
- Cyclic parent chains.
- Depth beyond the six-level limit.
- Empty branches as an advisory condition.

Self-links, orphan parents, and cycles are repairable link errors. Depth and empty-branch findings are advisory: automatic repair does not reorganize or delete them for you.

Tree repair refreshes current state, requires a valid expected revision, asks for confirmation, and creates a verified backup. It resets only selected invalid parent links to root, offers undo, reloads the saved tree, and reports remaining link errors and advisory warnings.

> **Screenshot placeholder — hierarchy scan result**
>
> Capture fictional self-parent/orphan findings plus a depth advisory, with repairable and advisory counts visible.

## Safe reorganization workflow

1. Create a Recovery snapshot.
2. Switch sorting to manual if order matters.
3. Move one branch at a time.
4. Verify direct members and children on the runtime page.
5. Check Dashboard if that type is displayed there.
6. Use recent-change undo when offered; otherwise restore the safety snapshot.

## Common mistakes

- Confusing a hidden preview member with removed membership.
- Expecting manual dragging to persist while an automatic sort mode is active.
- Assigning the same member through overlapping rules without checking priority.
- Deleting a parent without reviewing the nested branch.
- Using folder names as permanent automation identifiers when folder IDs are available.

Next: [Folder Editor](Folder-Editor) · [Automation, Rules, and Templates](Automation-Rules-and-Templates)

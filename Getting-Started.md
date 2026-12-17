# Getting Started

This guide takes you from a fresh installation to a small, verified folder layout. The safest approach is to start manually, verify the runtime pages, create a backup, and then add automation.

## 1. Open FolderView Plus

Go to `Settings -> FolderView Plus` in the Unraid webGUI.

The Settings page has two modes:

- **Basic** is for creating, finding, ordering, importing, exporting, and deleting Docker and VM folders.
- **Advanced** groups Operations, Bulk assignment, Rules, and Docker start order under Workflows; Themes and Appearance under Appearance; and Recovery, Diagnostics, and Logs under Support. Themes manages imports and shows host-theme status. Appearance keeps the Customization layer. Use the left navigation rail on desktop or section picker on a phone.

Everyday preference changes save automatically. Imports, restores, bulk changes, and destructive operations provide previews or confirmations because they can replace or remove data.

## 2. Choose a setup route

### Guided route

Select **Setup Assistant**. Choose Guided or Expert detail and review the proposed folders and member moves. If you enable Smart auto-assign, check the proposed destinations before selecting **Apply setup**. Uncertain matches stay where they are. See [Setup Assistant](Setup-Assistant).

<p align="center"><img src="https://raw.githubusercontent.com/wiki/alexphillips-dev/FolderView-Plus/images/screenshots/wizard.png" alt="FolderView Plus Setup Assistant"></p>

### Manual route

1. Stay in Basic mode.
2. In Docker or VMs, select **Add folder/group**, then **Single folder**. Create the folder and open its editor for membership and hierarchy settings. See [Folder Management](Folder-Management#create-a-folder) for preconfigured and saved groups.
3. Enter a unique name, choose an icon, and select members.
4. Review the editor preview and save.
5. Repeat for your main groups.

Good starter folders include Media, Network, Home Automation, Databases, Development, and Test VMs. Use names that describe a purpose rather than a particular host path.

## 3. Verify runtime behavior

Open each relevant surface:

- **Docker:** confirm containers appear under the intended folders. Use the View menu to compare FolderView with Host list.
- On **VMs**, check membership and order. Collapse every folder and confirm the names, previews and Autostart switches stay aligned. Expand a folder again to check its actions.
- **Dashboard:** confirm the same Docker and VM folders appear in their widgets.

Expand and collapse every new folder. If you use nested folders, verify both direct members and child folders. Runtime pages are the final behavior check; the folder editor preview is a design preview.

## 4. Set a sensible display profile

The default **Standard** performance profile is appropriate for small and normal installations. **Adaptive** is recommended when the server has many folders or members because it increases safeguards based on workload. **Maximum performance** reduces motion and defers more preview work for very large installations.

Profiles affect presentation and refresh work. They do not delete members or disable saved folder configuration.

## 5. Create a safety point

Open **Advanced → Recovery** and create a manual snapshot for each folder type you use. Download an environment export off the Unraid flash device before a major reorganization. Before uninstalling or replacing the flash device, use the [full plugin-directory backup](Backup-Recovery-and-Migration#choose-the-right-protection) to keep uploaded icons, saved templates, and local recovery history.

## 6. Add advanced behavior gradually

- Use [Bulk Assignment](Automation-Rules-and-Templates#bulk-assignment) for a one-time large move.
- Use [Auto-Rules](Automation-Rules-and-Templates#ordered-auto-assignment-rules) for ongoing organization.
- Use [Saved folder templates](Automation-Rules-and-Templates#saved-folder-templates) to reuse folder settings.
- Configure [Docker Start Order](Docker-Start-Order) only after visible folder order is correct.
- Enable [Privacy](Privacy) before recording or sharing runtime screens.

## First-session checklist

- [ ] Stable or intended dev branch is installed.
- [ ] Docker and VM folders load in Settings.
- [ ] Runtime pages show the same membership and hierarchy.
- [ ] Collapsed previews and folder actions behave as expected.
- [ ] A manual backup and an external export exist.
- [ ] Browser console has no new FolderView Plus errors.
- [ ] Advanced automation remains preview-first.

Next: [Folder Management](Folder-Management) · [Settings Reference](Settings-Reference) · [Troubleshooting](Troubleshooting)

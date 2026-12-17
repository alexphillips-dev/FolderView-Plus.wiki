# Frequently Asked Questions

## Does FolderView Plus move or rename containers and VMs?

No. It stores organization, presentation, and eligible action configuration. Native Docker/VM configuration remains in Unraid.

## Can one member appear in several folders?

Native Plus membership can combine manual, label, legacy-regex, and managed-rule sources. Primary display ownership places a live member under the first eligible folder in display order; that does not erase other effective membership. Migrated FolderView3 folders retain their own legacy ownership precedence. Use the [rule simulator and conflict inspector](Automation-Rules-and-Templates#simulator-and-conflicts) to understand overlap before applying assignments.

## Are Docker and VM folders shared?

No. They use consistent concepts but separate data. Dashboard displays both maps in their corresponding widgets.

## How can I find a container or VM without opening every folder?

Use the magnifying glass left of Basic/Advanced, or Ctrl+K (Command+K on macOS), and type a name or folder path. Docker searches containers and Docker folders; VMs searches virtual machines and VM folders. Empty queries intentionally show no results. Click a result or use arrow keys and Enter to reveal it. See [Docker Quick finder](Docker#quick-finder) and [VM Quick finder](Virtual-Machines#quick-finder).

## Why is a member missing from a collapsed preview?

Large Docker and VM previews can wait until you scroll near the folder. If a member is still missing, expand the folder to check membership, then review the editor’s **Preview** tab. An item hidden from the preview can still belong to the folder through an automatic rule. See [collapsed previews](Troubleshooting#collapsed-folders-are-blank).

## Does hiding a Docker folder delete it or stop its containers?

No. Hide changes only FolderView row visibility. The folder, assignments, nested branch, and container state remain intact. Use the immediate **Undo** notice or **View -> Hidden folders** to restore it.

## What is the difference between Open all WebUIs and a custom WebUI profile?

**Open all WebUIs** opens every ready WebUI in the Docker folder. A custom profile opens only its selected direct members that are currently running, not paused, and WebUI-capable. Profiles store selections rather than URLs and can be managed per folder.

## What is the safest import mode?

**Merge safely** works for most migrations. **Add new only** preserves existing records. **Replace exactly** may delete destination folders. Review its planned removals even when the source is a valid empty export. See [Import modes](Backup-Recovery-and-Migration#import-modes).

## Does Privacy secure the Unraid server?

No. It masks supported rendered values. It is not authentication, authorization, encryption, or a replacement for network security.

## Where is configuration stored?

Under `/boot/config/plugins/folderview.plus`. Runtime package files under `/usr/local/emhttp/plugins/folderview.plus` are replaceable; `/tmp` caches are disposable.

## Do normal updates delete settings?

No. Normal updates preserve the persistent configuration directory. Uninstall deletes it.

## Why will Unraid not reinstall the plugin?

Unraid normally refuses the same or an older version. Check the installed version and update channel first. For an intentional reinstall or channel switch, back up the plugin directory and follow [Install a same or older version](Installation-and-Upgrades#install-a-same-or-older-version). Keep the cached packages intact for rollback.

## Can I use the development branch permanently?

You can, but it changes frequently and is best-effort prerelease testing. Stable `main` is recommended for normal operation.

## Does the wiki replace release notes?

No. The wiki explains current concepts; [GitHub releases](https://github.com/alexphillips-dev/FolderView-Plus/releases) describe version-specific changes.

## Can I customize CSS?

Yes. Use **Advanced -> Appearance -> Customization layer** for profile tokens and CSS, and **Advanced -> Themes** for GitHub imports and managed-theme actions. Prefer documented tokens and stable selectors. Broad custom CSS/JS is a common cause of clipping, blank pages, and observer conflicts.

## Why does Aurora show zero managed themes?

The active host theme and imported managed themes are separate. Aurora appears in **Active theme** while **Managed themes** stays at zero until you import a theme into FolderView Plus. Keep Aurora configured through Unraid. Current Aurora builds recognize Plus; update both plugins before applying an older Page enhancements workaround. See [Aurora compatibility](Compatibility-and-Performance#aurora-theme).

## Why did Storage and paths report a retired Docker script?

An earlier diagnostics update replaced the geometry module, but its old installed file could remain and trigger runtime integrity. Updating to **2026.10.27.05** removes that exact retired file automatically. No manual deletion or configuration reset is required. Other findings still need review; see [Storage and paths](Troubleshooting#storage-and-paths-reports-an-installed-runtime-finding).

## Why does safe mode leave the native Docker page unchanged?

FolderView Plus detected an unknown or future host surface and chose not to inject legacy grouping. This protects native Unraid behavior and saved data.

## How do I back up everything?

Copy the entire `/boot/config/plugins/folderview.plus` directory off-server. Environment export is portable configuration, but it does not contain uploaded custom-icon binaries, saved folder-template files, or local history. Type-specific snapshots remain useful for quick Docker/VM rollback.

## What if Settings says saved configuration is unavailable?

The plugin could not load folders or preferences for the affected type. Look in **Advanced → Diagnostics**, then check **Recovery** for a known-good backup before changing saved files. A failed configuration read can leave you with no folders shown even when the saved files are still present. See [Recover unavailable configuration](Backup-Recovery-and-Migration#recover-unavailable-configuration).

## Why did a scheduled backup show Skipped?

A due-check found no changes to folders/saved preferences, or there were no folders to snapshot. Read the reason, interval, and retained backup time in Advanced Logs. Unchanged checks retain existing recovery points; manual backups remain available. See [Scheduled backups](Backup-Recovery-and-Migration#scheduled-backups).

## Why did the Stopped badge turn on after updating?

2026.10.20.11 enables Stopped once for existing Docker and VM configurations on the first preference load so the corrected badge behavior is visible. Turn it off again in Filters and view settings if desired; that choice remains saved. Existing Running and Docker Updates choices are preserved.

## Why are there several kinds of templates?

Starter folder templates create an initial layout, rule templates build common matchers, saved folder templates reuse folder settings, and Setup Assistant presets remember wizard choices in the browser. See [Automation, Rules, and Templates](Automation-Rules-and-Templates#know-the-four-reusable-systems).

## What should I attach to a public issue?

A sanitized support bundle, copied diagnostic summary, reproduction steps, versions, and privacy-reviewed screenshots. Never attach raw environment/configuration exports.

## Where do I request a feature?

Use the [GitHub issue chooser](https://github.com/alexphillips-dev/FolderView-Plus/issues/new/choose).

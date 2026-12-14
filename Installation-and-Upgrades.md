# Installation and Upgrades

FolderView Plus supports Unraid 7.0.0 or newer. Use the stable branch for normal operation and `dev` only when testing an unreleased change.

## Install the stable release

Open `Plugins -> Install Plugin` and paste only this URL:

```text
https://raw.githubusercontent.com/alexphillips-dev/FolderView-Plus/main/folderview.plus.plg
```

Alternatively, run this complete command in an Unraid terminal:

```bash
plugin install https://raw.githubusercontent.com/alexphillips-dev/FolderView-Plus/main/folderview.plus.plg
```

After installation, open `Settings -> FolderView Plus`.

## Install the development build

Use this only for directed testing. Paste this URL into `Plugins -> Install Plugin`:

```text
https://raw.githubusercontent.com/alexphillips-dev/FolderView-Plus/dev/folderview.plus.plg
```

Alternatively, run this complete command in an Unraid terminal:

```bash
plugin install https://raw.githubusercontent.com/alexphillips-dev/FolderView-Plus/dev/folderview.plus.plg
```

The installed manifest retains its branch-specific update URL. Reinstall the stable `main` manifest when testing ends.

## Understand the installation report

The final FolderView Plus report distinguishes installation, upgrade, reinstall, and downgrade. It reports core package state, previous/current versions, icon-pack verification and activation, preserved or initialized configuration, scheduled-backup registration, elapsed time, and a recommended next action.

A failed stage reports the stage and exit code instead of printing a success summary. Save that output for support.

> **Screenshot placeholder — successful installation report**
>
> Capture the final FolderView Plus report after a stable installation. Redact server name, IP addresses, private mirror URLs, and terminal history outside the command/output.

## Normal updates

Use the latest stable main release for normal updates. Confirm the installed version and hard-refresh Settings, Docker, VMs, and Dashboard so scripts, styles, and language catalogs load together. Normal updates preserve configuration, assignments, preferences, icons, profiles, and schedules; no reset is required. If returning from dev, install the stable main manifest and verify its main update URL. Use current Aurora and Plus builds before applying an older theme workaround; see [Aurora compatibility](Compatibility-and-Performance#aurora-theme).

1. Create a recovery snapshot before large behavior changes.
2. Open `Plugins -> Check for Updates`.
3. Install the available FolderView Plus update.
4. Reload affected pages. Use `Ctrl+F5` if stale JavaScript or CSS is suspected.
5. Verify Settings, Docker, VMs, Dashboard, privacy choices, custom icons, rules, and start order.

A normal update replaces runtime files under `/usr/local/emhttp/plugins/folderview.plus` and preserves persistent configuration under `/boot/config/plugins/folderview.plus`. If an update overlaps a scheduled backup or **Run scheduler now**, wait for installation to finish before retrying the check.

After upgrading from **2026.12.02.02**, verify both folder types and open **Advanced → Recovery** to confirm saved snapshots are still listed. If Settings reports unavailable configuration, preserve the saved files and follow [Recover unavailable configuration](Backup-Recovery-and-Migration#recover-unavailable-configuration).

The update installer removes the retired `scripts/docker.runtime.layout-geometry.js` from the installed runtime when it is present. This clears the known leftover-file integrity warning automatically; users do not need a terminal cleanup command. Later updates safely do nothing for an absent file. Current diagnostics and saved data remain intact, and unrelated unexpected files still require investigation. See [Storage and paths](Troubleshooting#storage-and-paths-reports-an-installed-runtime-finding).

Settings also provides an in-plugin update check that reports installed/remote versions, manifest source, request status, and timing. The **What Changed** panel shows categorized notes for the installed version and can be dismissed without changing the installation.

### Force-refresh helper

The development update tools can prepare a maintainer-directed force-refresh install script. It removes cached `folderview.plus-*.txz` package files, downloads a cache-busted copy of the configured manifest, runs `installplg`, and prints the installed version.

This is not a routine update path. Use it only when a maintainer is diagnosing a stale development manifest/package cache, review the generated manifest URL, and copy the persistent plugin directory first when recovery risk exists.

## “Not reinstalling same version”

Without a forced installation, Unraid refuses a manifest with the same version as the installed plugin. `plugin: not installing older version` means the selected manifest is older. Both refusals leave the installed manifest and update channel unchanged; the popup's Finished heading does not confirm an installation succeeded.

For routine updates, check for a newer manifest. For an intentional channel switch or reinstall, follow [Install a same or older version](#install-a-same-or-older-version). Do not edit the installed version file to bypass comparison.

For a maintainer-directed commit test:

```bash
plugin install https://raw.githubusercontent.com/alexphillips-dev/FolderView-Plus/<commit>/folderview.plus.plg
```

Return to the normal branch URL afterward. The package referenced by that commit must still exist. If the test or return manifest has the same or an older version, the forced-install guidance below applies.

## Move from manual/dev installation to Community Applications

Community Applications lists the stable `main` manifest. A manual install from that same URL is the same plugin and needs no separate configuration migration. A `dev` install follows dev until stable installation succeeds.

1. Record the installed version and manifest URL in Plugins or the support bundle's build identity.
2. Export configuration and keep a full off-server copy of `/boot/config/plugins/folderview.plus`.
3. Compare stable with the installed version. Returning to an older stable version is a downgrade; review the downgrade guidance first.
4. Install the stable URL shown above without uninstalling. If stable is newer, use a normal installation. If stable is the same version or older, follow [Install a same or older version](#install-a-same-or-older-version). A refused installation does not switch channels.
5. Refresh Apps/Plugins, hard-refresh the webGUI, and confirm the version, `main` update URL, folders, settings, and backups.

Do not uninstall or edit version files to clear an installation warning. If CA or Fix Common Problems still warns, rerun that application's check and record its exact wording. A healthy FolderView Plus check does not dismiss an external warning. See [Troubleshooting](Troubleshooting#persistent-installation-warnings).

## Install a same or older version

Use this for an intentional channel switch or reinstall after comparing versions and release notes. If stable is older, this is a downgrade: newer fixes may be absent and older code may ignore or normalize newer settings. You can remain on dev until a suitable newer stable release is available instead.

1. Export configuration and keep a full off-server copy of `/boot/config/plugins/folderview.plus`, including local backups, uploaded icons, and custom overrides. An environment export alone is not a complete backup. Read [Downgrades](#downgrades) before installing older code.
2. On **Unraid 7.2 or newer**, open **Plugins -> Install Plugin**, paste the stable URL from above, select **Force Install**, and install. Paste only the URL into the webGUI field. The checkbox permits the same or an older plugin version.
3. If the checkbox is unavailable, use the Unraid terminal command below. The final `force` argument is required to bypass the plugin version check:

   ```bash
   plugin install https://raw.githubusercontent.com/alexphillips-dev/FolderView-Plus/main/folderview.plus.plg force
   ```

4. Wait for successful installation, then verify the installed version and update URL with these read-only terminal commands:

   ```bash
   plugin version /boot/config/plugins/folderview.plus.plg
   plugin pluginURL /boot/config/plugins/folderview.plus.plg
   ```

   For stable tracking, the URL must be `https://raw.githubusercontent.com/alexphillips-dev/FolderView-Plus/main/folderview.plus.plg`. Compare the version with the selected manifest; a version or description alone does not confirm the update channel.
5. Refresh Apps/Plugins and hard-refresh the webGUI with `Ctrl+F5`. Check Settings, Docker, VMs, Dashboard, saved folders, custom icons, and backups. Rerun any CA/Fix Common Problems check that originally reported a warning. If installation is refused or fails, preserve its exact output, installed version/channel, and Unraid version for support.

The forced installation uses the plugin installation path and does not run its uninstall action. **Do not remove the plugin or edit version files to switch channels.** Uninstall deletes persistent configuration and local recovery data. Force Install permits installation; it does not guarantee older code can read newer configuration.

Unraid documents the webGUI control in its [7.2.0 release notes](https://docs.unraid.net/unraid-os/release-notes/7.2.0/). The [plugin-manager source](https://github.com/unraid/webgui/blob/master/emhttp/plugins/dynamix.plugin.manager/scripts/plugin) documents forced installation and installed-manifest attribute queries.

## Upgrading from 2026.11.26.06

Use **Plugins → Check for Updates** and hard-refresh Settings, Docker, VMs, Dashboard, and any open folder editor. Stable **2026.12.02.02** introduced the startup and native action checks below. The normal update preserves saved configuration. Verify saved folders and backups before making changes.

- Open **Advanced → Docker start order** and choose **Preview order** before synchronizing. Compare native switches and waits with your intended startup plan. If the file is unexpectedly missing or empty, follow the [Docker startup recovery guidance](Docker-Start-Order#safety-and-recovery).
- Check folder icon menus on Docker and VMs. For Docker containers managed by Unraid with a matching template, verify that **Edit** opens the native editor.
- Reproduce any remaining issue and download a fresh [sanitized v3 support bundle](Activity-Diagnostics-and-Support#sanitized-support-bundles) from **Advanced → Diagnostics**.

## Upgrading from 2026.11.13.05

Docker uses **Folders first** by default. Select [Saved Docker order](Docker#docker-row-placement) if you want existing mixed folder and standalone positions to persist on refresh.

When installing a local manifest, keep the exact filename `folderview.plus.plg` so Unraid registers the correct plugin. During an upgrade, FolderView Plus retains the verified core and icon packages needed to recover the installed version. It preserves a newer staged download for a later boot when possible. If an update reports a failure, wait for any installation to finish, verify the registered version, and keep the **Stage** and **Exit code** from Plugin Manager. See [upgrade failure troubleshooting](Troubleshooting#an-update-fails-during-rollback-preparation).

## Upgrade notes for 2026.11.13.05

Use the stable main URL and confirm **2026.11.13.05** after installation. Hard-refresh Settings, Docker, VMs, Dashboard, and any open folder editor. Normal updates preserve saved folders, preferences, rules, icons, profiles, and backup formats. No uninstall, configuration reset, or manual migration is required for these corrections.

Check the workflows you use:

- New standalone Docker containers appear below the complete folder tree, while assigned containers remain in their folders. In multi-row previews, editable names open the native container editor and icons retain the native menu.
- An unchanged existing folder closes immediately on **Submit**. Actual changes wait for confirmed saving and any required Docker order synchronization. Dependent controls enable immediately; **Cancel** discards unsaved edits.
- Aurora's extra Docker heading/support beta chip and extra folder-editor heading are suppressed only when Aurora is detected. The editor's own title and other themes remain available.
- Settings, Docker, folder editor, and first-use Dashboard graphs preserve ordered initialization while their downloads can overlap. A loading error still needs investigation; no fixed load time is promised.

Review imports before applying them, and retain an external backup before deliberate reorganization or rollback. Export a fresh sanitized support bundle after reproducing a remaining issue on this installed version.

## Upgrade notes for 2026.10.27.05

Review rule previews before applying assignments: an explicit Apply can move existing manual assignments to the previewed rule destinations. Changed configuration, identities, images, or relevant labels require a fresh preview. Automatic regex rules use consistent Unicode matching; unsupported patterns need correction when edited or applied. Existing folder-level regex compatibility remains separate. Check [Automation, Rules, and Templates](Automation-Rules-and-Templates#simulator-and-conflicts), Docker startup order, and VM/Dashboard membership after a large rules change.

Use **Advanced -> Themes** for active host/managed-theme status, GitHub imports, and managed-theme actions. **Appearance** directly below keeps the Customization layer. Existing profiles and export/backup formats are retained. Aurora may be the active host theme while the imported managed-theme count is zero; configure host themes through Unraid.

Auto and Host retain saved accent, panel, border, and status overrides through runtime theme refreshes. Removing an override restores inherited colors. Safe and High contrast keep recovery palettes. Current Aurora builds recognize Plus and leave its Docker renderer in charge. Disabling Page enhancements remains a comparison or workaround for older/conflicting builds, rather than a requirement for every installation.

### When also upgrading from before 2026.10.20.11

Hard-refresh Settings, Docker, VMs, and Dashboard after updating. Running, Stopped, and Docker Updates badges default to on; Stopped is enabled once for existing Docker/VM configurations on the first preference load. You can disable it again afterward, and that choice stays saved. Existing Running and Updates choices remain unchanged.

The Docker title is optional and disabled by default. Scheduled backups keep saved custom schedules and check for changes at the configured interval; a **Skipped** event with an unchanged configuration preserves the existing recovery point. Routine server check history resets at restart, but backup files remain saved. See [Settings Reference](Settings-Reference) and [Scheduled backups](Backup-Recovery-and-Migration#scheduled-backups).

## Icon asset pack

The large third-party icon library is versioned separately from the core package.

| Purpose | Location |
| --- | --- |
| Persistent verified archive | `/boot/config/plugins/folderview.plus/folderview.plus-icons-<version>.txz` |
| Active RAM cache | `/tmp/folderview.plus-assets/icons-<version>` |
| Runtime link | `/usr/local/emhttp/plugins/folderview.plus/images/third-party-icons` |

Reboot clears the RAM cache; installation recreates it from the persistent verified archive. A core update normally reuses an unchanged icon pack.

## USB replacement or restore

1. Restore `/boot/config/plugins/folderview.plus` from the USB backup.
2. Install the correct stable or dev manifest.
3. Allow icon-pack verification and activation to finish.
4. Run `Advanced -> Diagnostics`.
5. Verify folders before importing or restoring anything else.

If the plugin directory was not backed up, use an external FolderView Plus export for the configuration it contains. Local snapshots cannot help if their entire directory was lost, and environment export does not contain uploaded custom-icon binaries or saved folder-template files.

## Legacy Folder View conflicts

FolderView Plus detects active Folder View 2 and Folder View 3 installations. To prevent two runtimes from modifying the same pages, it pauses FolderView Plus injection on Docker, VMs, and Dashboard while keeping Settings, backups, migration, and conflict guidance available.

Recovery sequence:

1. Keep FolderView Plus installed.
2. Back up the old plugin's configuration.
3. Preview/apply migration where needed.
4. Remove only the detected conflicting Folder View 2/3 plugin.
5. Refresh the webGUI.
6. Confirm the conflict-resolved banner and verify Docker, VMs, and Dashboard.

This conflict pause is different from native-Docker safe mode, which protects an unknown/future Unraid host surface.

> **Screenshot placeholder — legacy conflict banner**
>
> Capture the paused-runtime guidance and resolved banner on an isolated test system with no server identity.

## Downgrades

Older releases may ignore or normalize newer fields. Before downgrading, export the environment, copy the persistent plugin directory off-server, review intervening release notes, and avoid extensive saves until behavior is verified. Returning to the latest release and restoring the pre-downgrade export is safer than hand-editing JSON.

To reinstall the previous stable build after making an external backup, use the [version-pinned recovery command in the repository guide](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/INSTALLATION_AND_UPGRADES.md#reinstall-a-previous-stable-version). It pins the manifest and package downloads to the same revision.

## Uninstall

Copy the entire `/boot/config/plugins/folderview.plus` directory off-server before uninstalling. An environment export alone is not a complete backup. The remove action deletes:

- Docker and VM folder configuration and preferences.
- Local backups, rollback snapshots, and change history.
- Uploaded icons and custom styles/scripts.
- The persistent icon-pack archive and runtime cache.
- Scheduled-backup registration and any staged FolderView Plus update.

If Plugin Manager reports a failed or interrupted removal, retain the exact output and retry through Plugin Manager. A failed native removal keeps the registration and stops before deleting the saved configuration.

Docker containers, VMs, and their application data are not deleted. FolderView Plus organization and recovery data are deleted.

## Post-update checklist

- [ ] Expected plugin version appears in `Plugins`.
- [ ] Settings loads without a fatal diagnostic banner.
- [ ] Docker, VMs, and Dashboard render the expected folders.
- [ ] Custom icons and theme overrides load.
- [ ] Diagnostics reports the installed runtime as intact.
- [ ] Scheduled backup registration is present when enabled.

See also: [Security and Package Trust](Security-and-Package-Trust) · [Troubleshooting](Troubleshooting)

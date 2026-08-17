# Troubleshooting

Start with the least destructive check. Copy visible diagnostics before refreshing, and do not edit persistent JSON by hand unless a maintainer specifically directs it.

## Settings page is blank

1. Hard-refresh with `Ctrl+F5`.
2. Confirm the installed version and branch.
3. Open browser developer tools and record the first FolderView Plus error.
4. Disable custom CSS/JS overrides.
5. Reinstall the same verified package if Diagnostics reports missing/modified runtime files.
6. Preserve `/boot/config/plugins/folderview.plus` before deeper recovery.

Settings has a fatal diagnostic surface and an empty-surface recovery path. Copy its report before navigating away.

## Runtime banner on Docker or VMs

Copy the banner diagnostics before refreshing. Compare Docker Host list or the native VM page to confirm Unraid inventory exists. A runtime error does not necessarily mean saved folders are gone.

## Folder editor opens blank

Copy the editor bootstrap diagnostics, then check the browser console and network request for the folder. Confirm the folder still appears in Basic Settings. Do not repeatedly submit when a stale-revision conflict is reported; reload current state first.

## Safe-mode banner

Safe mode means FolderView Plus did not recognize a host surface strongly enough to modify it safely. Preserve the native page, collect diagnostics, record the Unraid version, and check compatibility. Do not force legacy selectors with custom JavaScript.

## Updates do not appear

- Run `Plugins -> Check for Updates`.
- Confirm the installed manifest tracks `main` or `dev` as intended.
- Unraid will not reinstall an identical version.
- Hard-refresh after a successful update.
- Do not manually edit the installed version file.

## Import fails validation

Confirm the file is a FolderView Plus/eligible legacy export and matches Docker versus VM. Re-open the preview, use Merge safely for normal migration, and resolve reported hierarchy or identity conflicts. Never remove schema/type fields simply to bypass validation.

## Icons are missing

1. Run Diagnostics and inspect icon-pack state.
2. Confirm the persistent icon archive exists.
3. Confirm the runtime link resolves to the active cache.
4. Reinstall the verified package to reactivate the pack.
5. For uploaded icons, confirm they remain under persistent plugin configuration.

See [Installation and Upgrades](Installation-and-Upgrades#icon-asset-pack) for paths.

## Collapsed folders are blank

- Expand the folder to confirm actual members.
- Check Preview-tab inclusion separately from membership.
- Check child-folder preview depth.
- Clear temporary runtime filters.
- Disable lazy preview temporarily for diagnosis.
- Compare Host list/native rows.

An explanatory empty preview can be correct when every member is intentionally excluded.

## Native rows briefly appear

FolderView Plus preserves native content during bootstrap rather than hiding the page indefinitely. A short transition can be normal. Repeated flashing or a page that never settles is not; collect console/runtime diagnostics and test without overrides.

## Folder rows refresh repeatedly

Increase the live-refresh interval or disable it temporarily. Switch to Adaptive/Maximum performance, reduce preview depth, disable custom scripts, and look for host/plugin observers repeatedly rebuilding the same area.

## Host list or view switching looks wrong

Use **Reset view**, clear filters, return zoom to 100%, and hard-refresh. Host list should display native Docker rows without FolderView grouping; changing view must not delete configuration.

## Dashboard cards or names are clipped

Try Classic layout, reset density/view controls, test 100% zoom and a supported browser, then disable custom CSS. Compare desktop and mobile widths and capture a screenshot with Privacy enabled.

## Privacy choice is not applied

Confirm Privacy is enabled for the correct Docker/VM type and the individual mask is selected. Close/reopen previews and menus, then trigger a runtime refresh. Remember that FolderView Plus cannot mask browser developer tools or unrelated Unraid/plugin surfaces.

## Settings or runtime is slow

- Switch from Standard to Adaptive or Maximum performance.
- Enable lazy preview with a sensible threshold.
- Increase live-refresh interval.
- Reduce collapsed preview depth/contents.
- Disable custom scripts.
- Run Diagnostics performance retest.
- Capture folder/member counts without exposing names.

## Backup or restore fails

Stop further destructive operations. Record the error and Activity entry. Confirm flash-device free space and permissions, inspect Diagnostics storage health, and compare available non-empty snapshots. Preserve the current persistent directory before manual intervention.

## Start order does not match

Refresh the preview, confirm follow-folder versus custom mode, verify autostart-enabled containers, and resolve missing/duplicate identities. Sync again only after the displayed plan is complete. Verify actual behavior during a controlled reboot.

## Paths for diagnosis

| Purpose | Path |
| --- | --- |
| Persistent configuration | `/boot/config/plugins/folderview.plus` |
| Installed runtime | `/usr/local/emhttp/plugins/folderview.plus` |
| Icon RAM cache | `/tmp/folderview.plus-assets` |
| Disposable plugin cache | `/tmp/folderview.plus-cache` |
| Ephemeral security state | `/var/run/folderview.plus` |
| Installed version | `/boot/config/plugins/folderview.plus/version` |

Do not publish directory contents without reviewing them.

## Legacy CSS/JS overrides

Compatibility roots for `folder.view`, `folder.view2`, and `folder.view3` can still load. Temporarily rename/disable overrides when diagnosing. If the issue disappears, migrate to documented tokens and stable selectors rather than re-enabling broad legacy rules unchanged.

## Escalate with evidence

If the issue remains, use [Activity, Diagnostics, and Support](Activity-Diagnostics-and-Support) to build a sanitized report.

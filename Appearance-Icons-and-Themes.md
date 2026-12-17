# Appearance, Icons, and Themes

FolderView Plus combines per-folder styling, built-in and custom icons, named appearance profiles, managed imported themes, compatibility modes, shared runtime tokens, and optional custom CSS.

## Find the theme controls

Open **Settings -> FolderView Plus -> Advanced -> Themes** for host-theme status, GitHub theme scanning/import, and managed-theme activation, updates, disabling, and removal. **Appearance**, immediately below Themes, contains the **Customization layer** for profiles, scopes, presets, token controls, preview, and custom CSS. Switching between the two tabs preserves the current customization draft. Appearance fills the available space and scrolls with the Advanced Settings page. Save the layer in Appearance when ready.

The **Active theme** card describes the detected host theme. Aurora Theme is detected from its enabled colors stylesheet, even with Aurora's Page enhancements disabled. If Aurora's colors are disabled or the theme is switched off for that browser, the card falls back to the native Unraid theme. Host themes are configured through Unraid, not imported into FolderView Plus automatically.

**Active managed theme** and **Managed themes** describe only themes imported into FolderView Plus. Aurora can be the active host theme while the managed count is zero. **Disable managed theme** is unavailable when no imported theme is active.

NeoRaid is also recognized as a host theme when its enabled same-origin color stylesheet is active. Native Unraid identity, host adaptation, and imported managed themes remain separate. See [NeoRaid compatibility](Compatibility-and-Performance#neoraid).

Stable **2026.10.30.05** excludes unsuitable icon-only Aurora header controls from ordinary button-size sampling. Basic/Advanced/Wizard and the Docker/VM folder toolbars retain consistent caption spacing and centered icons, with larger touch controls. Toolbar icon alignment also accounts for browser font differences on Windows and Linux, including when Aurora is disabled. The native Sort control remains fully clickable and supports keyboard selection. Hard-refresh Settings after updating.

Basic Settings also protects the compact Order column from ordinary host button padding, keeping tree-move icons centered beside the drag handle. Mobile reorder retains its larger targets. Redundant Aurora/native Settings headings are suppressed while the plugin's heading, native actions, and tab navigation remain available.

On Docker, Aurora's additional heading, description, and support beta chip are suppressed from bootstrap. The folder editor also hides Aurora's additional heading while retaining its own title. Both changes require Aurora detection and do not remove other themes' headers. Docker folder status text uses the available Application-column width instead of Aurora's smaller fixed status width; narrow-column overflow handling remains.

> **Screenshot placeholder — Themes and Appearance tabs**
>
> Capture Themes with Aurora as the active host theme and zero managed themes, then Appearance with its Customization layer. Use fictional profiles and capture light/dark desktop/mobile views.

> **Screenshot placeholder — current theme appearance**
>
> Capture the current Themes/Appearance workspaces and matching runtime controls in light/dark modes. The former dark-theme Settings image showed retired navigation and is historical rather than a current UI reference.

## Icon sources

The folder editor can use:

- Built-in FolderView Plus SVG icons.
- The separately versioned third-party icon pack.
- Uploaded custom icons.
- A direct supported image URL or data-image value.
- The default/fallback icon.

Clicking an eligible Docker/VM member icon in the picker can reuse it as the folder icon. A missing selected icon falls back safely; run Diagnostics to repair stale custom-icon references.

## Third-party icon picker

The folder editor has one inline browser in Basic and Advanced modes. Open **General -> Icon -> Icon Packs**. It starts at **Scope: all packs**. Search, **Filters**, **Scope**, and **Sort** form a compact toolbar; narrow screens wrap the controls. Tags appear inside the Filters dropdown, which closes on Escape, outside interaction, source changes, or editor navigation.

Use scope choices for all packs, a selected pack, favorites, recent, suggested, or duplicate icons. **Duplicates** shows installed pack icons with matching file checksums. The view is read-only and leaves each installed path available to saved folders. The former duplicate-cleanup command generator has been removed. The favorite star is a separate control on compact cards. Long filenames wrap and remain available in full on hover. Use **Pack actions** to pin or hide a pack in the browser.

Select a thumbnail to preview it, choose **Use icon**, then save the folder. Picker **Cancel** can restore the previous applied icon. Search and browsing context remain available during the editor session; returning to General opens Built-in icons. The URL/path field stays beneath the current icon preview.

> **Screenshot placeholder — inline icon browser**
>
> Capture Built-in icons, Icon Packs with its filter dropdown, favorite stars and read-only Duplicates scope, and My uploads with reference and action controls. Include keyboard focus and desktop/mobile light/dark variants using fictional icons.

## Custom Icon Manager

Uploaded icons live in `/boot/config/plugins/folderview.plus/images/custom` and are restored into the runtime path after reboot or upgrade. The manager provides storage statistics, quota status, search/sort, usage counts, select-for-use, rename, delete, and replacement.

| Limit | Value |
| --- | ---: |
| Allowed extensions | PNG, JPG/JPEG, GIF, WebP, SVG, BMP, ICO, AVIF |
| Maximum file size | 16 MiB |
| Maximum files | 2,000 |
| Maximum total storage | 256 MiB |
| Maximum raster source pixels | 16,777,216 total pixels, such as 4,096 × 4,096 |
| Optimized maximum dimension | 1,024 px where optimization applies |
| Upload rate | 24 uploads per minute |

FolderView Plus can reuse an identical upload when both the saved icon and the active copy match the uploaded file. The manager checks file contents even when the name, size and timestamp are unchanged. A matching filename offers **Keep both**, **Replace**, or **Cancel**. Replace updates that file for existing references.

Renaming is refused while an icon is referenced by Docker or VM folders, saved folder defaults, custom folder groups, or the current editor selection. Remove or replace those references and choose another editor icon before renaming. An icon still referenced by folders cannot be deleted until those references are changed or repaired.

Use **Upload** in **My uploads**. A successful upload previews the icon; choose **Use icon**, then save the folder to persist it. Picker cancellation keeps the uploaded file. Cards show file size/dimensions with reference count or unused status on a separate line, followed by reference, rename, and delete controls. Deleting that unused selected icon returns the icon field, heading, icon panel, and live preview to the default folder icon. A different icon chosen while deletion is pending is preserved. Failed or cancelled deletion leaves the selection intact.

Replacement and deletion verify both persistent and public copies. A failed operation attempts to restore the prior files and saved metadata; inspect the reported outcome before retrying. Deleted public mirrors must not re-create an icon that was successfully removed.

SVG uploads are parsed and restricted to an allowlisted SVG surface; unsafe external/script-like content is not accepted. Still use icons from sources you trust.

Usage, rename/delete protection, diagnostics, and missing-reference repair consider saved folder defaults and custom groups as well as Docker/VM folders. Remove or replace every saved reference before deleting a used icon. Icon/configuration changes are serialized; failed repairs preserve the previous configuration so the failure can be reviewed before retrying.

> **Screenshot placeholder — Custom Icon Manager**
>
> Capture quota statistics, a search result, usage count, and rename/delete controls using fictional icon names.

Custom-icon binaries are not included in an environment export. Copy the full persistent plugin directory before uninstall or flash-device replacement. See [Backup, Recovery, and Migration](Backup-Recovery-and-Migration#choose-the-right-protection).

Custom icons use ordinary form uploads, avoiding the reported multipart stall on Unraid 7.3.3. Larger files transfer in authorized parts below 1 MiB per request, so the 16 MiB file cap works with the normal PHP POST limit. Progress and Cancel remain available. Only a complete, validated image becomes an icon; abandoned parts remain private, expire after five minutes, and are removed on a subsequent chunked upload. No PHP or Nginx setting change is required.

Empty responses, timeouts, and authorization failures stop the upload without automatically replaying it. If it fails, record the visible error and HTTP status, then export sanitized diagnostics. Do not include authentication headers or cookies. A healthy storage check alone does not prove an upload request succeeded.

## Theme compatibility modes

| Mode | Use |
| --- | --- |
| Auto | Detect the active host palette and inherit supported text, accent, surface, border, and button variables. |
| Host | Follow supported host-provided values closely, including modern theme colors. |
| Safe | Use a conservative palette when host variables are unreliable. |
| High contrast | Increase visual separation and readability. |

Compatibility mode controls how FolderView Plus integrates with the current host theme. It is separate from managed imported themes and appearance profiles.

Auto and Host follow supported palette changes across Settings, Docker, VMs, Dashboard, and the folder editor. When a page/card variable contract is absent, usable native computed surfaces and controls can supply colors and button metrics. Stylesheet, font, theme, viewport, and accessibility changes trigger a shared refresh that is cleaned up on navigation. Saved customization colors remain active; removing an override restores inheritance. Safe and High contrast retain recovery palettes, and per-folder status choices remain authoritative. See [Aurora Theme](Compatibility-and-Performance#aurora-theme) for current ownership requirements and older-build workarounds.

Themes reports **Host identity source**, **Theme adaptation**, and **Control sizing** separately from imported managed themes. An unidentified host theme can still adapt correctly. Mixed light/dark surfaces, hover/selected states, keyboard focus, and OS forced colors retain readable foregrounds and visible control boundaries. Theme authors should use the [maintainer integration fixture](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/THEME_GUIDE.md#maintainer-integration-fixture) and dispatch the documented theme-change event after CSSOM-only changes.

## Appearance profiles

`Advanced -> Appearance` supports named profiles. A profile contains four layers:

| Scope | Applies to |
| --- | --- |
| Global | Every FolderView Plus surface. |
| Docker | Docker page overrides layered over Global. |
| VM | VM page overrides layered over Global. |
| Dashboard | Dashboard overrides layered over Global. |

For a scoped page, global variables/CSS are applied first and the page-specific layer overrides or appends to them. The active profile is the only profile resolved at runtime.

You can create, activate, preview, save scoped layers, and delete profiles. Preview validates the selected profile and scope without persisting it; Save writes the normalized variables and custom CSS atomically. Keep an alternate known-good profile before a large redesign. The final remaining profile cannot be deleted.

Delayed profile reads preserve newer unsaved Appearance choices. If validation or saving fails, correct the visible draft and retry from Appearance. A failed removal of an inactive stylesheet rolls back the theme change. If neither the saved Theme Workspace nor its recovery copy can be read, Settings preserves the damaged files. Review the storage finding in **Diagnostics** and use a known-good environment snapshot from **Recovery** if one is available.

The normalized profile store accepts up to 32 profiles. Profile identifiers and names are bounded, duplicate identifiers are removed during normalization, and one valid active profile is always selected.

Configured CPU and memory graph colors apply to Docker and Dashboard advanced previews, including existing themes that use legacy graph colors.

Color presets **Inherited**, **Orange**, **Blue**, **Green**, and **Muted** preview accent and graph colors in the selected scope. They retain status colors and other customizations. Inherited removes the preset's color overrides so the parent scope or surrounding theme supplies them. **Undo preset preview** restores the previous layer. **Save customization layer** updates the selected profile; enter a profile name and choose **Save as new profile** to activate a copy while retaining the original. Merely previewing a preset does not save it.

> **Screenshot placeholder — appearance preset preview**
>
> Capture the preset choices, selected scope, Undo preset preview, and Save as new profile with a fictional profile name at desktop and smartphone widths.

> **Screenshot placeholder — appearance profile scopes**
>
> Capture the profile selector, Global/Docker/VM/Dashboard scopes, token controls, and preview using a test profile.

## Managed imported themes

**Advanced → Themes** can scan a supported public GitHub source. When the scan offers multiple theme directories, pick the one you want and review its stylesheets before importing. Imported themes remain inactive until explicitly activated. Customize their token and CSS layer in **Appearance**.

Available lifecycle actions include:

- Activate, deactivate, and delete.
- Customize tokens/CSS in Appearance.
- Check for source updates.
- Preview individual or bulk update plans.
- Update one theme or a selected group.

Review a source before importing. Do not paste credentials or private access tokens into a public support report. Theme sources and files are bounded, normalized, and scanned, but imported CSS still changes what the browser renders.

Managed-theme checks include escaped CSS spelling and reject external network URLs, `@import`, and executable legacy constructs. FolderView Plus scans generated styles before publishing them and keeps imported file names out of the stylesheet. Diagnostics recognizes generated Docker and VM Theme Workspace styles as managed appearance assets. Diagnostics continues to flag custom scripts and other unmanaged style overrides where applicable.

Advanced capacity limits are 24 managed themes, 16 files per theme, 256 KiB per theme file, and 64 KiB for a custom-CSS layer.

> **Screenshot placeholder — managed themes**
>
> Capture Themes with a managed theme, activation state, and update status using a public test theme. Capture token edits and preview separately in Appearance. Do not include private repository URLs or credentials.

## Runtime tokens and custom CSS

Shared `--fvplus-*` variables control core surfaces. Prefer profile token overrides and documented stable selectors over broad rules. Avoid unscoped selectors such as `button`, `table`, or `img`, which can break Unraid and other plugins.

Legacy custom override roots from folder.view generations remain supported. Stable-selector compatibility and deprecation policy are documented in the repository's [Support Policy](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/SUPPORT_POLICY.md).

## Folder status palette

The modern folder editor's **Status** tab controls four independent colors: Started, Paused, Stopped, and Text. By default the Started indicator matches Unraid's native green and **Theme default** keeps the status text synchronized with the active Unraid theme: dark text on light themes and light text on dark themes. The saved palette applies to folder rows, collapsed previews, Dashboard cards, inherited folder defaults, and starter folders. Pending Start, Resume, and Restart feedback uses the Started color; Pause and Stop use their matching destination colors.

Choosing a Text color disables **Theme default** and saves that color as an explicit override. Resetting the status palette restores automatic theme text. **Lock status colors** keeps explicitly selected colors authoritative, but does not replace automatic theme text with white. Upgrades migrate an unmarked white Text value from the previous default to **Theme default**, preserve existing non-white custom Text colors, and continue preserving an explicitly saved white override after it is selected with the updated editor. Verify custom combinations in every theme you support.

## Custom JavaScript

Legacy custom JavaScript may still load from supported override directories, but it can interfere with navigation, observers, dialogs, and actions. Disable it first when diagnosing repeated refresh, blank pages, clipped menus, or stale state.

## Accessibility guidance

- Preserve focus indicators and keyboard navigation.
- Do not encode status through color alone.
- Test light, dark, high-contrast, and reduced-motion modes.
- Test 100%, 125%, and 150% browser zoom.
- Test desktop and smartphone widths.
- Keep started, paused, stopped, warning, and critical text/background combinations readable.

## Recover from broken appearance

1. Switch Theme compatibility to Safe or High contrast.
2. Activate a known-good appearance profile or deactivate the imported managed theme.
3. Disable custom CSS/JavaScript.
4. Hard-refresh with `Ctrl+F5`.
5. Confirm Settings and runtime pages separately.
6. Restore a prior environment snapshot if Theme Workspace data itself is damaged.
7. Export sanitized diagnostics if the failure persists.

See also: [Compatibility and Performance](Compatibility-and-Performance) · [Backup, Recovery, and Migration](Backup-Recovery-and-Migration) · [Troubleshooting](Troubleshooting)

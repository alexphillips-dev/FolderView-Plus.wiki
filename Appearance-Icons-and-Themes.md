# Appearance, Icons, and Themes

FolderView Plus combines per-folder appearance, built-in/custom icons, shared runtime theme tokens, compatibility modes, managed themes, and optional custom CSS.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/alexphillips-dev/FolderView-Plus/images/screenshots/theme-dark-mode.png" alt="FolderView Plus dark theme"></p>

## Folder icons

Choose an icon in the folder editor:

- Built-in FolderView Plus SVG icons.
- The separately versioned third-party icon pack.
- Uploaded custom icons.
- Default/fallback icon when no custom choice is needed.

The third-party picker supports search, pack/category filtering, and Basic/Advanced views. Custom uploads are persistent configuration and are deleted on uninstall unless exported separately.

> **Screenshot placeholder — third-party icon picker**
>
> Capture Find, Pack, Filters, and Results with no private filenames. Include the active-filter badges and one selected test icon.

## Theme compatibility modes

| Mode | Use |
| --- | --- |
| Auto | Detect the host theme and apply normal shared tokens. |
| Host | Follow host-provided values closely. |
| Safe | Use a conservative palette when host variables are unreliable. |
| High contrast | Increase separation and readability. |

## Theme Workspace

`Advanced -> Appearance` can import a theme, manage saved themes, edit color tokens, preview samples, and append custom CSS. Imports can come from a file or supported GitHub source. Review the preview and fallback behavior before activation.

> **Screenshot placeholder — Theme Workspace**
>
> Capture managed themes, color tokens, and preview sample using a non-production test theme. Do not include private repository URLs or access tokens.

## Runtime tokens and custom CSS

Shared `--fvplus-*` variables control core runtime surfaces. Prefer token overrides and documented stable selectors over broad element rules. Avoid global selectors such as unscoped `button`, `table`, or `img`, which can break Unraid and other plugins.

Legacy custom override roots from folder.view generations remain supported. Stable selector compatibility and deprecation notices are documented in the repository's [Support Policy](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/SUPPORT_POLICY.md).

## Custom JavaScript

Legacy custom JavaScript may still load from supported override directories, but it can interfere with navigation, observers, dialogs, and actions. Disable it first when diagnosing repeated refresh, blank pages, clipped menus, or stale state.

## Accessibility guidance

- Preserve focus indicators and keyboard navigation.
- Do not encode status through color alone.
- Test light, dark, high-contrast, and reduced-motion modes.
- Test at 100%, 125%, and 150% zoom.
- Test desktop and smartphone widths.
- Keep text/background contrast readable for started, stopped, warning, and critical states.

## Recover from a broken theme

1. Switch Theme compatibility to Safe or High contrast.
2. Disable custom CSS/JS.
3. Reload with `Ctrl+F5`.
4. Confirm Settings and runtime pages separately.
5. Restore a prior environment snapshot if the managed theme configuration itself is damaged.
6. Export sanitized diagnostics if the failure persists.

See also: [Compatibility and Performance](Compatibility-and-Performance) · [Troubleshooting](Troubleshooting)

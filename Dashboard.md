# Dashboard

The Dashboard renders Docker and VM folders as cards using the same saved folder maps as their runtime pages. Dashboard settings affect presentation only; they do not create a separate hierarchy.

Folder membership follows the same saved assignments and matching rules as Docker, VMs, Settings, and diagnostics. Changes to a workload's identity, image, or relevant labels can refresh grouping. A same-name replacement keeps its own native controls and runtime details. Review unresolved saved assignments in the folder editor. [Folder Management](Folder-Management#membership-and-display-ownership)

## Layout choices

- **Classic:** normal folder-card presentation.
- **Legacy:** compatibility-oriented presentation.
- **Fullwidth:** uses the available widget width.
- **Accordion:** emphasizes one expanded section at a time.
- **Inset:** visually nests folder content.
- **Compact Matrix:** denser multi-card layout.
- **Embossed:** alternative card styling.

Choose layouts independently for Docker and VM widgets. Expansion state is remembered across normal refreshes and tab changes where supported.

Rapid expand/collapse changes, nested Accordion transitions, and navigation now preserve the latest expansion state. Clearing or resetting expansion memory cannot be undone by an older queued save. Docker and VM state remain independent. Browser storage is optional, but remembered local state cannot survive reload when the browser blocks it.

Classic, Fullwidth, Inset, and Embossed wrap collapsed folders and ungrouped items across the widget. Expanding a folder keeps its header in the original row and column; only the member preview spans the full width below that header row. Multiple expanded previews remain separate, and columns adapt when the widget resizes. Classic, Fullwidth, and Inset use matching vertical spacing for collapsed folder headers and ordinary container/VM tiles, including compact density. Embossed keeps its distinctive styling. Accordion uses stacked headers and responsive member columns. Compact Matrix stacks cards independently in up to three columns without shared-row gaps or native-table overflow; ungrouped items use the available columns even with few or no folders. Nested panels stay within their parent. Legacy retains its existing presentation. Judge width against the widget, not the entire Dashboard page.

Accordion keeps ancestors open when a nested folder expands while collapsing sibling branches normally. Saved nested expansion and **Expand all** survive refresh. Compact Matrix reclaims the space from hidden cards as runtime status changes.

**Running only** in View options follows Unraid’s **Started Only** switch. It keeps a parent card visible even if its only active member is inside a collapsed subfolder. Expand the branch to find that member. The filter includes running and paused items, including VMs in power-management suspension. The VM **Running** count includes only executing guests, so a paused VM can keep a card visible without increasing that count. Turn the filter off to see stopped VMs and those whose state is **Unknown**.

> **Screenshot placeholder — Dashboard layout comparison**
>
> Capture Classic with a second-column folder expanded and its header still in the same row, then Accordion and Compact Matrix with identical fictional folders. Enable Privacy and exclude server-identifying widgets.

## Folder-card controls

Enabled accent bars have their own space beside the folder artwork in collapsed and expanded cards. Hover animations respond to the header, preserve the configured accent color, and respect reduced motion.

Dashboard preferences can show an expand toggle, dim collapsed cards, show folder labels, and control previews. Docker can use native or advanced preview context, click or hover trigger, a selected graph, and a configurable graph time window. Select **None** for no graph; that selection remains saved and displayed after reopening Settings.

The quick-action rail can provide layout cycling, expand/collapse all, running-only filtering, health emphasis, compact density, reset view, and a Settings shortcut. Available controls depend on the widget and current state.

Open the widget's **View options** and choose **Capture layout diagnostics** while a clipping, overflow, spacing, or expansion problem is visible. The menu closes and the affected widget displays **Layout diagnostics captured** with support-bundle export guidance. The control gives pressed feedback; keyboard activation returns focus to View options. Dismissing the notice keeps the saved capture. If browser storage blocks saving, a warning asks you to allow storage for the Unraid site and retry.

The capture records bounded aggregate geometry and state for the current widget/viewport, including header/native-tile heights, row spacing, expanded-preview sizes, and before/after movement. Resize or layout changes invalidate the movement comparison rather than producing a false expansion warning. Captures do not store folder names, IDs, URLs, selectors, CSS, or raw DOM. Capture again after changing viewport, layout, or plugin version; confirm freshness in Settings Diagnostics before exporting.

> **Screenshot placeholder — Dashboard diagnostic capture**
>
> Capture View options with Capture layout diagnostics and the success message on a fictional isolated Dashboard.

## Nested folders and previews

Top-level cards can expose nested trays and configured child previews. If direct members vanish while children remain, compare the Docker/VM runtime page and the folder editor's Members versus Preview selections.

If an individual folder fails to render, other folders and native controls remain accessible. A warning links to the affected folder's settings. Healthy child folders may appear at the top level while a parent cannot render. Saved hierarchy and expansion preferences are preserved; a successful reload clears the warning.

Enable **Group unassigned items** under **Filters and view settings → Layout** for Docker, VMs, or both in FolderView Plus Settings. Each enabled Dashboard tile groups its own unassigned items in a collapsible **Unassigned items** card. A tile can recover its grouping after a transient inventory failure, independently of the other tile.

For Docker, set **Container preview** to **Advanced popup** in the Dashboard settings, open a member preview, then expand **Runtime details** to inspect Compose labels, restart policy, network mode, and environment variable names. The panel loads only when opened and respects Docker Privacy. See [Docker runtime details](Docker#runtime-details-in-an-advanced-preview).

Configured CPU and memory graph colors apply to Advanced Preview. Open previews update status and WebUI actions when Unraid refreshes the same container. When the identity changes, the next verified tile uses its own WebUI and preview data. Switching the widget to **Legacy** restores Unraid's native widget controls.

## Privacy

Dashboard cards honor the saved Docker/VM privacy masks. After changing Privacy, verify the visible labels and actions in the affected widget. Native refreshes preserve the saved masks on open advanced previews.

## Performance

For a large Dashboard, try **Adaptive** or **Maximum performance**, a compact layout and a longer refresh interval. With **Live auto-refresh** enabled, the widget can apply changed states from a single check. Unchanged checks return a short response.

If you only need the native Docker preview, leave **Container preview** on **Native menu**. The Dashboard requests the CPU core count when preparing advanced Docker previews and shares that result across members.

Graph libraries load only when an advanced preview first needs a graph. Their downloads can overlap while initialization retains dependency order. Concurrent graph requests share script execution. When loading is retried after a dependency fails, that failed file receives a fresh retry URL while successful dependencies remain cached instead of executing again. Lazy loading and existing graph-error handling are preserved. First-graph timing depends on the actual server and network.

## Troubleshooting

- **Clipped cards/names:** return browser zoom to 100%, try Classic, and disable custom CSS.
- **Overlap:** reset view and compare at desktop and mobile widths.
- **Missing folders:** verify the source Docker/VM folder is top-level and not hidden by filters.
- **Repeated refresh:** increase live-refresh interval and check browser console for observer errors.
- **Preview graph unavailable:** confirm the host exposes required runtime statistics; the Dashboard should fall back without breaking the card.

For a layout defect, reproduce it on the same device/browser, capture layout diagnostics before navigating away, then open Settings Diagnostics and confirm the capture timestamp before exporting a sanitized bundle.

Next: [Appearance, Icons, and Themes](Appearance-Icons-and-Themes) · [Compatibility and Performance](Compatibility-and-Performance)

# Setup Assistant

The Setup Assistant is a guided first-run, migration, and advanced-configuration planner. It previews intended changes and applies them only after review.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/alexphillips-dev/FolderView-Plus/images/screenshots/wizard.png" alt="FolderView Plus Setup Assistant"></p>

## Routes and detail modes

The assistant detects existing folders, rules, and backups to suggest a route:

- **New:** clean first-time setup.
- **Migrate:** bring in existing FolderView data or exports.
- **Advanced:** tune an established environment.

**Guided** mode keeps safer defaults and fewer decisions. **Expert** exposes import behavior, thresholds, and other fine-grained controls. You can review the plan regardless of detail mode.

## Quick presets

Quick presets include Balanced, Minimal, Power, and Media Stack. Detection may suggest Power for a large environment or Media Stack for a Docker-heavy layout. Presets are starting points; review their impact instead of assuming the name fits your server.

You can save, load, and delete local Setup Assistant presets. Saved presets live in browser storage, so they are browser/profile-specific and should not replace a configuration export.

Quick presets are wizard plans, not saved folder templates. Starter folder templates are proposed folders/rules that become normal server configuration only after Apply. Rule templates create individual ordered matchers, while saved folder templates in Advanced Operations hold reusable folder settings. See [Automation, Rules, and Templates](Automation-Rules-and-Templates#know-the-four-reusable-systems).

Smart detection uses current inventory and configuration scale to suggest a starting preset or starter layout. A suggestion does not apply anything and may not understand application-level relationships; the Review plan remains authoritative.

Starter templates you deselect stay deselected as suggestions refresh. **Cloud & Sync** suggestions recognize matching cloud/synchronization workloads; review the proposed matches before Apply. A missing assignment target or failed preset save is reported as a failure; do not assume a visible suggestion or success elsewhere means that choice was saved.

Suggestions and rule-template previews use the same ordered matching contract as saved rules and runtime membership. Review earlier Include/Exclude decisions and missing destinations rather than treating a suggested match count as permission to overwrite an existing assignment. Explicit assignment Apply behavior is described in [Rules](Automation-Rules-and-Templates#simulator-and-conflicts).

## Imports

Fresh setup does not require an import. Migration routes can include Docker and VM files independently. The assistant checks the file type and the whole folder map before including it in a plan. If a file is rejected, re-export it from the source or correct a copy, then review the new plan. Guided mode uses Merge. Expert mode exposes additional import behavior.

For FolderView3 exports, review [current migration paths and limitations](FolderView3-Migration#current-release-paths-and-limitation). Use Recovery **Additional tools** for a complete FolderView3 version-1 backup. The assistant accepts scoped per-type exports and directs complete backups to that dedicated replacement preview; per-type imports do not promise coordinated startup/appearance conversion.

## Review and safety modes

- **Auto:** normal safeguards based on planned operations.
- **Strict:** blocks apply when warnings remain, when no changes exist, or when post-apply verification is incomplete.
- **Fast:** skips the global rollback checkpoint; use only when you already have a verified external recovery point.

The Review step summarizes route, mode, preset, imports, rules, defaults, warnings, and planned change counts. Use **Copy Summary** to retain a text record without exposing raw configuration.

Review each selected import and the planned parent, members, and changed fields. If settings or folders change after that review, reopen the plan before applying. If Settings reports unavailable configuration, review [Recovery](Backup-Recovery-and-Migration#recover-unavailable-configuration) before starting a setup plan. The guided apply protects newer settings and rules if it has to undo an incomplete run.

## Keyboard and accessibility

- `Alt+Left` / `Alt+Right`: previous/next step.
- `Ctrl+Enter`: apply from Review when allowed.
- `Ctrl+Shift+C`: copy the plan summary.

The assistant supports keyboard focus, reduced motion, compact/mobile layouts, live status messaging, and collapsible chips on small screens.

## After apply

1. Review the verification results and any failed items.
2. Retry failed import/rule operations only after reading their error.
3. Open Docker, VMs, and Dashboard.
4. Run Diagnostics.
5. Create a manual recovery snapshot after confirming the result.

> **Screenshot placeholder — Setup Assistant Review step**
>
> Capture a dry-run plan showing impact totals, warnings, and safety mode with fictional folder names. Do not include import filenames containing personal data.

## When to avoid the assistant

Use standalone import/restore tools when you need to compare specific snapshots, replace exactly, restore a known backup, or troubleshoot one operation independently. The assistant is for coordinated setup plans, not a substitute for Recovery.

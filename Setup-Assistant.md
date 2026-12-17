# Setup Assistant

Use Setup Assistant to plan a new installation, migration, or changes to an existing setup. Settings loads the assistant when you open it. If the download fails, try opening it again. You can review your plan before saving anything.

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

For starter rules, check the order of Include and Exclude decisions and look for missing destinations. Smart auto-assign is a separate choice for starter folders. See [Rules](Automation-Rules-and-Templates#simulator-and-conflicts) for how applying a rule plan can move existing assignments.

If you switch off **Apply environment defaults**, check that your manual choices are back in place before continuing.

## Imports

Fresh setup does not require an import. Migration routes can include Docker and VM files independently. The assistant checks the file type and the whole folder map before including it in a plan. If a file is rejected, re-export it from the source or correct a copy, then review the new plan. Guided mode uses Merge. Expert mode exposes additional import behavior.

For FolderView3 exports, review [current migration paths and limitations](FolderView3-Migration#current-release-paths-and-limitation). Use Recovery **Additional tools** for a complete FolderView3 version-1 backup. The assistant accepts scoped per-type exports and directs complete backups to that dedicated replacement preview; per-type imports do not promise coordinated startup/appearance conversion.

## Review and safety modes

- **Auto:** normal safeguards based on planned operations.
- **Strict:** blocks plans with warnings or no changes. If verification fails after applying, the assistant attempts to roll back.
- **Fast:** skips the global rollback checkpoint; use only when you already have a verified external recovery point.

If you enabled Smart auto-assign, open **Review** and expand **Template auto-assign** under **Details**. Check each container or VM against its proposed destination. A match can move a member out of its current folder. Only high-confidence matches with a selected destination move. Items needing review and unmatched items show **Unchanged**.

Choose **Run preview** in dry-run mode to check totals without saving. **Copy summary** gives you a text record. Check it for private information before sharing. Once **Apply setup** starts, wait for it to finish. **Start fresh** is unavailable while setup is running.

Review each selected import and the planned parent, members, and changed fields. If settings or folders change after that review, reopen the plan before applying. If Settings reports unavailable configuration, review [Recovery](Backup-Recovery-and-Migration#recover-unavailable-configuration) before starting a setup plan. The guided apply protects newer settings and rules if it has to undo an incomplete run.

## Keyboard and accessibility

- `Alt+Left` / `Alt+Right`: previous/next step.
- `Ctrl+Enter`: apply from Review when allowed.
- `Ctrl+Shift+C`: copy the plan summary.

The assistant supports keyboard focus, reduced motion, compact/mobile layouts, live status messaging, and collapsible chips on small screens.

## After apply

1. Review the verification results and any failed items.
2. If offered, **Retry failures** uses the reviewed selections for failed imports, starter folders and rules. To change your selection, review a new plan.
3. To revert immediately, choose **Undo setup** when offered. It restores the checkpoint and reverses changes that setup made to Docker startup order and waits. If a later edit conflicts, undo stops. Review the current configuration and [Docker start order](Docker-Start-Order#preview-synchronize-and-verify) before proceeding. Fast mode skips this checkpoint.
4. Check Docker, VMs, and Dashboard, then run Diagnostics.
5. Create a manual recovery snapshot after confirming the result.

> **Screenshot placeholder — Setup Assistant Review step**
>
> Capture a dry-run plan showing impact totals, warnings, and safety mode with fictional folder names. Do not include import filenames containing personal data.

## When to avoid the assistant

Use standalone import/restore tools when you need to compare specific snapshots, replace exactly, restore a known backup, or troubleshoot one operation independently. The assistant is for coordinated setup plans, not a substitute for Recovery.

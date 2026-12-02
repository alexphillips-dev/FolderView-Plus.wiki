# Glossary

| Term | Meaning |
| --- | --- |
| Basic | Everyday Settings mode for Docker/VM folders and display preferences. |
| Advanced | Settings mode containing nine workspaces grouped under Workflows, Appearance, and Support; Themes appears above Appearance. |
| Folder map | Saved Docker or VM hierarchy, membership, and folder configuration. |
| Direct member | Container/VM assigned to a folder itself, not through a child folder. |
| Effective membership | Membership after manual, legacy-regex, label, and managed-rule contributions or the applicable FolderView3 ownership policy are evaluated. |
| Manual members | Stored references retained even when a resource is temporarily unavailable. |
| Live members | Effective members present in current inventory. |
| Primary display owner | First eligible folder in explicit display order that renders a live member; distinct from effective membership. |
| Rule-preview digest | Server identity binding the reviewed assignment plan to its configuration and matching facts; Apply revalidates it. |
| Collapsed preview | Configured summary shown while a runtime folder is closed. |
| Folder action sheet | Context-aware menu for folder editing, runtime actions, branch operations, and diagnostics. |
| FolderView | Docker view that groups native rows into folders. |
| Host list | Docker view that shows the native table without FolderView grouping. |
| Command view | Docker folder-oriented command surface. |
| Hidden folder | FolderView row/branch intentionally suppressed without deleting configuration, changing assignments, or stopping members. |
| WebUI profile | Named set of direct Docker-folder members whose currently ready WebUIs can be opened together. Profiles store selections, not URLs. |
| Auto-Rule | Ordered Include/Exclude assignment rule. First enabled matching decision wins. |
| Bulk assignment | Previewed one-time multi-member move plan. |
| Starter folder template | Setup Assistant proposal that creates ordinary folders/rules after review. |
| Rule template | Builder for a common ordered Include/Exclude matcher. |
| Saved folder template | Reusable folder settings stored separately for Docker or VMs; not a backup. |
| Setup Assistant preset | Browser-local wizard choices; not server configuration. |
| Snapshot | Stored Docker/VM recovery point under persistent plugin configuration. |
| Environment export | Portable JSON containing Docker/VM folders and preferences plus Theme Workspace. It excludes custom-icon binaries, saved folder templates, and history. Sensitive by design. |
| Safety snapshot | Backup created before a supported destructive mutation. |
| Logs | Advanced browser-local action and selected recovery-event feed: up to 100 entries for 30 days. Replaces the former Settings Activity Center. |
| Sanitized bundle | Public-support-oriented diagnostic export with sensitive values removed/summarized. |
| Incident timeline | Recent diagnostic events in a sanitized v3 support bundle, linked when they share a recorded request. |
| Runtime integrity | Detection of missing, modified, unexpected, unreadable, or wrong-mode installed files. |
| Safe mode | Compatibility behavior that preserves an unknown native host surface without injecting legacy grouping. |
| Legacy conflict pause | Runtime pause caused by an active Folder View 2/3 installation; Settings remains available until the old plugin is removed. |
| Stable (`main`) | Latest supported release channel. |
| Development (`dev`) | Prerelease testing channel. |
| Theme token | Scoped CSS variable used by FolderView Plus surfaces. |
| Host theme | Active Unraid webGUI theme, such as Aurora; detected separately from themes imported into FolderView Plus. |
| Appearance profile | Named Global/Docker/VM/Dashboard token and custom-CSS layers; one profile is active. |
| Managed theme | Imported theme source tracked separately from compatibility mode and appearance profiles. |
| Page diagnostics | Short-lived, allowlisted aggregate layout/runtime capture added to sanitized support evidence. |
| FolderView3 migration | Coordinated preview/digest/apply transaction for FolderView3 folders, rules, defaults, start order, and inactive appearance. |
| Lazy preview | Defers heavier preview rendering beyond a configured scale. |
| Adaptive profile | Recommended performance profile that adds workload-based safeguards. |
| Last-good | Validated recovery mirror used by durable storage when current JSON is malformed. |

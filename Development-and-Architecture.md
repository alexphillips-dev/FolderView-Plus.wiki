# Development and Architecture

FolderView Plus is an Unraid webGUI plugin with PHP endpoints, browser runtimes, persistent JSON configuration on the flash device, shared contracts, and generated Slackware packages.

## Repository map

| Path | Purpose |
| --- | --- |
| `src/folderview.plus/` | Source copied into the installed plugin package. |
| `src/.../usr/local/emhttp/plugins/folderview.plus/` | Deployed plugin root layout. |
| `scripts/` | CI, guards, packaging, smoke tests, and maintenance tools. |
| `tests/` | Contract, regression, lifecycle, integration, privacy, workflow, and browser tests. |
| `docs/` | User, architecture, security, compatibility, and release documentation. |
| `archive/` | Generated versioned `.txz` packages and checksum files. |
| `asset-packs/` | Independently versioned icon assets. |
| `folderview.plus.plg` | Unraid plugin manifest and install/update/remove hooks. |
| `pkg_build.sh` | Authoritative package builder. |

## Major layers

| Layer | Responsibility |
| --- | --- |
| Page integration | Loads assets into Settings, Docker, VMs, Dashboard, and folder editor. |
| Host adapters | Find native structures, observe host changes, and expose lifecycle hooks. |
| Runtime state | Normalize inventory, resolve membership/order, render groups, and reconcile changes. |
| Rules and membership engine | Compile ordered predicates and produce matching, ownership, and membership projections; callers own inventory, persistence, backups, and mutations. |
| Docker provider/coordinator | Detect GraphQL capabilities, merge API state into known PHP identities, control retries/fallback, and cancel stale work. |
| Settings/editor | Edit folders/preferences and orchestrate previewed workflows. |
| Request client | Tokens, nonces, trace IDs, encoding, timeouts, parsing, uploads, and errors. |
| Endpoint contract | Declares methods, guards, content types, limits, parameters, response types, and audit category. |
| Durable storage | Validates and atomically commits configuration/recovery data with last-good support. |
| Shared UI | Buttons, fields, dialogs, confirmations, status, progress, empty/loading states. |
| Localization | Versioned namespaces, English fallback, generated coverage, aliases. |
| Diagnostics | Build, health, storage, localization, theme, telemetry, integrity, and sanitized support data. |
| Packaging | Core archive, manifest/checksums, release notes, and separate icon pack. |

## Request flow

1. A page calls the shared browser request client.
2. The client attaches request protection and trace metadata.
3. The PHP endpoint resolves its declaration from `server/api-endpoints.json`.
4. Shared runtime enforces method, content type, size, parameters, mutation guard, and response contract.
5. Domain validation runs.
6. Durable mutations commit through shared storage.
7. Responses/activity preserve bounded trace, transaction, and audit context.

### Reviewed changes

Reopen Settings after updating so the browser sends the current request fields. Folder deletion and template application require the reviewed `expectedRevision`. Backup deletion uses `backupSetHash`. For Undo, `preview_undo` identifies the snapshot to review before sending `expectedName` and `reviewHash`. Restoring a named checkpoint also requires its `reviewHash`. If the selection changes, fetch a fresh preview and ask for confirmation again.

## Runtime lifecycle

Docker and VM adapters preserve native content during bootstrap, load a coherent snapshot, then render folders. For Docker, the native/PHP inventory owns identity and metadata while a single API coordinator prefers supported GraphQL reads for runtime state. Structural changes can rebuild grouping; lifecycle changes reconcile incrementally. Timers, observers, event listeners, requests, subscriptions, retry timers, and host hooks must be torn down on navigation/pagehide to prevent duplicate behavior.

Dashboard consumes the same normalized folder/inventory contracts but renders cards. Settings and editor use shared request/UI primitives rather than separate ad-hoc protocols.

Startup resource hints overlap downloads without transferring initialization ownership. The folder editor preserves its dependency queue, Settings preserves foundation/workspace staging, Docker retains compatibility/provider/custom-script gates, and Dashboard graph assets remain lazy. Configuration-only editor requests avoid starting unrelated host services. Unchanged existing-folder submits skip writes; changed records retain request guards, revision checks, durable persistence, and required post-save synchronization.

Docker and VM membership resolution uses authoritative live identities where available. The shared membership asset supplies identity matching and FolderView3 membership evaluation to Settings, Docker, VMs, Dashboard, and the folder editor. Saved references and provider hints can describe membership, while a native action still verifies the target against fresh host state. VM state normalization distinguishes unknown status and transitions from stopped guests.

Settings loads Setup Assistant, Bulk assignment and FolderView3 migration on demand. Docker and VM pages can defer large previews outside the viewport. When the preview becomes visible or receives interaction, it uses the current member state. VM width measurements apply to the VM table so they do not trigger a document theme change.

### Docker API coordinator contract

- Capability paths are checked dynamically; an API version string is never treated as proof that an operation exists.
- Full reads and targeted post-action reads share one in-flight owner and generation counter, so superseded responses cannot overwrite newer state.
- Container names plus full/short IDs may match an existing runtime entry, but API data cannot create an unknown FolderView row.
- PHP metadata survives partial API responses. Only supported runtime fields are enriched.
- Authentication, permission, endpoint, and required-capability failures disable the API read path for that page lifecycle.
- Transient failures use bounded cooldowns of 15, 30, 60, 120, then 300 seconds; the PHP snapshot remains available throughout.
- Diagnostics receive aggregate status only. Raw results and server error details remain outside support exports.

Docker actions on the legacy host surface continue through native `eventControl`. Provider mutation capabilities are discovered independently for future-compatible consumers, but API-first reads do not transfer ownership of existing Unraid controls.

Deferred Docker details enrich the accepted runtime map through the shared runtime-info owner. They cannot replace accepted identities, image/label membership inputs, or newer state, and cannot recreate removed/replaced entries. The integration layer owns application/fallback decisions and generation checks. Sanitized hydration counters describe missing, conflicting, and discarded detail entries without retaining raw payloads.

## Repository maintenance automation

The repository treats upstream compatibility and supply-chain health as reviewed contracts:

- `docs/unraid-compatibility-baseline.json` records reviewed public Unraid OS/PHP, webGUI, plugin-manager, API, and Community Applications identities. Explicit manual tools report drift but cannot rewrite or approve the baseline; the scheduled compatibility workflow is retired.
- `docs/sbom.cdx.json` is the generated CycloneDX inventory for shipped libraries, host runtime contracts, development dependencies, and pinned GitHub Actions. OSV scanning runs weekly, on main inventory/dependency-metadata changes, and on manual dispatch; it evaluates supported package identities and publishes SARIF. npm names and scoped package identifiers are normalized so supported dependencies can be recognized accurately.
- CodeQL, OpenSSF Scorecard, OSV, cross-browser fixtures, and traffic-metric jobs are reviewed directly in GitHub Actions. The scheduled-workflow health watchdog and its recurring recovery issues are retired. Repository guards reject restoration of the two retired monitor workflows.

All tracked automated validation uses isolated fixtures, public upstream inputs, or disposable runner profiles. Live Unraid systems and their credentials are outside repository automation.

Stable qualification uses Node 24 LTS and an exact-commit temporary tag rather than a release branch. Functional browser engines and security scans run in parallel; trusted evidence binds the candidate tree, archive, lockfile, validation inputs, and comparison baseline. Main publication reuses that evidence only while it remains valid. Main OSV can reuse a fresh, clean candidate report bound to the committed inventory and scanner inputs, uploads the results to main code scanning, and scans fresh if validation fails. Scheduled/manual OSV always scans fresh. See [Contributing, Testing, and Releases](Contributing-Testing-and-Releases).

## Rules and preview/apply contracts

The browser `folderviewplus.rules-engine.js` and PHP `lib.rules-engine.php` own reusable rule compilation and membership evaluation. Existing utility APIs delegate to them. Snapshots distinguish stored manual references, effective members, live inventory members, and primary display owners; consumers choose the projection appropriate to editing, rendering, diagnostics, startup order, or actions. Resource-map entry order is canonicalized without sorting away explicit rule, member, or folder order.

The simulator reads an authoritative server plan and input digest. Apply recomputes it under the configuration lock before a recovery backup and one guarded assignment transaction. A browser cache signature is not a security token. See the [rules contract](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/rules-engine.md) for Unicode matching, FolderView3 ownership, invalid targets, and explicit assignment-authoring behavior.

## Durable configuration

Docker and VM maps/preferences are separate. Writes use validated sibling temporary files, flush where supported, and atomic rename. Metadata tracks revisions. Reads can fall back to a usable last-good copy. When neither saved copy is readable, the configuration remains unavailable and Recovery can list readable backups. Batch operations validate the plan before a guarded commit.

The transaction journal records the pre-write state of supported multi-file operations under the configuration mutation lock. Before using saved state, the next eligible request can finish rolling back an interrupted write. Native Docker start-order rollback verifies the current file against the interrupted operation's recorded writes, preserving newer native changes. FolderView3 Detect and Preview run read-only.

Import planning and legacy-rule conversion reuse their established owners. Custom-icon reference analysis includes folders, defaults, and groups. The managed theme renderer checks the assembled CSS before persisting it. Sanitized diagnostic projections use fixed categories for Docker manager values and count keys, and the browser verifies the final bundle before download.

## Architectural decisions

The repository records long-lived decisions for branch/package integrity, browser compatibility, native Docker safe mode, diagnostics privacy, and artifact storage under [`docs/adr`](https://github.com/alexphillips-dev/FolderView-Plus/tree/main/docs/adr).

## Authoritative references

- [Architecture overview](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/ARCHITECTURE.md)
- [API endpoint contract](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/api-endpoint-contract.md)
- [Docker API integration](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/unraid-docker-api-integration.md)
- [Durable storage](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/durable-storage.md)
- [Docker runtime architecture](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/docker-runtime-architecture.md)
- [VM runtime architecture](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/vm-runtime-architecture.md)
- [Runtime host adapter](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/runtime-host-adapter.md)
- [Shared UI primitives](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/shared-ui-primitives.md)
- [Visual runtime contract](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/visual-runtime-contract.md)

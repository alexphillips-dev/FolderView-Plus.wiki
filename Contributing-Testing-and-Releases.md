# Contributing, Testing, and Releases

Development happens on `dev`; `main` is the stable release branch. Normal pull requests should branch from and target `dev`.

## Before starting

1. Search existing issues and discussions.
2. Use the bug, feature, support, or translation issue form.
3. Keep one focused problem per pull request.
4. Read current architecture/support contracts for the affected surface.

## Local setup

Release and validation tooling uses Node.js **24 LTS**, PHP, Bash, and shellcheck. Clone/fork the repository, create a branch from `dev`, install dependencies as documented, and enable repository hooks:

```bash
bash scripts/install_git_hooks.sh
```

Development browser tests use **Playwright 1.66.0** with its matching Chromium, Firefox, and WebKit builds. Browser qualification covers file selection, font and icon pickers, and accessibility. The Firefox integration includes the upstream fix for premature file-picker cancellation. See the [release workflow's toolchain notes](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/release-workflow.md#coverage-without-repeated-work).

## Shared validation

Check the owner's workspace-performance policy before choosing lanes. The complete entry point includes a performance-budget guard, so use it only when all included checks are authorized. Otherwise select the permitted functional lanes separately and apply the local timing-test exclusions described below.

```bash
bash scripts/run_ci_suite.sh
```

Focused lanes include lint, tests, workflow-tests, guards, workflow-guards, docs-guards, fixture-browser, browser-smoke, and theme-matrix. Use `--help` for the current list.

Run Node and PHP on the same platform for the `tests` lane. If you use WSL, run both inside WSL. The lane checks that PHP can read Node's isolated fixture directory before starting the unit suite.

Runtime rendering/shared UI changes should run deterministic browser fixtures:

```bash
bash scripts/run_ci_suite.sh --lane fixture-browser
```

When the owner explicitly requests workspace performance qualification for hydration, rendering, reconciliation, observers, or large-data changes, use:

```bash
npm run test:runtime-performance
```

Workspace performance checks require the owner's explicit instruction. When they are prohibited, select functional lanes separately and set `FVPLUS_SKIP_WORKSPACE_PERFORMANCE=1` for local release commands so the pre-push hook omits only its local performance-budget check. The override is ignored in GitHub Actions; all other push guards and exact-candidate evidence checks remain required. To exclude the two timing-based large-library unit smokes locally, use `NODE_OPTIONS=--test-skip-pattern=^large-library.perf.smoke` and propagate it through `WSLENV` on Windows/WSL. Contract tests that do not measure a workload remain enabled. Hosted CI stays unchanged.

Routine component and production benchmark inventories are capped at 500 resources. Larger retained scenarios require an explicit investigation and are reported as excluded from routine runs, rather than claimed as qualified.

Tracked validation does not connect to a live Unraid server and does not accept live target URLs or credentials. Browser smoke, theme, responsive, release, back-merge, and weekly scheduled validation use isolated local fixtures.

The Docker API fixture matrix includes compatible full and targeted reads, an absent legacy API, denied introspection, limited and partial shapes, permission denial, rate limiting, service unavailability, schema drift, and a future native host. Use the prerelease qualification checklist for any additional manual observation on a disposable test system; it is not a secret-backed CI requirement.

## Scheduled and upstream monitoring

- Cross-browser fixtures run every Monday in Chromium, Firefox, and WebKit.
- Compatibility review uses the explicit manual tools for public OS, PHP, webGUI, plugin-manager, API, and Community Applications contracts; its former daily workflow is retired.
- CodeQL and the generated-SBOM OSV scan run weekly. OSV also runs when main's inventory or dependency metadata changes and supports manual dispatch. OpenSSF Scorecard runs on every `main` push and weekly so code-scanning posture stays current after maintenance and release changes.
- The scheduled-workflow watchdog is retired. Review failures or stale runs directly in GitHub Actions; there is no recovery-issue automation.
- Manual CodeQL dispatch performs a lightweight preflight before the expensive analysis jobs, and the alert guard evaluates only results from the expected CodeQL tool for the analyzed commit/ref.

Compatibility baseline updates are always human-reviewed. Scheduled jobs must stay deterministic and isolated; do not add live-Unraid targets or secrets to make a monitor pass.

## Pull request expectations

- Explain what changed, why, impact, and root cause for fixes.
- Add/update focused tests.
- Include desktop/mobile and light/dark screenshots for UI changes.
- Update user docs, troubleshooting, current-state metadata, screenshots, release notes, and translations when behavior changes.
- Preserve compatibility unless an intentional deprecation is documented.
- Do not commit secrets, private URLs, support bundles, or machine-specific configuration.

## Coding standards

- Follow existing structure and naming.
- Prefer small composable functions and shared modules.
- Avoid global CSS selectors and new inline event handlers.
- Escape user/persisted content before HTML insertion.
- Use shared request, storage, UI, localization, theme, and lifecycle contracts.
- Ensure repeated Unraid navigation does not duplicate listeners, observers, timers, or requests.

## Versioning and packaging

Versions use `YYYY.MM.DD.UU`, with a zero-padded update counter. The package builder selects versions and generates checksums; contributors should not hand-edit generated hashes.

Stage the intended package source before building. The builder checks the working files against the Git index and rejects untracked package inputs. The release and install checks compare the entire archive with the expected files, generated metadata, modes and ownership. For runtime changes, also review the release notes, run the applicable checks, inspect the generated package and verify the public download after pushing to `dev`.

Release-note tags use the canonical `release-note-categories.json` shipped with the plugin. The shell guards, PHP update parser, and frontend headline handling share this contract. Alongside the existing tags, use **Improvement:** for an existing capability, **Dependencies:** for dependency updates, **Deprecation:** for a planned retirement, **Removal:** for a completed removal, or **Breaking change:** when users must act or migrate. Use the exact spelling; avoid synonym aliases. Improvement contributes to the existing feature summary group; the other four contribute to maintenance. Removal and breaking-change notes must identify affected users and migration/replacement steps. See the [release-note category guide](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/release-workflow.md#release-note-categories).

Stable releases are prepared from `main` and publish package/checksum assets, attestations, and SBOM evidence. See [Security and Package Trust](Security-and-Package-Trust).

Stable preparation inventories the full difference from the previous stable release, writes curated notes for the final behavior, and audits the Wiki. Run `bash scripts/simulate_main_release.sh` when packaging, installation, versioning, or release tooling changes; the isolated rehearsal checks packaging rather than repeating the full functional suite. From clean current `main`, `bash scripts/release_prepare.sh --push-main` builds and commits the final package, qualifies that exact candidate, and performs the guarded main push only after required checks pass.

For a reviewed workflow, script, test, or documentation correction that changes no installed plugin files or package metadata, `bash scripts/release_prepare.sh --workflow-only --push-main` keeps the stable version and archive unchanged. It rejects runtime/package/SBOM changes and retains exact-candidate qualification and main push guards. Implement and validate the correction on dev before applying it to main.

Functional and benchmark CI jobs use Ubuntu 24.04 with Node 24 LTS. Browser caches are separated by runner image, architecture, and engine so a hosted runner migration cannot reuse incompatible browser binaries.

The release profile runs the full Chromium, Firefox, and WebKit fixtures once in parallel, plus focused light/dark desktop/mobile layout checks. CodeQL and OSV start alongside functional validation. Candidate dependency review retains high/critical vulnerability and approved-license checks. Main CI and the publisher reuse evidence only when the commit, tree, archive, dependencies, validation inputs, comparison baseline, trusted run, and original validation age match. Evidence expires after 24 hours; missing, changed, failed, cancelled, or expired evidence requires fresh qualification.

The exhaustive theme matrix runs on schedule or with the explicit exhaustive profile. Performance-sensitive changes run component benchmarks and the affected Settings/Docker production startup surfaces; an explicit benchmark request retains full coverage. Browser smoke is an optional local subset, not another required release suite. Do not treat skipped checks as passes or relax budgets to make qualification pass.

Verify the remote raw package and monitor every main-triggered workflow and GitHub release to completion. Then run `bash scripts/release_sync.sh --push-dev` from current main and return to a clean, aligned dev checkout. The Back-Merge workflow provides a read-only plan; it creates no remote branch or PR. Maintained channel branches are `main` and `dev`, with `metrics` for repository metrics; automated dependency PR branches can also exist. Do not invent release/back-merge branches. Temporary qualification tags are removed after successful publication; failed candidates remain available for diagnosis. Documentation-only changes do not require a plugin package. See the [stable release workflow](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/release-workflow.md) for retries and recovery.

The planner checks out trusted main, accepts successful same-repository main push or manual publication events, and verifies the triggering commit before executing repository scripts. Fork, pull-request, failed, and stale publication events cannot select code for execution.

## Documentation changes

Keep wiki language user-oriented, link rapidly changing internal contracts to source docs, use standardized screenshot placeholders, and avoid embedding version-specific claims unless the page is explicitly historical. Validate all internal links before publishing.

Authoritative contributor guide: [CONTRIBUTING.md](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/.github/CONTRIBUTING.md)

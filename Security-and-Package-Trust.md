# Security and Package Trust

## Supported versions

The latest tagged release on `main` is supported. `dev` is best-effort prerelease testing; older releases are unsupported.

## Installation trust

The plugin manifest publishes MD5 for compatibility and SHA-256 as the security boundary for the core archive and icon pack. Packages include build metadata and an installed-runtime integrity manifest.

Release builds use an explicit compression mode so the same package contents produce identical archive bytes on Windows and Linux. Release validation compares the published archive with independent rebuilds.

Diagnostics can report missing files, modified content, unexpected executable/runtime files, unreadable files, and changed modes. Integrity checking is detection-only: FolderView Plus does not silently overwrite findings.

Installation/update cleanup is a separate, explicit step limited to named retired package-owned scripts. Stable **2026.10.27.05** removes the old Docker geometry script when present, clearing that known leftover finding automatically. It preserves current runtime and persistent data, and does not ignore or delete unrelated unexpected files. A healthy clean extraction alone is not proof of an upgrade path; the cleanup has a regression covering an older installed file and repeated updates.

When updating, the installer keeps the verified core and icon archives needed by the currently registered manifest until the replacement is ready. A rollback attempts to restore a verified package and its scheduled-backup registration. Use the [installation guide](Installation-and-Upgrades) for version and channel checks or to reinstall a specific stable build.

## GitHub attestations and SBOM

Stable releases publish provenance attestations for the archive/checksum and a CycloneDX SBOM attestation. Administrators can verify a downloaded stable archive online:

```bash
gh attestation verify folderview.plus-YYYY.MM.DD.UU.txz \
  --repo alexphillips-dev/FolderView-Plus
```

Unraid installation does not require GitHub CLI; it uses manifest checksum verification.

Stable publication requires successful exact-candidate functional, vulnerability, license, CodeQL, and OSV checks. Reused validation is bound to the source tree, package digest, dependency and validation inputs, comparison baseline, trusted repository/run, and original validation age, with a 24-hour maximum. Main publication refreshes CodeQL and OSV code-scanning results; OSV reuses a clean candidate report only when its inventory, scanner inputs, report digest, run, and freshness match, otherwise it scans again. Scheduled/manual OSV always scans fresh. Evidence reuse does not waive security checks or renew an old validation timestamp.

The main-to-dev planning workflow has read-only permissions and checks out trusted main. It accepts only successful same-repository main push or manual publication events and rejects a stale triggering commit before running repository scripts; event-provided commits are never used as checkout targets.

## Continuous security monitoring

Stable **2026.12.02.02** refreshes the CodeQL Action pin and the development dependencies `fast-check` and `cross-spawn`, with an updated CycloneDX inventory.

Stable 2026.10.02.01 includes patched development-tool dependencies and refreshed immutable CodeQL/build-action pins with a matching software inventory. These development dependencies are not added to the installed Unraid runtime. A dependency audit is evidence about the versions checked, not a guarantee that future advisories will never appear.

Stable **2026.11.13.05** refreshes coverage-tool dependencies, including pinned `glob` and `minimatch` overrides, and immutable security/release-action revisions with the matching inventory. These changes keep development tooling separate from shipped Unraid runtime libraries.

Stable **2026.10.05.03** updates the bundled browser-side Moment.js library to **2.31.0**, resolving **CVE-2026-17495** and protecting against prototype locale names. Docker/Dashboard date parsing remains compatible. The filesystem-loading aspect of the advisory applies to server-side use; this plugin loads Moment in the browser. The inventory now identifies the patched runtime and npm package names/scoped identifiers accurately. The already-patched brace-expansion development dependency remains at **5.0.12**.

Repository security checks run without connecting to an Unraid server:

- CodeQL analyzes `dev` and `main` changes and performs a weekly scan.
- Dependency Review blocks pull requests that introduce high/critical known vulnerabilities or unapproved licenses.
- OpenSSF Scorecard publishes a supply-chain posture report to GitHub code scanning on every `main` push and on its weekly schedule.
- OSV Scanner checks the generated CycloneDX inventory every Wednesday, on main pushes that change the inventory or dependency metadata, and on manual dispatch. It retains SARIF evidence, publishes supported findings to code scanning, and fails when it reports a known vulnerability.
- Review scheduled results directly in GitHub Actions. The separate workflow-health watchdog and its recovery-issue automation are retired; security scans continue.
- Manually dispatched CodeQL recovery runs validate their requested ref and prerequisites before starting analysis; release alert checks filter for the repository's expected CodeQL tool and exact analyzed commit/ref.

OSV can evaluate versioned components with supported package identifiers. Host-provided or vendored snapshots without a reliable package identifier remain in the inventory for manual upstream review; they are not silently described as scanned. These workflows use isolated runners and public upstream inputs. They do not store live-Unraid URLs, sessions, cookies, credentials, or API keys.

## Request protection

Plugin-owned mutations use POST, an install-specific request marker/token, same-origin checks, a short-lived endpoint/action-bound nonce, a unique transaction ID, and rate limits. Mutation retries remain disabled; uncertain results are reconciled from current state instead of replaying a write.

Unraid's page CSRF token remains separate from the plugin token and one-time nonce. Missing page security information blocks writes and asks you to refresh the logged-in webGUI. Credentials are attached only to the current origin. Docker folder saves wait for protected order synchronization before leaving the editor.

Custom icons use form requests with a 16 MiB file cap. Larger icons transfer as individually authorized parts into private, bounded staging; only a complete transfer enters image/SVG validation and atomic storage. Empty responses, timeouts, and security failures stop the operation without automatically replaying a write. Cancelled partial uploads expire after five minutes and are cleaned on a subsequent chunked upload.

Durable-storage writes reject unsafe path components before creating directories or files. Imports, restores, and appearance changes stop before mutation if required rollback capture is unsafe. Failed configuration saves compensate configuration and revision writes; incomplete rollback is reported so recovery evidence can be preserved. These checks do not require a configuration migration.

Managed-theme safety checks inspect CSS escape spellings as well as ordinary syntax and reject external-network imports/URLs and executable legacy constructs. Theme source-subdirectory and icon directory checks enforce their exact boundaries. Unsafe symlinked icon-pack cache roots fail installation instead of being reused. Preserve the precise error and investigate the path finding; do not bypass these checks by weakening permissions or editing package hashes.

FolderView Plus supports a TLS-terminating reverse proxy without disabling those controls. The proxy must provide one coherent `Host`, `X-Forwarded-Host`, `X-Forwarded-Proto`, and `X-Forwarded-Port` authority. The forwarded hostname must match the browser-facing host, the protocol must be `http` or `https`, and any explicit forwarded-host port must match the forwarded port. Partial, repeated, malformed, conflicting, or spoofed values fail closed.

Standard LinuxServer SWAG `proxy.conf` supplies the required headers. Do not inject `X-FV-Request`, remove browser `Origin`/`Referer` headers, or disable the request guard; the FolderView Plus request client supplies its own marker. See [Troubleshooting](Troubleshooting#reverse-proxy-actions-say-blocked-by-request-guard) for the supported configuration and diagnostic flow.

Ephemeral nonce/rate state lives under `/var/run/folderview.plus` and resets on reboot. Security audit entries deliberately omit names, paths, addresses, URLs, payloads, tokens, and nonces.

## Secure administration practices

- Use the stable manifest for production.
- Keep Unraid and browsers updated.
- Do not expose the Unraid webGUI directly to the public internet.
- Review custom themes, CSS, JavaScript, and User Scripts before enabling them.
- Keep external backups of configuration exports.
- Review integrity findings before reinstalling.
- Never post raw configuration or credentials in issues.

## Report a vulnerability

Do not open a public issue. Go to the repository [Security tab](https://github.com/alexphillips-dev/FolderView-Plus/security), choose **Report a vulnerability**, and include affected FolderView Plus/Unraid versions, reproduction, impact, and privately reviewed evidence.

Response targets are an initial acknowledgement within 72 hours and triage/severity assessment within 7 days. A mitigation/fix timeline follows triage.

In scope: PHP endpoints, browser runtimes, import/export/recovery, packaging, storage/process boundaries, privacy/injection defenses, replay/rate controls, and runtime integrity. Unraid core and third-party plugin/theme vulnerabilities are out of scope unless the defect is in FolderView Plus integration.

Authoritative references: [Security policy](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/.github/SECURITY.md) · [Package trust](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/security/PACKAGE_TRUST.md) · [Request security](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/security/REQUEST_SECURITY.md)

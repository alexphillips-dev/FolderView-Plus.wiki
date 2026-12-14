# Translation and Accessibility

FolderView Plus ships versioned language catalogs with English fallback, production locales, regional aliases, and pseudo-locales for layout testing.

## Translation model

- English is the source catalog and fallback.
- Modern messages are organized into namespaces.
- A generated `legacy-surface` namespace covers remaining static/dynamic UI text.
- Runtime diagnostics reports namespace coverage and potentially stale translations.
- Locale aliases map Unraid/browser locale forms to canonical catalogs.

The requested Unraid/browser locale is normalized to BCP 47 form, then resolved to the closest shipped catalog. A missing message falls back to English without preventing the page from rendering. Important aliases include generic/Mainland/Singapore/Malaysia Chinese to `zh-Hans`, Taiwan/Hong Kong/Macau Traditional Chinese to `zh-Hant`, Unraid `no_NO` to `nb`, and Bengali `bn_BN`/`bn_BD` to `bn`.

## Shipped language catalogs

FolderView Plus ships 27 language catalogs:

| Catalogs | Languages |
| --- | --- |
| `ar`, `bn`, `ca`, `cs`, `da`, `de` | Arabic, Bengali, Catalan, Czech, Danish, German |
| `en`, `es`, `fr`, `hr`, `hu`, `it` | English, Spanish, French, Croatian, Hungarian, Italian |
| `ja`, `ko`, `lv`, `nb`, `nl`, `pl` | Japanese, Korean, Latvian, Norwegian Bokmål, Dutch, Polish |
| `pt-BR`, `pt-PT`, `ro`, `ru`, `sv` | Brazilian Portuguese, European Portuguese, Romanian, Russian, Swedish |
| `tr`, `uk`, `zh-Hans`, `zh-Hant` | Turkish, Ukrainian, Simplified Chinese, Traditional Chinese |

Catalog metadata and Diagnostics provide the current coverage/review status. Do not copy volatile completion percentages into the Wiki; consult the generated catalog status and repository translation guards.

Do not edit only one generated locale file. Source changes require catalog regeneration and structural guards.

## Message rules

Stable 2026.10.02.01 completes reviewed wording across all 27 locales for initial/delayed runtime content, dynamic counts, prompts, server recovery guidance, migration, and the redesigned Settings workflows. Complete count messages avoid English plural suffixes; dates and selected numeric displays follow the configured language. User-entered names, paths, stored values, confirmation tokens, and technical diagnostics retain their contents. Hard-refresh after updating to load catalogs together with scripts.

- Preserve `$1`, `$2`, and other parameters exactly.
- Preserve HTML/attribute intent and do not add unsafe markup.
- Keep product names and technical identifiers consistent.
- Translate destructive actions precisely; do not soften delete/replace/restore warnings.
- Use the glossary/context and screenshots when a short label is ambiguous.
- Review plural forms and regional language differences.

## Right-to-left and pseudo-locales

Arabic is a production RTL catalog. `en-XA` stresses expansion/accented text, while `ar-XB` stresses RTL and mixed technical content. Passing pseudo-localization does not replace real Arabic review, especially for names, paths, ports, and versions.

`en-XA` and `ar-XB` are test-only synthetic locales; they are not user translation choices or production language catalogs.

## Contributor workflow

1. Update English source and catalog version as required.
2. Regenerate catalogs using the repository scripts.
3. Translate with UI context.
4. Run localization and language-usage guards.
5. Test production locale plus pseudo-locales in browser fixtures.
6. Review destructive/security/privacy wording manually.
7. Update locale status only after complete accepted coverage.

See the authoritative [translation guide](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/TRANSLATING.md) and [platform setup](https://github.com/alexphillips-dev/FolderView-Plus/blob/main/docs/TRANSLATION_PLATFORM.md).

## Accessibility expectations

Quick finder supports Ctrl+K/Command+K, arrow-key result selection, Enter to reveal, Escape dismissal, translated labels, RTL layout, and reduced motion. The shortcut preserves focus in open dialogs and does not interrupt input-method composition. Status badges use text as well as color, and unavailable actions expose disabled state. See [Docker Quick finder](Docker#quick-finder) for the full workflow.

Labels rendered on Docker or VMs before language catalogs finish loading update when translations become available, preserving existing controls and keyboard focus. Health summaries, repairs, activity, navigation, privacy, Recovery, Operations, Start Order, Appearance, migration, defaults, and support-preview wording are localized. Saved user names and configuration values are not translated. Health cards and Appearance/support action groups wrap at narrow widths; report clipping with the language and viewport used.

Settings search preserves letter marks that distinguish Bengali and Devanagari words and continues to match Latin labels without requiring accents. Multilingual profile names retain valid text at byte limits. Folder-member and custom-action controls have accessible names without duplicate announcements from decorative icons. The Dashboard overflow selector is associated with its visible heading. Editor information help remains available beside disabled controls, and enabling a prerequisite updates its dependent controls immediately for keyboard, pointer, and touch use.

Stable **2026.10.27.05** includes localized rule-preview freshness, validation, and assignment outcomes, plus corrected Rules troubleshooting-switch and preview-table roles. Host adaptation preserves readable mixed surfaces and hover/selected/focus states, and OS forced colors retain system boundaries and disabled/selected states. Test these controls with keyboard, touch, RTL, and reduced motion when reporting an integration defect.

- All primary tasks must be keyboard reachable.
- Managed dialogs cycle **Tab** and **Shift+Tab** through available controls, skipping hidden, inert, or disabled descendants. Dialogs restore focus to an available opener when they close, support Escape or backdrop dismissal where permitted, and announce status.
- Focus indicators must remain visible in supported themes.
- Status cannot rely on color alone.
- Reduced-motion preferences must be respected. Docker **Command** view provides touch targets of at least 44 × 44 CSS pixels for the toolbar, member surface, and member action links on touch-capable pointers.
- Text must remain usable at browser zoom and smartphone widths.
- Mixed RTL/LTR technical content must remain readable.

## Report a translation or accessibility problem

Use the repository [issue chooser](https://github.com/alexphillips-dev/FolderView-Plus/issues/new/choose). Include locale, browser, Unraid/plugin versions, exact page/control, expected wording/behavior, and privacy-reviewed screenshot. Translation contributions should target `dev`.

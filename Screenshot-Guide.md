# Screenshot Guide

The wiki uses current stable screenshots where they exist and explicit placeholders where a visual would materially improve a task. This page is the capture checklist for replacing placeholders over time.

## Privacy rules for every capture

- Use an isolated test Unraid system and fictional workloads.
- Enable FolderView Plus Privacy where applicable.
- Remove server names, usernames, IP/MAC addresses, paths, URLs, serials, license details, terminal history, notifications, and unrelated widgets.
- Never include tokens, cookies, CSRF values, credentials, private repositories, or raw bundles.
- Capture the latest stable release on `main` unless documenting a named prerelease.
- Use PNG at readable native resolution; avoid aggressive compression.
- Capture light and dark variants when color/theme is the subject.
- Capture desktop and smartphone variants when layout is the subject.

## Existing stable screenshots

Home/setup pages already reference Docker Basic, VM Basic, Setup Assistant, Advanced Settings, Docker runtime folders, Folder editor, Rules, Start Order, Recovery, Activity Center, and dark theme images from the source repository.

## Placeholder inventory

| Priority | Page | Needed capture |
| --- | --- | --- |
| High | Installation and Upgrades | Successful final installation report. |
| High | Dashboard | Classic, Accordion, and Compact Matrix comparison. |
| High | Privacy | Privacy option menu plus masked test row. |
| High | Activity, Diagnostics, and Support | Healthy Diagnostics summary and sanitized bundle preview. |
| High | Backup, Recovery, and Migration | Import mode and row-diff preview. |
| Medium | Docker | View menu with FolderView, Host list, and Command. |
| Medium | Folder Editor | Preview tab with member/child inclusion. |
| Medium | Folder Editor | Custom folder action configuration. |
| Medium | Appearance, Icons, and Themes | Third-party icon picker. |
| Medium | Appearance, Icons, and Themes | Theme Workspace tokens and preview. |
| Medium | Setup Assistant | Review step with impact/safety mode. |
| Medium | Automation, Rules, and Templates | Bulk assignment plan/review. |
| Medium | Docker Start Order | Custom startup batches. |
| Medium | Virtual Machines | VM runtime nested folders. |
| Low | Compatibility and Performance | Desktop/mobile comparison. |

## Replacement procedure

1. Capture and privacy-review the image.
2. Add it under `docs/images/screenshots/` in the source repository through a normal reviewed change.
3. Update the corresponding wiki placeholder to the stable raw image URL.
4. Add descriptive alt text that explains the task, not visual decoration.
5. Verify the wiki at normal and mobile widths.

Placeholders are intentional documentation tasks, not claims that a feature is unfinished.

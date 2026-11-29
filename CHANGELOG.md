# Changelog

## 1.4.3 — 2026-11-26 (Mac App Store)

[Install from the Mac App Store](https://apps.apple.com/app/id6829191421?mt=12).

- Improved Arabic text recognition, language selection, and localized history dates.
- Arabic-capable annotation fonts and clearer accessibility labels in the editor.
- Protection for unsaved annotations before replacing an image or closing the app.
- Screen Recording status and recovery guidance based on actual capture readiness.
- Visible history and capture-card actions, with the selected save format shown.
- Native pixel dimensions and Balanced or High MP4 recording quality.

The app interface remains English. These notes describe the published Store edition.
GitHub DMG downloads are older; use the Store for the current release.

## Earlier development notes

### Changed

- The main capture button is now called **Smart Capture** (was "All in One").

### Added

- `LICENSE` file (all rights reserved) and a README with download and install steps.

## 1.3.1 — 2026-10-30

First release signed with Developer ID and notarized by Apple. macOS opens it
without a Gatekeeper warning. [Download](https://github.com/khaled1174/VantaShot/releases/tag/v1.3.1)

### Fixed

- Screen Recording permission: **Turn On…** now adds VantaShot to System Settings,
  so captures work as soon as the switch is on.

### Changed

- Capture cards stay on screen across captures until you close them, and continue
  in a new column when the screen is full.
- Capture cards no longer hide themselves after a few seconds.

### Added

- History: **Select**, **Select All**, bulk delete, and **Empty Trash**, which removes
  the files from your Mac.
- Developer ID release workflow with hardened runtime, Apple notarization and stapling
  for the app and DMG, Gatekeeper checks, and SHA-256 checksums
  (`script/notarize_release.sh`, see `NOTARIZATION.md`).

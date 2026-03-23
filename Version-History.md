# 🕰️ Version History & Milestone Archive

This page documents the evolution of the **OJT-Tracker**, from its humble SQL beginnings to the professional **Temporal Archives** suite.

## [v1.7.3] Holiday Integrity (Latest)
**Release Date**: March 23, 2026
- **Scraper Overhaul**: Hotfixed Selenium logic to support `D MMM` (e.g., "1 Jan") date formats for 100% coverage.
- **Manual Add Fix**: Restored integrity of manual holiday addition logic.
- **Year-End Sweep**: Automated prompt on Dec 31st to gracefully clean up past holidays.

## [v1.7.0] Time Scavenger
**Release Date**: March 23, 2026
- **Auto-Sync Holidays**: Built-in Selenium scraper to fetch Philippine holidays directly from timeanddate.com.
- **Sync Button**: Integrated "Sync Year" action directly into the Calendar Modal.

## [v1.6.10] Legacy Preservation
**Release Date**: March 22, 2026
- **Historical Integrity**: Disabled auto-deletion of past holidays on startup to preserve audit logs and absence context.

## [v1.6.0] Clockwork Calibration
**Release Date**: March 20, 2026
- **Night Owl Mode**: Crossover handling for shifts that span across midnight.
- **Auto-Normalization**: Smart time input correction (e.g., `1:00` -> `13:00`).
- **Manual Speed Strategy**: Fixed-rate projection override for customized trajectories.

## [v1.5.0] Heat of the Moment
**Release Date**: March 16, 2026

## [v1.4.0] Temporal Archives
**Release Date**: March 16, 2026
- **Snapshotting**: Automated DB backups to `data/snapshots/`.
- **Import Wizard**: Merging legacy logs from `.db`, `.csv`, and `.xlsx`.
- **Multi-Format Export**: Unified engine for Excel, Raw CSV, and Text Summaries.
- **Connection Hotfix**: v1.3.2 standardized loopback stability for Electron.

## [v1.3.x] Shell-Shocked
**Release Date**: March 15, 2026
- **Electron Migration**: Transitioned from browser-only to a native desktop shell.
- **Sidecar Architecture**: Electron shell managing a Flask background process.
- **AMOLED Dark Mode**: Optimized for low-light "Vibecoding".
- **Debloat (v1.3.1)**: Removed legacy PyInstaller artifacts for a cleaner repo.

## [v1.2.x] Smart Trajectory
**Release Date**: March 14, 2026
- **Recursive Projection**: Logic that simulates future calendar walks to predict end dates.
- **Holiday Tracker**: Dedicated modal for managing national and personal skip-dates.
- **Weekend Toggles**: Added support for Saturday/Sunday work schedules.
- **Mobile Responsive**: Flex-grid layout for different window sizes.

## [v1.1.0] Foundation
**Release Date**: March 13, 2026
- **Portable Core**: Introduction of the `data/` folder architecture.
- **SQL Data Layer**: Transitioned from simple lists to a robust SQLAlchemy backend.
- **Preset Logic**: "Full Day" and "Half Day" quick-log buttons.

---
*Roadmap maintained by FriendzoneGuardian*

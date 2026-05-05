# 🕰️ Version History & Milestone Archive

This page documents the evolution of the **OJT-Tracker**, from its humble SQL beginnings to the professional **Temporal Archives** suite.

## [v1.9.4] Voluntary Breaks & Weekend Auto-Config ✨ **(Latest)**
**Release Date**: May 5, 2026

This update fine-tunes the Transmutation Engine to better reflect "winding up/down" work periods and voluntary break policies.

- **Voluntary Break Support**: Clarified that `fixed_daily_deduction_minutes` is for mandatory downtime only. All default rulesets (including M. Montesclaros) now set this to **0 minutes** by default to prevent accidental "snack taxes."
- **Weekend Auto-Toggle**: Rulesets can now include `"include_saturday": true` or `"include_sunday": true`. When imported, the OJT-Tracker will automatically enable these workdays in the global settings, adjusting your trajectory instantly.
- **Ruleset Revision**: Updated the **M. Montesclaros Group** ruleset to use the 8:00 AM – 4:00 PM core window with Saturday work enabled by default.

---

## [v1.9.1] Transmutation Engine Refined
**Release Date**: May 4, 2026

The "Policy Hardening" update. This version refines the Transmutation logic to support real-world HR policies like grace periods, flexi-time, and mandatory snack/downtime deductions.

- **Grace Period Support**: Added `grace_period_minutes` to the engine. Penalties are only triggered if the discrepancy exceeds the grace window (e.g., 15 minutes).
- **Fixed Daily Deductions**: Added `fixed_daily_deduction_minutes` for mandatory non-working time like **Snack Breaks** or **Maintenance Downtime** applied to every logged day.
- **Thermal Receipt Audit**:
    *   Added a **`-D` (Deduction)** column to the Official OJT Log history table on receipts.
    *   Renamed summary labels to **`TOTAL TRANSMUTATION`** for better policy alignment.
    *   Displays **Fixed/Day** line items for transparency.
- **Window Scaling**: Increased the base application window size to **1400x900** to accommodate detailed transmutation summaries and interactive charts.
- **Dependency Update**: Added `python-escpos`, `pywin32`, and `setuptools` (v69) to the project requirements to ensure thermal printing stability on Python 3.14.

---

## [v1.9.0] Transmutation Engine
**Release Date**: May 4, 2026

The "Late and Undertime Transmutation" update. This version introduces a robust policy-aware engine for automatically calculating time deductions based on company rulesets.

- **Transmutation Engine**: New sidebar wizard for calculating penalty deductions. Supports tiered late/undertime rules, tiered 15-minute increments, and multi-shift (Morning/Afternoon) validation.
- **Company Rulesets**: Support for importing Markdown files with embedded JSON configuration blocks. Includes pre-loaded rulesets for major Bukidnon-based entities (M. Montesclaros Group, OBX, DENR, DepEd).
- **Government "4-Day" Compliance**: Added specific rulesets for the 2026 Energy Conservation mandate (7:00 AM – 6:00 PM compressed shifts).
- **Ruleset Segregation**: Organized company rulesets into `Government` and `Private` directories for easier management.
- **UI Polish**: Sidebar integration for the Transmute tool, improved modal contrast in light mode, and version bumping across all system labels.

---

## [v1.8.0] Chart Surgeon
**Release Date**: April 27, 2026

A major architectural pivot replacing the entire server-side charting stack with a client-side Chart.js implementation, plus full thermal printing support and several UI polish fixes.

- **Chart.js Migration**: Replaced Seaborn, Matplotlib, and NumPy (~150MB) with a locally-bundled Chart.js v4.4.3 (~200KB). Charts now render entirely in-browser with full interactivity.
- **4 Chart Views**: Area Chart (default), Progress Tracker (dual-axis combo), Monthly Breakdown (horizontal bar), Temporal Intensity Heatmap (custom Canvas2D).
- **New `/api/chart-data` Endpoint**: Returns raw JSON for all chart types in a single call instead of Base64-encoded PNG images.
- **Thermal Printing** (`print_time_summary.py`): Full OJT Proof Log for Epson TM-82X. Features monthly breakers with inline stats, H:MM time format, version in header, and RPG-style Level Summary (RANK/STATUS/EXP).
- **User Profile**: `user_name` field added to Settings. Auto-migrated on first boot. Appears in the receipt header.
- **UI Fixes**: Export dropdown dark-mode text contrast fixed, table headers bumped to `zinc-400`, all modals raised to `z-[100]`, fixed `@apply` CSS in `<style>` tag (caused settings name field to be un-selectable).
- **Loading Screen**: Phase labels (warmup), glowing pulse bar at completion, 13 new flavor quotes, version subtitle.
- **XlsxWriter**: Added as an explicit dependency for Excel export support.

---

## [v1.7.3] Holiday Integrity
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
- **Auto-Normalization**: Smart time input correction (e.g., `1:00` → `13:00`).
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

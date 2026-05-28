# 🕰️ Version History & Milestone Archive

This page documents the evolution of the **OJT-Tracker**, from its humble SQL beginnings to the professional **Temporal Archives** suite.

## [v1.11.0] Transmutation Integration 🔮 **(Latest)**
**Release Date**: May 28, 2026

Introduced dynamic company ruleset integration on the dashboard sidebar and enhanced the transmutation engine layout to track net rendered hours.

- **Dashboard Ruleset Integration**: Displays total penalties/deductions and net remaining hours (Left hours + Penalties) in a custom, responsive red glassmorphism card directly in the sidebar when a ruleset is active.
- **Sleek Dynamic Resizing**: Engineered a fluid CSS transition system that monitors completion and active ruleset states to compact spacing and scale down the circular progress donut. This saves up to 168px of height and prevents sidebar buttons from overflowing off-screen.
- **Transmute Modal Enhancement**: Upgraded the total deductions card to a side-by-side 2-column grid showing both "Total Deductions" and "Net Rendered" time, fully synchronized with the user's selected time format (Decimal, H+M, etc.).
- **Zero-Lag Cache Loading**: Populates the transmute modal immediately on open using cached backend statistics, offering instant response times.

---

## [v1.10.2] Daily Hours Cap Fix 🎯
**Release Date**: May 22, 2026

Critical fix to resolve the discrepancy between the app's logged hours and HR's calculations by strictly capping standard shifts.

- **8.0h Ceiling Hardening**: Corrected standard shift cap logic in `app.py` to strictly enforce an 8.0-hour cap when `allow_overtime` is disabled (previously capped at 12.0h).
- **Historical Recalculation**: Provided and ran `recalculate.py` to retroactively update all historical entries in `ojt_tracker.db` under the new 8.0h ceiling rules, successfully aligning total logged hours to match HR's figures.

---

## [v1.10.1] Forest Hardening — Hotfix 🔧

Emergency stability patch resolving two backend crashes introduced during the palette migration.

- **Emoji Encoding Fix**: Removed `🚀` rocket emoji from `app.py` `print()` statement that caused a `UnicodeEncodeError` on Windows `cp1252` terminals, crashing the Flask backend before it could bind to port 8080.
- **`npm run start` Bootloader Fix**: Corrected a logic bug in `main.js` where `!isDev` caused an empty argument list to be passed to Python in production mode, silently opening an interactive Python REPL instead of `app.py`.
- **Strict Compiled Mode Check**: The `scriptPath` selector now strictly checks `pythonPath.endsWith('app.exe')` to differentiate between the venv Python executable and a PyInstaller-compiled binary.

---

## [v1.10.0] Dev Mode & Bootloader Hardening 🛠️
**Release Date**: May 6, 2026

Introduced a developer-friendly workflow and stabilized the Electron bootloader.

- **Dev Mode (`npm run dev`)**: Added `--dev` flag support. In dev mode, the window expands to 1800px, `DevTools` opens automatically, and the menu bar is visible.
- **Hot Reloading**: Integrated `electron-reloader` for automatic UI refresh on file save during development.
- **Flask Debug Bridge**: The `--dev` flag passed from Electron now propagates a `--debug` flag to the Flask subprocess, enabling Werkzeug's interactive debugger.
- **Production Hardening**: Menu bar hidden, DevTools suppressed, and logging set to `ERROR` level in non-dev builds.
- **App Name**: Project renamed to `better-late-than-never-rendering` in `package.json`. A masterpiece.

---

## [v1.9.4c] CMU Forest Green Palette 🌿
**Release Date**: May 6, 2026

Color identity overhaul to match the **Central Mindanao University (CMU)** official branding.

- **Forest Green Palette**: Replaced the `scarlet` red color scheme with a `forest` green scale (`#16a34a` primary) across `tailwind.config.js`, `index.html`, `loading.html`, and `static/css/main.css`.
- **CMU Tri-Color**: Forest Green (primary) + Gold/Amber (accent warnings, update toast) + Light Green (highlights) — matching CMU institutional colors.
- **Chart.js Colors**: Updated hardcoded `#dc2626` hex values and `rgba(220,38,38)` fills to `#16a34a` and `rgba(22,163,74)` for chart lines and heatmaps.
- **Glow Effects**: Progress bar and loading screen glows updated from red to green RGB values.
- **Tailwind Rebuild**: Recompiled `static/css/main.css` to include all new `forest-*` utility classes.

---

## [v1.9.4b] UI Hierarchy Hardening & Toast System 🏗️
**Release Date**: May 6, 2026

Critical UI fix for the broken update notification and modal layering issues.

- **Update Notification → Toast**: Migrated the `#update-banner` from a broken `absolute`-positioned element to a `fixed bottom-6 right-6` toast with `z-index: 99999`. It now slides in from the bottom right and is always fully interactive.
- **Modal Z-Index Audit**: Applied explicit `z-[10000]` to all 5 modal overlays (`Settings`, `Import`, `Calendar`, `Entry`, `Transmute`) and `z-[10001]` to their inner content boxes. Eliminates all stacking conflicts with dropdowns (`z-[100]`) and sidebar (`z-10`).
- **Strict Element Hierarchy**: `Page Content < Sidebar < Dropdowns < Modals < Update Toast`.

---

## [v1.9.4] Voluntary Breaks & Weekend Auto-Config ✨
**Release Date**: May 5, 2026

This update fine-tunes the Transmutation Engine to better reflect "winding up/down" work periods and voluntary break policies.

- **Voluntary Break Support**: Clarified that `fixed_daily_deduction_minutes` is for mandatory downtime only. All default rulesets (including M. Montesclaros) now set this to **0 minutes** by default to prevent accidental "snack taxes."
- **Weekend Auto-Toggle**: Rulesets can now include `"include_saturday": true` or `"include_sunday": true`. When imported, the OJT-Tracker will automatically enable these workdays in the global settings, adjusting your trajectory instantly.
- **Ruleset Revision**: Updated the **M. Montesclaros Group** ruleset to `07:30 AM – 12:00 PM / 01:00 PM – 04:30 PM` to match the actual company policy, correcting a prior mismatch with the JSON config.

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

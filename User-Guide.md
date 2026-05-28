# 📖 User Guide

## ⏱️ Logging Hours
1. Click the **Log Entry** button (Top Right).
2. Use the **Preset Buttons** (Full Day, Half Day) for speed, or manually enter times.
3. The table updates instantly. Hover over entries to see delete/edit options.

## 🗓️ Smart Trajectory (Expected End)
The "Expected End" date in your sidebar is calculated using a **Simulated Calendar Walk**:
- It looks at your **Last 14 days** average.
- It steps through the future calendar day-by-day.
- It **skips** non-working days (Weekends, Holidays, and your custom Exclusions).
- It stops exactly when your `Target Hours` are reached.

## ⚙️ Settings & Weekends
Need to include Saturdays in your work week?
1. Click the **Gear Icon** in the sidebar.
2. Toggle **Include Sats** or **Include Suns**.
3. Hit **Save**. Your trajectory will recalculate immediately.

## 📅 Managing Holidays
Use the **Calendar Icon** to manage non-working dates:
- **Sync Holidays**: Click the Sync button to automatically download the current year's Philippine holidays directly from the web! (v1.7.3 supports multiple date formats for 100% coverage).
- **Holidays**: Shared national dates.
- **Exclusions**: Personal skip-dates (Sick days, personal leaves).
- **Pagination**: Use the search and page controls to manage large lists.
- **Year-End Sweep**: On New Year's Eve (Dec 31), you'll gracefully be prompted to wipe past holidays clean and prep for the next year.

## 🚪 Closing & Re-opening
To stop the app, simply **close the window** like any professional piece of software. 
- **To Restart**: Open your terminal in the `OJT-Tracker` folder and run `npm start`.
- **Note**: The backend (Flask) shuts down automatically when you close the Electron shell. No more terminal wrestling!

## 🕰️ Temporal Archives (v1.4.0)
Located inside **Settings**, the Temporal Archives suite provides database snapshots and legacy import tools.

## 📊 Visuals & Aesthetics (v1.5.0)
Elevate your data tracking with new visualization tools:
- **Temporal Intensity (Heatmap)**: The default dashboard view showing work density over the last 8 weeks.
- **Chart Toggle**: Use the **"Switch to..."** button near the chart to swap between the Heatmap and Bar Graph on the fly.
- **AMOLED Excellence**: High-contrast readability fixes for all dropdowns and modals in dark modes.

## 🕒 Clockwork Calibration (v1.6.0)
The v1.6.0 "Clockwork" engine introduces smarter shift handling:
- **Night Owl Duty**: Use the toggle in the Entry Modal for overnight shifts (e.g., 10 PM to 6 AM). It handles the midnight crossover automatically.
- **Auto-Normalization**: Type `1:00` in Afternoon fields and it automatically becomes `13:00`. (Intelligently disabled for Night Owls!)
- **Manual Speed**: Found in **Settings**, this lets you override the rolling average with a fixed daily target (e.g., 8h/day).
- **Overtime Toggle**: Allow hours to exceed 8.0h daily by enabling this in Settings.
 
+## 🪄 Transmutation Engine (v1.9.1)
+The Transmuter is a policy-aware calculator for late/undertime penalties:
+- **Importing**: Click "Transmute Lates" in the sidebar and upload a Ruleset (`.md` or `.json`).
+- **Grace Period**: Many rulesets include a "Flexi" window (e.g., 15 mins) where you aren't penalized for minor delays.
+- **Fixed Deductions**: Mandatory deductions for snack breaks or daily downtime are applied automatically to every working day.
+- **Recalculation**: Every time you import or update a ruleset, the app performs a full historical audit. The dashboard will display a **Penalty Card** with remaining time, and the modal shows your total **Net Hours**!
+- **Thermal Proof**: Your daily deductions are tracked in the `-D` column of the printed log receipt.

> [!TIP]
> Need to add a new company? Check out the [📖 Creating Rulesets](Creating-Company-Rulesets) guide for a step-by-step walkthrough using our maid-approved template!

## 🎓 OJT Completion & Extra Hours (v1.11.0)
When you finally hit your target hours, the app celebrates with you:
- **Completion Swirl**: The donut chart receives a dynamically rotating, transparent green flair.
- **Extra Hours Tracking**: If you continue logging hours past your target, an "Extra Hours" field dynamically appears below your Expected End date to track the surplus.
- **Responsive Navigation**: The sidebar buttons scale dynamically to ensure everything remains accessible, even when new Penalty or Extra Hour cards appear.
+

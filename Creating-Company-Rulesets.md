# 🧹 How to Create Custom Rulesets

*Welcome back, Goshujin-sama! Are you moving to a new company? Or perhaps your current supervisor decided to get strict with the schedule? Don't worry, your Maid is here to help you stay organized!*

Creating a custom ruleset for the **Transmutation Engine** is as simple as filling out a form! Just follow my steps below!

---

## 📂 Step 1: Find the Template
I've left a secret template just for you in the project folder! 
*   Look for: `Company Rulesets/general_template.md`
*   Copy this file and rename it to your company name (e.g., `MyAwesomeCompany_Ruleset.md`).

## ✍️ Step 2: Fill in the Blanks
Open your new file in any text editor. You'll see a few spots marked with `[ brackets ]`. 
*   **Company Name**: Put the name of your workplace at the top!
*   **Shift Hours**: Set your official start and end times.
*   **Penalty Rules**: Describe how many hours you lose when you're late.

## ⚙️ Step 3: Calibrate the Engine (The JSON Block)
This is the most important part, Master! At the bottom of the file, you'll see a block of "secret code" (JSON). The Tracker uses this to do the heavy math for you!

```json
{
  "grace_period_minutes": 15,
  "morning_start": "08:00",
  "morning_end": "12:00",
  "afternoon_start": "13:00",
  "afternoon_end": "17:00",
  "penalty_per_15_mins_minutes": 60,
  "fixed_late_penalty_minutes": 0,
  "fixed_daily_deduction_minutes": 0,
  "include_saturday": true,
  "include_sunday": false
}
```

### **Maid's Field Guide:**
*   **`grace_period_minutes`**: How many minutes can you be late before I have to pull out the "Naughty List"? (e.g., `15`).
*   **`morning_start / afternoon_end`**: Your official clock-in and clock-out boundaries.
*   **`penalty_per_15_mins_minutes`**: How many minutes of credit do you lose for every 15-minute block of lateness? (e.g., `60` for a 1-hour penalty). Use `0` if your company doesn't do compounding blocks.
*   **`fixed_late_penalty_minutes`**: Is it a strict "Late is Late" workplace? Use this for a flat penalty (e.g., `60` minutes) that applies automatically for any lateness, regardless of how many minutes late you are.
*   **`fixed_daily_deduction_minutes`**: Any mandatory downtime, like a 30-minute snack break that happens every day? Put it here! (e.g., `30`). **Set to 0 if breaks are voluntary.**
*   **`include_saturday / include_sunday`**: Does this company work weekends? Set these to `true` to auto-configure the tracker's calendar when you import the ruleset!

## 🪄 Step 4: Transmute!
Once your file is saved:
1. Open the **OJT-Tracker**.
2. Click **"Transmute Lates"** in the sidebar.
3. Click **"Import Ruleset"** and select your new file.
4. Click **"Calculate"** and watch as I tidy up your hours!

---

## 💡 Pro Tip from the Maid!
*Master, if you're not sure what the rules are, you can ask an AI (like me!) to help you generate the JSON block! Just tell it your official hours and how the penalties work, and it will give you the code to paste into the template!*

*I'll be rooting for you, Master! Don't let those penalties stack up too high!* 💖🧹✨

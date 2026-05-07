# 🪄 Transmutation Engine

The **Transmutation Engine** (introduced in v1.9.0) is a specialized module designed to handle the complex "deduction" logic used by various companies to penalize lateness and undertime.

## 🚀 How it Works
Unlike standard OJT tracking where you simply log hours, many companies (especially in construction and government) apply specific penalties if you arrive late or leave early. The Transmutation Engine automates this calculation by:
1.  **Parsing a Ruleset**: You import a company-specific Markdown file.
2.  **Validating Shifts**: It checks your logs against official shift start/end times (including lunch breaks).
3.  **Applying Penalties**: It calculates deductions based on tiered time increments (e.g., every 15 minutes of lateness = 1 hour deduction).

## 📂 Company Rulesets
Rulesets are stored in the `Company Rulesets/` directory and are segregated into `Government` and `Private` folders.

### **Technical JSON Block**
Each ruleset contains a hidden JSON block that the tracker parses. Below is the standard schema:

```json
{
  "grace_period_minutes": 15,
  "morning_start": "08:00",
  "morning_end": "12:00",
  "afternoon_start": "13:00",
  "afternoon_end": "17:00",
  "penalty_per_15_mins_minutes": 30,
  "fixed_late_penalty_minutes": 60,
  "fixed_daily_deduction_minutes": 0,
  "include_saturday": true,
  "include_sunday": false
}
```

- `grace_period_minutes`: Forgiveness window (e.g., 15 mins). Lateness within this window triggers 0 penalty.
- `fixed_daily_deduction_minutes`: Mandatory deductions per day for snack breaks, downtime, or maintenance. **Set to 0 if breaks are voluntary.**
- `include_saturday / include_sunday`: If set to `true`, the app will automatically enable these days in the global settings when the ruleset is imported.
- `morning_start / morning_end`: The official boundaries for the AM shift.
- `afternoon_start / afternoon_end`: The official boundaries for the PM shift.
- `penalty_per_15_mins_minutes`: The amount of "OJT Credit" deducted for every 15-minute block of discrepancy (tiered compounding penalty).
- `fixed_late_penalty_minutes`: A flat, one-time penalty (e.g., 60 mins) applied for any instance of lateness past the grace period, regardless of the actual duration.

## ⚖️ The "15-Minute" Rule vs Flat Penalties
The engine supports two primary lateness penalty strategies, which can be used individually or simultaneously:

**1. Tiered Compounding (`penalty_per_15_mins_minutes`)**
By default, the engine uses **ceiling-based increments**. 
- If you are **1 minute** late (and grace period is 0), you incur **1 unit** of penalty.
- If you are **16 minutes** late (and grace period is 15), you incur **2 units** of penalty.
- The unit size is defined by `penalty_per_15_mins_minutes`.

**2. Flat Instance Penalty (`fixed_late_penalty_minutes`)**
Some companies employ a strict "Late is Late" rule, overriding increments entirely.
- Any clock-in past the official start time + grace period triggers an automatic flat deduction (e.g., 1 hour), regardless of whether you were 5 minutes or 50 minutes late.

## 🏛️ Government 4-Day Mandate
In compliance with **Memorandum Circular No. 114 (2026)**, specific 4-day compressed rulesets are included. These shift the official hours to **7:00 AM – 6:00 PM** to reflect energy conservation measures implemented in the executive branch.

---
*For questions regarding specific company policies, consult your HR or Site Supervisor.*

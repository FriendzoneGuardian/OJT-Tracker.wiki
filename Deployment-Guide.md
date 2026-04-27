# 🛞 Deployment Guide (\"On Wheels\")

The OJT-Tracker follows the **"On Wheels" philosophy**: portable, self-contained, and zero system-wide installation required once set up.

---

## ⚡ First-Time Setup

```bash
git clone https://github.com/FriendzoneGuardian/OJT-Tracker.git
cd OJT-Tracker

# Create and activate virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Mac/Linux

# Install Python dependencies
pip install -r requirements.txt

# Install Node dependencies
npm install
```

---

## 🚀 Running the App

```bash
npm start
```

`npm start` runs the full **Cold Start Protocol** (v1.6.8+):
1. Kills any lingering `python.exe` processes on port 8080.
2. **Auto-detects** your `venv/Scripts/python.exe` — no manual activation needed.
3. Starts the Flask "Sidecar" in the background.
4. Launches the Electron window with the loading screen.
5. Navigates to the dashboard once Flask signals **"Engine Ready"**.

> [!IMPORTANT]
> **You do NOT need to manually `activate` the venv before `npm start`.** The app finds it automatically. Just run `npm start` from the project root.

---

## 🔴 Troubleshooting: Stuck on Loading Screen

If the app opens but stays on the loading screen forever, Flask **never started**. Here's how to diagnose:

### Step 1 — Check if venv exists
```
venv\Scripts\python.exe
```
If that file doesn't exist, your venv is missing. Run:
```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

### Step 2 — Check if port 8080 is already in use
```powershell
netstat -ano | findstr :8080
```
If a process is already on 8080, kill it:
```powershell
taskkill /PID <PID_NUMBER> /F
```
Then re-run `npm start`.

### Step 3 — Run Flask directly to see errors
```bash
venv\Scripts\python.exe app.py
```
This shows the raw Flask output. Any import errors or DB issues will be visible here.

### Step 4 — PowerShell Execution Policy (venv won't activate manually)
If you're trying to activate manually and getting a policy error:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```
This only affects manual activation — `npm start` bypasses this entirely.

---

## ⚡ Bootstrap Matrix (All Methods)

| Method | Command | When to Use |
| :--- | :--- | :--- |
| **Primary** | `npm start` | Normal use — fully automated |
| **PowerShell Manual** | `.\venv\Scripts\Activate.ps1; npm start` | If you want to see live Flask logs |
| **Flask Standalone** | `venv\Scripts\python.exe app.py` | Debug mode — no Electron shell |
| **Browser Only** | Run standalone then open `http://127.0.0.1:8080` | Legacy / non-Electron access |

---

## 📦 Running the Standalone EXE (v1.3.0+)
If you built the app using `npm run dist`:
1. Distribute the **portable EXE** found in `dist_electron/`.
2. The app and database are fully self-contained in the `data/` directory.

## 🏗️ How to Bundle (v1.3.0+)
To create a new executable:
1. Ensure `electron-builder` is installed (`npm install`).
2. Run `npm run dist`.
3. Check the `dist_electron/` folder for your portable target.

---

*Last updated: v1.8.0 "Chart Surgeon" — April 27, 2026*

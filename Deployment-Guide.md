# 🛞 Deployment Guide ("On Wheels")

The OJT-Tracker follows the **"On Wheels" philosophy**: it should be portable, self-contained, and require zero system-wide installation once bundled.

## 📦 Running the Standalone EXE (v1.3.0+)
If you built the app using `npm run dist`:
1. Distribute the **portable EXE** found in `dist_electron/`.
2. The app and database are fully self-contained in the `data/` directory.

## ⚡ Setup & Development
If you are running the source code:
1. **Python**: `pip install -r requirements.txt`
2. **Node**: `npm install`
3. **Run**: `npm start` (v1.6.8: Automatically detects `venv` and launches Sidecar)

## 🏗️ How to Bundle (v1.3.0+)
To create a new executable:
1. Ensure `electron-builder` is installed (`npm install`).
2. Run `npm run dist`.
3. Check the `dist_electron/` folder for your portable target.

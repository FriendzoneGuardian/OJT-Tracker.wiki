# 🛠️ Technical Reference (Agent-Friendly)

Welcome, Vibecoders and AI Agents. This project is optimized for AI collaboration.

## 🏗️ Architecture
- **Backend**: Flask + SQLAlchemy (SQLite).
- **Frontend**: Tailwind CSS (custom `forest` palette) + Lucide Icons + Vanilla JS (Modern Fetch API).
- **Storage**: Portable `data/` directory at the project root.
- **Shell**: Electron (Sidecar mode — spawns Flask as a child process).

## 🤖 AI Agent Guidelines
We maintain specialized documentation to help AI assistants understand the "vibes" and strict logic of the project:
- [Agent Instructions](../AgentInstructions.md): Rules on versioning, trajectory logic, and aesthetics.
- [Agent Context](../AgentContext.md): Rationale behind architectural decisions (Portable storage, recursive projection).

## 🚀 Local Setup
```bash
git clone https://github.com/FriendzoneGuardian/OJT-Tracker.git
cd OJT-Tracker

# Backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt  # Now includes selenium for holiday syncing

# Frontend
npm install

# Run (Production / Sidecar Mode)
npm start

# Run (Dev Mode — Hot Reload + DevTools)
npm run dev
```

## 🔧 Dev Mode Details (`--dev` flag)
When `npm run dev` is invoked, `main.js` passes `--dev` to the Electron process:
- Window width expands to **1800px** for DevTools side-panel.
- `DevTools` opens automatically on `ready-to-show`.
- Menu bar remains **visible** for debugging.
- The `--debug` flag is forwarded to the Flask subprocess, enabling Werkzeug's interactive debugger.
- `electron-reloader` watches for file changes and hot-reloads the window.

> [!WARNING]
> **Windows Terminal Encoding**: The Windows console may default to `cp1252`. Avoid printing non-ASCII emoji characters (like 🚀) directly in `app.py` `print()` calls — they will cause a `UnicodeEncodeError` that crashes the Flask process before it can bind to port 8080.

## 🎨 UI Color System
The theme is defined in `tailwind.config.js` as a custom `forest` scale:

| Token | Hex | Usage |
|---|---|---|
| `forest-500` | `#22c55e` | Highlights, light accents |
| `forest-600` | `#16a34a` | **Primary** buttons, progress ring, loading bar |
| `forest-700` | `#15803d` | Hover states |
| `amber-500` | `#f59e0b` | Warning accents, Update Toast border |

## 📐 Z-Index Hierarchy
Strict stacking order enforced in `index.html`:

| Layer | Element | Z-Index |
|---|---|---|
| 1 (bottom) | Page content, table | `z-0` |
| 2 | Sidebar | `z-10` |
| 3 | Header / search bar | `z-50` |
| 4 | Export dropdown | `z-[100]` |
| 5 | Modal overlays | `z-[10000]` |
| 6 | Modal inner boxes | `z-[10001]` |
| 7 (top) | Update Toast | `z-[99999]` |

## 📊 Logic: Projecting the End Date
The logic resides in `app.py` under the `get_stats()` endpoint. It uses an iterative `while` loop that increments `timedelta(days=1)` and validates each day against the `Settings` model's weekend toggles and the `Holiday`/`ExcludedDate` tables.

## 📡 API Reference
- `/api/export/multi?format=[xlsx|csv|txt]`: Unified export engine.
- `/api/snapshot`: (POST) Triggers a `shutil` copy of the DB.
- `/api/import`: (POST) Handles multipart file uploads for merging logic.
- `/api/holidays/sync`: (POST) Triggers `scraper.py` (Selenium) to fetch current year holidays.
- `/api/cleanup_year`: (POST) Removes holidays and exclusions earlier than today.
- `/api/loading-quote`: (GET) Returns a random loading quote from `data/loading_quotes.csv`.

# Installation & Local Setup Guide

Follow this guide to run **RunbookDrift** locally on **Windows (PowerShell)** or **Linux / macOS (bash/zsh)**.

---

## Prerequisites

- **Git**
- **Python 3.11+** (`backend/pyproject.toml` specifies `requires-python = ">=3.11"`)
- **Node.js 18+** and **npm**
- **API Credentials (only required for `LIVE` mode):**
  - **Groq API Key** (`GROQ_API_KEY`) from [console.groq.com](https://console.groq.com/)
  - **Vectorize Hindsight API Key** (`HINDSIGHT_API_KEY`) for remote Hindsight Cloud memory (`https://api.hindsight.vectorize.io`). *If `HINDSIGHT_API_KEY` is omitted while `GROQ_API_KEY` is set, live Groq analysis falls back cleanly to `demo/snapshot_recalls.json` and in-memory session citations.*
  - *For offline cached demos (`DEMO_MODE=cached`), no external API keys are required for preset triage or drift audit.*

---

## Step 1: Clone the Repository

```bash
git clone https://github.com/Dubey-206/Run-BookDrift.git
cd Run-BookDrift
```

---

## Step 2: Configure Environment Variables

Copy `.env.example` to `.env` in the repository root (`Run-BookDrift/.env`) and optionally copy `frontend/.env.example` to `frontend/.env.local`.

### Windows (PowerShell)
```powershell
Copy-Item .env.example .env
```

### Linux / macOS
```bash
cp .env.example .env
```

Open `.env` and configure:
- `GROQ_API_KEY` — Your Groq key (`gsk_...`) when using `DEMO_MODE=live`.
- `HINDSIGHT_API_KEY` — Your Hindsight Cloud key (`hsk_...`) when persisting to Hindsight Cloud.
- `DEMO_MODE` — `live` or `cached`.
- `NEXT_PUBLIC_API_URL` — Defaults to `http://localhost:8000`.
- `DEBUG_INGEST_TOKEN` — Required (`>= 16` chars, not starting with `rbd_your_`) to unlock **Live Debug Intelligence** and run the local collector. Generate a strong token:

```powershell
# Windows PowerShell
python -c "import secrets; print('DEBUG_INGEST_TOKEN=rbd_' + secrets.token_urlsafe(24))"
```

```bash
# Linux / macOS
python3 -c "import secrets; print('DEBUG_INGEST_TOKEN=rbd_' + secrets.token_urlsafe(24))"
```

---

## Step 3: Backend Installation & Startup

Dependencies are declared in `backend/pyproject.toml`.

### Windows (PowerShell)
```powershell
python -m venv backend\.venv
.\backend\.venv\Scripts\python.exe -m pip install --upgrade pip
.\backend\.venv\Scripts\pip.exe install -e ".\backend[dev]"

# Start FastAPI server (from backend/)
cd backend
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

### Linux / macOS
```bash
python3 -m venv backend/.venv
backend/.venv/bin/pip install --upgrade pip
backend/.venv/bin/pip install -e "backend[dev]"

# Start FastAPI server (from backend/)
cd backend
./.venv/bin/python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

On startup, `backend/app/main.py` automatically creates SQLite tables in `backend/runbookdrift.db`.

---

## Step 4: Frontend Installation & Startup

Dependencies are declared in `frontend/package.json` (`next`, `react`, `tailwindcss`, `motion`, `lucide-react`, `clsx`, `tailwind-merge`).

### Windows (PowerShell)
```powershell
cd frontend
npm.cmd install
npm.cmd run dev
```

### Linux / macOS
```bash
cd frontend
npm install
npm run dev
```

Access the application at **[http://localhost:3000](http://localhost:3000)**.

---

## Step 5: Optional — Offline Demo Mode & Sample Payment Collector

### Offline Cached Mode (`DEMO_MODE=cached`)
```powershell
# Windows PowerShell (from backend/)
$env:DEMO_MODE = "cached"
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

```bash
# Linux / macOS (POSIX Make target)
make demo-cached
```

### Standalone Sample Payment API (`:4100`) & Local Log Collector
```powershell
# Terminal 3 — Sample Payment API
cd sample_app
node server.js

# Terminal 4 — Persistent Read-Only Log Collector (from repo root)
.\backend\.venv\Scripts\python.exe .\collector\runbookdrift_collector.py `
  --project-dir ".\sample_app" `
  --log-file "logs/app.log" `
  --service "checkout-api" `
  --app "sample-payment-api" `
  --env "dev" `
  --from-start
```

---

## Step 6: Verify Installation & Run Tests

1. **Verify Backend & OpenAPI:** Open [http://127.0.0.1:8000/health](http://127.0.0.1:8000/health) (`{"status":"ok"}`) and [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).
2. **Verify UI:** Open [http://localhost:3000](http://localhost:3000), select `ALERT-LIVE-001` in **Incident Triage**, and click **Analyze: Stateless vs. Hindsight**.
3. **Run Automated Suite:**

```powershell
# Backend test suite (26 tests)
cd backend
.\.venv\Scripts\python.exe -m pytest -v

# Frontend TypeScript & production build check
cd ..\frontend
npx.cmd tsc --noEmit
npm.cmd run build
```

For common errors (`401`, `422 CacheMissError`, `503`, PowerShell `.ps1` shims), see [`docs/TROUBLESHOOTING.md`](TROUBLESHOOTING.md).

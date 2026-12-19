# Troubleshooting Guide

Common issues encountered when running RunbookDrift locally and how to resolve them.

---

### 1. `Valid X-Debug-Token or Authorization Bearer header required to open a debug session` (`401`)
**Cause:** The token entered in the **Live Debug** authentication prompt does not match the active `DEBUG_INGEST_TOKEN` loaded by the backend, or `GROQ_API_KEY` (`gsk_...`) was pasted instead of `DEBUG_INGEST_TOKEN`.
**Fix:**
1. Open `.env` in the repository root and copy the exact value of `DEBUG_INGEST_TOKEN`.
2. Ensure there are no leading/trailing spaces and only one `DEBUG_INGEST_TOKEN=` definition in `.env`.
3. Restart the FastAPI server if you edited `.env`.

### 2. `503` on `/debug/security/status`: `DEBUG_INGEST_TOKEN is not configured`
**Cause:** `DEBUG_INGEST_TOKEN` in `.env` is empty, shorter than 16 characters, or still uses the placeholder prefix `rbd_your_`.
**Fix:** Generate a strong token (`>= 16` chars):
```powershell
.\backend\.venv\Scripts\python.exe -c "import secrets; print('DEBUG_INGEST_TOKEN=rbd_' + secrets.token_urlsafe(24))"
```
Put it in `.env` and restart Uvicorn.

### 3. `422 CacheMissError`: `No cached LLM response found for task...`
**Cause:** Runtime mode is set to **`CACHED`** (`DEMO_MODE=cached`), and you submitted a custom log text whose SHA-256 prompt hash is not pre-saved in `demo/llm_cache.json`.
**Fix:**
- Click the **LIVE** toggle in the top header bar (or set `DEMO_MODE=live` in `.env`) to analyze custom test cases with Groq, **or**
- Select one of the frozen presets (`ALERT-LIVE-001`, `ALERT-LIVE-002`) when testing offline cached mode.

### 4. `GROQ_API_KEY is not configured` in `LIVE` mode
**Cause:** `DEMO_MODE=live` is selected, but `GROQ_API_KEY` in `.env` is empty or starts with `gsk_your_`.
**Fix:** Set a valid `GROQ_API_KEY` in `.env` and restart the backend, or switch the UI toggle to **CACHED** for offline demo playback.

### 5. `HINDSIGHT_API_KEY` Not Set (Running Live Groq with Snapshot Memory)
**Behavior:** If `GROQ_API_KEY` is configured but `HINDSIGHT_API_KEY` is left as a placeholder, RunbookDrift automatically falls back to `demo/snapshot_recalls.json` plus in-memory session citations (`just_learned: true`) during live Groq triage, outcome retention, and drift detection. However:
- Session-learned entries in this fallback mode are **not** persisted remotely to Hindsight Cloud across backend restarts.
- Running `demo/seed_data/seed_hindsight.py` (`make seed`) or `demo/freeze_demo.py` (`make freeze-demo`) still requires a valid `HINDSIGHT_API_KEY`.

### 6. Windows PowerShell Blocks `npx` (`npx.ps1 cannot be loaded`)
**Cause:** Windows execution policy blocks PowerShell `.ps1` shims for Node tools.
**Fix:** Invoke the `.cmd` wrappers instead:
```powershell
npx.cmd tsc --noEmit
npm.cmd run dev
npm.cmd run build
```

### 7. Collector Rejects Log Path (`400` / `CollectorSecurityError`)
**Cause:** `collector_guard.py` blocks paths containing `..`, absolute paths, symlinks, Windows directory junctions/reparse points, or sensitive filenames/extensions (`.env`, `.pem`, `.key`, `.sqlite`, `.db`, `.py`, `.sh`, etc.).
**Fix:** Pass `--log-file` as a clean relative text/log path inside `--project-dir` (for example, `logs/app.log` with extension `.log`, `.txt`, `.json`, `.ndjson`, `.out`, or `.err`).

### 8. Rate Limit Exceeded (`429 Too Many Requests`)
**Cause:** `/debug/*` endpoints enforce a sliding-window limit (`DEBUG_RATE_LIMIT_REQUESTS=60` requests per `DEBUG_RATE_LIMIT_WINDOW_SECONDS=60` per IP and scope).
**Fix:** Wait for the `Retry-After` interval or raise `DEBUG_RATE_LIMIT_REQUESTS` in `.env` for heavy local testing.

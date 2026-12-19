# Hackathon Evaluation Guide — RunbookDrift

**Tagline:** AI-Powered Incident Response with Persistent Memory  
**Team:** Team Hexasquad  
**Repository:** `https://github.com/Dubey-206/Run-BookDrift`  
**Demo Video (YouTube):** [https://youtu.be/b0Gh0dg92rI](https://youtu.be/b0Gh0dg92rI)  
**Screen Recording (Google Drive):** [Watch Full Walkthrough MP4](https://drive.google.com/file/d/1MSSM9nBc77uQUH9AZIRA-3vO2Dwi6LHF/view?usp=drivesdk) ([Drive Folder](https://drive.google.com/drive/folders/1EYemdEBnw8LYAL45wvo4sAyd73EySuap))

---

## 1. Project Introduction

### The Problem
During production incidents, responders rely on static markdown runbooks and stateless LLM chat tools. Both fail in predictable ways:
- **Outdated Runbooks:** Documentation drifts from actual cluster architecture (`RUNBOOK-CHK-04` still suggests `FLUSHDB`, raising `DB_POOL_MAX=100`, or naive replica scaling).
- **Repeated Mistakes:** Stateless AI models analyze each stack trace from scratch with no memory that a textbook command previously triggered a wider outage on that exact service.

### Our Solution & Objective
**RunbookDrift** is a **read-only** SRE incident response, runbook drift auditing, and live debugging platform that pairs **Groq** inference with **Vectorize Hindsight** persistent memory (`retain`, `recall`, `reflect`). It makes memory impact immediately visible: judges can run the same incident simultaneously through a **Stateless AI** panel and a **Hindsight-Enhanced AI** panel, trigger runbook drift diffs, teach memory from outcomes, and test live sanitized application logs.

---

## 2. Repository Navigation

| Area | Path | Purpose |
| :--- | :--- | :--- |
| **Frontend Entry & Tabs** | [`frontend/app/page.tsx`](../frontend/app/page.tsx) | Navigation across Triage, Live Debug, Statuspage Feed, Drift Audit, Memory Banks, and Settings |
| **Triage & Comparison UI** | [`frontend/app/components/`](../frontend/app/components/) | `AlertInput.tsx`, `CompareView.tsx`, `MemoryPanel.tsx`, `OutcomeBar.tsx`, `DriftModal.tsx` |
| **Live Debug Intelligence UI** | [`frontend/app/components/debug/`](../frontend/app/components/debug/) | `DebugWorkspace.tsx`, `TestCaseRunner.tsx`, `DebugCharts.tsx`, `LogExplorer.tsx`, `InvestigationPanel.tsx`, `DebugMemoryView.tsx` |
| **FastAPI Entry & Lifespan** | [`backend/app/main.py`](../backend/app/main.py) | App startup, SQLite init, background queue worker, CORS, `/health` |
| **Core Incident & Drift Routes** | [`backend/app/routes/incidents.py`](../backend/app/routes/incidents.py), [`backend/app/routes/runbook.py`](../backend/app/routes/runbook.py) | `/incidents/compare`, `/incidents/outcome`, `/live-feed/*`, `/runbook/drift`, `/demo/*` |
| **Hindsight Integration** | [`backend/app/memory/hindsight_client.py`](../backend/app/memory/hindsight_client.py) | Single-file isolated adapter (`acreate_bank`, `aretain`, `arecall`, `areflect`) + snapshot fallback |
| **Groq LLM & Drift Logic** | [`backend/app/ai/`](../backend/app/ai/) | `llm.py` (Groq + fallback + cache), `compare.py`, `drift.py` (`difflib` side-by-side diffs) |
| **Live Debug Engine & Security** | [`backend/app/debug/`](../backend/app/debug/), [`backend/app/routes/debug.py`](../backend/app/routes/debug.py) | Cookie/header auth, CSRF, rate limits, two-stage redaction, normalizer, queue, analytics |
| **Local Collector & Sample App** | [`collector/runbookdrift_collector.py`](../collector/runbookdrift_collector.py), [`sample_app/server.js`](../sample_app/server.js) | Read-only scoped file tailer + standalone fault-injectable Payment API |
| **Seed Fixtures & Cached Mode** | [`demo/`](../demo/) | Seed incidents, real postmortems, `RUNBOOK-CHK-04`, frozen LLM/recall/feed snapshots |
| **Tests** | [`backend/tests/`](../backend/tests/) | 26 pytest tests (`test_api_and_pipeline.py`, `test_debug_intelligence.py`, `test_debug_security.py`) |
| **Configuration Examples** | [`.env.example`](../.env.example), [`frontend/.env.example`](../frontend/.env.example) | Safe environment variable templates |

---

## 3. Setup Instructions

### Prerequisites
- Python **3.11+**
- Node.js **18+** and npm
- Optional API Keys (only needed for **`LIVE`** mode): `GROQ_API_KEY` and `HINDSIGHT_API_KEY`
- Required for **Live Debug** tab: `DEBUG_INGEST_TOKEN` (`>= 16` chars in `.env`)

### Quick Local Run (Two Modes)

Full OS-specific instructions are in [`docs/SETUP.md`](SETUP.md).

#### Fast Evaluation in Offline `CACHED` Mode (Zero API Keys Required for Core Triage/Drift)
1. Clone and copy environment templates:
   ```bash
   git clone https://github.com/Dubey-206/Run-BookDrift.git
   cd Run-BookDrift
   cp .env.example .env
   ```
   *(Set `DEMO_MODE=cached` and replace `DEBUG_INGEST_TOKEN` with a 16+ char local token if testing the Live Debug tab.)*
2. Install & start Backend (`backend/`):
   ```powershell
   python -m venv backend\.venv
   .\backend\.venv\Scripts\pip.exe install -e ".\backend[dev]"
   cd backend
   $env:DEMO_MODE = "cached"
   .\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
   ```
3. Install & start Frontend (`frontend/`):
   ```powershell
   cd frontend
   npm.cmd install
   npm.cmd run dev
   ```
4. Open **[http://localhost:3000](http://localhost:3000)** (and Swagger API docs at **[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)**).

#### `LIVE` Mode Setup
Set `GROQ_API_KEY=gsk_...` and `DEMO_MODE=live` in `.env` (plus `HINDSIGHT_API_KEY=hsk_...` for remote Hindsight Cloud writes). If `HINDSIGHT_API_KEY` is omitted while `GROQ_API_KEY` is configured, live Groq calls run using `demo/snapshot_recalls.json` plus in-memory session citations.

---

## 4. Verification Walkthrough

Follow this exact evaluation path in the browser (`http://localhost:3000`):

1. **Dashboard Launch & Theme Switcher:**
   - The app opens in **Light + Mono** by default. Click the **Settings** tab (or the left-dock Moon button) to verify switching to **Dark** mode and **Pastel / Ocean / Sage** palettes, plus inspecting backend readiness in **Runtime Status**.
2. **Incident Triage — Preset Comparison (`ALERT-LIVE-001`):**
   - On **Incident Triage**, open **Drift Presets** → click `ALERT-LIVE-001` (*Checkout Redis Connection Storm & Pool Exhaustion*).
   - Optionally expand the bundled static runbook **`RUNBOOK-CHK-04`** below the selector to observe outdated guidance (`STALE`).
   - Click **Analyze: Stateless vs. Hindsight**.
3. **Inspect Side-by-Side Comparison:**
   - **Left Panel (Stateless AI):** Recommends generic actions like `kubectl rollout restart deployment/checkout-api -n prod`, `--replicas=18`, or `redis-cli ... FLUSHDB`.
   - **Right Panel (Hindsight-Enhanced AI):** Flags red **Blocked Actions** (`INC-2026-0203`, `INC-2026-0308`, `INC-2026-0219`) and provides a multi-step **Verified Safe Fix** (PgBouncer transaction pooling, bounded pool sizes, explicit timeouts) backed by **Memory Citations**.
4. **Live Outcome Retention (`retain()`):**
   - In the **Outcome Bar**, record a mitigation as **Worked** or **Made It Worse**.
   - **Observe:** A newly learned citation (`JUST LEARNED`) appears in the **Memory Citations** panel.
5. **Runbook Drift Audit (`reflect()`):**
   - Click **Detect Runbook Drift** in the header (or switch to **Drift Audit**).
   - **Observe:** `drift_score` (0–100), severity classification, `stale_sections`, and a red/green line-by-line patch diff (`Copy Patched Runbook`).
6. **Real-World Statuspage Feed & Memory Banks:**
   - Open **Live Statuspage** (`GitHub`, `Cloudflare`, `Supabase`, `Vercel`) to inspect fetched public outages (with optional `POST /live-feed/ingest`), and open **Memory Banks** to view the `service:*` episodic banks and `postmortem_playbook`.
7. **Live Debug Intelligence (`/debug/*`):**
   - Open **Live Debug**, enter `DEBUG_INGEST_TOKEN` from `.env` (not `GROQ_API_KEY`) to mint an `HttpOnly` cookie session.
   - Use **Test Case Processor & Live AI Reply** (select a template like *Payments PgBouncer* or paste a trace) and click **Process & Reply Output** (`LIVE` mode required for live Groq inference).
   - **Observe:** Inline processed hypotheses, remediation, recalled Hindsight count, 6 KPI cards, interactive **Log Severity Donut Chart**, **Error Trends Line Chart**, **Error Category Bar Chart** (click a slice or bar to filter **Log Explorer**), and exportable Markdown/JSON debug reports.

---

## 5. Expected Outputs (Verified Examples)

![Stateless AI vs Hindsight Comparison](assets/screenshots/02-stateless-vs-hindsight.png)
![Live Debug Visual Analytics](assets/screenshots/03-live-debug-intelligence.png)
![Runbook Drift Audit](assets/screenshots/07-runbook-drift-audit.png)

- **Backend Automated Test Suite:** Running `.\.venv\Scripts\python.exe -m pytest -v` inside `backend/` yields **`26 passed`** across API/pipeline, Live Debug intelligence, and security guardrails.
- **Verified Live Comparison Output (`payments-worker` `DuplicatePreparedStatementError` in `LIVE` mode):**
  - *Stateless AI (`openai/gpt-oss-120b`):* Recommended bypassing PgBouncer directly to the RDS primary endpoint.
  - *Hindsight-Enhanced AI:* Recalled `12` memory citations (`INC-2026-0520`, `INC-2026-0308`, etc.), **blocked** direct RDS bypass, force-restarting without drain, and inflating `DB_POOL_MAX=100`, and proposed keeping PgBouncer (`6432`) with `statement_cache_size=0` (`confidence: 0.96`).
- **Verified Drift Audit Output (`RUNBOOK-CHK-04`):** `drift_score: 92`, `54` side-by-side `diff_rows`.

---

## 6. Architecture Explanation

1. **Next.js Frontend (`:3000`)** calls FastAPI REST endpoints and connects to `/debug/stream` via authenticated `fetch` SSE streaming using an `HttpOnly` cookie (`rbd_debug_session`).
2. **FastAPI Backend (`:8000`)** orchestrates parallel Groq prompts in `compare.py`, deterministic markdown diffs in `drift.py`, and debug ingestion/sanitization/grouping/analytics in `backend/app/debug/`.
3. **Groq Inference** powers structured JSON analysis (`openai/gpt-oss-120b` with `qwen/qwen3-32b` fallback, repair retry, and SHA-256 prompt-hash caching in `demo/llm_cache.json`).
4. **Vectorize Hindsight** sits exclusively inside `backend/app/memory/hindsight_client.py` managing `service:{name}` and `postmortem_playbook` via `acreate_bank`, `aretain`, `arecall`, and `areflect`.
5. **SQLite (`runbookdrift.db`)** persists operational metadata, normalized log events, fingerprinted error groups, generated `DebugReport`s, and registered collector projects.

---

## 7. Technology Justification

| Technology | Why Chosen |
| :--- | :--- |
| **Vectorize Hindsight** | Purpose-built agent memory primitives (`retain`, `recall`, `reflect`) across separated episodic (`service:*`) and cross-service (`postmortem_playbook`) banks |
| **Groq** | Low-latency structured JSON inference (`openai/gpt-oss-120b` + `qwen/qwen3-32b` fallback) responsive enough for parallel side-by-side triage comparisons |
| **FastAPI + Pydantic v2** | Async concurrency (`asyncio.gather` for parallel Stateless/Hindsight calls and SSE streams) paired with strict schema validation and automatic OpenAPI docs |
| **Next.js 15 + React 19 + Tailwind v4** | Fast App Router iteration, custom SVG observability charts without heavy library conflicts, and clean token-based light/dark theming |
| **SQLModel / SQLite** | Zero-dependency local persistence for operational metadata, incident grouping, and report auditing during evaluation |

---

## 8. Known Limitations

- **No Remote Cloud Persistence Without `HINDSIGHT_API_KEY`:** If `HINDSIGHT_API_KEY` is unconfigured, recall/retain/reflect use `demo/snapshot_recalls.json` and in-memory session citations, which reset on backend restart.
- **Runbook Management Scope:** Runbook inspection currently renders the bundled `RUNBOOK-CHK-04` document (`demo/seed_data/runbook_checkout.md`) and copies patched markdown from Drift Audit; multi-runbook CRUD/upload management is not yet implemented in the UI.
- **Cached Mode Scope:** `DEMO_MODE=cached` only serves pre-frozen prompts in `demo/llm_cache.json` and returns `422 CacheMissError` for novel un-cached log strings.
- **Single-Process Queue & Rate Limiter:** `DebugInvestigationQueue` (`asyncio.Queue`) and `SlidingWindowRateLimiter` run in single-process memory.
- **Strictly Read-Only Guardrail:** Automatic shell command execution and process wrapping remain disabled by design (`process_wrapping_enabled: false`).

---

## 9. Demo Reference

- **Demonstration Video (YouTube):** [https://youtu.be/b0Gh0dg92rI](https://youtu.be/b0Gh0dg92rI)
- **Full Screen Recording (Google Drive):** [`Screen Recording 2026-12-17 214924.mp4`](https://drive.google.com/file/d/1MSSM9nBc77uQUH9AZIRA-3vO2Dwi6LHF/view?usp=drivesdk) ([Drive Folder](https://drive.google.com/drive/folders/1EYemdEBnw8LYAL45wvo4sAyd73EySuap))
- **Extracted UI Screenshots:** [`docs/assets/screenshots/`](assets/screenshots/README.md)

---

## 10. Contact & Team — Team Hexasquad

1. **L Shri Charan** — Team Leader
2. **Sanjay Krishna**
3. **RUKESH S.G**
4. **SANJAY N**
5. **Pandaram Dillibabu**
6. **Nishant S**

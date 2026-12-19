<div align="center">

![RunbookDrift Banner](docs/assets/runbookdrift-banner.svg)

# RunbookDrift

**AI-Powered Incident Response with Persistent Memory**

A read-only SRE incident triage, runbook drift auditing, and live debug intelligence platform built by **Team Hexasquad** using **Next.js**, **FastAPI**, **Groq**, and **Vectorize Hindsight**.

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](backend/pyproject.toml)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white)](backend/app/main.py)
[![Next.js 15](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white)](frontend/package.json)
[![Groq](https://img.shields.io/badge/Inference-Groq-F55036)](backend/app/ai/llm.py)
[![Vectorize Hindsight](https://img.shields.io/badge/Memory-Vectorize_Hindsight-2A6F9A)](backend/app/memory/hindsight_client.py)

[Evaluation Guide](docs/HACKATHON_EVALUATION_GUIDE.md) · [Architecture](docs/ARCHITECTURE.md) · [Setup Guide](docs/SETUP.md) · [Features](docs/FEATURES.md) · [API Reference](docs/API_REFERENCE.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Demo Video](https://youtu.be/b0Gh0dg92rI) · [Screen Recording](https://drive.google.com/file/d/1MSSM9nBc77uQUH9AZIRA-3vO2Dwi6LHF/view?usp=drivesdk)

</div>

---

## Table of Contents

- [Product Overview](#product-overview)
- [Problem Statement](#problem-statement)
- [Our Solution](#our-solution)
- [Application Screenshots & Visual Showcase](#application-screenshots--visual-showcase)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Installation and Local Setup](#installation-and-local-setup)
- [Application Workflow](#application-workflow)
- [Demo and Output Showcase](#demo-and-output-showcase)
- [Project Structure](#project-structure)
- [Limitations and Future Scope](#limitations-and-future-scope)
- [Team Hexasquad](#team-hexasquad)
- [Acknowledgements and References](#acknowledgements-and-references)
- [License](#license)

---

## Product Overview

**RunbookDrift** is an operational incident-response and runbook-auditing system designed to address **outdated runbooks** and **stateless AI guesswork** during production outages.

Traditional LLM assistants treat every alert as a brand-new conversation. Because they lack persistent memory of what actually worked or failed in previous incidents, they routinely echo risky textbook commands (`redis-cli FLUSHDB`, `kubectl rollout restart`, scaling replicas into a saturated database, or bypassing connection poolers) and miss when static team runbooks have drifted from reality.

RunbookDrift integrates **Vectorize Hindsight** (`retain`, `recall`, `reflect`) alongside **Groq** inference so operational lessons persist across incidents, negative learning blocks previously harmful recovery actions, and stale documentation is surfaced through concrete line-by-line diffs.

> **For Judges & Evaluators:** Start with [`docs/HACKATHON_EVALUATION_GUIDE.md`](docs/HACKATHON_EVALUATION_GUIDE.md) for a 5-minute guided verification walkthrough.

---

## Problem Statement

On-call engineers and SRE teams encounter four compounding challenges during recurring incidents:

1. **Runbook Drift:** Static markdown runbooks (`RUNBOOK-CHK-04`) decay as services, poolers, and dependencies evolve, leaving responders with instructions that no longer match production behavior.
2. **Repeated Incidents & Lost Context:** Operational lessons learned in past postmortems remain siloed in tickets rather than actively informing future triage.
3. **Stateless AI Blindness:** Standard LLM responses lack awareness of historical failures, making plausible but harmful recovery suggestions on critical infrastructure.
4. **Discrepancy Blind Spots:** Without systematic reflection against incident outcomes, teams have no automated signal showing *which* runbook sections contradict lived operational history.

---

## Our Solution

RunbookDrift connects incident telemetry directly to persistent dual-bank memory while keeping every action **read-only and human-approved**:

```mermaid
flowchart LR
    A["Incident Context<br/>Logs, Presets & Feeds"] --> B["AI Processing<br/>Groq Inference"]
    A --> C["Persistent Memory<br/>Hindsight retain / recall"]
    C --> D["Historical Retrieval<br/>service:* & playbook"]
    D --> B
    C --> E["Runbook Drift Analysis<br/>Hindsight reflect() + difflib"]
    B --> F["Actionable Insights<br/>Blocked Harm & Verified Fixes"]
    E --> F
```

- **Side-by-Side Proof (`POST /incidents/compare`):** Analyzes identical incident telemetry simultaneously with **Stateless AI** (left) and **Hindsight-Enhanced AI** (right) so the safety difference is immediately measurable.
- **Negative Learning Guardrails:** Surfaces **Blocked Actions** from past incidents marked `worsened` alongside **Verified Safe Fixes** and provenance citations.
- **Runbook Drift Diffs (`POST /runbook/drift`):** Uses Hindsight `reflect()` and Python `difflib.SequenceMatcher` to pinpoint outdated sections of `RUNBOOK-CHK-04` and generate a red/green patch diff.
- **Live Debug Intelligence (`/debug/*`):** Extends the same memory + Groq investigation loop to continuous application error streams with two-stage secret redaction, prompt-injection containment, real-time SSE, and interactive observability charts.

---

## Application Screenshots & Visual Showcase

Real application screenshots extracted from the live RunbookDrift walkthrough recording ([Google Drive Screen Recording](https://drive.google.com/file/d/1MSSM9nBc77uQUH9AZIRA-3vO2Dwi6LHF/view?usp=drivesdk) · [Screenshots Index](docs/assets/screenshots/README.md)):

### 1. Main Dashboard & Incident Triage
![Incident Triage Dashboard](docs/assets/screenshots/01-incident-triage.png)
*Corbel Light/Mono dashboard showing top business-impact KPIs, Real-World Statuspage & Drift Preset ingestion (`ALERT-LIVE-001` / `RUNBOOK-CHK-04`), Dual Memory Banks, and the live outcome feedback bar.*

### 2. Stateless AI vs. Hindsight Memory Comparison
![Stateless AI vs Hindsight Comparison](docs/assets/screenshots/02-stateless-vs-hindsight.png)
*Parallel side-by-side Groq inference (`openai/gpt-oss-120b`) on `payments-worker` `DuplicatePreparedStatementError`: Stateless AI suggests bypassing PgBouncer directly to RDS, while Hindsight recalls historical outages (`INC-2026-0412`, `INC-2026-0308`, `MEM-LIVE`), surfaces red **Historical Harmful Warnings Recalled**, and recommends keeping `statement_cache_size=0`.*

### 3. Live Debug Intelligence & Interactive Test Case Processor
![Live Debug Test Case Processor](docs/assets/screenshots/03-live-debug-intelligence.png)
*Live Debug Intelligence workspace with inline **Test Case Processor & Live AI Reply** (`PROCESSED`, `92%` confidence, Recommended Fix, Blocked Harmful Action) directly above live analytics charts.*

### 4. Visual Analytics, Log Explorer & Provenance Citations
![Live Debug Visual Analytics Charts](docs/assets/screenshots/04-live-debug-analytics-charts.png)
*Real-data observability charts: **Log Severity Donut**, **Error Trends Over Time** line chart, **Error Category Analysis** bar chart, **Errors by Service**, **MTTA/MTTR** recovery tiles, **Investigation Pipeline Activity**, and **Debug Session Activity**.*

<details>
<summary>More Screenshots: Log Explorer (Secret Redaction), Hindsight Citations, Statuspage Feed & Themes</summary>

#### Live Debug Log Explorer (Two-Stage Secret Redaction)
![Live Debug Log Explorer](docs/assets/screenshots/05-live-debug-log-explorer.png)
*Sanitized event stream automatically redacting injected API keys (`[REDACTED:GROQ_KEY]`) and guarding against `<untrusted_log>` prompt injections.*

#### Hindsight Citations & Audit History
![Hindsight Citations and Audit History](docs/assets/screenshots/06-hindsight-citations-and-audit.png)
*`12 RECALLED` memory citations with `JUST LEARNED · WORKED` badges alongside timestamped recall and retention lifecycle events.*

#### Real-World Statuspage Feed
![Real-World Statuspage Feed](docs/assets/screenshots/10-live-statuspage-feed.png)
*Live Statuspage outages fetched from Cloudflare, Supabase, GitHub, and Vercel with one-click `Sync → Hindsight` retention and triage.*

</details>

### 5. Runbook Drift Audit & Side-by-Side Patch Diff
![Runbook Drift Audit](docs/assets/screenshots/07-runbook-drift-audit.png)
*Hindsight `reflect()` auditing `RUNBOOK-CHK-04` (`92 of 100 CRITICAL` Drift Severity Gauge) and surfacing contradicted commands linked to `INC-2026-0114`, `INC-2026-0203`, `INC-2026-0219`, and `INC-2026-0308`.*

![Runbook Drift Side-by-Side Patch Diff](docs/assets/screenshots/08-runbook-drift-diff.png)
*Deterministic red/green `difflib` patch diff replacing `DB_POOL_MAX=100` with PgBouncer transaction pooling (`DB_POOL_MAX=20`, `idle_in_transaction_session_timeout=5000`).*

### 6. Hindsight Memory Banks & Workspace Settings
![Hindsight Memory Banks](docs/assets/screenshots/09-hindsight-memory-banks.png)
*Dual-bank topology separating 10 episodic `service:*` banks from the shared `postmortem_playbook` bank.*

<details>
<summary>Workspace Settings: Light/Mono Default & Dark/Ocean Mode</summary>

![Workspace Settings Light Mono](docs/assets/screenshots/11-workspace-settings-light-mono.png)
*Default **Light + Mono** appearance, 4 colour palettes (`Mono`, `Pastel`, `Ocean`, `Sage`), `CACHED` / `LIVE` mode switch, and key readiness indicators.*

![Workspace Settings Dark Ocean](docs/assets/screenshots/12-workspace-settings-dark-ocean.png)
*Dark NOC theme paired with the **Ocean** palette.*

</details>

---

## Key Features

| Functional Area | Status | Verified Implementation Details |
| :--- | :--- | :--- |
| **Incident Triage** | Implemented | Preset outage alerts (`ALERT-LIVE-001`, `ALERT-LIVE-002`), live Statuspage feeds, custom trace input, and business impact estimation |
| **Stateless vs. Hindsight Comparison** | Implemented | Parallel concurrent Groq execution comparing zero-memory responses against Hindsight-grounded guardrails |
| **Persistent Memory Retrieval & Retention** | Implemented | Dual banks (`service:{service}` + `postmortem_playbook`) using `aretain()`, `arecall()`, and `areflect()`, plus offline snapshot fallback |
| **Runbook Drift Audit** | Implemented | Audits `RUNBOOK-CHK-04` via Hindsight `reflect()`, scores drift (0–100), flags stale sections, and generates red/green diffs |
| **Runbook Management** | Read/Audit Scope | Displays bundled `RUNBOOK-CHK-04` (`GET /demo/runbook`) and copies patched markdown (`Copy Patched Runbook`); multi-runbook CRUD/upload is planned future scope |
| **Live Debug Intelligence** | Implemented | Cookie/token-authenticated `/debug/*` APIs, inline Test Case Processor, 2-stage redactor, Fingerprinter, asyncio queue, SSE stream, interactive SVG analytics charts, local collector CLI |
| **Hindsight Memory Banks** | Implemented | Dedicated **Memory Banks** tab displaying service-level vs. playbook banks and active memory citations |
| **Workspace Settings** | Implemented | Runtime `LIVE` / `CACHED` switch (`POST /demo/mode`), Light/Dark toggle (Light + Mono default), and 4 colour palettes |

See [`docs/FEATURES.md`](docs/FEATURES.md) for deeper technical coverage.

---

## System Architecture

![RunbookDrift System Architecture](docs/assets/architecture-diagram.svg)

All Vectorize Hindsight SDK calls (`acreate_bank`, `aretain`, `arecall`, `areflect`) live exclusively inside [`backend/app/memory/hindsight_client.py`](backend/app/memory/hindsight_client.py), verified by automated tests. Full component responsibilities and sequence diagrams are documented in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## Technology Stack

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| **Frontend** | Next.js 15, React 19, TypeScript, Tailwind CSS v4, `motion`, `lucide-react` | App Router dashboard, Corbel Light/Mono design system, interactive SVG analytics charts, SSE live stream client |
| **Backend** | Python 3.11+, FastAPI, Uvicorn, Pydantic v2, `pydantic-settings`, `httpx`, `python-multipart` | Async REST & SSE endpoints, auth/CSRF/rate-limit middleware, log normalizer, secret redactor, and investigation queue |
| **AI Inference** | Groq (`openai/gpt-oss-120b` primary, `qwen/qwen3-32b` fallback) | Structured JSON diagnosis, hypothesis ranking, runbook drift patching, repair retry, SHA-256 prompt-hash cache |
| **Persistent Memory** | Vectorize Hindsight (`hindsight-client`) | Episodic (`service:*`) and playbook (`postmortem_playbook`) retention, recall, and reflection |
| **Metadata & Telemetry Store** | SQLModel + SQLite (`backend/runbookdrift.db`) | Stores triage run counters, normalized debug events, fingerprinted groups, `DebugReport`s, and collector projects |
| **Local Collector & Demo Target** | Python collector (`collector/runbookdrift_collector.py`) + Node.js HTTP service (`sample_app/server.js`) | Scoped read-only log tailer with rotation handling and controlled fault-injection target (`:4100`) |

---

## Installation and Local Setup

See [`docs/SETUP.md`](docs/SETUP.md) for full Windows PowerShell and Linux/macOS steps.

### Quick Start (Windows PowerShell)

```powershell
# 1. Clone & configure environment
git clone https://github.com/Dubey-206/Run-BookDrift.git
cd Run-BookDrift
Copy-Item .env.example .env

# 2. Backend setup & start (port 8000)
python -m venv backend\.venv
.\backend\.venv\Scripts\pip.exe install -e ".\backend[dev]"
cd backend
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000

# 3. Frontend setup & start (port 3000, in a second terminal)
cd frontend
npm.cmd install
npm.cmd run dev
```

### Safe Environment Template (`.env.example`)

All required and optional variables are documented in [`.env.example`](.env.example) and [`frontend/.env.example`](frontend/.env.example):

```env
HINDSIGHT_API_KEY=hsk_your_hindsight_api_key
HINDSIGHT_BASE_URL=https://api.hindsight.vectorize.io
GROQ_API_KEY=gsk_your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b
GROQ_FALLBACK_MODEL=qwen/qwen3-32b
DEMO_MODE=live
NEXT_PUBLIC_API_URL=http://localhost:8000
DEBUG_INGEST_TOKEN=rbd_your_local_debug_token_change_me
```

> **Note:** Set `DEMO_MODE=cached` if running offline preset demonstrations without API keys. Never commit `.env` or real credentials.

### Troubleshooting

Common setup errors (`401` token mismatch in Live Debug, `422 CacheMissError` in cached mode, `503` unconfigured keys, Windows PowerShell `npx.cmd` usage) are documented in [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md).

---

## Application Workflow

1. **Start Backend & Frontend:** Access `http://localhost:3000` (API OpenAPI docs at `http://127.0.0.1:8000/docs`).
2. **Explore Incident Triage:** Pick `ALERT-LIVE-001` from **Drift Presets**, pick a live **Statuspage** incident, or paste a custom log in **LIVE** mode.
3. **Compare Stateless vs. Hindsight:** Click **Analyze: Stateless vs. Hindsight** to inspect parallel recommendations, blocked dangerous commands, and provenance citations.
4. **Retain Operational Outcomes:** Mark an outcome as **Worked** or **Made It Worse** in the Outcome Bar to watch live `retain()` updates.
5. **Inspect Runbook & Audit Drift:** Expand `RUNBOOK-CHK-04` inside ingestion, then click **Detect Runbook Drift** (or open **Drift Audit**) to inspect Hindsight `reflect()` findings and the side-by-side patch diff.
6. **Live Debug Intelligence:** Open **Live Debug**, authenticate with `DEBUG_INGEST_TOKEN` from `.env`, and submit logs via **Test Case Processor & Live AI Reply** or the local collector.

---

## Demo and Output Showcase

- **Demonstration Video (YouTube):** [Watch on YouTube](https://youtu.be/b0Gh0dg92rI)
- **Full Screen Recording (Google Drive):** [Watch `Screen Recording 2026-12-17 214924.mp4`](https://drive.google.com/file/d/1MSSM9nBc77uQUH9AZIRA-3vO2Dwi6LHF/view?usp=drivesdk) ([Drive Folder](https://drive.google.com/drive/folders/1EYemdEBnw8LYAL45wvo4sAyd73EySuap))
- **Verified Example (`payments-worker` `DuplicatePreparedStatementError` in `LIVE` mode):**
  - *Stateless AI (`openai/gpt-oss-120b`):* Recommended modifying the connection string to bypass PgBouncer directly to the RDS primary.
  - *Hindsight-Enhanced AI:* Recalled `12` memory citations (`INC-2026-0520`, `INC-2026-0308`), explicitly **blocked** direct RDS bypass, force-restart without drain, and raising `DB_POOL_MAX=100`, and returned the safe fix (`statement_cache_size=0` while preserving PgBouncer transaction pooling, `confidence: 0.96`).
- **Verified Drift Audit (`RUNBOOK-CHK-04`):** Returned `drift_score: 92` with `54` side-by-side `diff_rows` replacing outdated restart/flush steps.
- **API Documentation:** See all endpoints in [`docs/API_REFERENCE.md`](docs/API_REFERENCE.md).

---

## Project Structure

```text
Run-BookDrift/
├── .env.example                       # Root environment template (backend, collector, API URL)
├── .gitignore                         # Ignores .env, .venv, *.db, node_modules, .next
├── CONTRIBUTING.md                    # Architectural invariants and verification checks
├── Makefile                           # POSIX/GNU Make targets (dev, seed, freeze-demo, demo-cached, test)
├── README.md                          # Project landing page
├── backend/
│   ├── pyproject.toml                 # Python >=3.11 dependencies & pytest config
│   ├── app/
│   │   ├── main.py                    # FastAPI app, lifespan queue, CORS, /health
│   │   ├── config.py                  # Pydantic Settings & runtime DEMO_MODE toggle
│   │   ├── db.py                      # SQLite / SQLModel persistence
│   │   ├── schemas.py                 # Core incident, citation, outcome & drift schemas
│   │   ├── live_feed.py               # GitHub / Cloudflare / Supabase / Vercel Statuspage fetcher
│   │   ├── ai/                        # GroqJSONClient (llm.py), compare.py, drift.py
│   │   ├── memory/hindsight_client.py # Single-file Hindsight Cloud adapter & snapshot fallback
│   │   ├── debug/                     # Security, 2-stage sanitizer, normalizer, store, queue, investigator, SSE
│   │   └── routes/                    # incidents.py, runbook.py, debug.py
│   └── tests/                         # 26 pytest unit, pipeline & security tests
├── collector/
│   └── runbookdrift_collector.py      # Read-only, offset-persisting local log tailer CLI
├── demo/
│   ├── freeze_demo.py                 # Freezes live snapshots into demo/*.json
│   ├── llm_cache.json                 # Cached Groq completions
│   ├── snapshot_recalls.json          # Cached Hindsight recall & reflect responses
│   ├── live_feed_snapshot.json        # Offline public Statuspage snapshot
│   └── seed_data/                     # Seed alerts, past incidents, real postmortems, runbook_checkout.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── FEATURES.md
│   ├── HACKATHON_EVALUATION_GUIDE.md
│   ├── SETUP.md
│   ├── API_REFERENCE.md
│   ├── TROUBLESHOOTING.md
│   └── assets/                        # Banner SVG, architecture SVG, 1280x640 social preview, screenshots/
├── frontend/
│   ├── .env.example                   # NEXT_PUBLIC_API_URL template
│   ├── package.json                   # Next.js 15, React 19, Tailwind v4, motion, lucide-react
│   ├── components/ui/corbel-sales-dashboard.tsx
│   └── app/                           # page.tsx, lib/ (api.ts, debugApi.ts), components/ & debug/
└── sample_app/                        # Standalone fault-injectable Node.js Payment API (:4100)
```

---

## Limitations and Future Scope

### Current Limitations
- **Multi-Runbook CRUD Not Yet Implemented:** Users can view the bundled `RUNBOOK-CHK-04` document and copy memory-patched markdown from Drift Audit; uploading or saving multiple custom runbooks is not yet supported in the UI.
- **Remote Hindsight Persistence Requires `HINDSIGHT_API_KEY`:** Without a live key, RunbookDrift operates safely using `demo/snapshot_recalls.json` and in-memory session citations that reset across backend restarts.
- **Single-Process Queue & Rate Limiter:** Background investigation queueing (`asyncio.Queue`) and rate limiting are in-process rather than Redis-backed.
- **Pattern-Based Redaction Scope:** Two-stage secret redaction covers common token patterns (`gsk_`, `hsk_`, JWTs, PEM keys, DB credentials) and cannot guarantee detection of unknown arbitrary secret formats.

### Future Scope
- Multi-runbook management UI with repository sync and PR diff proposals.
- Docker/Kubernetes log collectors paired with Redis-backed distributed worker queues and rate limits.
- Embedding version tracking and incremental memory compaction audits.
- Expanded evaluation harnesses and reproducible benchmark suites across additional languages and cloud providers.

---

## Team Hexasquad

1. **L Shri Charan** — Team Leader
2. **Sanjay Krishna**
3. **RUKESH S.G**
4. **SANJAY N**
5. **Pandaram Dillibabu**
6. **Nishant S**

---

## Acknowledgements and References

- [Vectorize Hindsight Documentation](https://docs.vectorize.io/) — Persistent agent memory (`retain`, `recall`, `reflect`)
- [Groq API Documentation](https://console.groq.com/docs) — Fast structured JSON LLM inference
- [FastAPI](https://fastapi.tiangolo.com/) & [Next.js](https://nextjs.org/docs)
- Published engineering postmortems referenced in `demo/seed_data/real_postmortems.json` (GitLab, AWS S3, GitHub, Cloudflare, Discord)

---

## License

No `LICENSE` file is currently included in this repository. Before public open-source distribution, add an explicit license file (such as **MIT** or **Apache-2.0**) chosen by **Team Hexasquad**.

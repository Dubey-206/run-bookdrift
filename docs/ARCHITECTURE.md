# Architecture Overview

![RunbookDrift System Architecture](assets/architecture-diagram.svg)

RunbookDrift combines a **Next.js App Router** frontend, a **Python FastAPI** backend, **Groq** structured JSON LLM inference, **Vectorize Hindsight** persistent dual-bank memory, and **SQLite / SQLModel** operational persistence to deliver read-only SRE incident triage, runbook drift auditing, and live debug intelligence.

---

## High-Level System Architecture

```mermaid
flowchart TB
    subgraph Client["Frontend & External Sources"]
        UI["Next.js 15 + React 19 + Tailwind CSS<br/>Corbel UI (Light/Mono Default + Theme Switcher)"]
        Sample["Standalone Sample App<br/>(sample_app/server.js :4100)"]
        Collector["Local Read-Only Collector<br/>(collector/runbookdrift_collector.py)"]
        Feeds["Public Statuspage APIs<br/>(GitHub, Cloudflare, Supabase, Vercel)"]
    end

    subgraph API["FastAPI Backend (:8000)"]
        RoutesInc["Incident & Feed Routes<br/>(/incidents/*, /live-feed/*)"]
        RoutesRB["Runbook & Mode Routes<br/>(/demo/*, /runbook/drift)"]
        RoutesDbg["Authenticated Debug Routes<br/>(/debug/* + Cookie/Header Auth + CSRF)"]
        Sanitizer["Two-Stage Secret Redactor &<br/>&lt;untrusted_log&gt; Containment"]
        Normalizer["Normalizer, Fingerprinter &<br/>Error Category Classifier"]
        Queue["Bounded Asyncio Queue<br/>(Cooldown, Deduplication & Retries)"]
        SSE["SSE Broadcaster<br/>(/debug/stream)"]
    end

    subgraph Engines["AI, Memory & Storage"]
        Groq["GroqJSONClient<br/>(Primary: openai/gpt-oss-120b<br/>Fallback: qwen/qwen3-32b)"]
        Hindsight["HindsightMemoryAdapter<br/>(backend/app/memory/hindsight_client.py)"]
        Cloud["Vectorize Hindsight Cloud<br/>(service:{name} + postmortem_playbook)"]
        Snapshots["Offline Cache & Snapshots<br/>(demo/llm_cache.json,<br/>snapshot_recalls.json,<br/>live_feed_snapshot.json)"]
        SQLite[("SQLite / SQLModel<br/>(runbookdrift.db)")]
    end

    UI <-->|"REST + Cookie Session"| RoutesInc
    UI <-->|"REST"| RoutesRB
    UI <-->|"Fetch SSE + HttpOnly Cookie"| SSE
    UI <-->|"REST + HttpOnly Cookie"| RoutesDbg

    Sample -->|"Writes logs/app.log"| Collector
    Collector -->|"X-Debug-Token POST /debug/ingest"| RoutesDbg
    Feeds -->|"httpx async fetch"| RoutesInc

    RoutesDbg --> Sanitizer --> Normalizer --> SQLite
    Normalizer --> Queue --> Groq
    Queue --> Hindsight
    Normalizer --> SSE

    RoutesInc --> Groq
    RoutesInc --> Hindsight
    RoutesInc --> SQLite
    RoutesRB --> Groq
    RoutesRB --> Hindsight
    RoutesRB --> SQLite

    Hindsight <-->|"acreate_bank, aretain,<br/>arecall, areflect"| Cloud
    Hindsight -.->|"DEMO_MODE=cached or<br/>unconfigured fallback"| Snapshots
    Groq -.->|"DEMO_MODE=cached lookup"| Snapshots
```

---

## Core Architectural Boundaries

### 1. Frontend Workspace (`frontend/`)
- **Entry & Shell (`frontend/app/page.tsx` & `frontend/components/ui/corbel-sales-dashboard.tsx`):**
  - Renders the six top-level sections: **Incident Triage**, **Live Debug**, **Live Statuspage**, **Drift Audit**, **Memory Banks**, and **Workspace Settings**.
  - Defaults to `theme="light"` and `palette="mono"` with live ViewTransition toggles for `Dark`, `Pastel`, `Ocean`, and `Sage`.
- **Core Triage & Drift Components (`frontend/app/components/`):**
  - `AlertInput.tsx`, `CompareView.tsx`, `MemoryPanel.tsx`, `OutcomeBar.tsx`, and `DriftModal.tsx`.
- **Live Debug Intelligence (`frontend/app/components/debug/` & `frontend/app/lib/debugApi.ts`):**
  - `DebugWorkspace.tsx`: Cookie-authenticated workspace coordinator, 6 KPI cards, SSE reconnect client, and sub-views (`Overview`, `Investigation`, `Log Explorer`, `Memory Intel`, `Collector Health`).
  - `TestCaseRunner.tsx`: Side-by-side manual test-case processor posting to `/debug/ingest` + `/debug/groups/{group_id}/investigate` and rendering processed hypotheses and Hindsight citations inline.
  - `DebugCharts.tsx`: Interactive SVG donut chart (`Level` / `Severity` click-to-filter), multi-series error trends line chart, clickable horizontal error category bar chart, recurring pattern bars, outcomes/MTTA/MTTR, and latency percentiles.
  - `LogExplorer.tsx`, `InvestigationPanel.tsx`, `DebugMemoryView.tsx`, `DebugReportSheet.tsx`, `DebugSessionActivity.tsx`, `LocalCollectorModal.tsx`.

### 2. Backend API & Core Triage Engine (`backend/app/`)
- **Application Lifecycle (`backend/app/main.py`):**
  - Initializes SQLite tables (`init_db()`), starts/stops the `debug_investigation_queue` background asyncio worker, manages CORS for `localhost` / `127.0.0.1`, and closes shared `httpx` / Groq / Hindsight clients cleanly.
- **Parallel Incident Analysis (`backend/app/ai/compare.py`):**
  - Executes two concurrent LLM evaluations via `GroqJSONClient`:
    1. **Stateless AI:** Receives only the raw incident log and service metadata (`StatelessLLMOutput`).
    2. **Hindsight-Enhanced AI:** Receives the identical incident log **plus** retrieved memories from `service:{service_name}` and `postmortem_playbook` (`HindsightLLMOutput`: blocked actions, verified fix, warnings).
- **Runbook Drift Detection (`backend/app/ai/drift.py`):**
  - Runs `hindsight_memory.reflect_runbook_drift()` on static `RUNBOOK-CHK-04` (`demo/seed_data/runbook_checkout.md`), prompts Groq to identify contradicted guidance and produce a safer patched markdown document, and builds line-by-line red/green `diff_rows` deterministically with Python `difflib.SequenceMatcher`.
- **Groq Resilient JSON Client (`backend/app/ai/llm.py`):**
  - Uses `AsyncGroq` with primary model `openai/gpt-oss-120b` and automatic step-down to `qwen/qwen3-32b` on rate limits or availability errors.
  - Strips `<think>...</think>` reasoning blocks and markdown code fences, retries JSON validation once with schema repair instructions, and uses SHA-256 prompt hashing (`compute_prompt_hash`) for deterministic `DEMO_MODE=cached` lookups.

### 3. Single-File Hindsight SDK Isolation (`backend/app/memory/hindsight_client.py`)
- Enforced by an automated test (`test_hindsight_sdk_isolated_to_single_file`): **all** `hindsight_client` imports and calls live exclusively inside `HindsightMemoryAdapter`.
- **Dual Bank Design:**
  - `service:{service}` — Episodic memory scoped per microservice (blocked commands, past failure symptoms, successful fixes, recovery durations).
  - `postmortem_playbook` — Cross-service operational guardrails retained from verified incident resolutions and public Statuspage postmortems.
- **Memory Verbs:**
  - `aretain()` — Stores historical seed incidents, live Statuspage incidents, and operator-verified outcomes.
  - `arecall()` — Queries both banks in parallel during comparison and debug investigation, deduplicating and merging with in-memory session citations (`just_learned: true`).
  - `areflect()` — Synthesizes contradicted guidance for runbook drift auditing (`include_facts=True`).
- **Fallback Safety:** When `DEMO_MODE=cached` **or** `HINDSIGHT_API_KEY` is not yet configured in live mode, recall/retain/reflect transparently use `demo/snapshot_recalls.json` and session memory instead of failing Groq inference; `seed_incidents()` and `capture_snapshots_for_freeze()` remain fail-closed when keys are absent.

### 4. Live Debug Intelligence Pipeline (`backend/app/debug/` & `collector/`)
```mermaid
sequenceDiagram
    participant App as App / Collector
    participant API as FastAPI /debug/ingest
    participant Guard as Sanitizer & Normalizer
    participant DB as SQLite Store
    participant Q as Asyncio Queue
    participant Groq as Groq + Hindsight
    participant UI as Next.js SSE UI

    App->>API: POST sanitized/raw log (Header token or HttpOnly cookie)
    API->>Guard: Size check + 2-stage regex/key redaction + prompt-injection tagging
    Guard->>DB: Normalize timestamp/stack/category + fingerprint & group
    DB-->>SSE: Publish event_ingested & group_updated
    SSE-->>UI: Live dashboard & chart refresh
    API->>Q: Enqueue group if new or pattern_changed (respecting cooldown)
    Q->>Groq: Recall service + playbook banks & analyze with <untrusted_log> fencing
    Groq->>DB: Persist structured DebugReport (facts vs hypotheses)
    DB-->>UI: Report ready -> Human review -> Verify outcome -> retain()
```

- **Security Controls (`backend/app/debug/security.py`, `sanitizer.py`, `collector_guard.py`):**
  - Every `/debug/*` route enforces either `X-Debug-Token` / `Authorization: Bearer` header auth or an HMAC-SHA256 signed `HttpOnly`, `SameSite=Lax` cookie (`rbd_debug_session`), rejecting URL query tokens (`400`) and enforcing Origin + `X-Requested-With: RunbookDrift` CSRF checks on cookie-authenticated mutations.
  - Sliding-window in-memory rate limiting (`60 req / 60s` default per IP & scope).
  - Read-only collector guards enforce relative log path boundaries inside `--project-dir`, reject `..` traversal, symlinks, Windows reparse points/junctions, sensitive filenames (`.env`, `.pem`, `.key`, `.sqlite`, etc.), and keep process wrapping permanently disabled.
- **Persistence Boundary (`backend/app/db.py`):**
  - SQLite (`backend/runbookdrift.db`) stores operational triage metadata, normalized debug events, error groups, investigation reports, timeline audit events, and registered collector projects—never replacing Hindsight's semantic memory banks.

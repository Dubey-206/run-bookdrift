# API Reference

**Base URL (Local Development):** `http://127.0.0.1:8000` (or `http://localhost:8000`)  
**Interactive OpenAPI Docs:** `http://127.0.0.1:8000/docs`

---

## Health & Runtime Endpoints

### `GET /health`
Returns server liveness.
- **Response `200`:** `{"status": "ok"}`

### `GET /demo/status`
Returns active mode, credential readiness flags (`groq_configured`, `hindsight_configured` — boolean only, never raw keys), configured Groq models, memory bank names, cache readiness, and run counters.

### `POST /demo/mode`
Switches runtime mode between `live` and `cached`.
- **Body:** `{"mode": "live" | "cached"}`

### `GET /demo/alerts`
Returns preset incident alerts (`ALERT-LIVE-001`, `ALERT-LIVE-002`) from `demo/seed_data/demo_alerts.json`.

### `GET /demo/runbook`
Returns the static runbook document (`RUNBOOK-CHK-04`) from `demo/seed_data/runbook_checkout.md`.

---

## Core SRE Incident & Runbook Drift Endpoints

### `GET /live-feed/incidents`
Fetches live public Statuspage incidents from GitHub, Cloudflare, Supabase, and Vercel (falls back to `demo/live_feed_snapshot.json` when offline).
- **Query Params:**
  - `provider` (default `"all"`)
  - `limit` (int, `1..40`, default `12`)

### `POST /live-feed/ingest`
Retains selected Statuspage incidents into Hindsight memory banks (`service:{service}` + `postmortem_playbook`).
- **Body:** `LiveFeedIngestRequest` (`incidents: list[LiveFeedIncident]`)

### `POST /incidents/compare`
Runs **Stateless AI** vs. **Hindsight-Enhanced AI** analysis in parallel using Groq (`openai/gpt-oss-120b` primary, `qwen/qwen3-32b` fallback).
- **Body:**
  ```json
  {
    "service": "payments-worker",
    "alert_id": null,
    "runbook_id": "RUNBOOK-PAY-02",
    "log_text": "2026-12-17T12:00:00Z ERROR [payments-worker] DuplicatePreparedStatementError..."
  }
  ```
- **Errors:** `422` (`CacheMissError`) if `DEMO_MODE=cached` and the prompt hash is not pre-cached; `503` if `GROQ_API_KEY` is missing in `live` mode.

### `POST /incidents/outcome`
Records whether an applied mitigation `worked` or `worsened` an incident, updates SQLite metadata, retains the lesson via Hindsight `aretain()`, and returns merged `new_citations` and `memory_citations`.
- **Body (`OutcomeRequest`):**
  - `service` (string, required)
  - `action_taken` (string, min length 3, required)
  - `outcome` (`"worked" | "worsened"`, required)
  - `run_id`, `alert_id`, `resolution_minutes` (`1..600`), `notes` (optional)

### `POST /runbook/drift`
Audits a static runbook against Hindsight `reflect()` and returns `drift_score`, `drift_severity`, `stale_sections`, `patched_markdown`, `diff_rows`, and `citations`.
- **Body (`DriftRequest`, optional):** `{"service": "checkout-api", "runbook_id": "RUNBOOK-CHK-04"}`

---

## Live Debug Intelligence Endpoints (`/debug/*`)

> **Authentication Required:** Every `/debug/*` endpoint requires either:
> - `X-Debug-Token: <DEBUG_INGEST_TOKEN>` or `Authorization: Bearer <DEBUG_INGEST_TOKEN>` header, **or**
> - Signed `HttpOnly`, `SameSite=Lax` cookie `rbd_debug_session` minted via `POST /debug/auth/session` (cookie mutations require `Origin` / `Referer` from localhost and JSON/multipart or `X-Requested-With: RunbookDrift`).
> - Passing tokens in URL query parameters (`?token=`, `?api_key=`, `?debug_token=`, etc.) is rejected with **`400`**.

### Authentication & Security

- **`POST /debug/auth/session`** — Exchanges a valid header token (`X-Debug-Token` or Bearer) for the `HttpOnly` session cookie. Returns `authenticated`, `auth_method`, `token_fingerprint`, `expires_in_seconds`.
- **`POST /debug/auth/logout`** — Revokes the current session `jti` server-side and deletes the cookie.
- **`GET /debug/security/status`** — Returns `authenticated`, `auth_method`, `token_fingerprint`, `query_token_rejected`, `two_stage_redaction_enabled`, `process_wrapping_enabled` (`false`), `read_only_default` (`true`), size limits, and rate-limit configuration.

### Ingestion & Uploads

- **`POST /debug/ingest`** — Accepts either a single `DebugIngestEvent` or `{"events": [...]}` batch (`<= DEBUG_MAX_BATCH_SIZE`), validates payload bounds (`413` if exceeded), performs two-stage secret redaction, normalizes timestamps/stack traces/fingerprints, groups incidents, broadcasts SSE updates, and queues auto-investigation when eligible.
- **`POST /debug/upload`** — Accepts `multipart/form-data` (`file`, `mode`, `application`, `service`, `environment`), blocks sensitive file extensions/names (`.env`, `.pem`, `.key`, `.py`, `.sh`, etc.), splits multi-line Python/Node tracebacks, and ingests events safely.

### Real-Time Stream, Queries & Analytics

- **`GET /debug/stream`** — Authenticated Server-Sent Events (`text/event-stream`) emitting `event_ingested`, `group_updated`, `investigation_queued`, `investigation_completed`, `investigation_failed`, `outcome_retained`, `collector_heartbeat`, `project_updated`, `project_removed`.
- **`GET /debug/events`** — Bounded query (`offset`, `limit` 1..500) supporting `mode`, `service`, `environment`, `severity`, `log_level`, `category`, `group_id`, `time_range` (`15m`, `1h`, `6h`, `24h`, `7d`, `all`), `since`, `until`, `q`, `sort_by` (`occurred_at | severity`), `sort_dir`.
- **`GET /debug/groups`** — Lists fingerprinted `DebugErrorGroup` records supporting `mode`, `service`, `environment`, `severity`, `category`, `status` (`active | investigating | resolved`), `time_range`, `q`, `sort_by` (`last_seen | occurrence_count | severity`), `offset`, `limit` (1..200).
- **`GET /debug/groups/{group_id}`** — Returns `{group, events, timeline, latest_report}`.
- **`GET /debug/analytics`** — Computes real SQLite-backed `kpis` (including `warning_events`), `volume_timeline`, `trend_timeline`, `severity_breakdown`, `level_breakdown`, `category_breakdown`, `service_breakdown`, `recurring_patterns`, `resolution_history`, `investigation_activity`, `latency_percentiles`, `new_vs_recurring`, `outcome_breakdown`, `mtta_minutes`, and `mttr_minutes`.

### Investigation, Reports & Resolution Lifecycle

- **`POST /debug/groups/{group_id}/investigate`** — Runs Groq + Hindsight root-cause investigation (`force`, optional `code_context`), separating `confirmed_facts` from AI `hypotheses`.
- **`POST /debug/groups/{group_id}/compare`** — Compares Stateless vs. Hindsight-grounded investigation for a specific error group.
- **`POST /debug/groups/{group_id}/action`** — Applies an explicit operator lifecycle transition: `accept_recommendation`, `reject_recommendation`, `mark_fix_applied`, `record_verification`, or `reopen`.
- **`POST /debug/groups/{group_id}/outcome`** — Records operator-verified `worked` or `worsened` outcome, updates group resolution status, and retains the operational lesson when verified.
- **`GET /debug/reports/{report_id}/export`** — Exports the `DebugReport` as `format=md` or `format=json` attachment.

### Collector & Project Management

- **`GET /debug/projects`** — Lists explicitly registered applications/projects.
- **`POST /debug/projects`** — Registers a project with validated relative log path (`allowed_log_relpath`; rejects `..` traversal or drive/root paths).
- **`PATCH /debug/projects/{project_id}`** — Enables/pauses monitoring or updates environment.
- **`DELETE /debug/projects/{project_id}`** — Unregisters a project.
- **`POST /debug/collector/heartbeat`** — Records collector liveness status (`online | degraded | offline`), `last_collected_at`, and `last_error`.

# Verified Features & Capabilities

All features documented below are implemented directly in the RunbookDrift codebase.

---

## 1. Incident Triage & Memory Impact Comparison
- **Side-by-Side Parallel Execution (`POST /incidents/compare`):** Sends identical alert logs and service metadata simultaneously to a **Stateless LLM** (zero memory context) and a **Hindsight-Enhanced AI** agent (grounded with recalled `service:{name}` and `postmortem_playbook` memories).
- **Business Impact Estimation (`infer_service_and_impact`):** Maps affected services to estimated revenue at risk per minute, affected customers per minute, SLA tier, and blast radius.
- **Negative Learning Guardrails (`blocked_actions`):** Surfaces previously harmful commands (`redis-cli FLUSHDB`, `kubectl rollout restart`, `--replicas=18`, `DB_POOL_MAX=100`, PgBouncer bypass, unsafe WAN MySQL failovers) with historical incident IDs, dates, and severity.
- **Verified Recovery Procedures (`verified_fix`):** Extracts concrete safe remediation steps, copyable CLI commands, recovery time estimates, and safety rationales from historical fixes.

## 2. Live Learning & Dual-Bank Hindsight Memory
- **Dual Bank Separation (`backend/app/memory/hindsight_client.py`):**
  - `service:{service}` — Service-specific episodic memory.
  - `postmortem_playbook` — Cross-service engineering anti-patterns and postmortem playbooks.
- **Operator Feedback Loop (`POST /incidents/outcome`):** Operators mark a mitigation as **Worked** (with resolution duration) or **Made It Worse**, retaining new memories via `aretain()` and immediately highlighting `JUST LEARNED` entries in **Memory Citations**.
- **Single-File SDK Isolation:** Verified via unit tests (`test_hindsight_sdk_isolated_to_single_file`) so `hindsight_client` is imported nowhere outside `backend/app/memory/hindsight_client.py`.

## 3. Runbook Inspection & Runbook Drift Audit (`GET /demo/runbook`, `POST /runbook/drift`)
- **Static Runbook Viewer (`GET /demo/runbook`):** Displays the bundled static runbook document (`RUNBOOK-CHK-04` from `demo/seed_data/runbook_checkout.md`) in an expandable reference drawer inside Incident Triage (`AlertInput.tsx`). Multi-runbook CRUD/upload management is not currently implemented in the UI and remains planned future scope.
- **Drift Audit (`POST /runbook/drift`):** Audits `RUNBOOK-CHK-04` against Hindsight `areflect()`, calculates `drift_score` (0–100) and `drift_severity` (`critical`, `high`, `moderate`, `aligned`), explains contradicted `stale_sections`, builds line-by-line red/green `diff_rows` via Python `difflib.SequenceMatcher`, and lets operators copy the updated markdown via **Copy Patched Runbook**.

## 4. Real-World Statuspage Feeds & Published Postmortems
- **Live Statuspage Aggregation (`backend/app/live_feed.py`):** Fetches active/recent incidents from **GitHub**, **Cloudflare**, **Supabase**, and **Vercel** public Statuspage JSON APIs (`GET /live-feed/incidents`), with automatic fallback to `demo/live_feed_snapshot.json` when offline.
- **Feed Retention (`POST /live-feed/ingest`):** Retains real-world Statuspage incidents into Hindsight memory banks.
- **Documented Postmortems (`demo/seed_data/real_postmortems.json`):** Includes historical outages from GitLab (`GITLAB-2017-0131`), AWS S3 (`AWS-S3-2017-0228`), GitHub (`GITHUB-2018-1021`), Cloudflare (`CLOUDFLARE-2019-0702`, `CLOUDFLARE-2020-0717`), and Discord (`DISCORD-2023-1106`) with verifiable `source_url` provenance.

## 5. Live Debug Intelligence Workspace (`/debug/*`)
- **Interactive Test Case Processor (`TestCaseRunner.tsx`):** Paste any application error log or stack trace (or use built-in templates), submit through ingestion → normalization → Groq investigation → Hindsight recall, and inspect processed hypotheses, remediation, and recalled citations inline.
- **Executive KPIs & Real-Data Charts (`DebugCharts.tsx`):**
  - 6 KPI cards: Total Logs Ingested, Critical Errors, Warning Events, Active Debug Sessions, Error Rate, and Investigation Status.
  - **Interactive Donut Chart:** Toggle between normalized **Log Level** (`Critical`, `Error`, `Warning`, `Info`, `Debug`) and **Classified Severity** (`critical`, `high`, `medium`, `low`); click any slice or legend row to filter logs.
  - **Error Trends Line Chart:** Responsive multi-series SVG chart (**Total**, **Critical**, **Warning**) over real timestamp buckets with hover tooltips.
  - **Error Category Bar Chart:** Deterministic classification into *Database errors*, *Authentication failures*, *Network failures*, *Configuration errors*, *API failures*, and *Runtime exceptions* with click-to-filter integration.
  - Service breakdown, recurring patterns, MTTA/MTTR recovery stats, pipeline transition activity, latency percentiles (`p50`/`p95`/`p99` when `latency_ms` is present), and operator/collector session activity (`DebugSessionActivity.tsx`).
- **Live Log Explorer (`LogExplorer.tsx`):** Bounded pagination, SSE live streaming (`GET /debug/stream`) with pause/resume, custom UTC `since`/`until` timestamp filtering, full-text search, and expandable technical details (event ID, fingerprint, source file/line, correlation IDs, redaction count, sanitized stack trace).
- **Autonomous Queue & Human Resolution Workflow:**
  - Lifespan-managed background `asyncio.Queue` (`backend/app/debug/queue.py`) with cooldowns, deduplication, and retries automatically investigates newly detected or pattern-changed groups.
  - Explicit human resolution lifecycle (`accept_recommendation`, `reject_recommendation`, `mark_fix_applied`, `record_verification`, `reopen`) and verified Hindsight outcome retention (`POST /debug/groups/{group_id}/outcome`).
  - Exportable structured debug reports in Markdown or JSON (`GET /debug/reports/{report_id}/export`).

## 6. Security, Sanitization & Local Collector (`collector/runbookdrift_collector.py`)
- **Authentication & CSRF:** Every `/debug/*` endpoint requires a valid `X-Debug-Token` / Bearer header or signed `HttpOnly`, `SameSite=Lax` cookie (`rbd_debug_session`), rejects tokens passed in URL query strings (`400`), enforces CSRF checks (`Origin` + `X-Requested-With: RunbookDrift`), and applies per-IP sliding-window rate limits (`429`).
- **Two-Stage Secret Redaction & Injection Defense (`sanitizer.py`):** Redacts sensitive keys (`password`, `api_key`, `authorization`, `cookie`, etc.) and regex patterns (`gsk_`, `hsk_`, JWTs, PEM private keys, AWS keys, Postgres/Redis URLs, GitHub tokens) before storage and LLM calls, and wraps logs in `<untrusted_log>` boundaries while recording detected prompt-injection markers.
- **Scoped Read-Only Collector (`collector_guard.py`):** Restricts collection strictly to `--project-dir` and `--log-file`, persists byte offsets/file identity safely across restarts, handles log rotation/truncation, blocks path traversal/symlinks/Windows junctions/sensitive extensions, and keeps arbitrary command execution (`process_wrapping_enabled: false`) permanently disabled.

## 7. Customizable Corbel Workspace & Offline Cached Mode
- **Default Theme & Switcher:** Opens in **Light + Mono** by default while offering live switching between **Light / Dark** modes and **Mono / Pastel / Ocean / Sage** palettes.
- **Offline `DEMO_MODE=cached`:** Powered by deterministic prompt-hash lookups (`demo/llm_cache.json`), recall snapshots (`demo/snapshot_recalls.json`), and live-feed snapshots (`demo/live_feed_snapshot.json`).

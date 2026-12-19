# Application Screenshots Guide (`docs/assets/screenshots/`)

Store captured screenshots of the running RunbookDrift UI here using the filenames below.

## Security & Capture Rules
- Capture clean browser views from `http://localhost:3000` with irrelevant browser toolbars cropped where practical.
- Never include `.env`, `GROQ_API_KEY`, `HINDSIGHT_API_KEY`, or `DEBUG_INGEST_TOKEN` values in screenshots.
- Keep a consistent desktop viewport (recommended `1440×900` or `1280×800`).

## Required Screenshot Inventory

| Filename | Application View | What It Demonstrates |
| :--- | :--- | :--- |
| `01-incident-triage.png` | **Incident Triage** | Top KPI tiles, incident ingestion presets (`ALERT-LIVE-001` / Real-World feed), and `RUNBOOK-CHK-04` viewer |
| `02-stateless-vs-hindsight.png` | **Incident Triage** (after Analyze) | Side-by-side **Stateless AI** vs. **Hindsight-Enhanced AI** showing red Blocked Actions, Verified Fix, and Citations |
| `03-live-debug-intelligence.png` | **Live Debug** (Overview) | 6 KPI cards, side-by-side **Test Case Processor & Live AI Reply**, Severity Donut, Error Trends Line, Category Bar Chart |
| `04-runbook-drift-audit.png` | **Drift Audit** | Drift score, contradicted stale sections, Hindsight `reflect()` summary, and red/green patch diff |
| `05-runbook-viewer.png` | **Incident Triage** (Expanded `RUNBOOK-CHK-04`) | Static runbook inspection inside the Incident Ingestion panel prior to drift remediation |
| `06-hindsight-memory-banks.png` | **Memory Banks** | `service:*` episodic banks, `postmortem_playbook`, and recalled provenance citations |
| `07-live-statuspage-feed.png` | **Live Statuspage** | Live public incidents fetched from GitHub, Cloudflare, Supabase, and Vercel with `POST /live-feed/ingest` |
| `08-workspace-settings.png` | **Settings** | **Light / Dark** toggle, **Mono / Pastel / Ocean / Sage** palette picker, and `CACHED` / `LIVE` execution mode |

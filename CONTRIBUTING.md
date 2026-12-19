# Contributing to RunbookDrift

Thank you for helping improve **RunbookDrift**. Please review these engineering conventions and architectural invariants before submitting changes.

---

## Core Architectural Invariants

1. **Hindsight SDK Isolation:**
   All `hindsight_client` imports and API calls must live strictly inside `backend/app/memory/hindsight_client.py`. This invariant is enforced by `test_hindsight_sdk_isolated_to_single_file` in `backend/tests/test_api_and_pipeline.py`.
2. **Read-Only By Default:**
   RunbookDrift assists SREs and developers with diagnosis, recommendations, and diffs. Never add automatic command execution, automatic source patching, or process wrapping (`ensure_process_wrap_disabled` must remain enforced).
3. **Never Fabricate Telemetry or Memory Provenance:**
   Charts, KPIs, root-cause hypotheses, and Hindsight citations must always reflect real backend responses or explicit empty/degraded states. Clearly separate confirmed observed telemetry from AI hypotheses and historical memory.
4. **Live Debug Security Controls:**
   - Every `/debug/*` endpoint must enforce authentication (`require_debug_auth`).
   - Never pass tokens or API keys in URL query parameters or `NEXT_PUBLIC_*` frontend variables.
   - Maintain two-stage secret redaction and `<untrusted_log>` prompt-injection wrapping in `backend/app/debug/sanitizer.py`.
   - Preserve collector directory boundary, traversal, symlink, and Windows reparse-point checks in `backend/app/debug/collector_guard.py`.
5. **Secret Hygiene:**
   Never commit `.env`, API keys (`GROQ_API_KEY`, `HINDSIGHT_API_KEY`, `DEBUG_INGEST_TOKEN`), or SQLite database files (`backend/*.db`).

---

## Development Setup

Follow [`docs/SETUP.md`](docs/SETUP.md) to set up your local Python virtual environment and Next.js frontend.

## Before Opening a Pull Request

Run the full verification suite cleanly:

### Backend Tests (Pytest)
```bash
# Linux / macOS
backend/.venv/bin/python -m pytest -v

# Windows PowerShell
cd backend
.\.venv\Scripts\python.exe -m pytest -v
```

### Frontend TypeScript Check & Production Build
```bash
cd frontend
# Windows PowerShell
npx.cmd tsc --noEmit
npm.cmd run build

# Linux / macOS
npx tsc --noEmit
npm run build
```

## Pull Request Guidelines
- Keep PRs focused on a single feature, bug fix, or documentation improvement.
- Document any new environment variables in `.env.example` (and `frontend/.env.example` if frontend-facing).
- Include test coverage for new backend security rules, normalizers, or API endpoints.

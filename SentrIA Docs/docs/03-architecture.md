# Sentria — Architecture

> Source: direct read of `api/main.py`, `pipeline/*.py`, `migrations/*.sql`, `requirements.txt`, `dashboard/package.json`, `Procfile.txt` at commit `46bbbe9` on the default branch. Nothing here is inferred from documentation that doesn't match the code.

## 1. System overview

```
                    ┌──────────────────────────┐
   CSV upload  ───► │   FastAPI  (api/main.py) │ ───► Sentry (errors)
   Dashboard   ───► │                           │
   (external,  ◄─── │  /health /upload /alerts  │
   not in this ◄─── │  /recommendations /ask    │ ───► Gemini (SentrIA chat)
   repo)       ◄─── │  /contractors /assignments│
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │   pipeline/ (rule engine)  │
                    │  alerts.py · recommendations.py │
                    │  crm.py · confidence.py    │
                    │  action_map.py · i18n.py   │
                    │  port_flow.py · critical_supplies.py │
                    │  lab_panels.py             │
                    └─────────────┬─────────────┘
                                  │  supabase-py (PostgREST, service-role key)
                    ┌─────────────▼─────────────┐
                    │   Supabase / Postgres      │
                    │  alerts · contractors ·    │
                    │  assignments ·             │
                    │  assignment_contractors    │
                    └────────────────────────────┘

   Notifications: Twilio SMS (single hardcoded MY_PHONE recipient today)
```

## 2. Repository layout (monorepo)

```
api/            FastAPI app — the only HTTP entrypoint
pipeline/       Alert engine, recommendations, CRM logic, i18n, demo/fake-DB scripts
dashboard/      Next.js 16 / React 19 app — currently an unmodified create-next-app scaffold
migrations/     Hand-written SQL for contractors/assignments only (run manually in Supabase's SQL editor)
test.csv        512KB sample dataset (AI4I2020 predictive-maintenance shape) for the industry sector
Procfile.txt    Heroku/Railway-style process declaration
requirements.txt Python deps (no lockfile/pinned versions beyond supabase>=2.0.0)
```

There is no `docker-compose`, no CI config, and no test runner config in the repo root — `pipeline/test_crm_multi.py` and the `demo_*.py` files are assertion-based scripts run directly (`python -m pipeline.demo_hospital`), not wired into a test framework.

## 3. Backend — FastAPI (`api/main.py`, 953 lines)

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Reports Gemini/Supabase client readiness, active model, CORS config — useful as the first thing to check after a deploy |
| `/upload` | POST | Accepts a CSV, runs it through `pipeline.alerts.run_pipeline` for the given `sector`/`business_type`/`ops_type`/`lang` |
| `/alerts` | GET | Reads from the `alerts` table |
| `/recommendations` | GET | Top-N ranked recommendations, filterable by `sector` |
| `/ask` | POST | SentrIA conversational endpoint — see `docs/04-agents.md` |
| `/contractors` | GET/POST/PATCH/DELETE | Contractor CRM; DELETE is a soft-delete (`active=false`) |
| `/assignments` | GET/PUT | Assignment board; PUT upserts on `(company_name, task_key)` |

Both the Supabase and Gemini clients are built defensively at import time — a missing key doesn't crash the process, it degrades that specific feature and `/health` reports exactly which client failed and why. This is a deliberate resilience pattern worth preserving in any refactor.

CORS is an explicit allowlist (`localhost:3000`, `sentria.vercel.app`, `sentria-4n.vercel.app`) plus a regex for `sentria*.vercel.app` preview branches, plus an `EXTRA_CORS_ORIGINS` env var escape hatch.

## 4. Alert engine (`pipeline/alerts.py`, 2,322 lines)

The core of the product. `SECTORS` maps 7 sector keys to per-row check functions:

```python
SECTORS = {
    "industry": check_industry, "health": check_health, "agriculture": check_agriculture,
    "transportation": check_transportation, "logistics": check_logistics,
    "energy": check_energy, "retail": check_retail,
}
```

- `industry`, `agriculture`, `transportation`, `energy` are flat — one check function, no sub-departments.
- `health`, `retail`, `logistics` route further by `business_type` (health: pharmacy/hospital/laboratory/wholesaler; retail: general/supermarket/convenience) or `ops_type` (logistics: default-equipment/transport/port).
- Most checks are **per-row** (threshold comparisons with sensible defaults, all overridable via optional columns in the CSV itself — e.g. a customer's own `max_torque` beats the hardcoded default).
- Some checks are **file-level**, needing multiple related rows in one upload to produce a signal: wholesaler rebalancing (≥2 pharmacies per product), lab test-panel coverage (`pipeline/lab_panels.py`'s `TEST_PANELS`, every reagent a panel needs must be present as a row), and port operations (`pipeline/port_flow.py` — vessel ETA/berth rows and customs declaration rows are two disjoint shapes distinguished by which ID column is non-empty).
- `save_alert()` writes to the `alerts` table with an `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` run inline from Python (`BUSINESS_TYPE_COLUMN_SQL`) — **the `alerts` table has no tracked baseline migration**; its schema exists only as this inline statement plus whatever was created manually. This is a gap worth closing (see §13).

`pipeline/ingestion.py` (`check_equipment(row)` called generically) is **dead code** — `api/main.py` never imports it; the real path is `run_pipeline` in `alerts.py`. Don't extend `ingestion.py` expecting it to run.

## 5. Recommendations & confidence

`pipeline/recommendations.py` ranks by severity then a confidence score from `pipeline/confidence.py`, a 6-factor formula. Two factors (`signal_convergence`, `track_record`) are honestly defaulted to "unknown" (0.5) because the data to compute them for real doesn't exist yet (see that file's docstring). `recurrence` is computed as a real count from the `alerts` table — not an estimate.

This formula has a **frontend twin**, `lib/confidence.ts`, referenced in comments but not present in this repo — it must be kept mathematically identical to this file whenever the formula changes, even though the two can't share code (Python vs. TypeScript, different repos).

## 6. Contractor CRM (`pipeline/crm.py`, `migrations/00{1,2}_*.sql`)

Three tables: `contractors`, `assignments`, `assignment_contractors` (many-to-many join, added in migration 002 to support multiple people per task; `assignments.contractor_id` is kept as a first-of-set mirror for backward compatibility rather than dropped). All three are partitioned by `company_name` — **a partition, not an access boundary**; see §12.

## 7. Conversational agent — SentrIA

Full behavior contract documented in `docs/04-agents.md`. Architecturally: a single-shot Gemini completion (`client.models.generate_content`, `GEMINI_MODEL` env-overridable, 3 retries), fed a constructed prompt containing the last 20 alerts and up to 10 prior turns of that `session_id`'s conversation, held **in-memory** in a module-level dict — lost on process restart, and won't survive horizontal scaling to multiple API instances without moving to shared storage (Supabase, Redis, etc.).

## 8. Data layer

Supabase (hosted Postgres) accessed exclusively via `supabase-py` (PostgREST over HTTPS) — no ORM, no SQLAlchemy, no direct `psycopg2` connection anywhere. `SUPABASE_URL`/`SUPABASE_KEY` (the **service-role** key) are the only connection config; there is no environment-tiered setup (no `.env.example`, no dev/staging/prod project separation encoded anywhere) — whichever project those two env vars point to *is* "the database," in every environment this code runs in.

## 9. Frontend (`dashboard/`)

Currently an **unmodified `create-next-app` scaffold**: Next.js 16.2.9, React 19.2.4, Tailwind CSS 4 (dev dep only), axios. No components beyond the default `layout.js`/`page.js`. A real, deployed frontend clearly exists (CORS allowlist names `sentria.vercel.app` / `sentria-4n.vercel.app`; backend comments reference `dashboard-view.tsx`, `lib/logistics-signals.ts`, `lib/confidence.ts`) but **is not part of this repository**. See `docs/02-design-system.md` §"Next step" — this needs resolving before real frontend work starts here, to avoid building a second, divergent implementation.

## 10. Deployment

`Procfile.txt`: `web: uvicorn api.main:app --host 0.0.0.0 --port $PORT` — Heroku/Railway-style single-process deploy, no separate worker process, no queue.

## 11. Configuration (environment variables)

| Variable | Required for | Notes |
|---|---|---|
| `SUPABASE_URL`, `SUPABASE_KEY` | All persistence | `SUPABASE_KEY` is the **service-role** key — see §12 |
| `GEMINI_API_KEY` | `/ask` | |
| `GEMINI_MODEL` | `/ask` | Defaults to `gemini-3.5-flash-lite`; deliberately overridable without a code change because `gemini-2.5-flash-lite` was retired mid-deployment once already (see the comment in `api/main.py` — real operational history, not hypothetical) |
| `SENTRY_DSN` | Error tracking | Optional |
| `TWILIO_SID`, `TWILIO_TOKEN`, `TWILIO_PHONE`, `MY_PHONE` | SMS notifications | Single hardcoded recipient today — see PRD §5.6 |
| `EXTRA_CORS_ORIGINS` | CORS | Comma-separated extra allowed origins |

No `.env.example` is committed (`.gitignore` whitelists one but none exists) — new contributors have to reconstruct this table from the code, which is exactly why it's captured here.

## 12. Security posture (read this before touching auth or RLS)

This is **documented as a deliberate, known state** by the migration authors, not an oversight — repeated verbatim here because it's easy to "fix" incorrectly:

- **No authentication anywhere in the API.** Any caller can pass any `company_name` and read/write that partition.
- **Row Level Security is intentionally disabled** on `contractors`/`assignments`/`assignment_contractors` — because the API talks to Supabase with the **service-role key**, enabling RLS with no policies would simply lock the service out of its own tables. A commented-out policy block sits at the bottom of `migrations/001_contractors_and_assignments.sql`, ready to enable *after* real authentication exists, keyed on an authenticated tenant claim.
- **Do not enable RLS as a standalone fix.** It will break the app. Auth has to come first.
- **`SentrIA`'s alert lookup in `/ask` has no `company_name` filter at all** — it pulls the 20 most recent rows from the entire `alerts` table regardless of caller. This is a gap beyond what the CRM migrations already flag (which at least partition by company) — SentrIA can currently surface one company's alerts to a caller claiming to be a different company. Flagging explicitly here since it's not mentioned in the migration comments and is easy to miss.
- Contractors have a free-text `note` field — explicitly documented as unencrypted and readable by anyone who knows the company name. Don't put anything sensitive there, and don't build a feature that assumes it's private.

## 13. Known technical debt

- `alerts` table has no tracked baseline migration (schema only exists as an inline `ALTER TABLE` in `alerts.py` plus whatever was created manually in Supabase's SQL editor).
- `pipeline/ingestion.py` is dead code — remove or wire it up, don't extend it believing it runs.
- SentrIA's `conversation_history` is in-memory and per-process — won't survive a restart or multiple instances.
- No test framework wiring (`demo_*.py`/`test_crm_multi.py` are standalone scripts, not `pytest`).
- No `.env.example` committed despite `.gitignore` expecting one.

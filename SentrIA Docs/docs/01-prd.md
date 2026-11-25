# Sentria — Product Requirements Document (PRD)

> **Source note:** This PRD is reconstructed from the current codebase (`README.md`, `api/main.py`, `pipeline/`, `migrations/`) plus the product's own README framing. Where the code doesn't yet answer a question, that's marked **[Open question]** rather than invented. Treat this as the living spec — update it as decisions get made, don't let it drift from what's actually shipped.

## 1. Problem

Operators of physical infrastructure — factories, hospitals, pharmacies, fleets, ports, energy sites — usually find out about a failure *after* it happens: a machine seizes, a fridge holding vaccines drifts out of range, a truck breaks down mid-route, a pharmacy runs out of a critical medicine. The data to see it coming (sensor readings, stock levels, maintenance logs, shipment records) already exists in their systems, but nobody is watching it continuously or turning it into a "do this, now" signal.

## 2. Vision

Sentria takes operational data these teams already have (as a CSV, today) and turns it into three things an operator can act on: **alerts** (what's wrong, how urgent), **recommendations** (what to do about it, ranked, with a confidence score), and **assignments** (who's doing it, tracked to completion). A conversational assistant, SentrIA, sits on top so a non-technical operator can ask about their operation in plain language instead of reading a table.

## 3. Target users

Per the product README, four verticals, each with recognizable sub-roles now reflected as `business_type` values in the code:

| Vertical | Sub-roles in the product | Sector key |
|---|---|---|
| Infrastructure & Energy | Utility companies, generator maintenance, industrial infra | `energy` |
| Logistics & Transport | Freight, port/cargo operators, fleet managers | `logistics` (equipment / `transport` / `port`), `transportation` |
| Healthcare & Pharmacies | Pharmacy networks (`pharmacie`), drug wholesalers (`grossiste-pharma`), hospitals (`clinique-hopital`), labs (`laboratoire`) | `health` |
| Manufacturing & SMEs | Small factories, production lines, equipment-heavy SMEs (incl. agri-food, `usine-agroalimentaire`) | `industry`, `agriculture` |
| Retail (implicit 5th, present in code) | Supermarkets/hypermarkets, convenience stores, general retail/distribution | `retail` |

**[Open question]** The README lists 4 verticals but the code independently implements a 5th (`retail`) with its own sub-types. Confirm whether retail is a first-class go-to-market segment or an internal/pilot addition.

## 4. Core user journeys

1. **Detect** — Operator uploads a CSV (`POST /upload?sector=...&business_type=...&ops_type=...`). The pipeline runs sector-specific rules row-by-row (and, for some departments, across the whole file — e.g. wholesaler rebalancing, lab test-panel coverage, port berth/customs timing) and writes alerts to Supabase.
2. **Understand** — Operator views alerts (`GET /alerts`) or asks **SentrIA** in natural language ("what's critical today?"). SentrIA reads the 20 most recent alerts and answers conversationally, in French or English.
3. **Decide** — Operator pulls ranked recommendations (`GET /recommendations`), each with a confidence score and reasoning built from that equipment's real alert history.
4. **Act** — Operator assigns the task to a contractor via the CRM (`POST /assignments`, `GET/POST/PATCH/DELETE /contractors`), tracked `todo → in_progress → done` with priority and a deadline.

## 5. Functional requirements

### 5.1 Data ingestion
- Accepts CSV upload per sector; `sector` defaults to `industry`.
- Column requirements are sector- and department-specific (see `pipeline/alerts.py`); there is no schema validation UI today — a wrong column name is silently ignored by pandas rather than rejected with a clear error. **[Gap]**
- Auto-detects `data_type="supplier_orders"` shape from column presence (`order_date` + a received/actual-delivery date) independent of `sector`.

### 5.2 Alert engine
- 7 sectors, each with severity-tiered rules (`WARNING` / `CRITICAL`), many with per-row threshold overrides (e.g. `max_torque`) so a customer's own equipment specs can override defaults without a code change.
- 3 sectors (`health`, `retail`, `logistics`) further branch into named departments with materially different data shapes.

### 5.3 Recommendations
- Top-N, ranked by severity then confidence.
- Confidence score is a 6-factor formula (`pipeline/confidence.py`); 2 of the 6 factors (`signal_convergence`, `track_record`) are **not yet wired to real data** and default to "unknown" — documented honestly in the code's own docstring. This directly affects how much an operator should trust the ranking today.
- Mirrored on the (separate, not-in-this-repo) frontend as `lib/confidence.ts` — the two must be kept in sync by formula, not by import, since they run in different languages.

### 5.4 Conversational assistant (SentrIA)
- See `docs/04-agents.md` for the full behavior contract.
- Product requirement: conversational-first, not a report generator — must not dump an alert summary unless asked.
- Responds in the caller's declared language (`fr`/`en`), addresses the operator's company by name when provided.

### 5.5 Contractor CRM
- Contractors have availability (`available`/`busy`/`off`) and role (free text, not an enum, by design — see `migrations/001`).
- Assignments are keyed by the dashboard's own `task_key` (e.g. `quai:GRUE-02`), not a generated ID, because the board rebuilds its cards from alerts every load.
- Multiple contractors per assignment supported via a join table; the original single-`contractor_id` column is kept as a mirror for backward compatibility with any client still reading it.

### 5.6 Notifications
- Twilio SMS is wired (`TWILIO_SID/TOKEN/PHONE`, `MY_PHONE`) — the single hardcoded `MY_PHONE` recipient suggests this is currently a personal/demo alerting channel, not a per-customer notification system. **[Open question]** confirm intended production notification design (per-user phone numbers? email? push?).

### 5.7 Multi-language
- French and English supported throughout the alert engine (`pipeline/i18n.py`) and SentrIA. French is the default language across the codebase — likely reflects the initial target market.

## 6. Non-functional requirements

- **Multi-tenancy is a partition, not a security boundary.** `company_name` separates one customer's contractors/assignments from another's in queries, but the API has no authentication — anyone who can reach the API and guess/knows a company name can read or write that partition. This is documented deliberately in `migrations/001_contractors_and_assignments.sql` and must not be treated as "fixed" until real auth ships.
- **Observability**: Sentry wired for error tracking (`SENTRY_DSN`); no product analytics/metrics pipeline exists yet.
- **Scale**: CSV processing is row-by-row in pandas, single-process; no stated volume target. **[Open question]**

## 7. Known gaps / explicitly out of scope today

- No authentication or per-user accounts anywhere in the API.
- No persisted "resolved/dismissed" state for alerts — `recommendations.py`'s own comment notes "no active/resolved concept yet"; today that state lives only in the frontend's `localStorage`, meaning it's lost if the operator switches devices or clears their browser.
- The committed `dashboard/` app is an unmodified `create-next-app` scaffold — there is no real UI in this repository yet (see `docs/02-design-system.md` and `docs/03-architecture.md`). A real frontend clearly exists in production (referenced in code comments and CORS config: `sentria.vercel.app`, `sentria-4n.vercel.app`) but is not part of this repo.
- SentrIA's alert lookup for `/ask` is not scoped by `company_name` — see `docs/04-agents.md` §3 for the security implication.

## 8. Success metrics

Not instrumented today. Candidate metrics once analytics exist: mean time-to-detect vs. mean time-to-failure baseline, % of critical alerts assigned within N hours, recommendation acceptance rate, SentrIA session length / repeat usage. **[Open question — needs a product decision, not a code answer.]**

## 9. Roadmap signals visible in the code (not commitments)

- Wiring `signal_convergence` and `track_record` into the confidence formula once alert co-occurrence and human resolution actions are tracked server-side.
- Persisting alert resolution state server-side (currently frontend-only).
- Building/committing the real dashboard UI into this repo, or documenting where it actually lives.
- Adding authentication ahead of enabling Row Level Security (a commented-out policy already sits at the bottom of `migrations/001` waiting for this).

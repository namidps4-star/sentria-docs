# Sentria — Design System

> **Status: foundation, not yet built.** The committed `dashboard/` app is an unmodified `create-next-app` scaffold — `layout.js`, `page.js`, `globals.css`, default favicon, and only `next` / `react` / `react-dom` / `axios` as runtime dependencies plus Tailwind CSS 4 as a dev dependency. There is **no existing visual design to document**. Code comments in `pipeline/confidence.py` and `pipeline/recommendations.py` reference a real production frontend (`dashboard-view.tsx`, `lib/logistics-signals.ts`, `lib/confidence.ts`) and the CORS allowlist in `api/main.py` names live deployments (`sentria.vercel.app`, `sentria-4n.vercel.app`) — so a real UI exists, but it is **not in this repository**. **[Open question]** Is it a separate repo? If so, this document should be reconciled with its actual design system rather than proposing a competing one.
>
> Until that's resolved, what follows is a **proposed starting foundation** for whoever builds the dashboard in this repo — tokens and components sized to what the product actually needs (alerts, severities, recommendations, a contractor kanban, a chat panel), not a generic UI kit. Treat every value below as a swappable default, not a locked brand decision.

## 1. Design principles

1. **Severity is the primary visual hierarchy.** An operator scanning the dashboard needs to find the one CRITICAL item in a sea of WARNINGs in under a second. Severity color + icon + position (critical always sorts first) reinforce each other — never color alone.
2. **Operational, not decorative.** This is a tool people check under time pressure, often on a factory floor or in a pharmacy back room. Favor density and clarity over whitespace-heavy marketing polish.
3. **Bilingual by default.** Every surface must accommodate French and English text of noticeably different lengths without breaking layout (French labels routinely run 20-30% longer).
4. **Never color-only.** Colorblind operators and printed/exported reports must still convey severity — always pair color with a label, icon, or shape.

## 2. Color tokens (proposed)

Semantic severity colors are the foundation — everything else is secondary.

| Token | Light | Dark | Usage |
|---|---|---|---|
| `--severity-critical` | `#DC2626` (red-600) | `#F87171` (red-400) | CRITICAL badges, borders, icons |
| `--severity-critical-bg` | `#FEF2F2` (red-50) | `#450A0A` (red-950) | CRITICAL card/row background |
| `--severity-warning` | `#D97706` (amber-600) | `#FBBF24` (amber-400) | WARNING badges, borders, icons |
| `--severity-warning-bg` | `#FFFBEB` (amber-50) | `#451A03` (amber-950) | WARNING card/row background |
| `--severity-ok` | `#16A34A` (green-600) | `#4ADE80` (green-400) | Resolved / no-alert state |
| `--surface` | `#FFFFFF` | `#0B0F14` | Page background |
| `--surface-raised` | `#F8FAFC` (slate-50) | `#151B23` | Cards, panels |
| `--border` | `#E2E8F0` (slate-200) | `#263140` | Dividers, card borders |
| `--text-primary` | `#0F172A` (slate-900) | `#F1F5F9` | Body text |
| `--text-secondary` | `#64748B` (slate-500) | `#94A3B8` | Metadata, timestamps |
| `--accent` | `#2563EB` (blue-600) | `#60A5FA` (blue-400) | Primary actions, links, SentrIA's own messages |

All severity pairs (foreground on background) target **WCAG AA (4.5:1)** minimum for body text; verify with a contrast checker before shipping, especially the dark-mode amber.

Implement via CSS custom properties on `:root`, redefined under `@media (prefers-color-scheme: dark)` and an explicit `[data-theme="dark"]` override for a manual toggle — standard Tailwind 4 pattern, no plugin needed.

## 3. Typography

- **UI font**: system font stack (`-apple-system, "Segoe UI", Roboto, sans-serif`) — no custom webfont load needed for an internal ops tool, and it renders French accents correctly everywhere with zero FOUT risk.
- **Scale** (Tailwind default step, 1.25 ratio): `text-xs` (12px, metadata/timestamps) → `text-sm` (14px, body/table) → `text-base` (16px, chat messages) → `text-lg` (18px, card titles) → `text-xl`/`text-2xl` (section headers, KPI numbers).
- **Weight**: 400 body, 600 for severity badges and KPI numbers, 700 sparingly for page titles only.
- Numbers in KPI tiles use tabular figures (`font-variant-numeric: tabular-nums`) so counts don't jitter on update.

## 4. Spacing & layout

- Tailwind's default 4px base scale (`1 = 4px`), used as-is.
- Content max-width `1280px` for dashboard views; alert/recommendation lists are the primary reading pattern, so keep line length reasonable (avoid full-bleed tables past ~120 characters of content).
- Standard card padding `16px` (`p-4`), card gap `12px` (`gap-3`).

## 5. Core component inventory

Sized to the actual product surfaces described in `docs/01-prd.md`, not a generic kit:

| Component | Purpose | Key states |
|---|---|---|
| **Severity Badge** | Small pill: icon + label + color, e.g. "⚠ WARNING" | critical / warning / ok |
| **Alert Card** | One alert: equipment, message, severity badge, sector tag, relative timestamp | default / expanded (params detail) |
| **Sector Tab Bar** | Switches the dashboard between the 7 sectors (+ department sub-filter where applicable, e.g. health → pharmacy/hospital/lab/wholesaler) | active / inactive / has-critical (dot indicator) |
| **KPI Stat Tile** | e.g. "3 CRITICAL", "12 WARNING", "94% uptime" | — |
| **Recommendation Card** | Ranked action with confidence meter and reasoning text | expanded reasoning / collapsed |
| **Confidence Meter** | Small horizontal bar or ring, 0–100%, muted style when built on "unknown" sub-factors (per `confidence.py`'s honest defaults — the UI should visually distinguish a fully-informed score from a partially-unknown one) | full / partial-data |
| **CSV Upload Dropzone** | Drag/drop + sector + business_type/ops_type selectors | idle / uploading / error (surface pandas/validation errors clearly, per PRD gap) |
| **Contractor Card** | Name, role (free text), availability pill, phone/email | available / busy / off / inactive (soft-deleted, hidden by default) |
| **Assignment Kanban Column** | todo / in_progress / done, cards show priority + deadline | drag target highlight |
| **SentrIA Chat Panel** | Message list + input; assistant messages render Markdown (bullet lists, `##` headers, tables only when explicitly requested — mirrors the actual system prompt's formatting rules) | typing/loading / error (quota, auth, model-unavailable — SentrIA already returns bilingual user-facing error text for these, the UI should render it as-is) |

## 6. Motion & feedback

- Keep animation minimal and fast (150–200ms ease-out) — this is a monitoring tool, not a marketing site.
- New CRITICAL alerts arriving live (if/when real-time is added) should get a brief, undismissable-until-seen visual pulse — audible alert optional and user-configurable, never on by default (factory/hospital floor noise sensitivity).

## 7. Accessibility checklist

- Severity never conveyed by color alone (icon + text label always present).
- All interactive elements keyboard-reachable; kanban drag-and-drop needs a keyboard-operable fallback (e.g. a "move to..." menu).
- Chat panel messages announced to screen readers as they arrive (`aria-live="polite"`).
- Minimum touch target 44×44px — factory-floor tablet use is a realistic scenario given the target verticals.

## 8. Next step

Before writing any component code: resolve the **[Open question]** above — locate or confirm the real production frontend referenced in the backend's own comments and CORS config, and either adopt its existing design system or explicitly supersede it here. Building a second, divergent design system in parallel is the single biggest risk this document is meant to prevent.

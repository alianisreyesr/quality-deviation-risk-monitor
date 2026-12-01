# Quality Deviation Risk Monitor

<div align="center">

[![CI](https://github.com/alianisreyesr/quality-deviation-risk-monitor/actions/workflows/ci.yml/badge.svg)](https://github.com/alianisreyesr/quality-deviation-risk-monitor/actions/workflows/ci.yml)
[![CodeQL](https://github.com/alianisreyesr/quality-deviation-risk-monitor/actions/workflows/codeql.yml/badge.svg)](https://github.com/alianisreyesr/quality-deviation-risk-monitor/actions/workflows/codeql.yml)
[![Release](https://img.shields.io/badge/Release-v1.5.0-2E7D32?style=flat)](https://github.com/alianisreyesr/quality-deviation-risk-monitor/releases/tag/v1.5.0)
[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel_%2B_Render-000000?style=flat&logo=vercel&logoColor=white)](https://quality-deviation-risk-monitor.vercel.app/)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-20232A?style=flat&logo=react&logoColor=61DAFB)
![SQLite](https://img.shields.io/badge/SQLite-audit%20trail-003B57?style=flat&logo=sqlite&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?style=flat&logo=pydantic&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?style=flat&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green?style=flat)

**GxP · CSV · 21 CFR Part 11 · ALCOA+ · Data Integrity · Audit Trail · CAPA**

*Explainable deviation risk scoring, CAPA workflow and audit trail for pharmaceutical quality data — full-stack prototype (synthetic data)*

[**Live Demo (Vercel + Render)**](https://quality-deviation-risk-monitor.vercel.app/) · [Static Demo](https://alianisreyesr.github.io/quality-deviation-risk-monitor/) · [Screenshots](#portfolio-preview) · [Quick Start](#quick-start) · [Case study](docs/CASE_STUDY.md) · [Architecture](docs/architecture.md) · [Risk Rules](docs/risk-rules.md) · [Security](SECURITY.md)

</div>

---

> **⚠️ Data Boundary:** Every record, name, and scenario is entirely fictional. This repository contains no proprietary information, employer data, processes, or code. It is not validated software and must not be used for regulated quality decisions.

---

## Portfolio preview

<table width="100%">
  <tr>
    <td width="50%" align="center"><b>Reviewer queue</b></td>
    <td width="50%" align="center"><b>Explainable review panel</b></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/dashboard.png" alt="Synthetic deviation reviewer queue with risk summary" /></td>
    <td width="50%"><img src="docs/assets/review-panel.png" alt="Explainable risk panel showing contributing rules and human-review boundary" /></td>
  </tr>
  <tr>
    <td width="50%" align="center"><b>High-risk CAPA (explainable, with aging)</b></td>
    <td width="50%" align="center"><b>Quality metrics</b></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/capas-high-risk.png" alt="High-risk CAPA records with risk_reasons and aging_days" /></td>
    <td width="50%"><img src="docs/assets/metrics.png" alt="Aggregated aging, recurrence, severity, closure, and root-cause metrics" /></td>
  </tr>
</table>

See the [case study](docs/CASE_STUDY.md) for the business problem, users, decisions, evidence, and production boundary.

## What This Is

A **full-stack quality deviation and CAPA prioritization system** that models how a data engineer approaches regulated backlog management: with traceable data pipelines, explainable rule-based scoring, aging-aware CAPA lifecycle tracking, and a tamper-evident audit trail aligned to 21 CFR Part 11 and ALCOA+.

In GxP manufacturing, unreviewed deviations and stalled corrective/preventive actions (CAPA) accumulate regulatory risk. This prototype answers: *how do you surface the right record, at the right time, with full traceability — and prove your quality metrics are computed the same way every time?* — using transparent engineering instead of black-box ML.

**Built with:** Python · FastAPI · Pydantic v2 · SQLite · React · Vite · Docker · GitHub Actions CI · Metabase (optional dashboard)

---

## Skills Demonstrated

> Mapped to job descriptions for **Quality Data Engineer**, **CSV Analyst**, and **IT Compliance** roles.

| Domain | What This Project Shows |
|---|---|
| **Data Pipeline & SQL** | Synthetic CSV → SQLite staging with schema constraints, indexes, and validated ingestion for **deviations and CAPA** |
| **SQL Transformations** | `sql/transformations.sql` — analytics-ready `fact_deviation_events` / `fact_capa_lifecycle` views (overdue flags, aging, severity weights) applied on every startup |
| **21 CFR Part 11 / Audit Trail** | Append-only `audit_log` table; `AuditMiddleware` logs every mutating HTTP request; UTC server-generated timestamps — never client-supplied |
| **ALCOA+ Data Integrity** | Attributable (actor from the verified JWT), Legible, Contemporaneous, Original, Accurate — modeled in schema and API layer |
| **Explainable Risk Scoring** | Independently versioned, rule-based scorers for deviations **and CAPA**; every response returns `risk_reasons[]` so reviewers can evaluate — not blindly accept — the output |
| **Data Quality Engineering** | Unique-ID, required-field, valid-date, and allowed-value checks for both datasets (`GET /data-quality`, `GET /capas/data-quality`) |
| **Quality Metrics** | `GET /metrics` — aging, recurrence, severity distribution, CAPA closure rate, and root-cause breakdown, computed live |
| **Operational Telemetry** | `GET /internal/metrics` — Prometheus-compatible request totals, status codes, route labels, and cumulative latency |
| **API Engineering** | FastAPI + Pydantic v2 with rate limiting (SlowAPI), structured error handling, and OpenAPI docs auto-generated |
| **Testing & CI** | Unit, integration, real-concurrency benchmark, and API tests; GitHub Actions runs the full suite on every push |
| **Containerization** | Dockerfile + docker-compose for reproducible, environment-agnostic deployment; optional Metabase dashboard profile |
| **Documentation** | Architecture, data model, risk rules, metrics, **regulatory references (FDA / MHRA / PIC/S / EU)**, controls, known limitations, and CHANGELOG |

---

## Architecture

```mermaid
flowchart TD
    CSV[Synthetic CSV\ndeviations + capas — all fictional]
    DB[(SQLite Staging\nschema + indexes)]
    FACT[Fact views\nfact_deviation_events\nfact_capa_lifecycle]
    RULES[Validation + Risk Rules\nexplainable · versioned · aging-aware]
    METRICS[Quality Metrics\naging · recurrence · severity\nCAPA closure · root causes]
    API["FastAPI Layer\n+ AuditMiddleware\n(logs every mutating request → audit_log)"]
    UI[React Dashboard\nreviewer UI]
    AUDIT[(audit_log table\nappend-only · tamper-evident)]
    DOCS[/docs UI\nSwagger/]
    BI[Metabase\noptional dashboard]

    CSV --> DB
    DB --> RULES
    DB --> FACT
    RULES --> METRICS
    METRICS --> API
    RULES --> API
    API --> UI
    API --> AUDIT
    API --> DOCS
    FACT --> BI
```

See [architecture and data lineage →](docs/architecture.md) · [data model →](docs/data-dictionary.md) · [regulatory references →](docs/REGULATORY_REFERENCES.md)

---

## Quick Start

### Option A — Local (Python + Node)

```bash
# 1. Clone
git clone https://github.com/alianisreyesr/quality-deviation-risk-monitor.git
cd quality-deviation-risk-monitor

# 2. Backend
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt   # runtime; use requirements-dev.txt for tests/lint
uvicorn app.main:app --reload
# → API at http://127.0.0.1:8000
# → Swagger UI (interactive API docs) at http://127.0.0.1:8000/docs
# → ReDoc at http://127.0.0.1:8000/redoc

# 3. Frontend (new terminal)
cd frontend
npm install && npm run dev
# → Reviewer dashboard at http://127.0.0.1:5173
```

Then work through the [local demo walkthrough](docs/demo-walkthrough.md) for a
scripted tour of every endpoint (health, deviations, CAPA, data quality,
metrics, review + audit trail).

### Option B — Docker (one command)

```bash
docker compose up --build
```

Add the optional BI dashboard (Metabase over the same SQLite database — see
[docs/dashboard.md](docs/dashboard.md) for one-time setup):

```bash
docker compose --profile dashboard up --build
```

---

## API Reference

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Service state + version + synthetic-data boundary confirmation |
| `/deviations` | GET | Scored deviations; filterable by `risk_level` and `review_status` |
| `/deviations/{id}` | GET | Single record with explainable `risk_reasons[]` |
| `/auth/token` | POST | Log in with a demo account, returns a bearer JWT (10/min) |
| `/auth/me` | GET | Identity and role of the current token |
| `/deviations/{id}/review` | POST | **Auth required.** Record review action (`acknowledge` / `investigate` / `close`) — appends to audit log; actor = token subject |
| `/summary` | GET | Queue counts, overdue items, unassigned records |
| `/capas` | GET | Scored CAPA records with `aging_days`; filterable by `risk_level` and `status` |
| `/capas/{id}` | GET | Single CAPA record with explainable `risk_reasons[]` |
| `/capas/{id}/review` | POST | **Auth required.** Record CAPA action (`start` / `submit_for_effectiveness_check` / `close`) |
| `/data-quality` | GET | Deviation dataset quality report (unique IDs, required fields, valid dates, allowed values) |
| `/capas/data-quality` | GET | CAPA dataset quality report — same checks as above |
| `/metrics` | GET | Aggregated aging, recurrence, severity, CAPA closure, and root-cause metrics |
| `/audit-log` | GET | Full immutable audit log, newest-first; filterable by `deviation_id` |
| `/cache/invalidate` | POST | **Admin only.** Manual cache invalidation |

### Authentication and roles

Mutating endpoints require `Authorization: Bearer <token>`. Read endpoints stay public (synthetic data). Get a token from `POST /auth/token`:

| Demo account | Password | Role | May do |
|---|---|---|---|
| `reviewer.demo` | `ReviewerDemo!2026` | reviewer | `acknowledge`, `investigate`, CAPA `start` / `submit_for_effectiveness_check` |
| `quality.demo` | `QualityDemo!2026` | quality_manager | all of the above plus `close` |
| `admin.demo` | `AdminDemo!2026` | admin | everything, including `POST /cache/invalidate` |

The audit `actor` is always the token subject. A body `actor` is optional and, if sent, must match the token (otherwise 403); `X-Actor` is ignored. Configuration: `JWT_SECRET_KEY` (mandatory, 32+ chars, when `ENVIRONMENT` is `production`/`prod`/`staging`), `JWT_EXPIRES_MINUTES` (default 60), `ENVIRONMENT`. Demo credentials are synthetic; see [SECURITY.md](SECURITY.md).

> Full interactive docs auto-generated at `/docs` (Swagger UI) and `/redoc` — run the project locally to explore.

---

## Risk Scoring Model

The score is **explainable, not predictive** — designed to assist reviewers, not replace their judgment. This mirrors the expectation in regulated environments where algorithmic decisions must be defensible.

| Signal | Points | Rationale |
|---|---|---|
| Severity = Critical | +3 | Highest regulatory exposure |
| Severity = Major | +2 | Significant process deviation |
| Past due | +2 | Overdue review creates backlog risk |
| Missing owner | +1 | Unassigned deviations stall investigation |
| Recurrence flag | +1 | Repeat issues indicate systemic failure |
| Incomplete record | +1 | Missing fields impede audit readiness |

**Thresholds:** `High` ≥ 5 · `Medium` 2–4 · `Low` 0–1

Every API response includes `risk_reasons[]` — a list of human-readable strings explaining the score. Reviewers evaluate, not blindly accept, the prioritization.

### CAPA Risk & Aging

CAPA (Corrective and Preventive Action) records use an independently versioned rule set (`app/capa_scoring.py`) so it can evolve without touching deviation scoring:

| Signal | Points | Rationale |
|---|---:|---|
| High / Medium severity | 3 / 1 | Same regulatory-exposure logic as deviations |
| Past due (still open) | 3 | Timeliness concern |
| No CAPA owner (still open) | 2 | Accountability gap |
| Recurring root cause | 2 | Systemic, not isolated, failure |
| Missing root cause | 1 | Incomplete investigation record |
| Closed without a completed effectiveness check | 2 | Unverified closure is a data-integrity gap |
| Open more than 60 / 30 days | 2 / 1 | Aging — a stalled corrective action |

Every CAPA response also returns `aging_days`: while open it is `today − opened_date`; once closed it **freezes** at `closure_date − opened_date` (time to close), so historical aging stays meaningful instead of growing forever.

See [risk rules and controls →](docs/risk-rules.md)

---

## Data Model

| Table | Purpose | Key fields |
|---|---|---|
| `deviations` | Quality events requiring review | `deviation_id`, `severity`, `due_date`, `review_status`, `repeat_occurrence` |
| `capas` | Corrective/preventive actions, optionally linked to a deviation | `capa_id`, `deviation_id`, `capa_type`, `root_cause`, `status`, `effectiveness_check_complete` |

`sql/transformations.sql` layers two analytics-ready SQL views on top, applied automatically on every startup:

- **`fact_deviation_events`** — one row per deviation with `severity_weight`, `is_overdue`, `is_unassigned`, `days_open`
- **`fact_capa_lifecycle`** — one row per CAPA with `is_overdue`, `days_open` (freezes at closure), `root_cause_bucket`, `closed_without_effectiveness_check`

These views back both `GET /metrics` and the [optional Metabase dashboard](docs/dashboard.md) — see full field definitions in the [data dictionary →](docs/data-dictionary.md)

---

## Quality Metrics

`GET /metrics` computes, live from the current dataset:

| Metric | What it answers |
|---|---|
| `deviation_aging` / `capa_aging` | How long open records have sat, bucketed at 30/60-day tiers |
| `recurrence` | Share of deviations/CAPAs flagged as a repeat occurrence / recurring root cause |
| `severity_distribution` | Low/Medium/High counts for both record types |
| `capa_closure` | Closure rate, effectiveness-check rate at closure, average time-to-close |
| `root_causes` | CAPA count per root-cause category |

Same figures back the [Metabase starter dashboard →](docs/dashboard.md).

---

## Audit Trail Design (21 CFR Part 11 / ALCOA+)

Every `POST /deviations/{id}/review` appends one immutable row. `AuditMiddleware` also logs all mutating HTTP requests. The `audit_log` table is **never updated or deleted** — only inserted into.

| Field | Description |
|---|---|
| `actor` | Authenticated username taken from the verified JWT subject — Attributable. Body `actor` and `X-Actor` are never trusted. Demo accounts only: there is no identity provider or electronic signature (see Security) |
| `action` | `acknowledge` / `investigate` / `close` / `METHOD /path` |
| `previous_status` / `new_status` | Before-and-after workflow state |
| `comment` | Optional rationale or request-body snapshot (max 1,000 chars) |
| `ip_address` / `user_agent` | Client traceability |
| `status_code` / `latency_ms` | HTTP metadata for middleware-logged events |
| `created_at` | UTC timestamp, server-generated — never client-supplied — Contemporaneous |

---

## Repository Structure

```mermaid
flowchart TB
  R["quality-deviation-risk-monitor"]
  R --> A["app — FastAPI, domain models, audit trail, and cache"]
  A --> AA["main.py and models.py — API, deviation and CAPA contracts"]
  A --> AB["audit modules — append-only evidence and review routes"]
  A --> AC["cache.py — in-memory TTL cache (deviations + CAPA)"]
  A --> AD["scoring.py / capa_scoring.py — explainable, versioned risk rules"]
  A --> AE["metrics.py — aging, recurrence, severity, closure, root causes"]
  A --> AF["data_quality.py — unique-ID, required, date, allowed-value checks"]
  R --> D["data — synthetic CSV inputs (deviations, capas)"]
  R --> F["frontend — Vite and React reviewer dashboard"]
  R --> S["sql — schema, indexes, and fact-table transformations"]
  R --> U["scripts — data generation and utilities"]
  R --> T["tests — API, audit, cache, database, middleware, models, scoring, CAPA, metrics, transformations"]
  R --> O["docs — architecture, data model, risk rules, metrics, dashboard, demo, regulatory references"]
  R --> P["Docker, contribution, security, changelog, and license files"]
```

---

## Test Suite

Full pytest suite (see the Tests badge) · runs on every push via GitHub Actions CI

```bash
pytest -q
```

See [`.github/workflows/ci.yml`](.github/workflows/ci.yml) for the CI configuration.

---

## Scope & Production Path

This is a **learning and portfolio artifact** built to demonstrate GxP-relevant engineering patterns. Production use in a regulated environment would additionally require:

- Formal IQ/OQ/PQ validation with test protocols and sign-off
- Requirements Traceability Matrix (RTM)
- A real identity provider (SSO/MFA), user lifecycle management and electronic signatures (the demo ships JWT + 3 synthetic roles only)
- Change control documentation and version locking
- Security assessment and penetration testing
- Governed SOPs and procedural controls

See [docs/IMPROVEMENTS.md](docs/IMPROVEMENTS.md) and [docs/REGULATORY_REFERENCES.md](docs/REGULATORY_REFERENCES.md).

---

## Portfolio Ecosystem

| Project | Domain Focus | Status |
|---|---|---|
| **[CSV Evidence Tracker](https://github.com/alianisreyesr/csv-evidence-tracker)** | Requirements traceability, IQ/OQ/PQ test execution, audit trail | ✅ Active |
| **[GxP Change Control](https://github.com/alianisreyesr/gxp-change-control)** | Controlled change lifecycle & approvals | ✅ Active |
| **[Data Integrity Case File](https://github.com/alianisreyesr/data-integrity-case-file)** | ALCOA+ investigation, CAPA readiness, local AI triage | ✅ Active |
| **[CSA Assurance Planner](https://github.com/alianisreyesr/csa-assurance-planner)** | Risk-based software assurance planning, FDA CSA alignment | ✅ Active |
| **[GxP Batch Data Pipeline](https://github.com/alianisreyesr/gxp-batch-data-pipeline)** | Batch manufacturing pipeline — DuckDB · dbt · quality gates | ✅ Active |
| **[AI Security Analyst](https://github.com/alianisreyesr/ai-security-analyst)** | Deterministic log detection, MITRE ATT&CK mapping, bounded AI summaries | ✅ Active |
| **[Service Operations Command Center](https://github.com/alianisreyesr/service-operations-command-center)** | Incident intake, SLA targets, controlled transitions, audit events | ✅ Active |
| **[Retail Operations Data Platform](https://github.com/alianisreyesr/retail-operations-data-platform)** | DuckDB analytics pipeline with tested quality gates | ✅ Active |
| **[AI Document Intelligence Evaluator](https://github.com/alianisreyesr/ai-document-intelligence-evaluator)** | RAG and AI evaluation: citations, recall@k, groundedness | ✅ Active |

---

<div align="center">

**Built by [Alianis Reyes Reyes](https://www.linkedin.com/in/alianis-reyes-reyes/)**

Information Systems @ UPRM

*Every iteration of this project is a question: what would make this more trustworthy, more traceable, more useful in a real regulated environment? That question doesn't have a final answer — and that's exactly what keeps it interesting.*

</div>

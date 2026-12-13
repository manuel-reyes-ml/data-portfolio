# 📺 STREAMSMART OPTIMIZER — Stage 1 Project Scope v1.6

## AI-Powered Streaming Subscription Rotation Advisor
## "Spend Less, Watch More" — Intelligent Subscription Optimization Dashboard

**Document Version:** 1.6 (🎯 **v10.0 ALIGNMENT** — Stage-1 foundation; Supporting/backlog; 3-stage model; destination Applied AI Engineer → FDE. Prior v1.5 note archived below.)
**Last Updated:** August 10, 2026 · 🆕 December 9, 2026 (roadmap v10.0 **CORRECTION 70** — data placement & warehouse ruling; harness note on the project tree (C67/C69); local-model routing annotated (C68); additive, same version) · 🆕 December 13, 2026 (roadmap v10.0 **CORRECTION 73** — course take-order table re-synced (one master easy → advanced order, every roadmap course this project uses, C50/C66 fixes); additive except the re-synced course table, same version)  
**Status:** 📋 DRAFT — Awaiting Approval  
**Author:** Manuel Reyes  
**Stage:** 1 (Foundation) — evolves S1 → S2 → S3 within the v10.0 3-stage model.
**Strategic Priority:** ⭐ CONSUMER-FACING AI PROJECT — Real-World Pain Point + Personal Finance Domain

---


## 🎯 v10.0 ROADMAP ALIGNMENT & STAGE-EVOLUTION ARC — AUTHORITATIVE

> **This block governs.** Where anything below it conflicts (old stage numbers, retired titles, pre-v10.0 portfolio lists), **this block wins.**

**Aligned to:** Career Roadmap **v10.0 (2026 Market Realignment)**.

**Governing model:** **3 stages, not 5.** The retired 14-month "ML Engineer" stage is now an **embedded ML-literacy module inside Stage 3** (earned-overlay — ships only if it beats the baseline). The destination title is **Applied AI Engineer → Forward Deployed Engineer (FDE)**; the retired "Senior LLM Engineer" title is dropped. **This project is ONE system that evolves across stages — never rebuilt per stage.**

**Portfolio role:** 🧩 **Supporting — backlog** (production-grade) — Stage 1 of StreamSmart; consumer/personal-finance domain. In v10.0, **flagship vs supporting = size & emphasis, not a quality tier — every project is production-grade.** Lead projects get new tooling first and are updated continuously as skills grow.

**Stage-evolution arc:**

| Stage | Theme | This project's layer |
|---|---|---|
| **S1** | Foundation (GenAI-first core) | Advisory dashboard — content/pricing-API ingestion + subscription-optimization advisor. |
| **S2** | DE/AE hardening | Data platform — dbt models over content/pricing feeds, cost-optimization marts, Airflow, contracts, Docker/ECS. |
| **S3** | Applied AI (RAG/agentic + eval) | Agentic subscription manager — autonomous rotation with HITL + eval + Phoenix. |

- **Every project's S2 adds:** ingestion → **dbt-tested models (CI-gated)** → **data contracts** (Great Expectations) → warehouse/lakehouse → **Airflow** (idempotent runs) → Docker/**ECS** → monitoring + written **postmortem** → **semantic/metrics layer**.
- 🆕 **Data placement & warehouse (roadmap v10.0 CORRECTION 70).** The *warehouse/lakehouse* step above is **named per project, not assumed**: only **DataVault** runs a cloud warehouse — **Snowflake**, as a second dbt target for its S2 gold marts beside DuckDB; every other project stays on local **DuckDB / Postgres**, and its ADR says why. Three data classes decide where data lives: **synthetic** → public repo + CI · **licensed / private** (vendor terms forbid redistribution, or the owner's own personal data) → private local store — gitignored or a private repo — never committed or displayed raw · **regulated real** (participant data) → never leaves the employer's environment and never lands in a personal account or warehouse. For LLM routing, licensed and personal data run as `data_class="real"` (CORRECTION 68: Claude API or Azure OpenAI only). **This project:** the owner's own subscription and viewing history, and cached Watchmode/TMDB responses (API terms), are private → local and gitignored; the public demo profile is synthetic; Postgres (S2); **no cloud warehouse**.
- **Every project's S3 adds:** RAG/GraphRAG/agentic layer + **three-layer eval** (per-query metrics · trajectory tracing · drift vs frozen golden set) + **observability (Arize Phoenix, OTel-native, free)** + MCP + **HITL** on irreversible actions.

**Production standard (non-negotiable, ALL projects):** business-outcome headline · Mermaid diagram · **C4 Context diagram (+ Container view on lead flagships)** 🆕 · **`docs/adr/` — numbered, immutable Architecture Decision Records (context → decision → consequences)** 🆕 · Dockerfile · eval-metrics table · 15–30s demo GIF · "What I Learned" · **synthetic data only in public repos** · `pyproject.toml` + `uv.lock` + `src/` + `py.typed` + ruff + mypy · **structured logging (`structlog` over stdlib via `ProcessorFormatter`) + PII redaction processor · typed config (`pydantic-settings`, `SecretStr` credentials) · capped jittered retries (`stamina`)** · Conventional Commits · **🆕 `.pre-commit-config.yaml` — pinned hook set, enforced locally (v10.0 CORRECTION 21)**. *(🆕 C4 + ADR added per roadmap v10.0 CORRECTION 8, July 2026 — additive documentation discipline: the decision-and-defense artifacts Applied-AI/FDE interviews probe; same doc version, no structural change.)* **🆕 Toolchain (v10.0 CORRECTION 14, July 2026):** the C4 diagram and the Mermaid diagram come from **one source** — the architecture is modeled once in **Structurizr DSL** (`docs/architecture.dsl`, version-controlled) and the C4 Context/Container views are exported to **Mermaid** via `structurizr-cli` for the README, so the two never drift. Structurizr Lite is free and self-hosts in Docker (already required); model in Structurizr, render out to Mermaid. Additive; same doc version.* **🆕 Dual agentic harness (July 2026; CORRECTION 42):** every repo carries **both** harnesses — **`.opencode/`** and **`.claude/`** — generated from one shared prompt layer and governed by a single portable **`AGENTS.md`** contract, plus a **`hooks/guard.py`** `PreToolUse` guard that blocks `git commit`/`push` so every commit is human by construction. Concretely, `.opencode/` carries (`agents/` — subagent definitions where the filename becomes the agent name; `commands/` — `/`-invoked slash commands), plus **`AGENTS.md`** and **`opencode.jsonc`** at the root. This mirrors the existing `.cursor/rules/` setup rather than replacing it — OpenCode's `instructions[]` field can load `.cursor/rules/*.md` directly and combines them with `AGENTS.md`, so **one set of standards drives both harnesses** and neither drifts. Tooling discipline, not a portfolio artifact.* *🆕 (roadmap v10.0 CORRECTION 69 · ADR-0013, propagated by CORRECTION 70): `.cursor/` is retired — the shared rules now live in `.github/docs/prompts/rules/<name>.md`; OpenCode loads them through `instructions[]` and generated agent bodies, Claude Code through generated `.claude/rules/`. One set of standards still drives both harnesses. Text kept as recorded.*

> **🆕 Pre-commit standard (roadmap v10.0 CORRECTION 21, August 2026).** This repo carries a pinned `.pre-commit-config.yaml`. **Governing rule: the hook set is a strict *subset* of the CI gate — CI stays authoritative, and no check exists locally that does not also run in CI.** Hooks are pinned by `rev:`, never floating. **Tier A (this repo):** `pre-commit/pre-commit-hooks` (`trailing-whitespace`, `end-of-file-fixer`, `check-yaml`, `check-toml`, `check-added-large-files`, `check-merge-conflict`, `detect-private-key`) · `astral-sh/ruff-pre-commit` → **`ruff-check` (with `--fix`) placed *before* `ruff-format`**, because the linter's fix behaviour can emit changes that then need reformatting (note: the linter hook id is `ruff-check`; the retired bare `ruff` id is not used) · `astral-sh/uv-pre-commit` → **`uv-lock`**, which is what turns the CORRECTION 13 reproducible-build claim from an assertion into an enforced invariant · **`gitleaks`** for secret scanning. **Tier C (`commit-msg` stage):** `conventional-pre-commit` — the Conventional Commits standard above is now **enforced, not merely declared**; install with `pre-commit install --hook-type commit-msg`.
>
> **`mypy` is deliberately excluded from the hook set — CI-only.** The `mirrors-mypy` hook passes `--ignore-missing-imports` by default, which silently degrades third-party types to `Any` and produces different results than running mypy directly. If a local hook is ever wanted, it must be a `local` hook with `language: system` running `uv run mypy` with `pass_filenames: false`. **This exclusion is recorded as an ADR** — it is a decision with a tradeoff, not an omission.
>
> **Known risk — version drift (ADR-worthy).** `.pre-commit-config.yaml` pins tool versions *independently* of `uv.lock`, so upgrading ruff via uv leaves the hook on the old pin and local checks diverge from CI. Mitigation: `sync-with-uv` (or `sync-pre-commit-deps`) plus a scheduled `pre-commit autoupdate --freeze`.
>
> **`prek` — evaluated, not selected (falsifier recorded).** `prek` is a Rust drop-in alternative that reads this same config file and uses uv natively (adopted by CPython, FastAPI, Airflow, Ruff). It is *not* adopted now: `.pre-commit-config.yaml` is the artifact a reviewer recognises, and because prek reads that identical file the migration stays free and reversible. **Falsifier:** adopt if hook install/run time becomes a measured friction point against the 25 hrs/week schedule.
>
> **🆕 Python version — pinned (roadmap v10.0 CORRECTIONS 27–28, August 2026).** **Python 3.14 is the official floor for every project in this portfolio (`3.14+`).** It is pinned in one place per repo — `requires-python = ">=3.14"` in `pyproject.toml` — and every downstream tool reads from that single declaration: `[tool.ruff] target-version = "py314"`, `[tool.mypy] python_version = "3.14"`, the Dockerfile base image, and the CI matrix. **One source, no second place to drift.** ⚠️ **Enforcement:** a mismatch between any of those four and `requires-python` is a CI failure, not a lint warning — the same discipline `uv.lock` gets from the `uv-lock` hook under CORRECTION 21.
>
> ⚙️ **Two binding constraints on the pin.** **(a) Standard GIL build only — the free-threaded build (`python3.14t`) is explicitly NOT used.** Free-threading is where the C-extension wheel compatibility problems live, this portfolio has no CPU-bound multicore workload that would benefit, and debugging wheel availability is pure schedule tax against a 25 hrs/week budget with zero portfolio value. **(b) Airflow constraint-file caveat:** Airflow 3.2.0+ officially supports Python 3.14, but a known open issue reports the 3.14 constraint files being out of sync between the published Docker image and `pip`/`uv` install. **Documented workaround: fall back to the `constraints-3.13.txt` file for the Airflow service only** — this is a constraint-file selection, *not* a second Python version, and the interpreter stays 3.14. ⚠️ **Falsifier:** raise the floor only when a named dependency in a committed lockfile requires it, or when 3.14 leaves security support — **never to chase a release**; 3.15 ships October 2026 and is explicitly not adopted on release.
> **🆕 Language & AI last-mile standard (roadmap v10.0 CORRECTIONS 22–23, August 2026).** **Python and SQL are confirmed as the correct and sufficient primary languages** for this portfolio. **SQL is the single highest-signal language in DE postings**, and **PySpark is the capturable differentiator — reached through Python, not adopted as a separate language.** **Rust, Go, Java, Scala and standalone JavaScript were each evaluated and declined with recorded falsifiers**; JavaScript specifically as *redundant*, since TypeScript is a superset of it and the Stage-2 TypeScript sprint already covers that ground. **TypeScript is retained for the last mile only** — MCP protocol tooling and the AI application/UI layer. **This project stays Python-primary:** agent cores, retrieval, orchestration, evaluation and any long-horizon planning remain Python. ⚠️ **Falsifier:** revisit only if a target employer posts a JD naming a different primary language for the role being applied to. **No TypeScript layer scoped for this project at present.** ⚠️ **Falsifier:** revisit only if a UI deliverable is added to this project's scope by approval.
>
> ⚠️ **Evidence note — guardrail independently corroborated (August 2026).** The last-mile guardrail no longer rests solely on the sources that recommended the SDK. An independent practitioner review of the **AI SDK 7** release (June 2026) draws the same boundary unprompted: the SDK is strongest as a **TypeScript-first application layer**, and weaker where the core problem is multi-hour orchestration, language-agnostic workflows or deeply stateful agent planning — with the explicit note that teams deploying agents across **Python services, queues and data pipelines** should treat it as *an SDK layer, not an orchestration standard*. That is this portfolio's exact shape. Convergent and independently sourced; recorded as **directional**, per the CORRECTIONS 18–19 evidence standard.

---

## 📋 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Market Validation](#2-market-validation)
3. [Business Problem](#3-business-problem)
4. [Data Architecture](#4-data-architecture)
5. [Feature Framework](#5-feature-framework)
6. [Phase 1: Data Pipeline & Analytics Dashboard](#6-phase-1-data-pipeline--analytics-dashboard-weeks-1-3)
7. [Phase 2: AI-Powered Optimization Engine](#7-phase-2-ai-powered-optimization-engine-weeks-4-6)
8. [AI Guardrails](#8-ai-guardrails)
9. [Tech Stack](#9-tech-stack)
10. [CI/CD Pipeline](#10-cicd-pipeline)
11. [Project Structure](#11-project-structure)
12. [Success Metrics](#12-success-metrics)
13. [Risk Mitigation](#13-risk-mitigation)
14. [Timeline Summary](#14-timeline-summary)
15. [Project Evolution (3 Stages)](#15-project-evolution-3-stages)

---

## 1. Executive Summary

**StreamSmart Optimizer** is a consumer-facing AI-powered dashboard that helps households optimize their streaming subscriptions through intelligent rotation scheduling, cost-per-view analytics, and AI-driven recommendations. Users input their subscriptions and viewing habits; the system analyzes their data and recommends optimal rotation schedules to maximize content access while minimizing spend.

### Why This Project Matters

**36% of U.S. streaming subscribers** are already "hopping" between services to cut costs (Antenna Research, 2025). The average household spends **$52+/month** on streaming subscriptions (Reviews.org, 2026). Yet no existing tool combines **AI-powered rotation planning + unified content search + cost analytics + savings tracking** into one platform. People currently manage this with spreadsheets and calendar reminders.

### What Makes This Project Different

| Dimension | Typical Tutorial Project | StreamSmart Optimizer |
|-----------|--------------------------|----------------------|
| **Problem** | Fabricated scenario | Real consumer pain point (36% already rotate manually) |
| **Domain** | Generic dataset | Personal finance optimization (your expertise) |
| **Data Sources** | Single static CSV | User input + Watchmode API + TMDB API (live content data) |
| **AI Architecture** | Single provider, raw text | Provider-agnostic SDK (Gemini/OpenAI/Claude) |
| **AI Outputs** | Unstructured text responses | Pydantic-validated structured outputs (RotationPlan, SavingsReport) |
| **AI Features** | Basic chatbot | LLM SDK + optimization engine + NL content search + savings forecasting |
| **Guardrails** | None | Budget validation, recommendation disclaimers, cost accuracy checks |
| **Observability** | None | Token usage, cost tracking, latency monitoring per query |
| **User Experience** | Developer-only | Consumer-friendly Streamlit with guided setup wizard |
| **CI/CD** | None | GitHub Actions on every PR |

### Core Capabilities (Stage 1)

- **Subscription Tracker:** Input and manage active streaming subscriptions with pricing
- **Viewing Habit Logger:** Log what you watch, where, and how often (manual input)
- **Cost Analytics:** Cost-per-view, cost-per-hour, monthly spend breakdown with pandas
- **Content Search:** "Where can I watch X?" via Watchmode/TMDB API integration
- **AI Rotation Planner:** LLM analyzes your habits + content calendar → optimal rotation schedule
- **Savings Forecaster:** AI projects annual savings from recommended rotation plan
- **AI Chat Interface:** Natural language queries: "What's my cheapest way to watch Marvel shows?"
- **Structured Outputs:** Pydantic-validated AI responses (RotationPlan, SavingsReport, ContentSearch)
- **AI Observability:** Token usage, cost tracking, latency monitoring per query
- **Production Practices:** GitHub Actions CI, type hints, comprehensive testing

---

## 2. Market Validation

### 2.1 The Problem Is Massive and Growing

| Statistic | Source | Implication |
|-----------|--------|-------------|
| 36% of subscribers actively rotate services | Antenna Research (2025) | Huge addressable market already doing this manually |
| $52+/month average household streaming spend | Reviews.org (2026) | Significant cost that people want to optimize |
| 23% practice subscription rotation | Antenna Research (2025) | Proven behavior, no good tool exists |
| $200+/year wasted on unused subscriptions | CNET (2025) | Clear savings opportunity |
| 12 avg subscriptions per person (all types) | Industry data (2025) | Complexity demands management tooling |

### 2.2 Competitive Landscape & Gap Analysis

| Category | Examples | What They Do | What They DON'T Do |
|----------|----------|--------------|---------------------|
| **Subscription Trackers** | Rocket Money, Trim, Hiatus | Detect charges, help cancel | No rotation planning, no content awareness |
| **Streaming Aggregators** | JustWatch, Reelgood | Unified content search | Zero subscription management |
| **Rotation Advisors** | Seasons (iOS) | Schedule subscriptions by shows | No budget caps, no AI optimization, no cancel help |
| **Generic Calculators** | AgentCalc Stack Optimizer | Basic value scoring | No content data, no AI, no personalization |

### 2.3 The Whitespace StreamSmart Fills

```
┌──────────────────────────────────────────────────────────┐
│  NO EXISTING APP COMBINES:                                │
│                                                           │
│  ✅ AI-powered rotation scheduling                        │
│  ✅ Live content availability data (where to watch)       │
│  ✅ Cost-per-view analytics                               │
│  ✅ Usage-based optimization rules                        │
│  ✅ Savings tracking & forecasting                        │
│  ✅ Natural language content search                       │
│                                                           │
│  INTO ONE PLATFORM.                                       │
│  That's the gap. That's StreamSmart.                      │
└──────────────────────────────────────────────────────────┘
```

---

## 3. Business Problem

### 3.1 User Personas

**Primary:** Budget-conscious household (25-45) managing 3-6 streaming subscriptions, spending $40-80/month, aware they're overpaying but lacks tools/time to optimize.

**Secondary:** "Cord-cutter optimizer" who actively rotates but uses spreadsheets/calendar reminders — wants automation and content intelligence.

### 3.2 User Journey (Stage 1)

```
1. SETUP (5 min)
   └─ User enters: active subscriptions, monthly prices, what they watch

2. ANALYZE (instant)
   └─ Dashboard shows: cost breakdown, cost-per-view, usage patterns

3. SEARCH (on-demand)
   └─ "Where can I watch Severance?" → API returns streaming availability

4. OPTIMIZE (AI-powered)
   └─ AI analyzes habits → recommends rotation schedule + projects savings

5. TRACK (ongoing)
   └─ User logs viewing → savings tracker updates → rotation plan adapts
```

### 3.3 Questions the System Answers

| Category | Example Questions |
|----------|-------------------|
| **Cost Analysis** | "How much am I spending per hour of content watched?" |
| **Content Discovery** | "Where can I watch The Bear for the cheapest price?" |
| **Rotation Planning** | "Which services should I keep this month based on upcoming releases?" |
| **Savings Projection** | "How much would I save if I rotated Disney+ and Max every other month?" |
| **Usage Insights** | "Which subscription has the lowest watch time vs cost?" |
| **Optimization** | "What's the optimal 2-service rotation for my watchlist under $25/month?" |

---

## 4. Data Architecture

### 4.1 Data Sources

| Source | Type | What It Provides | API/Method |
|--------|------|-----------------|------------|
| **User Input** | Manual entry (Streamlit forms) | Subscriptions, prices, viewing logs | Session state |
| **Watchmode API** | REST API (free tier: 1,000 calls/month) | Streaming availability, where to watch | `httpx` async |
| **TMDB API** | REST API (free, non-commercial) | Movie/TV metadata, ratings, genres, release dates | `httpx` async |
| **Static Pricing DB** | YAML config | Current streaming service prices (updated manually) | Config file |

### 4.2 Data Models (Pydantic)

```python
# Core data models — all validated with Pydantic v2

class Subscription(BaseModel):
    """Active streaming subscription."""
    service_name: str                    # e.g., "Netflix"
    tier: str                            # e.g., "Standard with Ads"
    monthly_cost: Decimal                # e.g., 15.49
    billing_date: int                    # Day of month (1-28)
    status: Literal["active", "paused", "cancelled"]
    subscribed_since: date

class ViewingLog(BaseModel):
    """Single viewing session."""
    title: str                           # e.g., "Severance S2E01"
    service: str                         # e.g., "Apple TV+"
    date_watched: date
    duration_minutes: int                # How long watched
    content_type: Literal["movie", "series", "documentary"]
    completed: bool                      # Finished the episode/movie?

class ContentAvailability(BaseModel):
    """Where a title can be streamed (from Watchmode/TMDB)."""
    title: str
    tmdb_id: int
    services: list[StreamingSource]      # Which platforms have it
    content_type: str
    genres: list[str]
    rating: float | None

class RotationPlan(BaseModel):
    """AI-generated rotation recommendation."""
    recommended_active: list[str]        # Keep these this month
    recommended_pause: list[str]         # Pause these this month
    upcoming_content: list[ContentHighlight]  # Why keep/add each service
    monthly_cost: Decimal                # Projected cost
    annual_savings: Decimal              # vs keeping all active
    confidence: float                    # 0-1 confidence score
    reasoning: str                       # AI explanation

class SavingsReport(BaseModel):
    """AI-generated savings analysis."""
    current_monthly_spend: Decimal
    optimized_monthly_spend: Decimal
    monthly_savings: Decimal
    annual_savings: Decimal
    cost_per_hour_current: Decimal
    cost_per_hour_optimized: Decimal
    top_recommendations: list[str]
```

### 4.3 Storage Structure

```
data/
├── config/
│   ├── services.yaml              # Streaming service pricing database
│   └── settings.yaml              # App configuration
├── cache/
│   ├── watchmode/                 # Cached API responses (TTL: 24h)
│   └── tmdb/                      # Cached API responses (TTL: 24h)
└── sample/
    └── demo_profile.json          # Demo user profile for Streamlit Cloud

logs/
├── app.log                        # Streamlit app logs
├── api.log                        # External API call logs
└── ai/
    ├── queries.log                # LLM queries, tokens, cost, latency
    └── guardrails.log             # Guardrail activation logs
```

### 4.4 API Caching Strategy

```yaml
caching:
  watchmode:
    ttl: 86400  # 24 hours — content availability changes slowly
    storage: local JSON files
    rationale: "Free tier = 1,000 calls/month. Cache aggressively."
  tmdb:
    ttl: 86400  # 24 hours
    storage: local JSON files
    rationale: "Free API but rate-limited. Cache metadata."
  strategy: |
    1. Check cache first (by title ID + region)
    2. If miss → API call → cache result
    3. Background refresh for user's watchlist titles
    4. Graceful degradation if API unavailable (use cached data)
```

---

## 5. Feature Framework

### 5.1 Pre-Built Analytics (No API Key Required)

| ID | Feature | Description | Visualization |
|----|---------|-------------|---------------|
| **SS01** | Monthly Spend Dashboard | Total cost, per-service breakdown, trend over time | Bar chart + KPI cards |
| **SS02** | Cost-Per-View Calculator | $ per episode/movie watched per service | Horizontal bar chart |
| **SS03** | Cost-Per-Hour Metric | $ per hour of content consumed per service | Comparison chart |
| **SS04** | Usage Heatmap | Which days/times you watch each service | Calendar heatmap |
| **SS05** | Service Utilization Score | Watch hours / monthly cost ratio per service | Gauge charts |
| **SS06** | Subscription Timeline | Visual timeline of active/paused subscriptions | Gantt-style chart |
| **SS07** | Watchlist Coverage | % of your watchlist available on each active service | Stacked bar |

### 5.2 AI-Powered Features (Gemini SDK)

| ID | Feature | AI Implementation | Structured Output |
|----|---------|-------------------|-------------------|
| **AI01** | Smart Rotation Planner | LLM analyzes viewing habits + content releases → rotation schedule | `RotationPlan` model |
| **AI02** | Content Search | "Find sci-fi shows under $15/month effective cost" → queries APIs | `ContentAvailability` model |
| **AI03** | Savings Optimizer | AI reviews usage vs budget → optimal subscription combo | `SavingsReport` model |
| **AI04** | Cancel Timing Alert | "You haven't watched Disney+ in 18 days. Renewal in 5 days." | `AlertNotification` model |
| **AI05** | Content Cost Estimator | "Watching The Bear costs $5.67/episode based on your usage" | `CostEstimate` model |
| **AI06** | Natural Language Chat | Free-form questions about subscriptions, content, savings | `ChatResponse` model |

---

## 6. Phase 1: Data Pipeline & Analytics Dashboard (Weeks 1-3)

### Week 1: Setup + Data Pipeline

```yaml
deliverables:
  - Project scaffold with CI/CD (GitHub Actions)
  - Pydantic data models for all entities
  - Streaming services pricing database (YAML)
  - User input forms (Streamlit): subscriptions, viewing logs
  - Session state management for user data persistence
  - Watchmode API client with caching (httpx async)
  - TMDB API client with caching (httpx async)
  - Demo profile generator for Streamlit Cloud deployment
  - Unit tests for data models and API clients
  - Cursor AI .mdc rule files
```

### Week 2: Analytics Engine

```yaml
deliverables:
  - SS01-SS07 metric calculations (pure pandas)
  - Cost-per-view and cost-per-hour calculations
  - Service utilization scoring algorithm
  - Watchlist coverage analysis (cross-reference APIs)
  - Data validation and edge case handling
  - Unit tests for all metric calculations (>80% coverage)
```

### Week 3: Dashboard Pages

```yaml
deliverables:
  - Streamlit multi-page app structure
  - Page 1: 📊 Spend Overview (SS01, SS06)
  - Page 2: 📈 Value Analysis (SS02, SS03, SS05)
  - Page 3: 📺 Content Search (API-powered "Where to watch")
  - Page 4: 🎯 My Watchlist (coverage analysis, SS07)
  - Plotly interactive charts
  - Responsive filters (date range, service, content type)
  - Demo mode toggle (pre-loaded sample data)
```

---

## 7. Phase 2: AI-Powered Optimization Engine (Weeks 4-6)

### Week 4: AI Layer Foundation

```yaml
deliverables:
  - Provider-agnostic LLM abstraction (Gemini primary)
  - Pydantic structured output schemas (RotationPlan, SavingsReport, etc.)
  - AI context builder (formats user data + API data for LLM prompts)
  - System prompt engineering for financial optimization domain
  - Unit tests for all structured output schemas
```

### Week 5: AI Features

```yaml
deliverables:
  - AI01: Smart Rotation Planner implementation
  - AI02: Natural language content search
  - AI03: Savings Optimizer with scenario comparison
  - AI04: Cancel timing alert engine (rule-based + AI commentary)
  - AI05: Content cost estimator
  - AI06: Chat interface (Page 5)
  - Guardrails system (budget validation, disclaimer injection)
  - Guardrail unit tests (>90% coverage)
```

### Week 6: Polish & Deploy

```yaml
deliverables:
  - AI observability (token/cost/latency per query)
  - Page 5: 🤖 AI Optimizer (chat + rotation planner + savings)
  - README with GIF demo, architecture diagram, live demo link
  - Streamlit Cloud deployment (FREE)
  - Demo video (3-5 minutes)
  - Final CI/CD green, all tests passing
```

---

## 8. AI Guardrails

### 8.1 Financial Advice Disclaimer

```yaml
disclaimer:
  text: |
    ⚠️ StreamSmart provides data-driven suggestions to help you make informed 
    decisions about your streaming subscriptions. This is NOT financial advice.
    Always verify pricing directly with streaming providers before making changes.
  location: "Header of every AI response + app footer"
  enforcement: "Injected automatically by guardrail middleware"
```

### 8.2 Budget Validation

```yaml
budget_guardrails:
  - name: "Price Accuracy Check"
    rule: "AI recommendations must reference pricing from services.yaml (updated monthly)"
    action: "Flag if AI cites a price not in config"
  - name: "Savings Realism Check"
    rule: "Projected savings cannot exceed current total spend"
    action: "Reject and regenerate if savings > current spend"
  - name: "Service Existence Check"
    rule: "AI can only recommend services that exist in the pricing database"
    action: "Filter out hallucinated service names"
```

### 8.3 Query Scope Guardrails

```yaml
scope_guardrails:
  allowed_topics:
    - Streaming subscription optimization
    - Content availability and search
    - Cost analysis and savings projections
    - Rotation scheduling
  blocked_topics:
    - Investment advice
    - Non-streaming financial products
    - Piracy or illegal streaming
    - Personal data beyond subscriptions
  enforcement: "Pre-query classification → reject out-of-scope queries"
```

### 8.4 AI Response Validation

```yaml
validation:
  all_responses:
    - Must pass Pydantic schema validation
    - Must include disclaimer footer
    - Monetary values must be Decimal (not float)
    - Confidence score required (0-1)
  rotation_plans:
    - Must not exceed user's stated budget
    - Must reference actual available content (API-verified)
    - Must include reasoning for each recommendation
```

---

## 9. Tech Stack

### Data Pipeline

| Category | Technology | Rationale |
|----------|------------|-----------|
| Language | Python 3.14+ | Consistent with all portfolio projects |
| Data Processing | **Polars** (default engine) · pandas, numpy *(boundary-scoped: plotting hand-off)* | Analytics engine. ⚠️ Honest framing: the dataset here is small, so **this is a consistency decision, not a performance one** — the point is that one engine policy holds across every repo (CORRECTION 35) |
| Data Validation | Pydantic v2 | Type-safe models + AI structured outputs |
| API Client | httpx (async) | Same pattern as Attention-Flow Catalyst |
| Configuration | YAML | Service pricing database |
| Caching | Local JSON | API response caching (TTL-based) |
| Testing | pytest | Comprehensive test suite |
| Linting | Ruff, mypy | Code quality |
| CI/CD | GitHub Actions | Automated on every PR |

### Dashboard

| Category | Technology | Rationale |
|----------|------------|-----------|
| Web Framework | Streamlit | Consistent with portfolio ecosystem |
| Charts | Plotly | Interactive visualizations |
| **AI (Primary)** | **Gemini SDK** (provider-agnostic abstraction) | SDK-first architecture |
| **Structured Outputs** | **Pydantic v2** | Type-safe AI responses |
| **AI Observability** | **LangSmith + Python logging (token/cost/latency tracking)** | Production tracing & monitoring |
| Hosting | Streamlit Cloud (FREE) |
| **AI Evaluation** | **DeepEval (recommendation quality, answer relevancy metrics)** |
| **Containerization** | **Docker (Dockerfile for deployment)** | Live demo for recruiters |

### External APIs

| API | Use Case | Tier | Rate Limit |
|-----|----------|------|------------|
| **Watchmode** | Streaming availability (where to watch) | Free | 1,000 calls/month |
| **TMDB** | Movie/TV metadata, ratings, genres | Free (non-commercial) | ~40 req/10 sec |

---

## 10. CI/CD Pipeline

```yaml
# .github/workflows/ci.yml
name: CI Pipeline
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v6
        with: { enable-cache: true, python-version: '3.14' }
      - run: uv sync --frozen --all-extras
      - run: uv run ruff check src/ tests/
      - run: uv run mypy src/ --ignore-missing-imports
      - run: uv run pytest tests/ -v --cov=src --cov-report=term-missing
```

---

## 11. Project Structure

> 🆕 **Harness lines superseded — roadmap v10.0 CORRECTIONS 67 & 69 (ADR-0010 · ADR-0013), propagated by CORRECTION 70.** `.cursor/` is retired: rule sources live in `.github/docs/prompts/rules/<name>.md` (generated into `.claude/rules/` and the OpenCode agent bodies), command bodies in `.github/docs/prompts/commands/`, plan artifacts in `.github/plans/`; there is no `.cursorignore` and no Cursor hook, and a `.cursor/rules/…` reference anywhere in this document resolves to `.github/docs/prompts/rules/…`. Roles: **Claude Code plans and reviews; OpenCode executes, on code and synthetic data only.** Scaffold the harness from `project-scaffold.md` in `learning_journey`, not from the harness lines below, which are kept as recorded.

```
streamsmart-optimizer/
├── .cursor/
│   ├── rules/                    # Production standards (version-controlled)
│   │   ├── git-workflow.mdc      # alwaysApply: true — branch, commit, PR conventions
│   │   ├── learning-mode.mdc     # alwaysApply: true — learning patterns, skill progression
│   │   ├── python-production-standards.mdc  # alwaysApply: true — code style, types, testing
│   │   ├── streamlit-patterns.mdc    # Auto-attached: app/**/*.py
│   │   ├── ai-sdk-patterns.mdc       # Auto-attached: src/ai/**/*.py
│   │   └── evaluation.mdc           # Auto-attached: tests/test_eval.py
│   ├── commands/                 # Repeatable agent workflows (/command-name)
│   │   ├── draft-issue.md        # /draft-issue <goal>
│   │   ├── task-brief.md         # /task-brief <issue#>
│   │   ├── pr-prep.md            # /pr-prep
│   │   ├── review.md             # /review
│   │   ├── test.md               # /test
│   │   ├── eval.md               # /eval
│   │   └── commit-msg.md         # /commit-msg
│   ├── hooks/                    # Auto-run scripts
│   │   └── format.sh             # Auto-format (`ruff format` + `ruff check --fix`) after agent edits — black retired per CORRECTION 21
│   ├── hooks.json                # Hook configuration
│   └── # (no plans/ — 🆕 ADR-0002, Sept 2026: Gate 1 task briefs relocated to
│     #  .github/plans/ so both harnesses read and write one harness-neutral path.
│     #  OpenCode's plan-cloud agent is edit-denied everywhere EXCEPT that glob.)
├── .cursorignore                 # Excludes data/logs/venv from Cursor indexing
├── .opencode/                    # OpenCode side of the dual harness (mirrors .cursor/; portable across editors)
├── .claude/                      # Claude Code side — generated from the same shared prompt layer
├── hooks/guard.py                # PreToolUse — blocks git commit/push; commits stay human
│   ├── agents/                   # subagent defs — filename = agent name (per OpenCode spec)
│   │   ├── docs-fix.md           # repairs drift in README / scope docs
│   │   ├── docs-sync.md          # keeps the 3 public docs aligned to the roadmap
│   │   ├── eval-guardian.md      # guards the eval-first blocking gates
│   │   ├── learn.md              # explain-before-merge; enforces "no vibe coding"
│   │   ├── pattern-scout.md      # finds prior art in-repo before new code
│   │   └── security-auditor.md   # secrets / dependency / config audit
│   ├── commands/                 # slash commands — /review, /test, /commit-msg, ...
│   │   ├── commit-msg.md
│   │   ├── draft-issue.md
│   │   ├── eval.md
│   │   ├── labels.md
│   │   ├── pr-prep.md
│   │   ├── readme.md
│   │   ├── review.md
│   │   ├── task-brief.md
│   │   └── test.md
│   ├── .gitignore                # ignores node_modules/ (harness deps are installed, not committed)
│   ├── package.json              # pinned OpenCode plugin dependencies
│   └── package-lock.json         # committed — reproducible harness
├── AGENTS.md                     # standing instructions; combined with opencode.jsonc instructions[]
├── opencode.jsonc                # harness config — model routing, permissions, instructions[]
├── .github/
│   ├── plans/                    # 🆕 ADR-0002 — Gate 1 task briefs, one per Issue,
│   │   │                         #  committed as evidence of plan-then-execute
│   │   └── issue-XX-task-brief.md  # frontmatter status: PROPOSAL until I approve by hand
│   ├── templates/                # Production workflow templates
│   │   ├── issue_template.md     # GitHub Issue format
│   │   ├── project_labels.md     # Approved labels + definitions
│   │   ├── pull_request_template.md  # PR body format
│   │   └── cursor_task_brief.md  # Agent execution contract
│   └── workflows/ci.yml
├── config/
│   ├── services.yaml              # Streaming service pricing DB
│   ├── settings.yaml              # App configuration
│   └── # (no logging.yaml — 🆕 CORRECTION 16: logging is configured in
│                                 #  src/observability/logging.py, not YAML dictConfig)
├── data/
│   ├── cache/                     # API response cache (gitignored)
│   │   ├── watchmode/
│   │   └── tmdb/
│   └── sample/
│       └── demo_profile.json      # Demo user data
├── logs/                          # Application logs (gitignored)
│   ├── app.log
│   ├── api.log
│   ├── evaluation/                # ⭐ DeepEval evaluation results
│   └── ai/
│       ├── queries.log
│       └── guardrails.log
├── src/
│   ├── __init__.py
│   ├── py.typed                   # PEP 561 — type hint support marker
│   ├── observability/           # 🆕 CORRECTION 16
│   │   ├── __init__.py
│   │   └── logging.py          # configure_logging() + redact_pii processor
│   ├── models/
│   │   ├── __init__.py
│   │   ├── subscription.py        # Subscription, ViewingLog models
│   │   ├── content.py             # ContentAvailability, StreamingSource
│   │   └── optimization.py        # RotationPlan, SavingsReport
│   ├── api/
│   │   ├── __init__.py
│   │   ├── watchmode.py           # Watchmode API client (async)
│   │   ├── tmdb.py                # TMDB API client (async)
│   │   └── cache.py               # TTL-based response caching
│   ├── analytics/
│   │   ├── __init__.py
│   │   ├── cost_metrics.py        # SS01-SS03: spend & cost-per analytics
│   │   ├── usage_metrics.py       # SS04-SS05: usage patterns
│   │   └── coverage.py            # SS06-SS07: watchlist coverage
│   ├── ai/
│   │   ├── __init__.py
│   │   ├── provider.py            # Provider-agnostic LLM abstraction
│   │   ├── schemas.py             # Pydantic AI response models
│   │   ├── context_builder.py     # Formats user data for LLM prompts
│   │   ├── guardrails.py          # Governance as code (testable)
│   │   └── observability.py       # Token/cost/latency tracking
│   └── utils/
│       ├── __init__.py
│       ├── config.py              # YAML config loader
│       └── logger.py              # Logging configuration
├── app/
│   ├── main.py                    # Streamlit entry point
│   ├── pages/
│   │   ├── 1_📊_Spend_Overview.py
│   │   ├── 2_📈_Value_Analysis.py
│   │   ├── 3_📺_Content_Search.py
│   │   ├── 4_🎯_My_Watchlist.py
│   │   └── 5_🤖_AI_Optimizer.py
│   └── components/
│       ├── input_forms.py         # Subscription & viewing log forms
│       ├── charts.py              # Reusable Plotly chart components
│       └── ai_chat.py             # AI chat interface component
├── tests/
│   ├── conftest.py                # Shared fixtures, mock API responses, test data
│   ├── test_models.py
│   ├── test_api_clients.py
│   ├── test_analytics.py
│   ├── test_ai_schemas.py
│   ├── test_ai_guardrails.py
│   ├── test_eval.py               # ⭐ DeepEval AI quality evaluation tests
│   └── eval_dataset.json          # ⭐ 30+ recommendation query-response pairs for evaluation
├── Dockerfile                     # Container definition for deployment
├── .dockerignore                  # Excludes .git, logs, data/cache, tests from image
├── .env.example                   # Required environment variables template
├── .gitignore
├── CONTRIBUTING.md                # Branch naming, commit style, PR process
├── LICENSE                        # MIT License
├── Makefile                       # make test, make lint, make eval, make docker-build
├── .pre-commit-config.yaml        # pinned hook set; strict subset of CI (CORRECTION 21)
├── pyproject.toml                 # Project metadata, dependencies, tool config (PEP 621)
├── uv.lock                         # committed lockfile — deterministic installs; `uv sync --frozen` in CI/Docker
├── docs/                           # architecture + decision records (v10.0 CORRECTION 8/14)
│   ├── architecture.dsl            # Structurizr DSL — single C4 model source; exported to Mermaid via structurizr-cli
│   └── adr/                        # numbered, immutable ADRs (context → decision → consequences)
│       ├── 0001-record-architecture-decisions.md
│       └── 0002-....md             # one file per architecturally-significant decision
└── README.md
```

---

## 12. Success Metrics

### Phase 1 (Pipeline + Dashboard)

| Metric | Target |
|--------|--------|
| All data models validated | ✅ Pydantic schemas pass |
| API clients working | Watchmode + TMDB with caching |
| SS01-SS07 metrics calculating | ✅ All 7 working |
| Dashboard pages rendering | 4/4 (analytics pages) |
| Demo mode functional | ✅ Pre-loaded sample profile |
| Test coverage | >80% |
| CI pipeline | Green |

### Phase 2 (AI Optimizer)

| Metric | Target |
|--------|--------|
| AI features working | AI01-AI06 |
| Structured outputs | 100% Pydantic-validated |
| Provider switching | Gemini ↔ OpenAI works via config |
| AI observability | Token/cost/latency logged per query |
| Guardrail test coverage | >90% |
| Financial disclaimers | 100% of AI responses |
| Deployment | Live on Streamlit Cloud |
| Page load time | <3 seconds |
| Demo GIF | In README |
| Demo video | 3-5 minutes |

### Portfolio Impact

| Platform | Goal |
|----------|------|
| **GitHub** | Professional README with GIF, live demo link, architecture diagram, market data |
| **LinkedIn** | Launch post: "36% rotate manually — I built an AI tool to do it smarter" |
| **Streamlit Cloud** | Live public demo (sample data) |
| **Resume** | "Built AI-powered streaming subscription optimizer serving real consumer need" |

---

## 13. Risk Mitigation

| Risk | Mitigation |
|------|------------|
| Watchmode free tier limits (1K/month) | Aggressive caching (24h TTL), batch queries, fallback to TMDB |
| TMDB rate limits | httpx with rate limiting, retry logic, local cache |
| AI hallucinating service prices | Guardrail validates against services.yaml pricing DB |
| AI recommending non-existent services | Filter against known service list before response |
| API downtime | Graceful degradation — dashboard works with cached/manual data |
| Provider lock-in | Provider-agnostic abstraction layer (swap via config) |
| AI cost overruns | Token/cost observability, rate limits, caching |
| Price data staleness | Monthly manual update cycle + last-updated timestamp displayed |
| Scope creep into subscription automation | Hard boundary: advisory only in Stage 1 (no account actions) |

---


### AI Evaluation Layer (2026 Production Requirement)

Every AI-powered feature includes measurable quality evaluation using DeepEval.

**Framework:** DeepEval (pytest-compatible, open-source)  
**Install:** `uv add deepeval`

| Metric | What It Measures | Target Score |
|--------|-----------------|-------------|
| Answer Relevancy | Does the AI response address the user's question? | > 0.8 |
| Faithfulness | Is the response grounded in provided context? | > 0.85 |
| Hallucination | Does the output contain fabricated info? | < 0.15 |

**Implementation:**
- Evaluation test cases live in `tests/test_eval.py`
- Run with: `deepeval test run tests/test_eval.py`
- Results logged to `logs/evaluation/` for README metrics
- CI pipeline includes evaluation gate (fail build if scores drop)

**Why This Matters for Portfolio:**
Hiring managers in 2026 specifically scan for evaluation-driven development.
Adding measurable AI quality metrics signals production maturity beyond typical junior portfolios.


### Docker Support (Containerization)

**Dockerfile** provided for reproducible local development and deployment.

```dockerfile
# Dockerfile
FROM python:3.14-slim
WORKDIR /app
# uv (Astral) — pinned binary from the official image; lockfile-strict install
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev
COPY . .
EXPOSE 8501
CMD ["uv", "run", "streamlit", "run", "app/Home.py", "--server.port=8501"]
```

**`.dockerignore`** (keeps image small and secure):
```
.git
.gitignore
.github/
.cursor/
.env
.env.example
*.md
LICENSE
CONTRIBUTING.md
Makefile
tests/
logs/
data/cache/
__pycache__/
*.pyc
.pytest_cache/
.venv/
```

**Run locally:**
```bash
docker build -t streamsmart-optimizer .
docker run -p 8501:8501 --env-file .env streamsmart-optimizer
```

**Why This Matters for Portfolio:**
Docker appears in 60%+ of AI/ML job postings. Including a Dockerfile
shows deployment readiness — critical for Junior AI Engineer applications.


---

## 14. Timeline Summary

```
Week 1 ──── Week 2 ──── Week 3 ──── Week 4 ──── Week 5 ──── Week 6
  │           │           │           │           │           │
  ▼           ▼           ▼           ▼           ▼           ▼
Setup       Analytics   Dashboard   AI Layer    AI Features  Deploy
Models       Engine      Pages     Foundation   Rotation     Polish
APIs         Metrics     Charts    Structured   Savings      Demo
Cache        Tests       Filters   Outputs      Chat         README

├──────── Phase 1: Pipeline ──────┼──────── Phase 2: AI Engine ────────┤
     + Analytics Dashboard               + AI Optimization Features
```

### Key Milestones

| Week | Milestone |
|------|-----------|
| **Week 1** | ✅ Data models, API clients, caching — CI green |
| **Week 3** | ✅ All 4 analytics dashboard pages rendering with data |
| **Week 6** | ✅ AI optimizer deployed to Streamlit Cloud, README with GIF |

---

## 15. Project Evolution (3 Stages)

This project evolves through the roadmap's **3 stages (v10.0)** — one system, never rebuilt per stage:

| Stage | Role (v10.0) | Enhancements |
|-------|------|--------------|
| **S1 (THIS SCOPE)** | Foundation (GenAI-first core) | Advisory dashboard + AI rotation planner + content search |
| **S2** | DE/AE hardening | AWS deployment, PostgreSQL, **dbt models + contracts**, Airflow price-monitoring pipeline, Kafka ingestion, vector DB for content similarity |
| **S3** | Applied AI (agentic + eval) | Agentic rotation via **LangGraph orchestrator-workers** (cancel / resubscribe / content-scout) with **mandatory human checkpoint before any action**; **MCP** + Playwright browser automation; LLM-as-judge eval gate + Phoenix tracing. ML prediction (churn / collaborative-filtering) folds in here as an **earned-overlay**. **Never stores credentials, never enters payment.** *Optional beyond-portfolio: multi-tenant SaaS, monetization, mobile.* |

### Stage 1 → S3 Evolution (3-stage model)

```
STAGE 1 (NOW):          "Tell me what to do" (Advisory AI)
  │
  │   Skills to build: AWS, Vector DBs, RAG, ML, LangGraph, MCP, A2A
  │
  ▼
STAGE 3 (FUTURE):       "Do it for me" — agentic, with mandatory human approval
```

**The Stage 1 advisory version seeds every future capability.** The rotation planning logic, content data pipeline, and savings models all carry forward into the full agentic platform.

---

## ✅ Approval Checklist

- [ ] Data models correctly defined (Subscription, ViewingLog, RotationPlan, SavingsReport)
- [ ] API strategy confirmed (Watchmode free tier + TMDB + caching)
- [ ] AI architecture aligned with portfolio ecosystem (same SDK patterns as DVA, ODI, AFC)
- [ ] Guardrails scoped (financial disclaimers, price validation, scope limits)
- [ ] Stage 1 boundary clear: advisory only, no account automation
- [ ] Timeline realistic (6 weeks at 25 hrs/week)
- [ ] Scope appropriately focused on Stage 1 (S2/S3 layers deferred, not built now)

---

## Quick Reference

```
┌─────────────────────────────────────────────────────────────┐
│         STREAMSMART OPTIMIZER v1.0 (Stage 1)                 │
│     ⭐ Consumer-Facing AI + Personal Finance Domain          │
│     "Spend Less, Watch More" — Subscription Optimization     │
├─────────────────────────────────────────────────────────────┤
│  📺 DATA SOURCES                                             │
│     • User input (subscriptions, viewing logs)               │
│     • Watchmode API (streaming availability)                 │
│     • TMDB API (content metadata, ratings)                   │
│     • Static pricing database (YAML config)                  │
├─────────────────────────────────────────────────────────────┤
│  📊 ANALYTICS (No API Key Required)                          │
│     • 7 pre-built metrics (SS01-SS07)                        │
│     • Cost-per-view, cost-per-hour calculations              │
│     • Service utilization scoring                            │
│     • Watchlist coverage analysis                            │
├─────────────────────────────────────────────────────────────┤
│  🤖 AI FEATURES (2026 Production Patterns)                   │
│     • LLM SDK (Gemini primary, OpenAI/Claude supported)      │
│     • Provider-agnostic abstraction layer                    │
│     • Pydantic-validated structured outputs                  │
│     • AI01-AI06: Rotation, Search, Savings, Alerts, Chat     │
│     • Financial disclaimer guardrails                        │
│     • AI observability (tokens, cost, latency per query)     │
├─────────────────────────────────────────────────────────────┤
│  🔧 ENGINEERING                                              │
│     • httpx async API clients with caching                   │
│     • Python logging + AI observability                      │
│     • GitHub Actions CI                                      │
│     • Streamlit Cloud deployment (FREE)                      │
│     • Test coverage >80%                                     │
├─────────────────────────────────────────────────────────────┤
│  🎯 MARKET VALIDATION                                        │
│     • 36% of subscribers already rotate manually             │
│     • $52+/month avg household streaming spend               │
│     • No existing tool combines AI + content + optimization  │
│     • Clear consumer pain point with finance domain tie-in   │
├─────────────────────────────────────────────────────────────┤
│  ⏱️ TIMELINE                                                 │
│     • 6 weeks total (25 hrs/week)                            │
│     • Phase 1: Pipeline + Dashboard (Weeks 1-3)              │
│     • Phase 2: AI Optimizer + Deploy (Weeks 4-6)             │
└─────────────────────────────────────────────────────────────┘
```

---


## Production README Standard

> **v8.2 Cross-Project Standard:** Every project README must include these elements to meet production-grade portfolio quality.

### README Presentation Order — ① Production · ② Cost · ③ Architecture

> **🆕 Roadmap v10.0 CORRECTION 18.** The README **leads with these three headings, in this order**, and every résumé bullet written beneath this project answers one of the three. Anything answering none is cut. **This adds no artifact and removes none** — every element in the standard above still ships; only the order they are met in, and the language on top, changes. Cost to adopt: **$0**.

> 🔒 **Personal-finance rule:** no personal account data, balances, or real subscription records in the public repo — synthetic fixtures only.

| # | Heading | What goes under it | What does *not* |
|---|---------|--------------------|-----------------|
| **①** | **Production** | Deploy path, eval/test gates, and — if it has real users — retention and failure behaviour. Backlog-tier: honesty about deployment status beats an inflated Production section. | A stack list is not a production claim. If nothing depends on it and nothing watches it, it is not in production — say so and move the content to Architecture. |
| **②** | **Cost** | Runtime and inference cost per run, and the *user-facing* saving the optimiser identifies stated as a **methodology**, not as a personal figure. | A number with no mechanism. And never a speed/cost win without its reliability disclosure — state the SLA the change held to. A win that hides a regression is the bait-and-switch reviewers watch for. |
| **③** | **Architecture** | ADR set + C4 Context; the ingestion → normalise → detect → recommend boundary. | Diagrams shown without the decision behind them. The ADR is what turns a diagram into evidence of judgement. |

**Everything else in the standard follows these three** — evaluation-metrics table, 15–30s demo GIF, "What I Learned", Conventional Commit history. Order changes; content does not.

**Résumé bullets beneath this project:** `Action + What + Outcome + Proof`, carrying the three senior components — *a named metric against a baseline · the method · the scope*. Cap at **4–6 bullets**; if a bullet cannot answer *"so what?"* quickly, cut it.

> **Honesty discipline (binds above the formula).** Use numbers **only when they can be defended in an interview**. Where a metric cannot be shared, substitute scale and reliability outcomes — tables, jobs, refresh cadence, incidents, users. **Never invent a figure to fill the shape**; a fabricated metric is a failed technical screen with extra steps.

> **📄 Diagrams stay in the repo.** The Mermaid and C4 diagrams render natively on GitHub and belong in this README. They must **never** be pasted onto a résumé — ATS parsers skip images entirely, which is a documented failure mode on data-engineering résumés. The résumé carries the *text* of the architecture (named components, deploy path, contracts) and a link here.

| Element | Description | Format |
|---------|-------------|--------|
| **Mermaid Architecture Diagram** | System flow rendered inline on GitHub — no external images needed | ```` ```mermaid ```` code block |
| **Dockerfile** | Containerized local setup for reproducibility | `Dockerfile` in project root |
| **Evaluation Metrics Table** | DeepEval + pytest results summary showing AI quality measurements | Markdown table in README |
| **Demo GIF** | 15-30 second walkthrough of key functionality | Embedded GIF in README hero section |
| **"What I Learned" Section** | Key technical takeaways, patterns discovered, and challenges overcome | README section before footer |
| **C4 Diagrams** 🆕 | Context (Level 1) on every project; Container (Level 2) on lead flagships — generated from one Structurizr DSL source | `docs/architecture.dsl` + exported image |
| **Architecture Decision Records (ADR)** 🆕 | Numbered, immutable log: context → decision → consequences, with rejected alternatives | `docs/adr/` (MADR or Nygard — pick ONE) |

### Architecture Diagram (Mermaid)

```mermaid
flowchart LR
    A[👤 User Input - Subscriptions + Habits] --> B[Analytics Engine - pandas]
    B --> C[📊 Cost Dashboard]
    C --> C1[Cost-per-View]
    C --> C2[Monthly Spend]
    C --> C3[Savings Projections]
    D[🔍 Content Search Query] --> E[Watchmode + TMDB APIs]
    E --> F[Where Can I Watch X?]
    A --> G[🤖 AI Rotation Planner]
    G --> H[LLM SDK - Gemini/OpenAI/Claude]
    H --> I[Pydantic RotationPlan Output]
    I --> J[📅 Optimal Rotation Schedule + Savings]
    H --> K[LangSmith Observability]
```

> **Why Mermaid?** Renders directly in GitHub README — no PNG files to maintain, stays in sync with code, signals architectural thinking to recruiters. Recruiters see the diagram without clicking external links.

---

**Document Status:** 📋 DRAFT (v1.2 — SDK-First AI Architecture + pyproject.toml + 2026 Production Patterns)  
**Date:** April 03, 2026  
**Stage:** 1 (Foundation) — evolves S1 → S2 → S3 within the v10.0 3-stage model.
**Total Timeline:** 6 weeks

*"Real consumer pain point + Finance domain expertise + SDK-first AI + Structured outputs + Live content APIs = Portfolio project that recruiters AND users actually care about"* 🚀
---

## Skills Required (Roadmap Alignment — v10.0)

*Maps roadmap **v10.0** skills to how **this specific project** uses them. ✅ = already in hand / built at this stage. Skills escalate **within** the project (S1→S2→S3) — the system is never rebuilt.*

| Skill | Stage | How this project uses it |
|-------|-------|--------------------------|
| Python, pandas, Pydantic v2 | S1 ✅ | Core models, analytics engine |
| **Polars** | ⬆️ S2 | Default engine for SS01–SS07 metric computation; pandas at the plotting boundary (CORRECTION 35) |
| LLM SDK, Streamlit | S1 ✅ | Advisory dashboard + rotation planner |
| Content/pricing API ingestion (Watchmode/TMDB) | S1 ✅ | The data source |
| Ollama (local LLM) | S1 ✅ | Privacy-preserving recommendations 🆕 *(superseded — CORRECTION 68, via C70: the owner's own viewing and subscription data runs as `data_class="real"` → Claude API or Azure OpenAI; a local model, if kept, runs on the synthetic demo profile only. Text kept as recorded.)* |
| Docker, pytest, ruff, mypy, GitHub Actions | S1 ✅ | Production standard |
| dbt + data contracts | S2 | Content/pricing models + cost-optimization marts |
| Airflow, Kafka, Terraform | S2 | Content-monitoring pipeline; ingestion; reproducible infra |
| AWS (S3, ECS, RDS), PostgreSQL, Redis | S2 | Cloud infra + production data layer |
| Vector DB (Pinecone), RAG | S2 | Content similarity |
| LangGraph orchestrator-workers + **mandatory HITL** | S3 | Rotation agent — human approves **every** action |
| MCP + Playwright (approval-gated browser actions) | S3 | Cancel/resubscribe with screenshot audit; **never enters payment** |
| LLM-as-judge eval + LangSmith/Phoenix tracing | S3 | CI eval gate + trajectory debugging |


> **Stage-1 lens:** only the S1 ✅ rows are built here. **Backlog project** — sequence behind the lead trio (DataVault → PolicyPulse → Crucible).

---

## 📚 Courses & Certifications — take-order table (v10.0 reference)

*Synced to roadmap **v10.0** (through CORRECTION 72) — 🆕 **re-synced by CORRECTION 73** (13 Dec 2026). **The table is ordered: take them top to bottom.** Numbering is continuous across all three stages — #1 is the next thing to start, not the first item of an unordered list. **One master order, filtered to this project:** stage first (S1 → S2 → S3); inside a stage, beginner before intermediate before advanced, except where the roadmap already rules otherwise — a pull-forward (dbt Fundamentals in plan Weeks 5–6 and the dbt Certified Developer Path from Week 11, CORRECTION 56; Pre-processing in S1 per the Build Progression), a stated prerequisite, or an exam placed straight after the course that prepares it. **Level** is the provider's own label where marked (P), otherwise inferred from prerequisites and content; exams and books carry none. Progress lives in the roadmap's done-cells and is not copied here, so this table cannot drift from it. Names match the roadmap's stage tables. 🎖️ = committed certification; ⏸️ = conditional, taken only on a named trigger and **never stacked**; 🔭 = watchlist, 0 hours. **All certifications are self-funded — seven committed ≈ $904** (the Claude exam moved to conditional — CORRECTION 50; was eight ≈ $1,029); ceiling ≈ $1,594 with one Claude exam, ≈ $1,719 with both. The shipped production-grade project is the primary hiring signal — certs are tiebreakers.*

### 🎓 Take-order — StreamSmart (consumer AI, backlog)

| # | Course / Certification | Source | Cost | Stage | Level | Why here, in this position |
|---|---|---|---|---|---|---|
| 1 | Python for Everybody Specialization | Coursera · U. Michigan | Free (audit) | S1 | Beginner | Language floor — everything below assumes it. |
| 2 | Mode Analytics SQL Tutorial | Mode | Free | S1 | Beginner | SQL fluency first — the most load-bearing skill in DE/AE postings. |
| 3 | Introduction to Git and GitHub | Coursera · Google | Free (audit) | S1 | Beginner | Branch → PR → self-review. |
| 4 | uv — Python Packaging & Environments | Astral docs + Sweigart quickstart | Free | S1 | Beginner | Before the first commit. |
| 5 | Pre-Commit Hooks — Molin four-part series | Blog series | Free | S1 | Beginner | Hooks before history. |
| 6 | Architecture Documentation: C4 + ADR | c4model.com + AWS Prescriptive Guidance | Free | S1 | Intermediate | Before the first architecture decision, so ADR-0001 is written properly rather than back-filled. |
| 7 | Docker for Beginners with Hands-on Labs | KodeKloud | Free | S1 | Beginner | Containerize. |
| 8 | dbt Fundamentals | dbt Labs | Free | S2 row 5 · taken in S1, plan Weeks 5–6 (C56) | Beginner | Cost-optimization marts. |
| 9 | CS50P — Introduction to Programming with Python | HarvardX | Free | S1 | Beginner | Unit tests and debugging — a gate is only as trustworthy as its tests. |
| 10 | AI Python for Beginners | DeepLearning.AI | Free | S1 | Beginner | Python for prompts and API calls — the bridge to the advisor. |
| 11 | 30 Days of Streamlit | Streamlit | Free | S1 | Beginner | The app surface. |
| 12 | 30 Days of AI Challenge | Streamlit | Free | S1 | Beginner | Chat UI for the advisory dashboard. |
| 13 | Building with the Claude API | Anthropic Academy | Free | S1 | Intermediate | Structured outputs for the recommendation surface. |
| 14 | 🎖️ **AI-901** Azure AI Fundamentals | Microsoft · Pearson VUE | **$99** ✅ | S1 · Q2, plan Weeks 13–14 (C58) | — | Shared with the lead projects; nothing StreamSmart-specific. 🆕 *C58: exam in Q2, plan Weeks 13–14.* |
| 15 | ⏸️ **AB-620** AI Agent Builder Associate | Microsoft | ~$165 — **CONDITIONAL** | S1–S2 | — | **Not by default.** |
| 16 | ⚡ Dataframe Engine Boundary — Polars-first pipelines | Polars User Guide (roadmap S2 row 6.5) | Free | S2 | Intermediate | Metric computation. ⚠️ **Honest framing: a consistency decision, not a performance one** — the dataset is small; the point is one engine policy across every repo. |
| 17 | Astronomer Academy — Airflow 101 + DAG Authoring | Astronomer | Free | S2 | Intermediate | Scheduled content/pricing ingestion. |
| 18 | Apache Kafka 101 | Confluent Developer | Free | S2 | Beginner | API/content ingestion patterns. |
| 19 | Terraform Fundamentals | HashiCorp Developer | Free | S2 | Beginner | Infrastructure. |
| 20 | 🎖️ **DP-700** Fabric Data Engineer | Microsoft | **$165** ✅ | S2 | — | Shared committed cert; carries over. |
| 21 | DeepLearning.AI Data Engineering PC (with AWS) | Coursera · DeepLearning.AI + AWS | Coursera Plus | S2 | Intermediate (P) | The AWS DE spine; DEA-C01 follows it. |
| 22 | 🎖️ **AWS DEA-C01** Data Engineer Associate | AWS | **$150** ✅ | S2 | — | Shared committed cert; carries over. |
| 23 | Docker & Kubernetes Masterclass | Coursera · Packt | Coursera Plus | S2 | Intermediate | Event-driven microservices in the Full-Production design. |
| 24 | TypeScript + MCP Server Sprint — HF MCP Course · Total TypeScript + Zod · MCP TS SDK | Hugging Face + Total TypeScript + MCP docs | Free | S2 | Intermediate | MCP tool servers (Watchmode) in TypeScript, next to the React + TypeScript front end. |
| 25 | Vercel AI SDK — AI last-mile build | Vercel Academy | Free | S2 (inside the sprint's 2 weeks) | Intermediate | Reused for the React + TypeScript web front end — no second TypeScript course. |
| 26 | Agentic AI (Andrew Ng) | DeepLearning.AI | Free | S3 | Intermediate | Opens S3 — agent patterns before the multi-agent design. |
| 27 | Claude Code: A Highly Agentic Coding Assistant | DeepLearning.AI · Anthropic Academy (Claude Code in Action) | Free | S3 | Beginner | The planner/reviewer harness this portfolio is built with, used properly — context management, MCP, parallel instances, diff review before merge. |
| 28 | MCP — Advanced Topics (full) | Anthropic Academy | Free | S3 | Intermediate | MCP tool servers for the advisor's agents. |
| 29 | AI Agents in LangGraph | DeepLearning.AI | Free | S3 | Intermediate | Agentic rotation with mandatory HITL. |
| 30 | LangChain Academy (LangGraph + LangSmith) | LangChain | Free | S3 | Intermediate | Tracing. |
| 31 | Long-Term Agentic Memory with LangGraph | DeepLearning.AI | Free | S3 | Advanced | LangMem's semantic, episodic and procedural memory — the Full-Production design uses it directly. |
| 32 | Automated Testing for LLMOps | DeepLearning.AI | Free | S3 | Intermediate | LLM-as-judge eval gate. |
| 33 | ⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)* | Anthropic · Pearson VUE | **~$125 each** ⚠️ | S3 | — | **Conditional (C50):** every Claude exam requires Claude Partner Network access — **CCDV-F first**, **CCA-F** after; the free Anthropic Academy certificates are the evidence meanwhile. Kept for: Optional; shared — not required for a backlog project. |

> 🆕 **Course map (CORRECTION 73).** Every course in the roadmap is mapped to the projects whose skills it builds; a course missing here is used by another project, not dropped. The master order, the project × course matrix, the items deliberately left unmapped and the row-by-row audit of this re-sync are in [`revisions/C73_COURSE_TAKE_ORDER_MAP.md`](../revisions/C73_COURSE_TAKE_ORDER_MAP.md).

> **🎯 Stage 3 deliverable (CORRECTION 8):** ADR set + C4 diagram + **architecture-defense rehearsal** — present and defend the design against a reviewer, mirroring the FDE panel format.

> ⛔ **The IBM AI-Native DE PC is deliberately absent from this table** — no corpus, no vector layer and no training data on a backlog consumer app, so all three gap-filling courses have nothing to bite on. Recorded as a decision, not an omission.

**Focus thread:** content/pricing ingestion → cost-optimization marts → agentic rotation with mandatory HITL → LLM-as-judge eval gate; never stores credentials, never enters payment.
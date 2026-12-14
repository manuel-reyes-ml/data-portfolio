# 📺 STREAMSMART OPTIMIZER — Full Production Scope v2.0

## AI-Powered Autonomous Streaming Subscription Manager
## "Your AI Agent That Manages Your Streaming — So You Don't Have To"

**Document Version:** 2.0 (🎯 **v10.0 REALIGNMENT** — Supporting/backlog (production-grade); 3-stage arc; destination Applied AI Engineer → FDE. Stage-4/5 & Month-35-37 references retired. Prior v1.5 note archived below.)
**Last Updated:** August 10, 2026 · 🆕 December 9, 2026 (roadmap v10.0 **CORRECTION 70** — data placement & warehouse ruling; harness note on the project tree (C67/C69); local-model routing annotated (C68); additive, same version) · 🆕 December 13, 2026 (roadmap v10.0 **CORRECTION 73** — course take-order re-synced and grouped by stage (every roadmap course this project uses, easy → advanced inside each stage, C50/C66 fixes); additive except the re-synced course table, same version)  
**Status:** 📋 DRAFT — v10.0-aligned; Supporting/backlog (sequence behind the lead trio).
**Author:** Manuel Reyes  
**Target (v10.0):** Stage 3 within the 3-stage model (backlog — no S3).
**Sequencing:** backlog — after the lead trio (DataVault → PolicyPulse → Crucible).
**Predecessor:** StreamSmart Optimizer Stage 1 (Advisory Dashboard)

---


## 🎯 v10.0 ROADMAP ALIGNMENT & STAGE-EVOLUTION ARC — AUTHORITATIVE

> **This block governs.** Where anything below it conflicts (old stage numbers, retired titles, pre-v10.0 portfolio lists), **this block wins.**

**Aligned to:** Career Roadmap **v10.0 (2026 Market Realignment)**.

**Governing model:** **3 stages, not 5.** The retired 14-month "ML Engineer" stage is now an **embedded ML-literacy module inside Stage 3** (earned-overlay — ships only if it beats the baseline). The destination title is **Applied AI Engineer → Forward Deployed Engineer (FDE)**; the retired "Senior LLM Engineer" title is dropped. **This project is ONE system that evolves across stages — never rebuilt per stage.**

**Portfolio role:** 🧩 **Supporting — backlog / positioned last** (production-grade when built; outside the active lead set). Consumer/personal-finance domain, not core trajectory — sequence behind the lead trio. In v10.0, **flagship vs supporting = size & emphasis, not a quality tier — every project is production-grade.** Lead projects get new tooling first and are updated continuously as skills grow.

**Stage-evolution arc:**

| Stage | Theme | This project's layer |
|---|---|---|
| **S1** | Foundation (GenAI-first core) | Advisory optimizer — content/pricing-API ingestion + subscription-optimization dashboard. |
| **S2** | DE/AE hardening | Data platform — **dbt models** over content/pricing feeds, cost-optimization marts, Airflow, contracts, Docker/ECS. |
| **S3** | Applied AI (RAG/agentic + eval) | Agentic subscription manager — autonomous rotation with **HITL** approval + eval + Phoenix. |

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
> **🆕 Language & AI last-mile standard (roadmap v10.0 CORRECTIONS 22–23, August 2026).** **Python and SQL are confirmed as the correct and sufficient primary languages** for this portfolio. **SQL is the single highest-signal language in DE postings**, and **PySpark is the capturable differentiator — reached through Python, not adopted as a separate language.** **Rust, Go, Java, Scala and standalone JavaScript were each evaluated and declined with recorded falsifiers**; JavaScript specifically as *redundant*, since TypeScript is a superset of it and the Stage-2 TypeScript sprint already covers that ground. **TypeScript is retained for the last mile only** — MCP protocol tooling and the AI application/UI layer. **This project stays Python-primary:** agent cores, retrieval, orchestration, evaluation and any long-horizon planning remain Python. ⚠️ **Falsifier:** revisit only if a target employer posts a JD naming a different primary language for the role being applied to.
>
> ⚠️ **Evidence note — guardrail independently corroborated (August 2026).** The last-mile guardrail no longer rests solely on the sources that recommended the SDK. An independent practitioner review of the **AI SDK 7** release (June 2026) draws the same boundary unprompted: the SDK is strongest as a **TypeScript-first application layer**, and weaker where the core problem is multi-hour orchestration, language-agnostic workflows or deeply stateful agent planning — with the explicit note that teams deploying agents across **Python services, queues and data pipelines** should treat it as *an SDK layer, not an orchestration standard*. That is this portfolio's exact shape. Convergent and independently sourced; recorded as **directional**, per the CORRECTIONS 18–19 evidence standard.
>
> **🆕 Pre-existing TypeScript frontend — reconciled, not retracted (roadmap v10.0 CORRECTION 22, August 2026).** This document already specifies a **React + TypeScript** web app and React Native mobile client. That specification **stands and is consistent with** the CORRECTION 22 last-mile ruling: the ruling restricts TypeScript to the **MCP tooling and AI application/UI layer**, and a product UI *is* the last mile. **The agent core, LangGraph orchestration, HITL checkpoints, browser automation and eval pipeline remain Python.** Recorded so the pre-existing TS stack is not later misread as a contradiction of the last-mile rule. ⚠️ **Status note:** this project is **backlog / positioned last** and outside the active lead set; nothing here authorises starting it ahead of the flagships.

**Sequencing (v10.0):** backlog — build only after the lead trio (DataVault → PolicyPulse → Crucible) and the Supporting set (FormSense/AFC) are production-hardened. Retired the Stage-4/5 & Month-35-37 framing (there is no S3 in the 3-stage model).

---

## 📋 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Vision: From Advisory to Autonomous](#2-vision-from-advisory-to-autonomous)
3. [Market Opportunity](#3-market-opportunity)
4. [Platform Architecture](#4-platform-architecture)
5. [Agentic AI System Design](#5-agentic-ai-system-design)
6. [Feature Framework: Complete Product](#6-feature-framework-complete-product)
7. [User Account System](#7-user-account-system)
8. [Subscription Automation Engine](#8-subscription-automation-engine)
9. [Content Intelligence Pipeline](#9-content-intelligence-pipeline)
10. [AI Guardrails & Safety](#10-ai-guardrails--safety)
11. [Tech Stack: Production SaaS](#11-tech-stack-production-saas)
12. [Infrastructure & DevOps](#12-infrastructure--devops)
13. [LLMOps & Evaluation](#13-llmops--evaluation)
14. [Data Architecture: Production Scale](#14-data-architecture-production-scale)
15. [Monetization Strategy](#15-monetization-strategy)
16. [Security & Compliance](#16-security--compliance)
17. [Project Structure](#17-project-structure)
18. [Development Phases](#18-development-phases)
19. [Success Metrics](#19-success-metrics)
20. [Risk Mitigation](#20-risk-mitigation)
21. [Skills Required (Roadmap Alignment)](#21-skills-required-roadmap-alignment)

---

## 1. Executive Summary

**StreamSmart Optimizer (Full Production)** is an **autonomous AI-powered subscription management platform** that goes beyond advising users — it **acts on their behalf**. Using multi-agent AI orchestration (LangGraph) implementing Anthropic's "Building Effective Agents" patterns — **sequential** (Planner → Content → Verifier → Action → Monitor), **evaluator-optimizer** (Verifier loop), and **human-in-the-loop checkpoints** — combined with **MCP** tool integration (browser, Watchmode, TMDB, calendar servers) and browser automation, it manages the entire subscription lifecycle: monitoring usage, recommending rotations, executing cancellations, re-subscribing when content drops, and tracking savings.

### Stage 1 vs Full Production

| Dimension | Stage 1 (Advisory) | Full Production (Agentic) |
|-----------|---------------------|---------------------------|
| **AI Role** | "Here's what I recommend" | "I'll handle it — approve my plan" |
| **Subscription Actions** | Manual (user does it) | Automated (agent does it with approval) |
| **Content Intelligence** | API search on demand | Continuous monitoring + predictive alerts |
| **User Data** | Session-based (Streamlit) | Persistent accounts + encrypted storage |
| **Scale** | Single user, local | Multi-tenant SaaS, cloud-deployed |
| **Architecture** | Monolith Streamlit app | Microservices + event-driven + agent orchestration |
| **AI Framework** | LLM SDK (direct calls) | LangGraph (stateful agents) + CrewAI (multi-agent) + MCP |
| **Memory** | None (per-session) | Long-term agentic memory (LangMem) |
| **Monetization** | Free (portfolio project) | Freemium SaaS ($4.99-9.99/month) |
| **Evaluation** | Manual testing | LLMOps: automated eval pipeline, CI/CD for AI |

### What Makes This an Applied AI Engineer → FDE Portfolio Piece

| Senior-Level Skill | How StreamSmart Demonstrates It |
|--------------------|-------------------------------|
| **Multi-Agent Orchestration** | 4+ specialized agents collaborating via LangGraph |
| **MCP Tool Integration** | Agents connect to browser, APIs, databases via MCP servers |
| **Long-Term Memory** | LangMem for user preferences, past decisions, learned patterns |
| **Evaluation-Driven Development** | LLM-as-Judge pipeline catches hallucinations, bad recommendations |
| **Production LLMOps** | CI/CD for AI, automated testing, monitoring, cost management |
| **System Design** | Event-driven microservices, message queues, multi-tenant architecture |
| **Browser Automation** | Playwright-based subscription management (cancel, resubscribe) |
| **Human-in-the-Loop** | LangGraph checkpoints for financial action approval |

---

## 2. Vision: From Advisory to Autonomous

**Evolution (v10.0 — 3 stages):** **S1 Advisory** (dashboard — "what should I do?") → **S2 DE/AE platform** (modeled, tested, orchestrated on cloud) → **S3 Agentic + eval** (manages subscriptions with **mandatory human approval**; never stores credentials, never enters payment). ML prediction folds into S3 as an earned-overlay; monetization / SaaS / mobile are optional beyond-portfolio extensions. See §18 for the full arc.

---

## 3. Market Opportunity

### 3.1 Addressable Market

| Metric | Value | Source |
|--------|-------|--------|
| U.S. streaming subscribers | ~230 million | Statista 2025 |
| % actively rotating | 36% | Antenna Research 2025 |
| Rotators (addressable) | ~82 million | Calculated |
| Avg monthly streaming spend | $52+ | Reviews.org 2026 |
| Avg annual waste on unused subs | $200+ | CNET 2025 |
| Potential savings per user/year | $300-750 | Based on rotation modeling |

### 3.2 Revenue Model Validation

```yaml
freemium_model:
  free_tier:
    - Track up to 3 subscriptions
    - Basic cost analytics (SS01-SS03)
    - 5 AI queries/month
    - Manual rotation reminders
    
  premium_tier: "$4.99/month"
    - Unlimited subscriptions
    - Full AI optimizer (all AI features)
    - Automated cancel/resubscribe (with approval)
    - Priority content alerts
    - Savings tracking + annual report
    - Family/household sharing (up to 5 profiles)
    
  pro_tier: "$9.99/month"
    - Everything in Premium
    - Concierge agent (handles customer service calls — Pine AI style)
    - Multi-household management
    - API access for power users
    - Priority support

conservative_projections:
  year_1_users: 10,000 free + 1,000 premium
  year_1_mrr: "$4,990 - $9,990"
  year_2_users: 50,000 free + 5,000 premium
  year_2_mrr: "$24,950 - $49,950"
```

### 3.3 Competitive Moat

```
┌─────────────────────────────────────────────────────────┐
│  WHY STREAMSMART WINS:                                   │
│                                                          │
│  1. FIRST full-stack AI subscription optimizer           │
│     (no competitor combines all features)                │
│                                                          │
│  2. AGENTIC — actually does it, not just advises         │
│     (Rocket Money cancels, but doesn't re-subscribe      │
│      or plan rotation. Seasons advises but doesn't act)  │
│                                                          │
│  3. CONTENT-AWARE — knows what's on each service         │
│     (subscription trackers have zero content data)       │
│                                                          │
│  4. AI MEMORY — learns your preferences over time        │
│     (gets smarter with every interaction)                │
│                                                          │
│  5. FINANCE + AI — built by someone who understands      │
│     both personal finance AND AI engineering              │
└─────────────────────────────────────────────────────────┘
```

---

## 4. Platform Architecture

### 4.1 High-Level System Design

```
┌─────────────────────────────────────────────────────────────────┐
│                        STREAMSMART PLATFORM                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────┐    ┌──────────────────┐    ┌──────────────────┐  │
│  │  Web App  │    │  Mobile App      │    │  API (REST)      │  │
│  │  (React)  │◄──►│  (React Native)  │◄──►│  (FastAPI)       │  │
│  └─────┬─────┘    └────────┬─────────┘    └────────┬─────────┘  │
│        │                   │                        │            │
│  ──────┼───────────────────┼────────────────────────┼──────────  │
│        │            API GATEWAY (Kong/Nginx)         │           │
│  ──────┼───────────────────┼────────────────────────┼──────────  │
│        │                   │                        │            │
│  ┌─────▼──────────────────────────────────────────────────┐     │
│  │              ORCHESTRATION LAYER (LangGraph)            │     │
│  │                                                         │     │
│  │  ┌─────────┐  ┌──────────┐  ┌─────────┐  ┌─────────┐ │     │
│  │  │ Planner │  │ Content  │  │ Action  │  │ Monitor │ │     │
│  │  │  Agent  │  │  Agent   │  │  Agent  │  │  Agent  │ │     │
│  │  └────┬────┘  └────┬─────┘  └────┬────┘  └────┬────┘ │     │
│  │       │            │             │             │       │     │
│  │  ─────┼────────────┼─────────────┼─────────────┼────── │     │
│  │       │     MCP TOOL SERVERS     │             │       │     │
│  │  ┌────▼────┐ ┌─────▼────┐ ┌─────▼─────┐ ┌────▼────┐ │     │
│  │  │Watchmode│ │  TMDB    │ │ Browser   │ │Calendar │ │     │
│  │  │ MCP     │ │  MCP     │ │ MCP       │ │  MCP    │ │     │
│  │  │ Server  │ │  Server  │ │(Playwright)│ │ Server  │ │     │
│  │  └─────────┘ └──────────┘ └───────────┘ └─────────┘ │     │
│  └─────────────────────────────────────────────────────────┘     │
│                                                                  │
│  ┌──────────────────────────────────────────────────────┐       │
│  │                  DATA LAYER                           │       │
│  │  PostgreSQL │ Redis │ S3 │ Pinecone │ LangMem        │       │
│  └──────────────────────────────────────────────────────┘       │
│                                                                  │
│  ┌──────────────────────────────────────────────────────┐       │
│  │               OBSERVABILITY & EVAL                    │       │
│  │  LangSmith │ Prometheus │ Grafana │ LLM-as-Judge      │       │
│  └──────────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Event-Driven Architecture

```yaml
event_bus: "Redis Streams or AWS SQS"

events:
  # User events
  - subscription.added
  - subscription.removed
  - viewing.logged
  - rotation.approved        # Human-in-loop approval
  - rotation.rejected

  # Agent events
  - agent.plan.generated     # Planner Agent creates rotation plan
  - agent.content.scanned    # Content Agent finds new releases
  - agent.action.pending     # Action Agent ready to cancel/subscribe
  - agent.action.completed   # Cancel/subscribe action executed
  - agent.monitor.alert      # Monitor Agent detects idle subscription

  # System events
  - billing.renewal.approaching  # 5 days before renewal
  - price.change.detected        # Service price changed
  - content.leaving.soon         # Title leaving platform in 7 days
```

---

## 5. Agentic AI System Design

### 5.1 Multi-Agent Architecture (LangGraph) — Sequential + Evaluator-Optimizer Patterns

```
┌──────────────────────────────────────────────────────────┐
│              LANGGRAPH AGENT ORCHESTRATION                 │
│                                                           │
│  ┌─────────────┐                                         │
│  │   PLANNER   │ "The Strategist"                        │
│  │    AGENT    │ Analyzes habits, budget, content →      │
│  │             │ creates optimal rotation plan             │
│  └──────┬──────┘                                         │
│         │ plan_generated                                  │
│         ▼                                                 │
│  ┌─────────────┐                                         │
│  │  CONTENT    │ "The Scout"                             │
│  │   AGENT     │ Monitors release calendars, tracks       │
│  │             │ watchlist availability, finds deals       │
│  └──────┬──────┘                                         │
│         │ content_enriched                                │
│         ▼                                                 │
│  ┌─────────────┐     ┌──────────────┐                    │
│  │  VERIFIER   │────►│   HUMAN      │                    │
│  │   AGENT     │     │  CHECKPOINT  │ "Do you approve    │
│  │ "The Critic"│◄────│  (LangGraph) │  this plan?"       │
│  └──────┬──────┘     └──────────────┘                    │
│         │ approved                                        │
│         ▼                                                 │
│  ┌─────────────┐                                         │
│  │  ACTION     │ "The Executor"                          │
│  │   AGENT     │ Cancels, re-subscribes, pauses via      │
│  │             │ browser automation (Playwright + MCP)     │
│  └──────┬──────┘                                         │
│         │ action_completed                                │
│         ▼                                                 │
│  ┌─────────────┐                                         │
│  │  MONITOR    │ "The Watchdog"                          │
│  │   AGENT     │ Tracks usage, detects idle subs,        │
│  │             │ alerts on upcoming renewals               │
│  └─────────────┘                                         │
│                                                           │
│  ── State Management: LangGraph checkpointer ──         │
│  ── Memory: LangMem (semantic + episodic + procedural) ──│
│  ── Tracing: LangSmith (every agent step logged) ───────│
└──────────────────────────────────────────────────────────┘
```

**Pattern Recognition (v8.3):** This architecture implements three of Anthropic's canonical "Building Effective Agents" patterns: **sequential** (Planner → Content → Verifier → Action → Monitor — each agent's output feeds the next), **evaluator-optimizer** (Verifier critiques Planner's output, can route back for revision), and **human-in-the-loop** (LangGraph checkpoint between Verifier approval and Action execution). Naming patterns explicitly is a 2026 hiring signal — recruiters scan project READMEs for this vocabulary.

### 5.2 Agent Specifications

#### Planner Agent — "The Strategist"

```yaml
planner_agent:
  role: "Streaming Subscription Strategist"
  capabilities:
    - Analyze user viewing history and patterns
    - Cross-reference with content release calendars
    - Optimize subscription selection against budget constraints
    - Generate monthly rotation plans with reasoning
    - Learn from past plan performance (LangMem episodic memory)
  
  tools_via_mcp:
    - watchmode_search        # Content availability
    - tmdb_metadata           # Release dates, ratings
    - user_history_query      # Past viewing data
    - pricing_database        # Current service prices
  
  state_tracked:
    - current_subscriptions
    - budget_limit
    - watchlist
    - past_plan_performance
  
  output_schema: RotationPlan (Pydantic)
  
  evaluation_criteria:
    - savings_accuracy: "Projected savings within 10% of actual"
    - content_coverage: ">80% of watchlist covered by recommended services"
    - budget_compliance: "Never exceeds stated budget"
```

#### Content Agent — "The Scout"

```yaml
content_agent:
  role: "Content Intelligence Analyst"
  capabilities:
    - Monitor content release calendars across all platforms
    - Track when titles are leaving platforms
    - Find cheapest way to watch specific content
    - Detect content overlap (same title on multiple services)
    - Identify bundle deals and promotional pricing
  
  tools_via_mcp:
    - watchmode_search
    - tmdb_metadata
    - web_search             # For press releases, announcements
    - calendar_events        # Schedule content alerts
  
  output_schema: ContentIntelligenceReport (Pydantic)
  
  scheduled_runs:
    - daily: "Scan for titles leaving platforms within 7 days"
    - weekly: "Full watchlist availability refresh"
    - on_demand: "User searches for specific content"
```

#### Action Agent — "The Executor"

```yaml
action_agent:
  role: "Subscription Action Executor"
  capabilities:
    - Cancel subscriptions via browser automation
    - Re-subscribe to services when content drops
    - Pause subscriptions (where supported)
    - Verify action completion
    - Retry on failure with different strategy
  
  tools_via_mcp:
    - browser_automation     # Playwright MCP server
    - screenshot_capture     # For verification + audit trail
    - email_confirmation     # Check for confirmation emails
  
  CRITICAL_SAFETY:
    - NEVER executes without human approval (LangGraph checkpoint)
    - NEVER stores payment credentials (uses saved browser sessions)
    - Full audit log of every action attempted/completed
    - Screenshot before/after every action
    - Rollback capability (re-subscribe if cancel was wrong)
  
  error_handling:
    - CAPTCHA detected → escalate to user
    - 2FA required → escalate to user
    - Site layout changed → alert + retry with updated selectors
    - Payment required → escalate to user (never enters payment)
```

#### Monitor Agent — "The Watchdog"

```yaml
monitor_agent:
  role: "Subscription Health Monitor"
  capabilities:
    - Track days since last use per subscription
    - Detect approaching renewal dates
    - Calculate real-time cost-per-view
    - Alert on price increases
    - Monitor for promotional deals/discounts
  
  alert_rules:
    - idle_subscription:
        condition: "No usage for 14+ days"
        action: "Send notification with cancel recommendation"
    - renewal_approaching:
        condition: "5 days before billing date"
        action: "Evaluate usage → recommend keep/cancel/pause"
    - price_increase:
        condition: "Detected via web monitoring"
        action: "Recalculate value → update rotation plan"
    - content_dropping:
        condition: "Watchlist title leaving in 7 days"
        action: "Priority notification to watch before it's gone"
  
  output_schema: MonitorAlert (Pydantic)
```

### 5.3 LangGraph State Machine

```python
from langgraph.graph import StateGraph, END
from langgraph.checkpoint import MemorySaver

class StreamSmartState(TypedDict):
    """Global state for the agent orchestration."""
    user_id: str
    subscriptions: list[Subscription]
    viewing_history: list[ViewingLog]
    budget: Decimal
    watchlist: list[str]
    content_intelligence: ContentIntelligenceReport | None
    rotation_plan: RotationPlan | None
    human_approved: bool
    actions_taken: list[ActionLog]
    errors: list[str]

# Build the graph
graph = StateGraph(StreamSmartState)

graph.add_node("planner", planner_agent)
graph.add_node("content_scout", content_agent)
graph.add_node("verifier", verifier_agent)
graph.add_node("human_checkpoint", human_approval_node)
graph.add_node("executor", action_agent)
graph.add_node("monitor", monitor_agent)

# Edges with conditional routing
graph.add_edge("planner", "content_scout")
graph.add_edge("content_scout", "verifier")
graph.add_conditional_edges(
    "verifier",
    route_verification,  # passes → checkpoint, fails → back to planner
    {"approved": "human_checkpoint", "rejected": "planner"}
)
graph.add_conditional_edges(
    "human_checkpoint",
    check_human_approval,
    {"approved": "executor", "rejected": END}
)
graph.add_edge("executor", "monitor")

# Compile with checkpointing
app = graph.compile(checkpointer=MemorySaver())
```

### 5.4 MCP Tool Server Architecture

```yaml
mcp_servers:
  watchmode_server:
    protocol: "MCP (Model Context Protocol)"
    tools_exposed:
      - search_title(query, region) → ContentAvailability[]
      - get_availability(title_id, region) → StreamingSource[]
      - get_changes(start_date, end_date) → ContentChange[]
    auth: "API key (stored in vault)"
    
  tmdb_server:
    protocol: "MCP"
    tools_exposed:
      - get_metadata(title_id) → TitleMetadata
      - get_release_calendar(service, month) → Release[]
      - search_by_genre(genre, min_rating) → Title[]
    auth: "API key (stored in vault)"
    
  browser_server:
    protocol: "MCP (Playwright)"
    tools_exposed:
      - navigate(url) → PageState
      - click_element(selector) → ActionResult
      - fill_form(selector, value) → ActionResult
      - screenshot() → Image
      - verify_cancellation(service) → bool
    safety: "Sandboxed browser, no credential storage, screenshot audit"
    
  calendar_server:
    protocol: "MCP"
    tools_exposed:
      - create_reminder(title, date, action) → Reminder
      - get_upcoming_renewals(days_ahead) → Renewal[]
      - schedule_rotation(plan) → Schedule
```

### 5.5 A2A Protocol — Inter-Agent Communication ⭐ NEW v8.3

**Why A2A:**
While MCP standardizes how an agent calls external tools (Watchmode API, browser, calendar), the **Agent-to-Agent (A2A) protocol** standardizes how independent agents discover and collaborate with each other. Originally Google (April 2025), donated to the Linux Foundation Agentic AI Foundation alongside MCP (December 2025).

**Use Case in StreamSmart Production:**
At multi-tenant household scale, A2A enables scenarios MCP alone can't:
- Mom-Agent discovers Kid-Agent's content preferences without Mom hardcoding them
- StreamSmart-Agent collaborates with external Budget-Agent (e.g., Monarch Money) to align subscription spending with overall household budget
- Service-Provider-Agents (e.g., a future Netflix-Agent) advertise pricing/content changes that StreamSmart-Agent can subscribe to

**Implementation Status:** A2A awareness in scope; full implementation deferred until A2A SDK matures (estimated late 2026 per Linux Foundation roadmap). Internal agent collaboration uses LangGraph today; A2A is the production-scale upgrade path.

**MCP vs A2A in StreamSmart:**

| Layer | Protocol | Example |
|-------|----------|---------|
| Agent ↔ Tool | MCP | Action-Agent calls `browser.click()` via Playwright MCP |
| Agent ↔ Agent (internal) | LangGraph | Planner hands off to Content-Agent |
| Agent ↔ Agent (external) | **A2A** (v2 roadmap) | StreamSmart-Agent ↔ Budget-Agent |

### 5.6 Long-Term Agentic Memory (LangMem)

```yaml
memory_types:
  semantic:
    what: "Facts about the user's preferences"
    examples:
      - "User prefers sci-fi and thriller genres"
      - "User watches mostly on weekends"
      - "User's budget hard limit is $30/month"
      - "User values HBO originals highly"
    storage: "Vector DB (Pinecone)"
    
  episodic:
    what: "Past decisions and their outcomes"
    examples:
      - "Cancelled Disney+ in March, re-subscribed in May for Marvel"
      - "Rotation plan #7 saved $47 over 3 months"
      - "User rejected cancellation of Netflix despite low usage (emotional attachment)"
    storage: "PostgreSQL + embeddings"
    
  procedural:
    what: "Learned patterns for better recommendations"
    examples:
      - "User always watches new Marvel content within 2 weeks of release"
      - "User never watches live sports — sports packages are low value"
      - "Cancel Disney+ after watching target show → user satisfaction high"
    storage: "Vector DB (Pinecone)"
```

---

## 6. Feature Framework: Complete Product

### 6.1 Free Tier Features

| ID | Feature | Description |
|----|---------|-------------|
| **F01** | Subscription Tracker | Add/manage up to 3 active subscriptions |
| **F02** | Basic Cost Dashboard | Monthly spend, per-service breakdown |
| **F03** | Content Search | "Where can I watch X?" (5 queries/month) |
| **F04** | Manual Rotation Reminders | Calendar reminders for billing dates |
| **F05** | Basic Savings Calculator | Simple before/after comparison |

### 6.2 Premium Features ($4.99/month)

| ID | Feature | Description |
|----|---------|-------------|
| **P01** | Unlimited Subscriptions | Track all services |
| **P02** | AI Rotation Planner | Monthly AI-optimized rotation schedules |
| **P03** | Auto-Cancel Agent | Browser automation to cancel subscriptions (with approval) |
| **P04** | Auto-Resubscribe Agent | Re-subscribes when target content drops |
| **P05** | Content Alerts | "Severance S3 drops on Apple TV+ June 15" |
| **P06** | Savings Dashboard | Historical savings tracker with projections |
| **P07** | Family Profiles | Up to 5 household members with shared optimization |
| **P08** | NL Chat | Unlimited AI queries about subscriptions |
| **P09** | Cancel Timing Alerts | "Haven't watched Max in 18 days. Renews in 5." |
| **P10** | Cost-Per-Episode | "The Bear costs $5.67/episode at your usage rate" |

### 6.3 Pro Features ($9.99/month)

| ID | Feature | Description |
|----|---------|-------------|
| **X01** | Concierge Agent | AI handles customer service calls (Pine AI style) |
| **X02** | Multi-Household | Manage separate households |
| **X03** | API Access | Programmatic access for power users |
| **X04** | Priority Content Intel | 48-hour early alerts on content drops |
| **X05** | Annual Report | PDF savings report with recommendations |

---

## 7. User Account System

### 7.1 Authentication

```yaml
auth:
  primary: "Auth0 or Supabase Auth"
  methods:
    - Email + password (bcrypt hashed)
    - Google OAuth 2.0
    - Apple Sign-In
  session: "JWT tokens (15 min access, 7 day refresh)"
  
  critical_rules:
    - NEVER store streaming service credentials
    - NEVER store payment information
    - Browser automation uses saved browser sessions (user logs in once)
    - All PII encrypted at rest (AES-256)
```

### 7.2 User Data Model

```yaml
user_profile:
  id: UUID
  email: encrypted
  name: encrypted
  household_size: int
  budget_limit: Decimal
  notification_preferences: NotificationSettings
  subscriptions: list[Subscription]
  viewing_history: list[ViewingLog]
  watchlist: list[WatchlistItem]
  rotation_history: list[RotationPlan]
  savings_history: list[SavingsRecord]
  agent_memory: LangMem reference
  created_at: datetime
  tier: Literal["free", "premium", "pro"]
```

---

## 8. Subscription Automation Engine

### 8.1 How Automation Works (Safety-First)

```
USER FLOW FOR AUTOMATED CANCEL:
═══════════════════════════════

1. Monitor Agent detects: "Disney+ unused 21 days, renews in 5 days"
   │
2. Planner Agent evaluates: "No upcoming Disney+ content on watchlist"
   │
3. Verifier Agent confirms: "Cancel recommendation is sound"
   │
4. ┌─────────────────────────────────────────────┐
   │  📱 PUSH NOTIFICATION TO USER:              │
   │                                              │
   │  "StreamSmart recommends cancelling          │
   │   Disney+ ($13.99/mo). No watchlist          │
   │   content upcoming. Renews in 5 days."       │
   │                                              │
   │  [✅ Approve Cancel]  [❌ Keep It]  [⏸ Pause] │
   └─────────────────────────────────────────────┘
   │
5. User taps "Approve Cancel"
   │
6. Action Agent:
   ├─ Opens browser session (already logged into Disney+)
   ├─ Navigates to account settings
   ├─ Screenshots current state
   ├─ Clicks cancel subscription
   ├─ Handles confirmation dialogs
   ├─ Screenshots final state
   ├─ Verifies cancellation confirmed
   └─ Logs full audit trail
   │
7. User receives: "✅ Disney+ cancelled. $13.99/mo saved. 
                    I'll alert you when to resubscribe."
```

### 8.2 Automation Safety Rails

```yaml
safety_rails:
  human_approval_required:
    - Every cancel action
    - Every resubscribe action
    - Every pause action
    - Budget changes
    
  never_automated:
    - Payment credential entry
    - New service sign-up (only reactivation of known accounts)
    - Password changes
    - Account deletion
    - Any action costing money without explicit approval
    
  audit_trail:
    - Screenshot before every action
    - Screenshot after every action
    - Full action log with timestamps
    - Rollback log (how to undo each action)
    
  failure_handling:
    - CAPTCHA → escalate to user
    - 2FA → escalate to user
    - Layout change → pause + alert engineering team
    - Unexpected dialog → screenshot + escalate to user
    - Action timeout → retry once, then escalate
```

---

## 9. Content Intelligence Pipeline

### 9.1 Continuous Content Monitoring

```yaml
content_pipeline:
  schedule:
    hourly:
      - "Check for price changes across all services"
    daily:
      - "Scan for new content announcements"
      - "Check titles leaving each platform within 14 days"
      - "Update content availability for all watchlisted titles"
    weekly:
      - "Full content catalog refresh from Watchmode"
      - "Release calendar update from TMDB"
      - "Bundle deal and promotional price scan"
    monthly:
      - "Service pricing database full refresh"
      - "Market trend analysis (new services, shutdowns, mergers)"

  data_sources:
    primary:
      - Watchmode API (streaming availability)
      - TMDB API (metadata, release dates)
    secondary:
      - RSS feeds from streaming service press rooms
      - Web scraping for price change announcements
    enrichment:
      - Genre classification (TMDB)
      - User rating aggregation (TMDB + Trakt)
      - Content similarity (vector embeddings in Pinecone)
```

### 9.2 Recommendation Engine (RAG + ML)

```yaml
recommendation_engine:
  approach: "Hybrid RAG + Collaborative Filtering"
  
  rag_component:
    what: "Content-aware recommendations"
    how: |
      1. Embed user's viewing history + watchlist
      2. Embed content catalog descriptions
      3. Similarity search in Pinecone
      4. LLM synthesizes personalized recommendation
    models:
      embedding: "text-embedding-3-small (OpenAI) or local sentence-transformers"
      generation: "Gemini Flash / Claude Haiku (cost-optimized)"
  
  collaborative_filtering:
    what: "Users like you also watched..."
    how: "scikit-learn / implicit library"
    requires: "Aggregated anonymized viewing data (Stage 3+)"
  
  hybrid_approach:
    weights:
      content_based: 0.6
      collaborative: 0.3
      popularity: 0.1
```

---

## 10. AI Guardrails & Safety

### 10.1 Financial Safety (Critical)

```yaml
financial_guardrails:
  budget_hard_limit:
    rule: "AI recommendations NEVER exceed user's stated budget"
    enforcement: "Pre-response validation + post-response check"
    
  savings_accuracy:
    rule: "Projected savings must be based on actual pricing data"
    enforcement: "Cross-reference services.yaml before every response"
    
  no_financial_advice:
    rule: "StreamSmart optimizes subscriptions — not investments"
    enforcement: "Topic classifier rejects out-of-scope financial queries"
    
  action_cost_transparency:
    rule: "Every automated action shows the financial impact before approval"
    enforcement: "Human checkpoint displays cost change before execution"
    
  rollback_guarantee:
    rule: "Every automated cancellation can be undone"
    enforcement: "Action Agent logs rollback steps for every action"
```

### 10.2 Automation Safety

```yaml
automation_guardrails:
  rate_limiting:
    max_actions_per_day: 3
    max_actions_per_week: 10
    cooldown_after_failure: "24 hours"
    
  scope_limitation:
    allowed_actions: ["cancel", "resubscribe", "pause", "resume"]
    blocked_actions: ["sign_up_new", "change_plan", "enter_payment", "delete_account"]
    
  verification:
    pre_action: "Screenshot + state verification"
    post_action: "Screenshot + confirmation email check"
    human_verify: "User confirms action was correct within 24h"
```

### 10.3 LLM-as-Judge Evaluation

```yaml
evaluation_pipeline:
  judges:
    recommendation_judge:
      evaluates: "Is this rotation plan reasonable and helpful?"
      criteria:
        - Budget compliance (binary)
        - Content coverage quality (1-5)
        - Savings claim accuracy (1-5)
        - Reasoning quality (1-5)
      model: "Claude Sonnet (separate from generation model)"
      
    safety_judge:
      evaluates: "Does this response contain any safety issues?"
      criteria:
        - No financial advice beyond subscriptions
        - No hallucinated services or prices
        - Disclaimer present
        - No PII leakage
      model: "Gemini Flash (fast, cheap)"
      
  ci_cd_integration:
    on_every_pr:
      - Run eval suite against 50 test scenarios
      - Compare to baseline scores
      - Block merge if scores drop >5%
    weekly:
      - Full eval suite against 500 scenarios
      - Regression detection
      - Cost analysis report
```

---

## 11. Tech Stack: Production SaaS

### Backend

| Category | Technology | Rationale |
|----------|------------|-----------|
| Language | Python 3.14+ | Consistency + AI ecosystem |
| API Framework | FastAPI | Async, type-safe, OpenAPI docs |
| Agent Orchestration | **LangGraph** | Stateful multi-agent workflows |
| Multi-Agent | **CrewAI** | Role-based agent collaboration |
| Tool Protocol | **MCP (Anthropic)** | Standard tool integration |
| Browser Automation | **Playwright** (via MCP) | Subscription actions |
| LLM Providers | Gemini (primary), Claude (judge), GPT-4o (fallback) | Provider diversity |
| Structured Outputs | Pydantic v2 | Type-safe everything |
| Memory | **LangMem** | Long-term agentic memory |
| Tracing | **LangSmith** | Agent step tracing + debugging |
| **AI Evaluation** | **DeepEval + LLM-as-Judge** | Automated eval pipeline, faithfulness, answer relevancy CI/CD gate |

### Data

| Category | Technology | Rationale |
|----------|------------|-----------|
| Primary DB | PostgreSQL (Supabase) | User data, subscriptions, history |
| Cache | Redis | Session cache, rate limiting, event bus |
| Vector DB | Pinecone | Content embeddings, memory search |
| Object Storage | AWS S3 | Screenshots, audit logs, exports |
| Migrations | Alembic | Schema versioning |

### Frontend

| Category | Technology | Rationale |
|----------|------------|-----------|
| Web App | React + TypeScript | Modern SPA |
| Mobile | React Native | iOS + Android |
| UI Framework | shadcn/ui + Tailwind | Clean, accessible design |
| State Management | Zustand or Redux Toolkit | Client state |
| API Client | TanStack Query | Server state management |

### Infrastructure

| Category | Technology | Rationale |
|----------|------------|-----------|
| Cloud | AWS (ECS/Fargate) | Scalable containers |
| CI/CD | GitHub Actions | Consistent with portfolio |
| Monitoring | Prometheus + Grafana | System health |
| Error Tracking | Sentry | Production error monitoring |
| Auth | Auth0 or Supabase Auth | User authentication |
| Secrets | AWS Secrets Manager | API keys, credentials |

---

## 12. Infrastructure & DevOps

### 12.1 Deployment Architecture

```yaml
environments:
  development:
    - Local Docker Compose
    - Hot reload for FastAPI + React
    - Local Playwright testing
    
  staging:
    - AWS ECS (Fargate) — mirrors production
    - Separate database instances
    - Full agent testing with sandbox browser
    
  production:
    - AWS ECS (Fargate) — auto-scaling
    - RDS PostgreSQL (Multi-AZ)
    - ElastiCache Redis
    - CloudFront CDN for frontend
    - Route 53 DNS
    
  ci_cd:
    on_push:
      - Lint (Ruff) + Type check (mypy)
      - Unit tests (pytest)
      - Integration tests (agent workflows)
      - LLM eval suite (50 scenarios)
    on_merge_to_main:
      - Build Docker images
      - Deploy to staging
      - Smoke tests
      - Deploy to production (blue-green)
```

---

## 13. LLMOps & Evaluation

### 13.1 The "Circle of Evaluation" (S3 Capstone Skill)

```
┌──────────────────────────────────────────────────────────┐
│            LLMOPS EVALUATION PIPELINE                     │
│                                                           │
│  ┌───────────┐    ┌────────────┐    ┌───────────┐       │
│  │ Test      │    │  LLM       │    │ Score     │       │
│  │ Scenarios │───►│  Generates │───►│ Judge     │       │
│  │ (500+)    │    │  Response  │    │ Evaluates │       │
│  └───────────┘    └────────────┘    └─────┬─────┘       │
│                                           │              │
│                                    ┌──────▼──────┐       │
│                                    │  Dashboard  │       │
│                                    │  Scores +   │       │
│                                    │  Regressions│       │
│                                    └──────┬──────┘       │
│                                           │              │
│                                    ┌──────▼──────┐       │
│                                    │  CI/CD Gate │       │
│                                    │  Block if   │       │
│                                    │  score < X  │       │
│                                    └─────────────┘       │
│                                                           │
│  Evaluation Dimensions:                                   │
│  • Recommendation quality (1-5)                          │
│  • Savings accuracy (within 10%)                         │
│  • Budget compliance (binary)                            │
│  • Safety (no hallucinations, disclaimers present)       │
│  • Latency (<3s for chat, <30s for rotation plan)        │
│  • Cost per query (< $0.05 avg)                          │
└──────────────────────────────────────────────────────────┘
```

### 13.2 Monitoring in Production

```yaml
monitoring:
  system_metrics:
    - Request latency (p50, p95, p99)
    - Error rates by endpoint
    - Active users (DAU/MAU)
    - Agent success rate (actions completed / attempted)
    
  ai_metrics:
    - Token usage per query (input/output)
    - Cost per query by model
    - LLM response latency
    - Guardrail activation rate
    - Structured output validation failures
    
  business_metrics:
    - Monthly savings generated (all users)
    - Subscriptions cancelled via automation
    - Subscriptions re-activated via automation
    - User satisfaction (thumbs up/down on recommendations)
    - Conversion rate (free → premium)
    - Churn rate
    
  agent_metrics:
    - Plan acceptance rate (human approval %)
    - Action success rate (cancel/subscribe succeeded)
    - Retry rate (how often agents need second attempt)
    - Escalation rate (how often agents escalate to user)
    - Memory utilization (semantic/episodic/procedural entries)
```

---

## 14. Data Architecture: Production Scale

### 14.1 Database Schema (Simplified)

```sql
-- Core tables (PostgreSQL)
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT UNIQUE NOT NULL,  -- encrypted
    name TEXT,                    -- encrypted
    household_size INT DEFAULT 1,
    budget_limit DECIMAL(8,2),
    tier TEXT DEFAULT 'free',
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE subscriptions (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    service_name TEXT NOT NULL,
    tier TEXT,
    monthly_cost DECIMAL(8,2) NOT NULL,
    billing_date INT,
    status TEXT DEFAULT 'active',
    subscribed_since DATE,
    last_used_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE viewing_logs (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    subscription_id UUID REFERENCES subscriptions(id),
    title TEXT NOT NULL,
    tmdb_id INT,
    duration_minutes INT,
    watched_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE rotation_plans (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    plan_data JSONB NOT NULL,         -- Full RotationPlan Pydantic model
    status TEXT DEFAULT 'proposed',   -- proposed, approved, rejected, executed
    savings_projected DECIMAL(8,2),
    savings_actual DECIMAL(8,2),
    created_at TIMESTAMPTZ DEFAULT now(),
    approved_at TIMESTAMPTZ
);

CREATE TABLE action_logs (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    subscription_id UUID REFERENCES subscriptions(id),
    action_type TEXT NOT NULL,         -- cancel, resubscribe, pause
    status TEXT DEFAULT 'pending',     -- pending, approved, executed, failed
    screenshot_before TEXT,            -- S3 URL
    screenshot_after TEXT,             -- S3 URL
    executed_at TIMESTAMPTZ,
    audit_data JSONB                   -- Full action context
);
```

---

## 15. Monetization Strategy

### 15.1 Pricing Tiers

| Tier | Price | Target User | Key Value |
|------|-------|-------------|-----------|
| **Free** | $0 | Casual optimizer | Try before you buy, basic tracking |
| **Premium** | $4.99/mo | Active rotator | Full AI + automation — pays for itself in month 1 |
| **Pro** | $9.99/mo | Power user / multi-household | Concierge + API + multi-household |
| **Annual Premium** | $39.99/yr | Committed user | 33% savings vs monthly |

### 15.2 Unit Economics

```yaml
unit_economics:
  premium_user:
    revenue_per_month: $4.99
    llm_cost_per_month: ~$0.50 (Gemini Flash + caching)
    infrastructure_per_user: ~$0.20
    api_costs_per_user: ~$0.10 (Watchmode/TMDB)
    gross_margin: ~$4.19 (84%)
    
  value_proposition:
    avg_savings_generated: "$25-50/month per user"
    cost_to_user: "$4.99/month"
    roi_for_user: "5-10x return"
```

---

## 16. Security & Compliance

```yaml
security:
  data_encryption:
    at_rest: "AES-256 (AWS KMS)"
    in_transit: "TLS 1.3"
    pii_fields: "Email, name encrypted at column level"
    
  authentication:
    method: "Auth0 with MFA support"
    sessions: "JWT (15min access + 7day refresh)"
    
  authorization:
    model: "RBAC (user, admin)"
    tenant_isolation: "Row-level security in PostgreSQL"
    
  browser_automation_security:
    credential_storage: "NEVER — uses browser saved sessions"
    session_isolation: "Separate Playwright contexts per user"
    audit_logging: "Every browser action logged with screenshots"
    sandbox: "Containerized browser (no host access)"
    
  compliance:
    gdpr: "Data export + deletion on request"
    ccpa: "Opt-out of data sharing"
    soc2: "Target for Year 2 (needed for enterprise)"
```

---

## 17. Project Structure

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
│   └── workflows/
│       ├── ci.yml                 # Lint, test, type-check
│       ├── eval.yml               # LLM evaluation suite
│       └── deploy.yml             # Build + deploy pipeline
├── backend/
│   ├── src/
│   │   ├── __init__.py
│   │   ├── py.typed               # PEP 561 — type hint support marker
│   │   ├── api/                   # FastAPI routes
│   │   │   ├── routes/
│   │   │   ├── middleware/
│   │   │   └── dependencies/
│   │   ├── agents/                # LangGraph agent definitions
│   │   │   ├── planner.py
│   │   │   ├── content_scout.py
│   │   │   ├── verifier.py
│   │   │   ├── executor.py
│   │   │   ├── monitor.py
│   │   │   └── graph.py           # LangGraph orchestration
│   │   ├── mcp_servers/           # MCP tool servers
│   │   │   ├── watchmode_server.py
│   │   │   ├── tmdb_server.py
│   │   │   ├── browser_server.py
│   │   │   └── calendar_server.py
│   │   ├── models/                # Pydantic schemas
│   │   ├── services/              # Business logic
│   │   ├── analytics/             # Metrics engine (from Stage 1)
│   │   ├── ai/                    # LLM abstraction + guardrails
│   │   ├── memory/                # LangMem integration
│   │   ├── evaluation/            # LLM-as-Judge eval pipeline
│   │   └── utils/
│   ├── tests/
│   │   ├── conftest.py            # Shared fixtures, mock agents, test DB
│   │   ├── unit/
│   │   ├── integration/
│   │   └── eval/                  # 500+ eval scenarios
│   ├── migrations/                # Alembic
│   ├── Dockerfile
│   ├── .dockerignore              # Excludes .git, tests, logs from image
│   ├── .pre-commit-config.yaml    # pinned hook set; strict subset of CI (CORRECTION 21)
│   ├── pyproject.toml             # Backend dependencies + tool config (PEP 621)
│   └── uv.lock                    # committed lockfile — deterministic installs; `uv sync --frozen` in CI/Docker
├── frontend/
│   ├── web/                       # React web app
│   └── mobile/                    # React Native app
├── infrastructure/
│   ├── terraform/                 # AWS infrastructure as code
│   ├── docker-compose.yml         # Local development
│   └── kubernetes/                # K8s manifests (if scaling)
├── docs/
│   ├── api/                       # OpenAPI docs
│   ├── architecture/              # System design diagrams
│   ├── architecture.dsl           # Structurizr DSL — single C4 model source; exported to Mermaid via structurizr-cli
│   ├── adr/                       # numbered, immutable ADRs (context → decision → consequences)
│   └── runbooks/                  # Operational procedures
├── .env.example                   # Required environment variables template
├── CONTRIBUTING.md                # Branch naming, commit style, PR process
├── LICENSE                        # MIT License
├── Makefile                       # make test, make lint, make eval, make docker-build
└── README.md
```

---

## 18. Project Evolution (3 Stages — v10.0)

*Backlog / positioned-last — production-grade **when built**, sequenced behind the lead trio. The retired v9.2 "S3 / Months 30-37 / Senior LLM Engineer capstone / monetization" framing is dropped; monetization, mobile, and multi-tenant SaaS are **optional beyond-portfolio extensions**, not requirements.*

| Stage | Role (v10.0) | StreamSmart layer & production deliverables | Exit criteria |
|---|---|---|---|
| **S1** | Foundation (GenAI-first core) | Advisory optimizer — content/pricing-API ingestion (Watchmode/TMDB) + subscription-rotation dashboard (Streamlit) + structured outputs; local **Ollama** for privacy-routed recommendations. 🆕 *(superseded — CORRECTION 68, via C70: the owner's own viewing and subscription data runs as `data_class="real"` → Claude API or Azure OpenAI; a local model, if kept, runs on the synthetic demo profile only. Text kept as recorded.)* | Advisory dashboard live; recommendations structured + validated. |
| **S2** | DE/AE hardening | Data platform — **dbt models** over content/pricing feeds + cost-optimization marts + **Airflow** content-monitoring pipeline + **data contracts** + **Kafka** ingestion + Docker/ECS. | Monitoring pipeline scheduled; contracts enforced; marts modeled + tested. |
| **S3** | Applied AI (agentic + eval) | Agentic subscription manager — **LangGraph** orchestration with **mandatory HITL approval on every financial/browser action**, LangSmith/**Arize Phoenix** tracing, LLM-as-judge eval gate. **Safety rail: never stores credentials, never enters payment**; screenshot audit trail; escalates on CAPTCHA/anti-bot. | HITL gate on 100% of actions; eval gate blocks regressions; safety rails audited. |

> **Optional beyond-portfolio extensions (not required):** Stripe/monetization, freemium tiers, React Native mobile, multi-household — pursue only as a personal-product choice, not as portfolio requirements.


## 19. Success Metrics

### Technical

| Metric | Target |
|--------|--------|
| Agent success rate | >95% (actions complete without escalation) |
| LLM eval score (recommendation quality) | >4.0/5.0 |
| Structured output validation rate | >99% |
| API response time (p95) | <500ms |
| Agent workflow completion (p95) | <30 seconds |
| System uptime | >99.5% |
| Test coverage | >85% |
| Eval suite scenarios | 500+ |

### Business

| Metric | Target (Year 1) |
|--------|------------------|
| Registered users | 10,000+ |
| Premium conversions | 1,000+ |
| MRR | $4,990+ |
| Avg savings per premium user | $25+/month |
| User retention (30-day) | >60% |
| NPS | >50 |

### Portfolio Impact

| Platform | Goal |
|----------|------|
| **GitHub** | Production-grade repo with full system design docs, comprehensive README |
| **LinkedIn** | "Built a production SaaS with multi-agent AI serving 10K+ users" |
| **Resume** | "Designed and deployed agentic AI platform with LangGraph, MCP, and LLMOps" |
| **Blog/Twitter** | Technical deep-dives on agent architecture decisions |
| **Monetization** | Real revenue-generating product (strongest possible portfolio signal) |

---

## 20. Risk Mitigation

| Risk | Severity | Mitigation |
|------|----------|------------|
| Streaming service ToS blocks automation | High | Browser automation mimics human behavior; rate-limited; fallback to manual guidance mode |
| CAPTCHA/anti-bot detection | High | Human escalation path; consider partnership with services for API access |
| Platform layout changes break automation | Medium | Resilient selectors + screenshot verification + alerting; community-maintained selector updates |
| LLM hallucinations in financial recommendations | High | LLM-as-Judge eval pipeline, price validation against DB, strict Pydantic schemas |
| User trust in autonomous actions | High | Mandatory human approval, screenshot audit trail, easy undo |
| API cost scaling | Medium | Gemini Flash for most queries, aggressive caching, token budgets per user |
| Data privacy breach | Critical | Encryption everywhere, no credential storage, SOC2 path, GDPR compliance |
| Market competition (Rocket Money adds rotation) | Medium | First-mover advantage + content intelligence moat + agent capabilities they lack |

---

## 21. Skills Required (Roadmap Alignment — v10.0)

| Skill | Stage | How StreamSmart Uses It |
|-------|-------|------------------------|
| Python, pandas, Pydantic | S1 ✅ | Core data models, analytics engine |
| **Polars** | ⬆️ S2 | Default engine for the analytics layer; pandas at the plotting boundary (CORRECTION 35) |
| LLM SDK, Streamlit | S1 ✅ | Stage-1 advisory dashboard |
| Ollama (local LLMs) | S1 | Privacy-preserving recommendations 🆕 *(superseded — CORRECTION 68, via C70: the owner's own viewing and subscription data runs as `data_class="real"` → Claude API or Azure OpenAI; a local model, if kept, runs on the synthetic demo profile only. Text kept as recorded.)* |
| **dbt + data contracts** | **S2** | **Content/pricing models + cost-optimization marts + quality gates** |
| **Airflow, Terraform, Kafka** | **S2** | **Content-monitoring pipeline; reproducible infra; API/content ingestion** |
| AWS (S3, ECS, RDS), Docker, PostgreSQL, Redis | S2 | Cloud infra, production data layer |
| Vector DBs (Pinecone), RAG | S2 | Content similarity + content-aware recommendations |
| **LangGraph agentic orchestration + HITL** | **S3** | **Rotation agent with mandatory human approval on every action** |
| **MCP + Playwright (approval-gated browser actions)** | **S3** | **Cancel/resubscribe with screenshot audit; never enters payment** |
| **LangSmith / Arize Phoenix tracing** | **S3** | **Agent trajectory tracing + debugging** |
| **LLM-as-judge eval + Automated Testing for LLMOps** | **S3** | **CI eval gate for recommendation quality** |
| FastAPI, System Design, Production Monitoring | S3 | Backend, architecture, observability |
| **Observability discipline (v10.0 CORRECTION 16)** | **S1 ✅** | **`structlog` over stdlib via `ProcessorFormatter` with `foreign_pre_chain` + `redact_pii` processor as the PII choke point; `pydantic-settings` + `SecretStr` as sole config entrypoint; `stamina` capped jittered retries. No `logging.yaml` — logging is configured in code.** |


---

## ✅ Approval Checklist

- [ ] Multi-agent architecture (4 agents) properly scoped
- [ ] MCP tool server design covers all integration needs
- [ ] Human-in-the-loop safety gates at every financial action
- [ ] LLMOps evaluation pipeline defined (LLM-as-Judge + CI/CD)
- [ ] Monetization tiers and unit economics validated
- [ ] Security architecture addresses automation risks
- [ ] Stage 1 → S3 evolution path is clear
- [ ] All roadmap skills mapped to product features
- [ ] Timeline realistic given skill acquisition schedule
- [ ] Scope matches an Applied AI Engineer → FDE portfolio piece (Stage 3; backlog / positioned-last)

---

## Quick Reference

```
┌─────────────────────────────────────────────────────────────┐
│      STREAMSMART OPTIMIZER — FULL PRODUCTION v1.0            │
│      🤖 Autonomous AI Subscription Management Platform       │
│      "Your AI Agent That Manages Streaming — So You Don't"   │
├─────────────────────────────────────────────────────────────┤
│  🧠 AGENT ARCHITECTURE                                       │
│     • 4 specialized agents (LangGraph orchestration)         │
│     • Planner → Content Scout → Verifier → Executor          │
│     • + Monitor Agent (continuous watchdog)                   │
│     • Human-in-the-loop at every financial action             │
│     • LangMem for long-term memory (3 types)                 │
│     • LangSmith for full agent tracing                       │
├─────────────────────────────────────────────────────────────┤
│  🔧 MCP TOOL INTEGRATION                                     │
│     • Watchmode MCP Server (content availability)            │
│     • TMDB MCP Server (metadata, releases)                   │
│     • Browser MCP Server (Playwright — cancel/subscribe)     │
│     • Calendar MCP Server (reminders, scheduling)            │
├─────────────────────────────────────────────────────────────┤
│  🤖 AUTOMATION ENGINE                                        │
│     • Auto-cancel unused subscriptions (with approval)       │
│     • Auto-resubscribe when content drops                    │
│     • Screenshot audit trail for every action                │
│     • NEVER stores credentials, NEVER enters payment         │
├─────────────────────────────────────────────────────────────┤
│  📊 PRODUCTION INFRASTRUCTURE                                │
│     • FastAPI + React + React Native                         │
│     • PostgreSQL + Redis + Pinecone + S3                     │
│     • AWS ECS (Fargate) with auto-scaling                    │
│     • Auth0 authentication + encryption                      │
├─────────────────────────────────────────────────────────────┤
│  🧪 LLMOPS & EVALUATION (S3 Capstone)                  │
│     • LLM-as-Judge evaluation pipeline                       │
│     • 500+ test scenarios                                    │
│     • CI/CD gate (blocks deploy if scores drop)              │
│     • Production monitoring (Prometheus + Grafana)            │
├─────────────────────────────────────────────────────────────┤
│  💰 MONETIZATION                                             │
│     • Free: 3 subs, basic analytics                          │
│     • Premium ($4.99/mo): Full AI + automation               │
│     • Pro ($9.99/mo): Concierge + API + multi-household      │
│     • Target: $5K+ MRR Year 1                                │
├─────────────────────────────────────────────────────────────┤
│  🎯 SKILLS SHOWCASED                                         │
│     • LangGraph, CrewAI, MCP, LangMem, LangSmith            │
│     • Playwright browser automation                          │
│     • LLMOps evaluation (LLM-as-Judge)                       │
│     • Event-driven microservices                             │
│     • Full-stack SaaS (FastAPI + React)                      │
│     • Revenue-generating production system                    │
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
    A[👤 User Account + Subscriptions] --> B[LangGraph Orchestrator]
    B --> C[📺 Content Agent - Watchmode/TMDB]
    B --> D[💰 Savings Agent - Cost Optimizer]
    B --> E[📅 Rotation Agent - Schedule Planner]
    B --> F[🌐 Browser Agent - MCP Cancel/Resubscribe]
    C --> G[Multi-Agent Consensus]
    D --> G
    E --> G
    F --> G
    G --> H[Pydantic Structured Plan]
    H --> I[📊 Production SaaS Dashboard]
    I --> J[LLMOps Evaluation Pipeline]
```

> **Why Mermaid?** Renders directly in GitHub README — no PNG files to maintain, stays in sync with code, signals architectural thinking to recruiters. Recruiters see the diagram without clicking external links.

---

**Document Status:** 📋 DRAFT (v1.3 — Roadmap v8.3 alignment: Agent Patterns Named + A2A Protocol Section)  
**Date:** May 07, 2026  
**Target (v10.0):** Stage 3 within the 3-stage model (backlog — no S3).
**Sequencing:** backlog — after the lead trio (DataVault → PolicyPulse → Crucible).
**Predecessor:** StreamSmart Optimizer Stage 1 (Advisory Dashboard)

*"Agentic subscription manager with mandatory human-in-the-loop, MCP browser actions, and an LLM-as-judge eval gate — a production-grade **Applied AI Engineer → FDE** portfolio piece (backlog / positioned-last)."*
---

## 📚 Courses & Certifications — take-order table (v10.0 reference)

*Synced to roadmap **v10.0** (through CORRECTION 72) — 🆕 **re-synced by CORRECTION 73** (13 Dec 2026). **Every course this project uses, grouped by the stage in which the project uses it — take them top to bottom.** Numbering is continuous across the stages. A course the roadmap schedules earlier for another project sits in the stage where this project first uses it, and its Stage cell says so (dbt, for example, is taken in Stage 1 for DataVault and used by most projects in Stage 2). **The Stage 1 build sheet carries the Stage 1 rows only.** Order inside a stage, the roadmap's master order, beginner before intermediate before advanced, except where the roadmap already rules otherwise — a pull-forward, a stated prerequisite, a timing ruling (dbt Fundamentals in plan Weeks 5–6 and the dbt Certified Developer Path from Week 11, CORRECTION 56; AI-901 in plan Weeks 13–14, CORRECTION 58), or an exam placed straight after the course that prepares it. **Level** is the provider's own label where marked (P), otherwise inferred from prerequisites and content; exams and books carry none. Progress lives in the roadmap's done-cells and is not copied here, so this table cannot drift from it. Names match the roadmap's stage tables. 🎖️ = committed certification; ⏸️ = conditional, taken only on a named trigger and **never stacked**; 🔭 = watchlist, 0 hours. **All certifications are self-funded — seven committed ≈ $904** (the Claude exam moved to conditional — CORRECTION 50; was eight ≈ $1,029); ceiling ≈ $1,594 with one Claude exam, ≈ $1,719 with both. The shipped production-grade project is the primary hiring signal — certs are tiebreakers.*

### 🎓 Take-order — StreamSmart (consumer AI, backlog)

🆕 **Courses per stage (CORRECTION 73):** Stage 1: **14** · Stage 2: **11** · Stage 3: **8** — **33 rows** in all (courses, certifications). The Stage 1 build sheet carries rows 1–14 only.

#### Stage 1 — Internal AI Builder (Months 1–8) · 14 rows

| # | Course / Certification | Source | Cost | Stage | Level | Why here, in this position |
|---|---|---|---|---|---|---|
| 1 | Python for Everybody Specialization | Coursera · U. Michigan | Free (audit) | S1 | Beginner | Language floor — everything below assumes it. |
| 2 | Mode Analytics SQL Tutorial | Mode | Free | S1 | Beginner | SQL fluency first — the most load-bearing skill in DE/AE postings. |
| 3 | Introduction to Git and GitHub | Coursera · Google | Free (audit) | S1 | Beginner | Branch → PR → self-review. |
| 4 | uv — Python Packaging & Environments | Astral docs + Sweigart quickstart | Free | S1 | Beginner | Before the first commit. |
| 5 | Pre-Commit Hooks — Molin four-part series | Blog series | Free | S1 | Beginner | Hooks before history. |
| 6 | Architecture Documentation: C4 + ADR | c4model.com + AWS Prescriptive Guidance | Free | S1 | Intermediate | Before the first architecture decision, so ADR-0001 is written properly rather than back-filled. |
| 7 | Docker for Beginners with Hands-on Labs | KodeKloud | Free | S1 | Beginner | Containerize. |
| 8 | CS50P — Introduction to Programming with Python | HarvardX | Free | S1 | Beginner | Unit tests and debugging — a gate is only as trustworthy as its tests. |
| 9 | AI Python for Beginners | DeepLearning.AI | Free | S1 | Beginner | Python for prompts and API calls — the bridge to the advisor. |
| 10 | 30 Days of Streamlit | Streamlit | Free | S1 | Beginner | The app surface. |
| 11 | 30 Days of AI Challenge | Streamlit | Free | S1 | Beginner | Chat UI for the advisory dashboard. |
| 12 | Building with the Claude API | Anthropic Academy | Free | S1 | Intermediate | Structured outputs for the recommendation surface. |
| 13 | 🎖️ **AI-901** Azure AI Fundamentals | Microsoft · Pearson VUE | **$99** ✅ | S1 · Q2, plan Weeks 13–14 (C58) | — | Shared with the lead projects; nothing StreamSmart-specific. 🆕 *C58: exam in Q2, plan Weeks 13–14.* |
| 14 | ⏸️ **AB-620** AI Agent Builder Associate | Microsoft | ~$165 — **CONDITIONAL** | S1–S2 | — | **Not by default.** |

#### Stage 2 — Analytics / Data Engineer (Months 9–20) · 11 rows

| # | Course / Certification | Source | Cost | Stage | Level | Why here, in this position |
|---|---|---|---|---|---|---|
| 15 | dbt Fundamentals | dbt Labs | Free | Roadmap: taken in S1, plan Weeks 5–6 (C56, for DataVault) · used here in S2 | Beginner | Cost-optimization marts. |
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

#### Stage 3 — Applied AI Engineer → FDE track (Months 21–32) · 8 rows

| # | Course / Certification | Source | Cost | Stage | Level | Why here, in this position |
|---|---|---|---|---|---|---|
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

---

**Document Status:** 📋 DRAFT — v10.0-aligned Full-Production companion. Stages: S1 (built first) → S2 (DE/AE) → S3 (Applied AI → FDE). One evolving system.
**Last aligned:** v10.0 (2026 Market Realignment).
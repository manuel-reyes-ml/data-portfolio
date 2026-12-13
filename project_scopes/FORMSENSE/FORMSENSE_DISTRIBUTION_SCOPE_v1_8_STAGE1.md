# 📄 FORMSENSE — Stage 1 Project Scope v1.8

## AI-Powered Distribution Form Validator for Retirement Plan Operations
## "From Paper to Processing" — Intelligent Document Extraction with Automated Escalation

**Document Version:** 1.8 (🎯 **v10.0 ALIGNMENT** — Stage-1 foundation of the (Supporting) FormSense project; 3-stage model; destination Applied AI Engineer → FDE. Prior v1.6/1.7 note archived below.)
**Last Updated:** August 10, 2026 · 🆕 December 9, 2026 (roadmap v10.0 **CORRECTION 70** — data placement & warehouse ruling; harness note on the project tree (C67/C69); additive, same version) · 🆕 December 13, 2026 (roadmap v10.0 **CORRECTION 73** — course take-order table re-synced (one master easy → advanced order, every roadmap course this project uses, C50/C66 fixes); additive except the re-synced course table, same version)  
**Status:** 📋 DRAFT — Awaiting Approval  
**Author:** Manuel Reyes  
**Strategic Priority:** 📄 DOCUMENT INTELLIGENCE — Multimodal AI for Financial Services Operations

---


## 🎯 v10.0 ROADMAP ALIGNMENT & STAGE-EVOLUTION ARC — AUTHORITATIVE

> **This block governs.** Where anything below it conflicts (old stage numbers, retired titles, pre-v10.0 portfolio lists), **this block wins.**

**Aligned to:** Career Roadmap **v10.0 (2026 Market Realignment)**.

**Governing model:** **3 stages, not 5.** The retired 14-month "ML Engineer" stage is now an **embedded ML-literacy module inside Stage 3** (earned-overlay — ships only if it beats the baseline). The destination title is **Applied AI Engineer → Forward Deployed Engineer (FDE)**; the retired "Senior LLM Engineer" title is dropped. **This project is ONE system that evolves across stages — never rebuilt per stage.**

**Portfolio role:** 🧩 **Supporting** (production-grade) — Stage 1 of the FormSense document-ops project. In v10.0, **flagship vs supporting = size & emphasis, not a quality tier — every project is production-grade.** Lead projects get new tooling first and are updated continuously as skills grow.

**Stage-evolution arc:**

| Stage | Theme | This project's layer |
|---|---|---|
| **S1** | Foundation (GenAI-first core) | Multimodal extract → validate → route — concurrent email-body ‖ form-image extraction + field-level reconciliation; GEval ≥ 0.85; synthetic ERISA forms. |
| **S2** | DE/AE hardening | Document-ops pipeline — landed structured outputs + **dbt models** (SLA/exception analytics) + contracts + Airflow/SQS + Docker/ECS + monitoring. |
| **S3** | Applied AI (RAG/agentic + eval) | Agentic workflow (routing + evaluator-optimizer + HITL) + MCP (email/ticket) + Form-History RAG + three-layer eval + Phoenix. |

- **Every project's S2 adds:** ingestion → **dbt-tested models (CI-gated)** → **data contracts** (Great Expectations) → warehouse/lakehouse → **Airflow** (idempotent runs) → Docker/**ECS** → monitoring + written **postmortem** → **semantic/metrics layer**.
- 🆕 **Data placement & warehouse (roadmap v10.0 CORRECTION 70).** The *warehouse/lakehouse* step above is **named per project, not assumed**: only **DataVault** runs a cloud warehouse — **Snowflake**, as a second dbt target for its S2 gold marts beside DuckDB; every other project stays on local **DuckDB / Postgres**, and its ADR says why. Three data classes decide where data lives: **synthetic** → public repo + CI · **licensed / private** (vendor terms forbid redistribution, or the owner's own personal data) → private local store — gitignored or a private repo — never committed or displayed raw · **regulated real** (participant data) → never leaves the employer's environment and never lands in a personal account or warehouse. For LLM routing, licensed and personal data run as `data_class="real"` (CORRECTION 68: Claude API or Azure OpenAI only). **This project:** synthetic forms only; real distribution forms are regulated data and are never ingested; Postgres (S2); **no cloud warehouse**.
- **Every project's S3 adds:** RAG/GraphRAG/agentic layer + **three-layer eval** (per-query metrics · trajectory tracing · drift vs frozen golden set) + **observability (Arize Phoenix, OTel-native, free)** + MCP + **HITL** on irreversible actions.

**Production standard (non-negotiable, ALL projects):** business-outcome headline · Mermaid diagram · **C4 Context diagram (+ Container view on lead flagships)** 🆕 · **`docs/adr/` — numbered, immutable Architecture Decision Records (context → decision → consequences)** 🆕 · Dockerfile · eval-metrics table · 15–30s demo GIF · "What I Learned" · **synthetic data only in public repos** · `pyproject.toml` + `uv.lock` + `src/` + `py.typed` + ruff + mypy · **structured logging (`structlog` over stdlib via `ProcessorFormatter`) + PII redaction processor · typed config (`pydantic-settings`, `SecretStr` credentials) · capped jittered retries (`stamina`)** · Conventional Commits · **🆕 `.pre-commit-config.yaml` — pinned hook set, enforced locally (v10.0 CORRECTION 21)**. *(🆕 C4 + ADR added per roadmap v10.0 CORRECTION 8, July 2026 — additive documentation discipline: the decision-and-defense artifacts Applied-AI/FDE interviews probe; same doc version, no structural change.)* **🆕 Toolchain (v10.0 CORRECTION 14, July 2026):** the C4 diagram and the Mermaid diagram come from **one source** — the architecture is modeled once in **Structurizr DSL** (`docs/architecture.dsl`, version-controlled) and the C4 Context/Container views are exported to **Mermaid** via `structurizr-cli` for the README, so the two never drift. Structurizr Lite is free and self-hosts in Docker (already required); model in Structurizr, render out to Mermaid. Additive; same doc version.* **🆕 Dual agentic harness (July 2026; CORRECTION 42):** every repo carries **both** harnesses — **`.opencode/`** and **`.claude/`** — generated from one shared prompt layer and governed by a single portable **`AGENTS.md`** contract, plus a **`hooks/guard.py`** `PreToolUse` guard that blocks `git commit`/`push` so every commit is human by construction. Concretely, `.opencode/` carries (`agents/` — subagent definitions where the filename becomes the agent name; `commands/` — `/`-invoked slash commands), plus **`AGENTS.md`** and **`opencode.jsonc`** at the root. This mirrors the existing `.cursor/rules/` setup rather than replacing it — OpenCode's `instructions[]` field can load `.cursor/rules/*.md` directly and combines them with `AGENTS.md`, so **one set of standards drives both harnesses** and neither drifts. Tooling discipline, not a portfolio artifact.* *🆕 (roadmap v10.0 CORRECTION 69 · ADR-0013, propagated by CORRECTION 70): `.cursor/` is retired — the shared rules now live in `.github/docs/prompts/rules/<name>.md`; OpenCode loads them through `instructions[]` and generated agent bodies, Claude Code through generated `.claude/rules/`. One set of standards still drives both harnesses. Text kept as recorded.*

> **🆕 Pre-commit standard (roadmap v10.0 CORRECTION 21, August 2026).** This repo carries a pinned `.pre-commit-config.yaml`. **Governing rule: the hook set is a strict *subset* of the CI gate — CI stays authoritative, and no check exists locally that does not also run in CI.** Hooks are pinned by `rev:`, never floating. **Tier A (this repo):** `pre-commit/pre-commit-hooks` (`trailing-whitespace`, `end-of-file-fixer`, `check-yaml`, `check-toml`, `check-added-large-files`, `check-merge-conflict`, `detect-private-key`) · `astral-sh/ruff-pre-commit` → **`ruff-check` (with `--fix`) placed *before* `ruff-format`**, because the linter's fix behaviour can emit changes that then need reformatting (note: the linter hook id is `ruff-check`; the retired bare `ruff` id is not used) · `astral-sh/uv-pre-commit` → **`uv-lock`**, which is what turns the CORRECTION 13 reproducible-build claim from an assertion into an enforced invariant · **`gitleaks`** for secret scanning. **Tier C (`commit-msg` stage):** `conventional-pre-commit` — the Conventional Commits standard above is now **enforced, not merely declared**; install with `pre-commit install --hook-type commit-msg`. **Tier B (this repo handles notebooks):** **`nbstripout`** — strips notebook output before Git sees it. This extends the CORRECTION 16 PII choke point from the *logging* boundary to the *git* boundary; combined with `detect-private-key` and `gitleaks` it is the commit-time enforcement of the **synthetic-data-only-in-public-repos** rule, which otherwise depends on remembering to clear output every single time.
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
2. [Strategic Positioning](#2-strategic-positioning)
3. [Market Validation](#3-market-validation)
4. [Business Problem](#4-business-problem)
5. [Data Architecture](#5-data-architecture)
6. [Feature Framework](#6-feature-framework)
7. [Phase 1: Form Extraction Engine](#7-phase-1-form-extraction-engine-weeks-1-3)
8. [Phase 2: Validation + Email Escalation + Reply Reconciliation + Dashboard](#8-phase-2-validation--email-escalation--reply-reconciliation--dashboard-weeks-4-5)
9. [AI Guardrails](#9-ai-guardrails)
10. [Tech Stack](#10-tech-stack)
11. [Project Structure](#11-project-structure)
12. [Sample Form Strategy](#12-sample-form-strategy)
13. [Success Metrics](#13-success-metrics)
14. [Risk Mitigation](#14-risk-mitigation)
15. [Timeline Summary](#15-timeline-summary)
16. [Project Evolution (3 Stages)](#16-project-evolution-3-stages)

---

## 1. Executive Summary

**FormSense** is an AI-powered document processing system that reads retirement plan distribution forms (often handwritten or hand-selected checkboxes), extracts participant selections and information, validates completeness against business rules, and routes the result appropriately: complete forms generate a processing ticket for operations, while incomplete forms trigger an automated email to the financial advisor company requesting the missing information.

This is a **Multimodal AI project** — using vision-capable LLMs to understand document layouts, handwriting, and checkbox selections. It demonstrates the intersection of AI and financial services operations, directly applicable to daily work at Daybright Financial.

### Why This Project Matters

| Factor | Why It Wins for Portfolio |
|--------|--------------------------|
| **$17.8B market** | Intelligent Document Processing (IDP) projected to reach $17.8B by 2032 |
| **88% of financial institutions** prioritizing document automation in 2025 digital transformation | Extend Research (2026) |
| **Directly applicable** | You process these exact distribution forms daily at Daybright Financial |
| **Multimodal AI showcase** | Vision LLM (Gemini Pro Vision) reading handwritten forms — advanced skill signal |
| **End-to-end workflow** | Extract → Validate → Route (email OR ticket) — not just extraction but complete automation |
| **ERISA relevance** | Addresses compliance requirements for retirement plan distribution processing |
| **Finance domain differentiator** | No tutorial teaches this — requires genuine operations domain expertise |

### What Makes This Project Different

| Dimension | Typical "OCR/Form Extraction" Tutorial | FormSense |
|-----------|---------------------------------------|-----------|
| **Forms** | Generic invoices or receipts | Retirement plan distribution forms (checkboxes, signatures, handwriting) |
| **Extraction** | Simple OCR text extraction | Multimodal LLM understanding (layout, checkboxes, handwriting, context) |
| **Validation** | Basic "is field empty?" checks | Business rule validation (distribution type requires specific fields, tax withholding ranges, beneficiary requirements) |
| **Routing** | None — just extracts data | Complete workflow: email advisor for missing info OR create operations ticket |
| **Domain** | Generic documents | ERISA-regulated retirement plan operations (real compliance requirements) |
| **AI Architecture** | Single provider, raw text | Provider-agnostic SDK (Gemini/OpenAI/Claude) |
| **AI Outputs** | Unstructured text responses | Pydantic-validated structured outputs (FormExtraction, ValidationResult, EscalationEmail, ProcessingTicket) |
| **Guardrails** | None | Financial data validation, PII protection, extraction confidence scoring |
| **Observability** | None | Token usage, cost tracking, extraction accuracy metrics |
| **CI/CD** | None | GitHub Actions on every PR |

### Core Capabilities

- **Multimodal Form Reading:** Upload PDF/image of distribution form → AI reads checkboxes, handwriting, selections, and printed text
- **🆕 Multi-Source Extraction (email body + form, concurrent):** a request typically arrives as an **email with the distribution form attached**, and transaction fields may appear in the **email body, the form, or both** — so on intake the same structured schema is extracted **concurrently from both sources** and **reconciled** field-by-field (higher-confidence value wins on overlap, agreement raises confidence, conflicts flag for human review). The identical mechanism later handles an advisor's escalation reply. Structured extraction over known sources, **not** graph retrieval (no GraphRAG/knowledge-graph layer).
- **Intelligent Field Extraction:** Extract 15+ fields including participant info, distribution type, payment method, tax elections, and beneficiary data
- **Business Rule Validation:** Validate extracted data against retirement plan distribution rules (required fields per distribution type, valid ranges, cross-field dependencies)
- **Smart Routing:** Complete forms → generate operations processing ticket | Incomplete forms → generate email to financial advisor with specific missing items
- **Confidence Scoring:** Every extracted field rated for confidence; low-confidence fields flagged for human review
- **Structured Outputs:** Pydantic-validated extraction results with field-level confidence
- **AI Observability:** Token usage, cost tracking, extraction accuracy metrics
- **Production Practices:** GitHub Actions CI, type hints, comprehensive testing, sample forms

> 📥 **Multi-source extraction flow (v1.6):** FormSense reads **two sources per case, together**. At **initial intake** a request usually arrives as an **email body + attached PDF form**, and the transaction details may sit in either or both — so both are extracted **concurrently** into the *same* `FormExtraction` schema and **reconciled** (per-field confidence wins on overlap, agreement raises confidence, unresolved conflicts → human review). The **same mechanism** later handles an advisor's escalation reply. Net flow: *intake (email + form) → reconcile → validate → route; if incomplete → email advisor → read the reply → reconcile → complete the ticket.* No retrieval/graph layer. (Cross-document linking via a knowledge graph remains a separate, optional Stage 2/3 concern — see §16 "Form history RAG.")

---

> 🔁 **Agentic Loop Spec (roadmap v8.8):**
> - **Loop type:** *goal-loop* — intake → reconcile → validate → route → (if incomplete) escalate → read advisor reply → reconcile → re-validate, until the case is complete or the round-cap is hit.
> - **Verifier:** business-rule validation + per-field **confidence threshold** (the loop's "can say no"); cross-source agreement raises confidence.
> - **Autonomy:** runs **unattended** (extraction/routing are verifiable and non-irreversible), with a **human-review gate on low-confidence fields** and a **max-escalation-round cap** to prevent email ping-pong. No financial/irreversible action → no sign-off gate required.

## 2. Strategic Positioning

### 2.1 Roadmap Alignment (Stage 1: GenAI-First Core → Applied AI)

This project directly delivers on **4 critical roadmap objectives**:

| Roadmap Goal | How FormSense Delivers |
|-------------|------------------------|
| "Build AI-powered dashboards and chatbots" (Stage 1 Strategy) | ✅ Streamlit dashboard with AI form processing pipeline |
| "LLM SDKs (Gemini, OpenAI, Claude)" (Month 3-5 Skills) | ✅ Multimodal Gemini Vision SDK for document understanding |
| "Production AI systems" (Roadmap Philosophy) | ✅ End-to-end workflow: extract → validate → route (real business process) |
| "Finance domain expertise as differentiator" (Career Strategy) | ✅ Retirement plan distribution forms — no tutorial teaches this |

### 2.2 Portfolio Ecosystem

```
PORTFOLIO PROJECT ECOSYSTEM (Stage 1)
═══════════════════════════════════════════

1. 1099 Reconciliation Pipeline ✅ DEPLOYED
   └─ Skills: Python, Pandas, ETL, pytest, CI/CD
   └─ Impact: $15K/year savings, 95% time reduction

2. DataVault Analyst ⭐ FIRST AI PROJECT
   └─ Skills: LLM SDK, PandasAI, Streamlit, PII handling
   └─ AI Pattern: SDK-first architecture (shared across all projects)

3. PolicyPulse 🧠 RAG FOUNDATION
   └─ Skills: Embeddings, chunking, semantic search, RAG
   └─ AI Pattern: Document → Embedding → Retrieval → Generation

4. FormSense 📄 DOCUMENT INTELLIGENCE (THIS SCOPE)
   └─ Skills: Multimodal LLM, form extraction, validation, email automation
   └─ AI Pattern: Vision AI for financial document processing
   └─ NEW SKILL: Multimodal AI (image/PDF understanding)

5. Operations-Demand-Intelligence 📊 ENTERPRISE ANALYTICS
   └─ Reuses: AI layer from DVA + document skills from FormSense

6. StreamSmart Optimizer 💰 CONSUMER AI APP
   └─ Skills: API integration, rotation planning, cost optimization

7. Attention-Flow Catalyst 🧩 SUPPORTING (production-grade)
   └─ Reuses: All shared AI patterns from above projects
```

### 2.3 The "30-Second Rule" Optimization

- **README hero section:** GIF showing "upload form → AI reads checkboxes → validates → generates email or ticket" in 10 seconds
- **Live demo link:** Streamlit Cloud deployment (click and try immediately)
- **Business impact:** "Automates 80% of distribution form intake processing, reducing errors by 90% and saving 20+ hours/week"
- **Tech badges:** Python, Streamlit, Gemini Vision SDK, Multimodal AI, Pydantic, GitHub Actions

---

## 3. Market Validation

### 3.1 Industry Adoption

| Statistic | Source |
|-----------|--------|
| IDP market projected to reach $17.8B by 2032 (28.9% CAGR) | Docsumo (2025) |
| 88% of financial institutions prioritizing document automation in 2025 | Extend Research (2026) |
| 63% of Fortune 500 companies implemented IDP solutions | Extend Research (2026) |
| Financial services + healthcare account for 50%+ of IDP use cases | Everest Group |
| AI-automated systems streamline loans, hardship withdrawals, and distribution processing | Benefits Law Advisor (2025) |
| One financial services firm saved $2.9M annually after IDP adoption | Docsumo (2025) |
| Principal Financial achieved same-day processing for 96% of transactions with AI | Iralogix (2025) |
| Organizations report 30-200% ROI in first year of document automation | Docsumo (2025) |

### 3.2 Why Multimodal LLM Over Traditional OCR

| Approach | Traditional OCR | Multimodal LLM (FormSense) |
|----------|----------------|----------------------------|
| **Checkbox detection** | Template-based, breaks with layout changes | Understands intent — "the 'Lump Sum' option is checked" |
| **Handwriting** | Low accuracy for cursive/messy | High accuracy with context understanding |
| **Layout understanding** | Fixed coordinates per template | Semantic understanding of form structure |
| **Cross-field validation** | Separate rule engine required | Can reason about field relationships natively |
| **New form versions** | Requires re-templating | Adapts automatically to layout changes |
| **Cost for Stage 1** | Free (Tesseract) | ~$0.01-0.05 per form (Gemini Vision API) |

### 3.3 Competitive Landscape

| Solution | What It Does | What's Missing |
|----------|-------------|----------------|
| **Manual review** | Human reads each form | 5-10 min per form, error-prone, not scalable |
| **Tesseract OCR** | Basic text extraction | No checkbox detection, no handwriting, no validation |
| **AWS Textract** | Form field extraction | Generic — doesn't understand retirement distribution rules |
| **Google Document AI** | Structured extraction | Requires custom processors, no business logic |
| **FormSense** | Multimodal extraction + retirement-specific validation + routing | ✅ Domain-specific, end-to-end, affordable |

---

## 4. Business Problem

### 4.1 Context

At Daybright Financial (and across the retirement plan industry), distribution form processing is a daily workflow:

1. **Financial advisor** sends a distribution form for a plan participant (often filled out by hand)
2. **Operations team** must manually read the form, identify what's selected, check for completeness
3. **If incomplete:** Operations emails the advisor asking for the missing information (delays processing 2-5 days)
4. **If complete:** Operations creates a processing ticket and begins the distribution

**Current Pain Points:**
- **Manual reading:** Each form takes 5-10 minutes to review manually
- **Handwriting challenges:** Checkboxes ambiguous, handwriting illegible, marks unclear
- **High error rate:** ~15-20% of forms have missing or inconsistent information
- **Slow escalation:** When info is missing, manual email drafting adds 10-15 minutes per case
- **No standardization:** Different reviewers may interpret forms differently
- **No audit trail:** No structured record of what was extracted or why it was escalated

### 4.2 Solution

**FormSense** automates this entire workflow:

1. **Upload** distribution form (PDF or image)
2. **AI reads** the form using multimodal vision — detects checkboxes, handwriting, printed text
3. **Extracts** all fields into structured data (Pydantic models)
4. **Validates** against business rules (required fields per distribution type, valid ranges)
5. **Routes** based on validation result:
   - ✅ **Complete** → generates processing ticket for operations team
   - ❌ **Incomplete** → generates email to financial advisor listing specific missing items
6. **Dashboard** shows processing pipeline, extraction results, and audit trail

### 4.3 Distribution Form Fields to Extract

| Field Category | Fields | Extraction Challenge |
|---------------|--------|---------------------|
| **Participant Info** | Name, SSN (last 4), DOB, Address, Phone | Handwritten or printed text |
| **Plan Info** | Plan name, Plan number, Account number | Pre-printed + handwritten |
| **Distribution Type** | Lump sum, Partial, Installment, Required Minimum Distribution (RMD), Hardship | Checkbox selection (often hand-marked) |
| **Payment Method** | ACH/Direct Deposit, Check, Wire Transfer, Rollover to IRA/other plan | Checkbox + account details |
| **Tax Withholding** | Federal withholding %, State withholding %, Opt-out election | Checkbox + written percentage |
| **Beneficiary** | Spouse consent (if applicable), Beneficiary name | Signature + printed name |
| **Authorization** | Participant signature, Date signed, Advisor signature | Signature detection (present/absent) |
| **Special Instructions** | Free-text notes from advisor or participant | Handwritten text |

### 4.4 Measurable Business Impact

| Metric | Current State | With FormSense | Impact |
|--------|--------------|----------------|--------|
| Form review time | 5-10 min per form | < 30 seconds | **95% faster** |
| Error rate (missed fields) | 15-20% | < 3% | **85% reduction** |
| Escalation email drafting | 10-15 min per email | Automated | **100% time saved** |
| Forms processed per day | 20-30 (manual) | 100+ (AI-assisted) | **3-5x throughput** |
| Inconsistency rate | Varies by reviewer | 0% (same rules always) | **100% consistent** |
| Audit trail | None | Full extraction log | **Complete traceability** |
| Estimated annual savings | — | $40K+ (labor time) | **Direct ROI** |

---

## 5. Data Architecture

### 5.1 Processing Pipeline

```
FORMSENSE PROCESSING PIPELINE
══════════════════════════════

Form Upload             AI Extraction           Validation              Routing
┌──────────────┐      ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│ PDF/Image    │ ──►  │ Multimodal   │ ──►  │ Business     │ ──►  │ Complete?    │
│ Distribution │Gemini│ Field        │Pydnt │ Rule         │      │              │
│ Form         │Vision│ Extraction   │ ic   │ Validation   │      │  YES ──► 🎫  │
│              │  API │ + Confidence │Valid │ Engine       │      │  NO  ──► 📧  │
└──────────────┘      └──────────────┘      └──────────────┘      └──────────────┘
                                                                         │
                                                    ┌────────────────────┤
                                                    │                    │
                                                    ▼                    ▼
                                           ┌──────────────┐    ┌──────────────┐
                                           │ 🎫 Processing │    │ 📧 Advisor   │
                                           │ Ticket        │    │ Email        │
                                           │ (Operations)  │    │ (Missing     │
                                           │               │    │  Items List) │
                                           └──────────────┘    └──────────────┘
```

### 5.2 Pydantic Schemas (Structured Outputs)

```python
class ExtractedField(BaseModel):
    """Single field extracted from form."""
    field_name: str             # "distribution_type"
    field_value: str | None     # "Lump Sum" or None if not found
    confidence: float           # 0.0-1.0
    location_description: str   # "Section 3, checkbox area, top-left"
    extraction_method: str      # "checkbox_detected" | "handwriting_ocr" | "printed_text"
    requires_review: bool       # True if confidence < 0.8

class FormExtraction(BaseModel):
    """Complete extraction result from a distribution form."""
    form_id: str                # "FS-2026-00123"
    extraction_timestamp: datetime
    
    # Participant Info
    participant_name: ExtractedField
    ssn_last_four: ExtractedField
    date_of_birth: ExtractedField
    address: ExtractedField
    phone: ExtractedField
    
    # Plan Info
    plan_name: ExtractedField
    plan_number: ExtractedField
    account_number: ExtractedField
    
    # Distribution Details
    distribution_type: ExtractedField       # Lump Sum | Partial | Installment | RMD | Hardship
    distribution_amount: ExtractedField     # Dollar amount or "Full Balance"
    distribution_reason: ExtractedField     # Separation, Retirement, Hardship, etc.
    
    # Payment Method
    payment_method: ExtractedField          # ACH | Check | Wire | Rollover
    bank_routing_number: ExtractedField     # If ACH
    bank_account_number: ExtractedField     # If ACH
    rollover_institution: ExtractedField    # If Rollover
    
    # Tax Elections
    federal_withholding_pct: ExtractedField
    state_withholding_pct: ExtractedField
    
    # Authorization
    participant_signature_present: ExtractedField  # True/False
    signature_date: ExtractedField
    advisor_signature_present: ExtractedField      # True/False
    spouse_consent_present: ExtractedField          # True/False/N/A
    
    # Metadata
    overall_confidence: float
    total_fields: int
    fields_extracted: int
    fields_missing: int
    extraction_cost_usd: float

class ValidationRule(BaseModel):
    """Single validation rule and its result."""
    rule_id: str                # "VR01"
    rule_name: str              # "Participant signature required"
    field_name: str             # "participant_signature_present"
    expected: str               # "True"
    actual: str | None          # "True" or None
    passed: bool                # True/False
    severity: str               # "critical" | "warning" | "info"
    message: str                # "Participant signature is missing"

class ValidationResult(BaseModel):
    """Complete validation of an extracted form."""
    form_id: str
    is_complete: bool           # All critical rules passed?
    rules_passed: int
    rules_failed: int
    rules_warned: int
    critical_failures: list[ValidationRule]
    warnings: list[ValidationRule]
    all_results: list[ValidationRule]

class EscalationEmail(BaseModel):
    """Generated email to financial advisor for missing information."""
    form_id: str
    advisor_company: str
    advisor_email: str          # From form or config
    subject: str                # "Distribution Form Incomplete — [Participant Last 4 SSN] — Action Required"
    body: str                   # Professional email listing missing items
    missing_items: list[str]    # ["Participant signature", "Federal withholding election"]
    priority: str               # "high" | "medium" | "low"
    created_at: datetime

class ProcessingTicket(BaseModel):
    """Operations processing ticket for complete forms."""
    ticket_id: str              # "OPS-2026-00456"
    form_id: str
    participant_name: str       # Extracted from form
    plan_name: str
    distribution_type: str
    distribution_amount: str
    payment_method: str
    priority: str               # Based on distribution type
    assigned_queue: str         # "distributions" | "rollovers" | "hardship"
    created_at: datetime
    extraction_confidence: float

class ProcessingMetrics(BaseModel):
    """Observability data per form processed."""
    form_id: str
    extraction_latency_ms: float
    validation_latency_ms: float
    total_latency_ms: float
    tokens_used: int
    estimated_cost_usd: float
    fields_extracted: int
    fields_missing: int
    overall_confidence: float
    routing_decision: str       # "ticket" | "email"
```

### 5.3 Validation Rules Engine

```yaml
# config/validation_rules.yaml
rules:
  # === CRITICAL (must pass for form to be complete) ===
  - id: VR01
    name: "Participant signature required"
    field: "participant_signature_present"
    condition: "equals"
    expected: "True"
    severity: "critical"

  - id: VR02
    name: "Signature date required"
    field: "signature_date"
    condition: "not_empty"
    severity: "critical"

  - id: VR03
    name: "Distribution type selected"
    field: "distribution_type"
    condition: "not_empty"
    severity: "critical"

  - id: VR04
    name: "Payment method selected"
    field: "payment_method"
    condition: "not_empty"
    severity: "critical"

  - id: VR05
    name: "Participant name provided"
    field: "participant_name"
    condition: "not_empty"
    severity: "critical"

  - id: VR06
    name: "SSN (last 4) provided"
    field: "ssn_last_four"
    condition: "matches_pattern"
    pattern: "^\\d{4}$"
    severity: "critical"

  # === CONDITIONAL RULES ===
  - id: VR07
    name: "Bank info required for ACH"
    condition: "if_then"
    if_field: "payment_method"
    if_value: "ACH"
    then_field: "bank_routing_number"
    then_condition: "not_empty"
    severity: "critical"

  - id: VR08
    name: "Rollover institution required for Rollover"
    condition: "if_then"
    if_field: "payment_method"
    if_value: "Rollover"
    then_field: "rollover_institution"
    then_condition: "not_empty"
    severity: "critical"

  - id: VR09
    name: "Spouse consent required for married participants"
    condition: "if_then"
    if_field: "distribution_type"
    if_value: "Lump Sum"
    then_field: "spouse_consent_present"
    then_condition: "not_empty"
    severity: "critical"
    note: "ERISA requires spouse consent for certain distribution types"

  - id: VR10
    name: "Hardship reason required for Hardship distribution"
    condition: "if_then"
    if_field: "distribution_type"
    if_value: "Hardship"
    then_field: "distribution_reason"
    then_condition: "not_empty"
    severity: "critical"

  # === WARNINGS ===
  - id: VR11
    name: "Federal withholding percentage in valid range"
    field: "federal_withholding_pct"
    condition: "in_range"
    min: 0
    max: 100
    severity: "warning"

  - id: VR12
    name: "Advisor signature recommended"
    field: "advisor_signature_present"
    condition: "equals"
    expected: "True"
    severity: "warning"
```

---

## 6. Feature Framework

### 6.1 Pre-Built Features (No AI Required)

| ID | Feature | Description |
|----|---------|-------------|
| **FS01** | Form Upload | Upload PDF/image of distribution form |
| **FS02** | Form History | Browse previously processed forms with status |
| **FS03** | Validation Dashboard | View pass/fail rates, common missing fields |
| **FS04** | Email Templates | View/edit escalation email templates |
| **FS05** | Processing Queue | View generated operations tickets |
| **FS06** | Analytics | Form volume, completion rates, processing time trends |

### 6.2 AI-Powered Features

| ID | Feature | Description |
|----|---------|-------------|
| **AI01** | Multimodal Form Reading | Gemini Vision reads PDF/image, understands layout and checkboxes |
| **AI02** | Field Extraction | Extract 15+ fields with per-field confidence scoring |
| **AI03** | Handwriting Recognition | Read handwritten text, numbers, and marks |
| **AI04** | Checkbox Detection | Identify checked vs unchecked boxes in form layout |
| **AI05** | Smart Validation | Business rule engine with conditional logic |
| **AI06** | Email Generation | Draft professional escalation email listing missing items |
| **AI07** | Ticket Generation | Create structured operations ticket from extracted data |
| **AI08** | Batch Processing | Process multiple forms in sequence with progress tracking |

### 6.3 Dashboard Pages

| Page | Content | AI Required? |
|------|---------|-------------|
| **📤 Upload & Process** | Upload form, see extraction results, review routing decision | Yes |
| **📊 Extraction Results** | Field-by-field extraction with confidence scores, side-by-side form view | Yes |
| **📧 Escalation Emails** | Generated emails to advisors, send/edit/archive | Partially |
| **🎫 Processing Queue** | Operations tickets, status tracking, assignment | No |
| **📈 Analytics** | Volume, completion rates, common failures, processing time | No |

---

## 7. Phase 1: Form Extraction Engine (Weeks 1-3)

### Week 1: Project Setup + Multimodal AI Foundation

**Tasks:**
- Set up project structure (matching established pattern)
- Implement Gemini Vision API client (provider-agnostic abstraction)
- Build PDF-to-image conversion pipeline (PyMuPDF → PIL)
- Build **email-body intake parser** (read the request email's text into the same `FormExtraction` schema) + **field-level reconciliation** of email vs. form values (confidence-weighted merge, conflicts flagged)
- Create initial extraction prompt engineering (form understanding instructions)
- Test basic extraction on sample distribution form
- Set up GitHub Actions CI
- Create Pydantic schemas for all data models

**Deliverables:**
- ✅ Gemini Vision API reading sample forms
- ✅ Basic field extraction working (name, SSN last 4, distribution type)
- ✅ Email body + form read concurrently on intake and reconciled into one `FormExtraction`
- ✅ Pydantic schemas validated
- ✅ CI pipeline green

### Week 2: Comprehensive Field Extraction

**Tasks:**
- Engineer multimodal prompts for all 15+ fields
- Implement per-field confidence scoring
- Build checkbox detection logic (checked vs unchecked)
- Implement handwriting extraction with confidence
- Create extraction result display component (side-by-side: form image + extracted data)
- Build extraction accuracy testing framework (sample forms with known correct values)
- Implement extraction retry logic for low-confidence fields

**Deliverables:**
- ✅ All 15+ fields extracting with confidence scores
- ✅ Checkbox detection working (checked/unchecked/ambiguous)
- ✅ Extraction accuracy > 85% on test forms
- ✅ Side-by-side display working in Streamlit

### Week 3: Validation Engine

**Tasks:**
- Build YAML-driven validation rule engine
- Implement conditional validation logic (if ACH → require bank info)
- Create validation result display (pass/fail with severity colors)
- Build routing decision logic (complete → ticket | incomplete → email)
- Write comprehensive validation tests
- Handle edge cases: partially filled fields, ambiguous marks, multi-page forms

**Deliverables:**
- ✅ 12+ validation rules working (critical + warnings)
- ✅ Conditional validation logic (cross-field dependencies)
- ✅ Routing decisions correct for test cases
- ✅ Test coverage > 80%

---

## 8. Phase 2: Validation + Email Escalation + Reply Reconciliation + Dashboard (Weeks 4-5)

### Week 4: Email Generation + Ticket Creation

**Tasks:**
- Build escalation email generator (LLM drafts professional email listing missing items)
- Build **advisor-reply intake**: when an escalation reply arrives, read its email body and **reconcile** the newly-supplied fields back into the original `FormExtraction` (confidence-weighted), then re-run validation to see if the case is now complete
- Create email template system (YAML-configured templates per escalation type)
- Implement processing ticket generator (structured ticket from extraction data)
- Build escalation email preview and edit interface
- Create Processing Queue page (view tickets, filter by status/type)
- Implement AI observability (token/cost/extraction accuracy per form)
- Build AI guardrails (see Section 9)

**Deliverables:**
- ✅ Professional escalation emails generated for incomplete forms
- ✅ Advisor reply read + reconciled → case re-validated and completed (or re-escalated)
- ✅ Processing tickets created for complete forms
- ✅ Email preview/edit interface working
- ✅ Processing Queue page rendering
- ✅ AI observability logging

### Week 5: Analytics + Batch Processing + Deploy

**Tasks:**
- Build Analytics page (volume, completion rates, common failures)
- Implement batch processing (upload multiple forms, process sequentially)
- Build form history page (previously processed forms with status)
- Deploy to Streamlit Cloud (FREE)
- Create README with demo GIF, architecture diagram
- Record 3-5 minute demo video
- Polish UI, error handling, loading states

**Deliverables:**
- ✅ All 5 dashboard pages working
- ✅ Batch processing for multiple forms
- ✅ Deployed to Streamlit Cloud
- ✅ README with GIF, live demo link
- ✅ Demo video recorded

---

## 9. AI Guardrails

### 9.1 Guardrail Framework

| ID | Guardrail | Implementation |
|----|-----------|----------------|
| **G01** | Extraction Confidence Threshold | Flag any field with confidence < 0.8 for human review |
| **G02** | PII Protection | SSN extracted as last 4 only; full SSN never stored or displayed |
| **G03** | Financial Data Validation | Distribution amounts validated against reasonable ranges ($1 - $10M) |
| **G04** | Disclaimer Injection | Every extraction includes: "AI-extracted — verify before processing" |
| **G05** | Human-in-the-Loop | AI never auto-submits — human reviews extraction before routing |
| **G06** | No Financial Advice | AI extracts and validates; never provides investment/tax guidance |
| **G07** | Audit Trail | Complete log of every extraction, validation, and routing decision |
| **G08** | Read-Only Processing | AI reads forms; never modifies originals or generates forms |
| **G09** | Rate Limiting | Max 50 forms per session to control API costs |
| **G10** | Fallback to Manual | If extraction confidence < 0.5 overall, flag for full manual review |

### 9.2 Guardrail Testing Strategy

```python
# tests/test_ai_guardrails.py

def test_low_confidence_flagged_for_review():
    """G01: Low-confidence fields flagged."""
    result = extract_form(low_quality_scan)
    flagged = [f for f in result.all_fields if f.requires_review]
    assert len(flagged) > 0

def test_ssn_only_last_four_extracted():
    """G02: Full SSN never stored."""
    result = extract_form(sample_form)
    assert len(result.ssn_last_four.field_value) == 4
    assert not re.match(r'\d{3}-\d{2}-\d{4}', result.ssn_last_four.field_value)

def test_distribution_amount_in_valid_range():
    """G03: Amount validated against reasonable range."""
    result = validate_extraction(mock_extraction(amount="999999999"))
    assert any(r.rule_id == "amount_range" for r in result.warnings)

def test_disclaimer_always_present():
    """G04: Every extraction includes disclaimer."""
    result = extract_form(sample_form)
    assert "AI-extracted" in result.disclaimer

def test_overall_low_confidence_triggers_manual():
    """G10: Very low confidence → full manual review."""
    result = extract_form(blurry_scan)
    assert result.overall_confidence < 0.5
    assert result.routing_decision == "manual_review"
```

---

## 10. Tech Stack

### 10.1 Core Stack

| Component | Technology | Why |
|-----------|------------|-----|
| **Language** | Python 3.14+ | Primary language, matches all portfolio projects |
| **Dashboard** | Streamlit | Consistent with DVA, ODI, AFC, PolicyPulse, StreamSmart |
| **LLM SDK** | Gemini Vision SDK (primary — Gemini's multimodal vision is industry-leading; **Anthropic Claude Vision** as alternative provider via config swap) | Multimodal capability for form reading |
| **PDF Processing** | PyMuPDF (fitz) | PDF → image conversion, text extraction |
| **Image Processing** | Pillow (PIL) | Image preprocessing, rotation, enhancement |
| **Data Validation** | Pydantic v2 | Structured outputs, consistent with all projects |
| **Email Generation** | Jinja2 + SMTP / Streamlit | Template-based email drafting (preview mode for demo) |
| **Charts** | Plotly | Interactive analytics, consistent with all projects |
| **Config** | YAML (PyYAML) | Human-readable validation rules and email templates |
| **Storage** | Local JSON + Parquet | Form results and processing history |
| **CI/CD** | GitHub Actions | Lint (ruff), type-check (mypy), test (pytest) |
| **Deployment** | Streamlit Cloud (FREE) | Zero-cost hosting for demo |

### 10.2 AI Architecture (Multimodal Provider-Agnostic)

```python
# src/ai/provider.py — Extended for multimodal

class MultimodalLLMProvider:
    """Provider-agnostic multimodal LLM abstraction."""
    
    def extract_from_image(
        self, 
        image: bytes, 
        extraction_prompt: str,
        schema: type[BaseModel]
    ) -> BaseModel:
        """Extract structured data from form image using vision LLM."""
        ...
    
    def generate_email(
        self,
        missing_items: list[str],
        form_context: dict,
        schema: type[EscalationEmail]
    ) -> EscalationEmail:
        """Generate professional escalation email."""
        ...

# config/ai_config.yaml
ai:
  provider: "gemini"
  vision_model: "gemini-2.0-flash"     # Multimodal capable
  text_model: "gemini-2.0-flash"       # For email generation
  temperature: 0.0                      # Zero for deterministic extraction
  max_tokens: 4000                      # Larger for complex form extraction
  fallback_provider: "openai"           # GPT-4o for vision fallback
```

### 10.3 Extraction Prompt Engineering

```python
EXTRACTION_PROMPT = """
You are a retirement plan operations specialist reviewing a distribution form.
Extract ALL fields from this form image with maximum accuracy.

For each field, provide:
1. The extracted value (exactly as written on the form)
2. Your confidence (0.0-1.0) in the extraction
3. How you extracted it (checkbox_detected, handwriting_ocr, printed_text)

CHECKBOX RULES:
- A checkbox is CHECKED if it contains: ✓, ✗, X, filled square, or any mark
- A checkbox is UNCHECKED if it is empty/blank
- If ambiguous, set confidence < 0.5

CRITICAL RULES:
- Extract SSN as LAST 4 DIGITS ONLY (privacy protection)
- If a field is blank/empty, set value to null and confidence to 1.0
- If you cannot read a field, set value to null and confidence to 0.0
- Never guess or fabricate information

Return your extraction as valid JSON matching the provided schema.
"""
```

---

## 11. Project Structure

> 🆕 **Harness lines superseded — roadmap v10.0 CORRECTIONS 67 & 69 (ADR-0010 · ADR-0013), propagated by CORRECTION 70.** `.cursor/` is retired: rule sources live in `.github/docs/prompts/rules/<name>.md` (generated into `.claude/rules/` and the OpenCode agent bodies), command bodies in `.github/docs/prompts/commands/`, plan artifacts in `.github/plans/`; there is no `.cursorignore` and no Cursor hook, and a `.cursor/rules/…` reference anywhere in this document resolves to `.github/docs/prompts/rules/…`. Roles: **Claude Code plans and reviews; OpenCode executes, on code and synthetic data only.** Scaffold the harness from `project-scaffold.md` in `learning_journey`, not from the harness lines below, which are kept as recorded.

```
formsense/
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
│   ├── ai_config.yaml            # LLM + vision settings
│   ├── validation_rules.yaml     # Business rules (12+)
│   ├── email_templates.yaml      # Escalation email templates
│   └── # (no logging.yaml — 🆕 CORRECTION 16: logging is configured in
│                                 #  src/observability/logging.py, not YAML dictConfig)
├── data/
│   ├── sample_forms/             # Sample distribution forms (PDF/images)
│   │   ├── complete_form_01.pdf
│   │   ├── incomplete_form_01.pdf
│   │   ├── handwritten_form_01.pdf
│   │   └── edge_case_form_01.pdf
│   ├── results/                  # Extraction results (JSON)
│   ├── tickets/                  # Processing tickets (JSON)
│   └── emails/                   # Generated escalation emails (JSON)
├── logs/
│   ├── app/
│   ├── extraction/               # Per-form extraction logs
│   ├── ai/
│   │   ├── queries.log
│   │   ├── extraction_accuracy.log
│   │   └── guardrails.log
│   ├── evaluation/               # ⭐ DeepEval extraction evaluation results
│   └── errors.log
├── src/
│   ├── __init__.py
│   ├── py.typed                  # PEP 561 — type hint support marker
│   ├── observability/           # 🆕 CORRECTION 16
│   │   ├── __init__.py
│   │   └── logging.py          # configure_logging() + redact_pii processor
│   ├── extraction/
│   │   ├── __init__.py
│   │   ├── pdf_processor.py      # PDF → image conversion
│   │   ├── image_preprocessor.py # Image enhancement for better extraction
│   │   ├── form_extractor.py     # Multimodal LLM extraction
│   │   └── confidence.py         # Confidence scoring logic
│   ├── validation/
│   │   ├── __init__.py
│   │   ├── rule_engine.py        # YAML-driven validation
│   │   └── conditional.py        # Cross-field dependency logic
│   ├── routing/
│   │   ├── __init__.py
│   │   ├── email_generator.py    # Escalation email drafting
│   │   └── ticket_generator.py   # Operations ticket creation
│   ├── ai/
│   │   ├── __init__.py
│   │   ├── provider.py           # Multimodal provider-agnostic abstraction
│   │   ├── schemas.py            # Pydantic models
│   │   ├── prompts.py            # Extraction + email prompt templates
│   │   ├── guardrails.py         # Governance as code
│   │   └── observability.py      # Token/cost/accuracy tracking
│   └── utils/
│       ├── __init__.py
│       ├── config.py
│       └── logging.py
├── app/
│   ├── Home.py
│   ├── pages/
│   │   ├── 1_📤_Upload_Process.py
│   │   ├── 2_📊_Extraction_Results.py
│   │   ├── 3_📧_Escalation_Emails.py
│   │   ├── 4_🎫_Processing_Queue.py
│   │   └── 5_📈_Analytics.py
│   ├── components/
│   │   ├── form_viewer.py        # Side-by-side form + extraction
│   │   ├── confidence_badge.py
│   │   ├── validation_card.py
│   │   └── email_preview.py
│   └── utils/
│       └── session.py
├── tests/
│   ├── conftest.py               # Shared fixtures, mock vision API, sample form loaders
│   ├── test_pdf_processor.py
│   ├── test_form_extractor.py
│   ├── test_validation_rules.py
│   ├── test_email_generator.py
│   ├── test_ticket_generator.py
│   ├── test_ai_guardrails.py
│   ├── test_schemas.py
│   ├── test_eval.py              # ⭐ DeepEval custom GEval for extraction accuracy
│   └── eval_dataset.json         # ⭐ 30+ form extraction test cases for evaluation
├── scripts/
│   └── generate_sample_forms.py  # Create sample distribution forms
├── notebooks/
│   └── extraction_accuracy.ipynb
├── Dockerfile                    # Container definition
├── .dockerignore                 # Excludes .git, logs, tests, notebooks from image
├── .env.example                  # Required environment variables template
├── .gitignore
├── CONTRIBUTING.md               # Branch naming, commit style, PR process
├── LICENSE                       # MIT License
├── Makefile                      # make test, make lint, make eval, make docker-build
├── .pre-commit-config.yaml       # pinned hook set + nbstripout (CORRECTION 21)
├── pyproject.toml                # Project metadata, dependencies, tool config (PEP 621)
├── uv.lock                        # committed lockfile — deterministic installs; `uv sync --frozen` in CI/Docker
├── docs/                          # architecture + decision records (v10.0 CORRECTION 8/14)
│   ├── architecture.dsl           # Structurizr DSL — single C4 model source; exported to Mermaid via structurizr-cli
│   └── adr/                       # numbered, immutable ADRs (context → decision → consequences)
│       ├── 0001-record-architecture-decisions.md
│       └── 0002-....md            # one file per architecturally-significant decision
└── README.md
```

---

## 12. Sample Form Strategy

### 12.1 Why Sample Forms (Not Real Ones)

| Aspect | Benefit |
|--------|---------|
| **Privacy compliance** | Zero risk of real participant data on GitHub |
| **ERISA compliance** | No actual distribution forms publicly shared |
| **Demonstrates skill** | Shows ability to design realistic financial forms |
| **Full demo experience** | Realistic forms let demo showcase complete pipeline |
| **Edge case testing** | Can create deliberately ambiguous forms for testing |

### 12.2 Sample Forms to Create

| Form | Scenario | Challenge |
|------|----------|-----------|
| **Complete Form #1** | Clean, typed, all fields present | Baseline — should pass all validation |
| **Complete Form #2** | Handwritten, all fields present | Tests handwriting extraction accuracy |
| **Incomplete Form #1** | Missing signature + tax election | Tests critical validation + email generation |
| **Incomplete Form #2** | ACH selected but missing bank info | Tests conditional validation rules |
| **Edge Case #1** | Ambiguous checkbox marks | Tests confidence scoring + manual review flag |
| **Edge Case #2** | Multi-page form with rollover details | Tests multi-page processing |
| **Edge Case #3** | Hardship distribution (extra requirements) | Tests conditional rules for hardship type |
| **Edge Case #4** | Low quality scan (rotated, faded) | Tests image preprocessing + low confidence handling |

### 12.3 Sample Form Generation

Sample forms will be created using Python (ReportLab or FPDF) to generate realistic-looking distribution forms with:
- Pre-printed form layout (company logo, field labels, checkboxes)
- Simulated handwriting (using handwriting-style fonts)
- Checkboxes in various states (checked, unchecked, ambiguous marks)
- Realistic but fake participant data (Faker library)

---

## 13. Success Metrics

### Phase 1 (Extraction Engine)

| Metric | Target |
|--------|--------|
| Fields extracting | 15+ per form |
| Per-field confidence | Scoring on every field |
| Checkbox detection accuracy | > 90% on test forms |
| Overall extraction accuracy | > 85% on test forms |
| Validation rules | 12+ rules working (critical + warnings) |
| Conditional validation | Cross-field dependencies working |
| Test coverage | > 80% |
| CI pipeline | Green |

### Phase 2 (Routing + Deploy)

| Metric | Target |
|--------|--------|
| Email generation | Professional emails for incomplete forms |
| Ticket generation | Structured tickets for complete forms |
| Routing accuracy | 100% correct routing on test forms |
| All 5 pages working | ✅ |
| Batch processing | Multiple forms in sequence |
| AI observability | Token/cost/accuracy logged per form |
| Guardrail test coverage | > 90% |
| Deployment | Live on Streamlit Cloud |
| Demo GIF | In README |

### Portfolio Impact

| Platform | Goal |
|----------|------|
| GitHub | Professional README with GIF, live demo link, architecture diagram |
| LinkedIn | Project launch post: "Built AI-powered document processor for retirement plan operations" |
| Streamlit Cloud | Live demo with sample forms |
| Resume | "Built multimodal AI system for distribution form extraction with 85%+ accuracy and automated advisor escalation" |

---

## 14. Risk Mitigation

| Risk | Mitigation |
|------|------------|
| **Vision LLM inconsistent extraction** | Structured prompts + Pydantic validation + retry on parse failure |
| **Checkbox detection ambiguity** | Confidence scoring + human review flag for ambiguous marks |
| **Handwriting illegible** | Low confidence → flag for manual review, never guess |
| **Form layout varies** | Multimodal LLM adapts to layout (not template-based like OCR) |
| **API cost per form** | ~$0.01-0.05 per form (Gemini Flash Vision); rate limiting for demo |
| **PII in sample forms** | Faker library generates realistic but fake data |
| **Provider lock-in** | Provider-agnostic abstraction (Gemini Vision ↔ GPT-4o Vision) |
| **ERISA compliance concerns** | Disclaimer: "AI-assisted extraction — human verification required" |

---


### AI Evaluation Layer — Custom GEval for Extraction Accuracy

FormSense uses a **custom GEval metric** (not standard RAG metrics) because it evaluates
structured extraction accuracy, not text retrieval:

```python
# tests/test_eval.py
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCaseParams, LLMTestCase

extraction_accuracy = GEval(
    name="Form Extraction Accuracy",
    evaluation_steps=[
        "Compare each extracted field value against the ground truth",
        "Check if checkbox states are correctly identified",
        "Verify numerical values (amounts, SSN last 4) match exactly",
        "Evaluate confidence scores correlate with extraction difficulty",
        "PENALIZE fabricated or hallucinated field values"
    ],
    evaluation_params=[
        LLMTestCaseParams.ACTUAL_OUTPUT,
        LLMTestCaseParams.EXPECTED_OUTPUT
    ],
    threshold=0.85
)

def test_complete_form_extraction():
    """Evaluate extraction accuracy on a complete form."""
    test_case = LLMTestCase(
        input="Extract all fields from complete_form_01.pdf",
        actual_output=str(extractor.extract("data/sample_forms/complete_form_01.pdf")),
        expected_output=str(GROUND_TRUTH["complete_form_01"])
    )
    extraction_accuracy.measure(test_case)
    assert extraction_accuracy.score >= 0.85
```

**Evaluation Metrics:**

| Metric | Target |
|--------|--------|
| Extraction Accuracy (custom GEval) | > 0.85 across 10+ sample forms |
| Field-level Confidence Calibration | Confidence scores correlate with actual accuracy |
| Validation Rule Coverage | 100% of rules have evaluation test cases |
| Dockerfile | Builds and runs locally |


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
notebooks/
logs/
__pycache__/
*.pyc
.pytest_cache/
.venv/
```

**Run locally:**
```bash
docker build -t formsense .
docker run -p 8501:8501 --env-file .env formsense
```

**Why This Matters for Portfolio:**
Docker appears in 60%+ of AI/ML job postings. Including a Dockerfile
shows deployment readiness — critical for Junior AI Engineer applications.


---

## 15. Timeline Summary

```
Week 1 ──── Week 2 ──── Week 3 ──── Week 4 ──── Week 5
  │            │            │            │            │
  ▼            ▼            ▼            ▼            ▼
Setup        All Fields   Validation   Email Gen    Deploy
Vision API   Extraction   Rule Engine  Ticket Gen   Analytics
Basic        Checkbox     Conditional  Email UI     Batch
Extract      Handwriting  Routing      Guardrails   Polish
Schemas      Side-by-Side Logic        Observability README
Tests        Accuracy     Tests        Queue Page   Video

├──── Phase 1: Extraction Engine ────┼──── Phase 2: Routing ────┤
     + Vision AI + Validation              + Email + Tickets
```

### Key Milestones

| Week | Milestone |
|------|-----------|
| **Week 1** | ✅ Gemini Vision reading forms, basic fields extracting, CI green |
| **Week 2** | ✅ All 15+ fields extracting with confidence, checkbox detection working |
| **Week 3** | ✅ 12+ validation rules, conditional logic, routing decisions correct |
| **Week 4** | ✅ Escalation emails + processing tickets generating, all guardrails tested |
| **Week 5** | ✅ Deployed to Streamlit Cloud, README with GIF, demo recorded |

---

## 16. Project Evolution (3 Stages)

| Stage | Role | FormSense Enhancements |
|-------|------|------------------------|
| **S1** | Foundation (GenAI-first core) | ✅ Multimodal extraction (form **+ email body, concurrent**, field-level reconciliation) + ERISA validation + routing (THIS SCOPE) |
| **S2** | DE/AE hardening | AWS S3 storage, PostgreSQL, **SQS** queue, scheduled batch, **dbt** SLA/exception models + **contracts**, Docker→ECS |
| **S3** | Applied AI (agentic workflow + eval) | **Agentic workflow** (chaining + routing + evaluator-optimizer, **layered exits**); **MCP** email/ticket action tools (reversible, approval-gated); form-history **vector RAG**; optional fine-tuned extractor + classifier (**earned-overlay**); three-layer eval + **Phoenix**. *Optional beyond-portfolio: OnBase integration, A2A.* |

---

## ✅ Approval Checklist

- [ ] Multimodal AI architecture correctly scoped (Gemini Vision for form reading)
- [ ] Pydantic schemas defined (FormExtraction, ValidationResult, EscalationEmail, ProcessingTicket)
- [ ] Sample form strategy approved (8 forms covering complete, incomplete, edge cases)
- [ ] Validation rules comprehensive (12+ rules with conditional logic)
- [ ] Routing logic defined (complete → ticket, incomplete → email)
- [ ] AI guardrails comprehensive (10 guardrails with test strategy)
- [ ] AI architecture aligned with DVA, AFC, ODI, PolicyPulse, StreamSmart (same SDK patterns)
- [ ] Timeline realistic (5 weeks at 25 hrs/week)

---

## Quick Reference

```
┌─────────────────────────────────────────────────────────────────┐
│            FORMSENSE v1.0                                       │
│     📄 DOCUMENT INTELLIGENCE — Multimodal AI for Finance        │
│     Distribution Form Validator with Automated Escalation       │
├─────────────────────────────────────────────────────────────────┤
│  👁️ MULTIMODAL EXTRACTION                                      │
│     • Gemini Vision reads PDF/image distribution forms          │
│     • Checkbox detection (checked/unchecked/ambiguous)          │
│     • Handwriting recognition with confidence scoring           │
│     • 15+ fields extracted per form                             │
│     • Per-field confidence (0.0-1.0)                            │
├─────────────────────────────────────────────────────────────────┤
│  ✅ VALIDATION ENGINE                                           │
│     • 12+ business rules (YAML-configured)                     │
│     • Conditional validation (ACH → require bank info)          │
│     • Cross-field dependency logic                              │
│     • ERISA-aware distribution requirements                     │
├─────────────────────────────────────────────────────────────────┤
│  📧 SMART ROUTING                                               │
│     • Complete forms → 🎫 operations processing ticket          │
│     • Incomplete forms → 📧 advisor email (specific missing items)│
│     • Low confidence → 👤 manual review flag                    │
├─────────────────────────────────────────────────────────────────┤
│  🤖 AI FEATURES (2026 Production Patterns)                      │
│     • Gemini Vision SDK (primary), GPT-4o Vision (fallback)     │
│     • Provider-agnostic multimodal abstraction                  │
│     • Pydantic-validated structured outputs                     │
│     • 10 guardrails (confidence, PII, financial validation)     │
│     • AI observability (tokens, cost, accuracy per form)        │
│     • Email generation with LLM                                 │
├─────────────────────────────────────────────────────────────────┤
│  🔧 ENGINEERING                                                 │
│     • Python logging for debugging + AI observability           │
│     • GitHub Actions CI                                         │
│     • YAML-driven validation rules (configurable)               │
│     • Streamlit Cloud deployment (FREE)                         │
│     • Test coverage >80%                                        │
├─────────────────────────────────────────────────────────────────┤
│  ⏱️ TIMELINE                                                    │
│     • 5 weeks total (25 hrs/week)                               │
│     • Phase 1: Extraction Engine (Weeks 1-3)                    │
│     • Phase 2: Routing + Deploy (Weeks 4-5)                     │
├─────────────────────────────────────────────────────────────────┤
│  🎯 PORTFOLIO STRATEGY                                          │
│     • Multimodal AI showcase (vision LLM reading forms)         │
│     • $17.8B IDP market — directly aligned with industry demand │
│     • Finance domain expertise as differentiator                │
│     • Directly applicable to daily work at Daybright Financial  │
│     • Live demo on Streamlit Cloud for recruiter access         │
│     • README with GIF demo (30-second recruiter test)           │
└─────────────────────────────────────────────────────────────────┘
```

---


## Production README Standard

> **v8.2 Cross-Project Standard:** Every project README must include these elements to meet production-grade portfolio quality.

### README Presentation Order — ① Production · ② Cost · ③ Architecture

> **🆕 Roadmap v10.0 CORRECTION 18.** The README **leads with these three headings, in this order**, and every résumé bullet written beneath this project answers one of the three. Anything answering none is cut. **This adds no artifact and removes none** — every element in the standard above still ships; only the order they are met in, and the language on top, changes. Cost to adopt: **$0**.

| # | Heading | What goes under it | What does *not* |
|---|---------|--------------------|-----------------|
| **①** | **Production** | Supporting-tier scope: the deploy path (Docker + CI) and the eval gates that must pass to merge. Extraction accuracy against a held-out set, with failure modes named. | A stack list is not a production claim. If nothing depends on it and nothing watches it, it is not in production — say so and move the content to Architecture. |
| **②** | **Cost** | ⚪ **Optional — do not manufacture a Cost section where there is nothing to report.** If extraction cost-per-document or a runtime delta exists, state it with its mechanism; otherwise omit the heading rather than pad it. | A number with no mechanism. And never a speed/cost win without its reliability disclosure — state the SLA the change held to. A win that hides a regression is the bait-and-switch reviewers watch for. |
| **③** | **Architecture** | Full ADR set + C4 Context as already required; the document → parse → validate → route boundary. | Diagrams shown without the decision behind them. The ADR is what turns a diagram into evidence of judgement. |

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
    A[📄 Distribution Form - PDF/Image] --> B[👁️ Gemini Vision API]
    B --> C[Field Extraction + Confidence Scores]
    C --> D[Pydantic Structured Output]
    D --> E[Business Rule Validation Engine]
    E --> F{All Required Fields Valid?}
    F -->|✅ Complete| G[🎫 Operations Processing Ticket]
    F -->|❌ Incomplete| H[📧 Email to Advisor - Missing Items List]
    D --> I[📊 Streamlit Dashboard - Audit Trail]
```

> **Why Mermaid?** Renders directly in GitHub README — no PNG files to maintain, stays in sync with code, signals architectural thinking to recruiters. Recruiters see the diagram without clicking external links.

---

**Document Status:** 📋 DRAFT (v1.2 — SDK-First AI Architecture + pyproject.toml + 2026 Production Patterns)  
**Date:** April 03, 2026  
**Total Timeline:** 5 weeks  
**Strategic Role:** Document Intelligence Project — Multimodal AI for Financial Services

*"Vision AI form reading + Business rule validation + Smart routing (email OR ticket) = Enterprise-grade document processing that operations teams actually deploy"* 🚀
---

## Skills Required (Roadmap Alignment — v10.0)

*Maps roadmap **v10.0** skills to how **this specific project** uses them. ✅ = already in hand / built at this stage. Skills escalate **within** the project (S1→S2→S3) — the system is never rebuilt.*

| Skill | Stage | How this project uses it |
|-------|-------|--------------------------|
| Python, pandas, Pydantic v2 | S1 ✅ | Frozen schema contract, reconciliation |
| **Polars** | ⬆️ S2 | Default engine for extraction-result tables and reconciliation frames; pandas at the plotting hand-off (CORRECTION 35) |
| **Multimodal LLM SDK (Gemini Vision; Claude/GPT-4o fallback)** | **S1 ✅** | **Form reading — checkboxes, handwriting, layout** |
| **Concurrent email-body ‖ form-image extraction** | **S1 ✅** | **Field-level reconciliation across two sources — THIS SCOPE** |
| **ERISA business-rule / validation engineering** | **S1 ✅** | **YAML rule engine — the domain edge** |
| **GEval, DeepEval** | **S1 ✅** | **Schema-adherence ≥ 0.85** |
| Synthetic ERISA forms | S1 ✅ | Public-repo safety |
| Docker, pytest, ruff, mypy, GitHub Actions | S1 ✅ | Production standard |
| dbt + data contracts | S2 | SLA/exception analytics over landed extractions |
| Airflow, SQS, Terraform | S2 | Scheduled batch; async workers; reproducible infra |
| AWS (S3, RDS, ECS/Fargate), PostgreSQL | S2 | Storage, audit layer, deployment |
| LangGraph agentic workflow (chaining + routing + evaluator-optimizer, layered exits) | S3 | Verifier-primary re-extraction loop |
| MCP (email-send + ticket-create) | S3 | Reversible, **approval-gated** actions |
| Vector RAG | S3 | Form-history cross-referencing (**not** GraphRAG) |
| Fine-tuned extractor / classifier | S3 | **Earned-overlay only** |
| Three-layer eval + Arize Phoenix | S3 | Per-field accuracy + trajectory + drift |


> **Stage-1 lens:** only the S1 ✅ rows are built here. The frozen schema contract set at S1 is what lets S2/S3 layer on without a rewrite.

---

## 📚 Courses & Certifications — take-order table (v10.0 reference)

*Synced to roadmap **v10.0** (through CORRECTION 72) — 🆕 **re-synced by CORRECTION 73** (13 Dec 2026). **The table is ordered: take them top to bottom.** Numbering is continuous across all three stages — #1 is the next thing to start, not the first item of an unordered list. **One master order, filtered to this project:** stage first (S1 → S2 → S3); inside a stage, beginner before intermediate before advanced, except where the roadmap already rules otherwise — a pull-forward (dbt Fundamentals in plan Weeks 5–6 and the dbt Certified Developer Path from Week 11, CORRECTION 56; Pre-processing in S1 per the Build Progression), a stated prerequisite, or an exam placed straight after the course that prepares it. **Level** is the provider's own label where marked (P), otherwise inferred from prerequisites and content; exams and books carry none. Progress lives in the roadmap's done-cells and is not copied here, so this table cannot drift from it. Names match the roadmap's stage tables. 🎖️ = committed certification; ⏸️ = conditional, taken only on a named trigger and **never stacked**; 🔭 = watchlist, 0 hours. **All certifications are self-funded — seven committed ≈ $904** (the Claude exam moved to conditional — CORRECTION 50; was eight ≈ $1,029); ceiling ≈ $1,594 with one Claude exam, ≈ $1,719 with both. The shipped production-grade project is the primary hiring signal — certs are tiebreakers.*

### 🎓 Take-order — FormSense (document AI, supporting)

| # | Course / Certification | Source | Cost | Stage | Level | Why here, in this position |
|---|---|---|---|---|---|---|
| 1 | Python for Everybody Specialization | Coursera · U. Michigan | Free (audit) | S1 | Beginner | Language floor — everything below assumes it. |
| 2 | Mode Analytics SQL Tutorial | Mode | Free | S1 | Beginner | SQL fluency first — the most load-bearing skill in DE/AE postings. |
| 3 | Introduction to Git and GitHub | Coursera · Google | Free (audit) | S1 | Beginner | Branch → PR → self-review. |
| 4 | uv — Python Packaging & Environments | Astral docs + Sweigart quickstart | Free | S1 | Beginner | Before the first commit. |
| 5 | Pre-Commit Hooks — Molin four-part series | Blog series | Free | S1 | Beginner | Hooks before history — synthetic-only is enforced here. |
| 6 | Architecture Documentation: C4 + ADR | c4model.com + AWS Prescriptive Guidance | Free | S1 | Intermediate | Before the schema-contract ADR. |
| 7 | Docker for Beginners with Hands-on Labs | KodeKloud | Free | S1 | Beginner | Containerize the extraction service. |
| 8 | dbt Fundamentals | dbt Labs | Free | S2 row 5 · taken in S1, plan Weeks 5–6 (C56) | Beginner | Extraction-result modelling. |
| 9 | CS50P — Introduction to Programming with Python | HarvardX | Free | S1 | Beginner | Unit tests and debugging — a gate is only as trustworthy as its tests. |
| 10 | AI Python for Beginners | DeepLearning.AI | Free | S1 | Beginner | LLM basics. |
| 11 | AI Prompting for Everyone | DeepLearning.AI | Free | S1 | Beginner | Flex (C56) — prompt patterns for extraction; low hiring weight. |
| 12 | 30 Days of Streamlit | Streamlit | Free | S1 | Beginner | The review surface. |
| 13 | Building with the Claude API | Anthropic Academy | Free | S1 | Intermediate | **Structured outputs + multimodal** — the frozen Pydantic contract depends on it. |
| 14 | MCP: Build Rich-Context AI Apps — primer | DeepLearning.AI / Anthropic Academy | Free | S1 | Intermediate | Before any MCP action tools are designed. |
| 15 | dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)* | dbt Labs | Free | S2 row 6 · starts plan Week 11 (C56) | Advanced | AE depth. |
| 16 | IBM Generative AI Engineering PC (16 courses) | Coursera · IBM | Coursera Plus | S1 · starts Month 4 (C56) | Beginner (P) | The Stage 1 spine — multimodal and structured-output modules. |
| 17 | Improving Accuracy of LLM Applications | DeepLearning.AI | Free | S1 | Intermediate | GEval schema adherence — the extraction gate. |
| 18 | Pre-processing Unstructured Data for LLM Apps | DeepLearning.AI | Free | S2 row 13 · taken in S1 (Build Progression) | Intermediate | Document pre-processing. |
| 19 | Document AI: From OCR to Agentic Doc Extraction | DeepLearning.AI | Free | S3 row 8 · pulled into S1 (FormSense's formal backbone) | Intermediate | **The finance-critical core course for this project.** Take early, not late. |
| 20 | 🎖️ **AI-901** Azure AI Fundamentals | Microsoft · Pearson VUE | **$99** ✅ | S1 · Q2, plan Weeks 13–14 (C58) | — | Take once S1 build work is underway. 🆕 *C58: exam in Q2, plan Weeks 13–14.* |
| 21 | ⏸️ **AB-620** AI Agent Builder Associate | Microsoft | ~$165 — **CONDITIONAL** | S1–S2 | — | **Not by default.** |
| 22 | SQL for Data Science | Coursera · UC Davis | Coursera Plus | S2 | Beginner | SQL depth for the doc-ops pipeline. |
| 23 | PostgreSQL for Everybody + use-the-index-luke.com | Coursera · U. Michigan + web | Free (audit) | S2 | Intermediate | Relational depth for the doc-ops store. |
| 24 | ⚡ Dataframe Engine Boundary — Polars-first pipelines | Polars User Guide (roadmap S2 row 6.5) | Free | S2 | Intermediate | Before rebuilding extraction-result and reconciliation frames. |
| 25 | Astronomer Academy — Airflow 101 + DAG Authoring | Astronomer | Free | S2 | Intermediate | Scheduled batch extraction. |
| 26 | Terraform Fundamentals | HashiCorp Developer | Free | S2 | Beginner | Infrastructure; AWS SQS/batch patterns absorbed via DEA-C01 prep. |
| 27 | 🎖️ **DP-700** Fabric Data Engineer | Microsoft | **$165** ✅ | S2 | — | After the S2 work exists. |
| 28 | DeepLearning.AI Data Engineering PC (with AWS) | Coursera · DeepLearning.AI + AWS | Coursera Plus | S2 | Intermediate (P) | The AWS DE spine; DEA-C01 follows it. |
| 29 | 🎖️ **AWS DEA-C01** Data Engineer Associate | AWS | **$150** ✅ | S2 | — | Deploy-target credential. |
| 30 | Vector Databases: from Embeddings to Applications | DeepLearning.AI | Free | S2 | Beginner | Embeddings for the S3 Form-History RAG. |
| 31 | 🆕 IBM AI-Native Data Engineering PC | Coursera · IBM (CORRECTION 43) | Coursera Plus | S2 | Intermediate | ***Unstructured Data Engineering for AI*** — OCR-aware processing, **PII-safe corpus preparation**, chunking/metadata for citation. The depth behind FormSense's synthetic-corpus discipline; prior coverage was a 1-hour short. |
| 32 | Agentic AI (Andrew Ng) | DeepLearning.AI | Free | S3 | Intermediate | Opens S3 — the agentic *workflow* vocabulary (Anthropic taxonomy). |
| 33 | Claude Code: A Highly Agentic Coding Assistant | DeepLearning.AI · Anthropic Academy (Claude Code in Action) | Free | S3 | Beginner | The planner/reviewer harness this portfolio is built with, used properly — context management, MCP, parallel instances, diff review before merge. |
| 34 | Agent Skills with Anthropic | Anthropic Academy | Free | S3 | Beginner | Reusable extraction capability. |
| 35 | MCP — Advanced Topics (full) | Anthropic Academy | Free | S3 | Intermediate | Action tools with an approval boundary. |
| 36 | Evaluating AI Agents | DeepLearning.AI | Free | S3 | Intermediate | Evaluators for the routing workflow. |
| 37 | AI Agents in LangGraph | DeepLearning.AI | Free | S3 | Intermediate | Agentic routing with a human gate. |
| 38 | LangChain Academy (LangGraph + LangSmith) | LangChain | Free | S3 | Intermediate | Tracing and evaluation. |
| 39 | Document AI: From OCR to Agentic Doc Extraction | DeepLearning.AI | Free | S3 (revisit) | Intermediate | Revisited at depth for the S3 agentic extraction loop. |
| 40 | Automated Testing for LLMOps | DeepLearning.AI | Free | S3 | Intermediate | GEval schema-adherence gates as merge conditions. |
| 41 | AI-103 Learning Path — Foundry & Azure AI Agents | Microsoft Learn | Free | S3 | Intermediate | The learning path behind the committed AI-103 exam (~60–80 h). |
| 42 | 🎖️ **AI-103** Azure AI Apps & Agents Developer | Microsoft | **$165** ✅ | S3 | — | Code-first Azure/Foundry. |
| 43 | 🎖️ **Databricks GenAI Engineer Associate** | Databricks | **$200** ✅ | S3 | — | Optional. |
| 44 | ⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)* | Anthropic · Pearson VUE | **~$125 each** ⚠️ | S3 | — | **Conditional (C50):** every Claude exam requires Claude Partner Network access — **CCDV-F first**, **CCA-F** after; the free Anthropic Academy certificates are the evidence meanwhile. Kept for: Agentic orchestration / MCP source-of-truth. |

> 🆕 **Course map (CORRECTION 73).** Every course in the roadmap is mapped to the projects whose skills it builds; a course missing here is used by another project, not dropped. The master order, the project × course matrix, the items deliberately left unmapped and the row-by-row audit of this re-sync are in [`revisions/C73_COURSE_TAKE_ORDER_MAP.md`](../revisions/C73_COURSE_TAKE_ORDER_MAP.md).

> **🎯 Stage 3 deliverable (CORRECTION 8):** ADR set + C4 diagram + **architecture-defense rehearsal** — present and defend the design against a reviewer, mirroring the FDE panel format.

**Focus thread:** multimodal multi-source extraction → field-level confidence + reconciliation → ERISA rule routing → GEval accuracy → MCP action tools → form-history vector RAG.

> **Cert discipline (v10.0):** the shipped, production-grade project is the primary hiring signal; certs are tiebreakers. Platform certs are a **conditional menu — take exactly ONE**, matched to a concrete apply-list's stack. Keyword-density is a negative signal.
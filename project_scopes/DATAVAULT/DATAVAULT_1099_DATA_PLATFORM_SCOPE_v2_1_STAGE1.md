# 🔐 DATAVAULT / 1099 DATA PLATFORM — Stage 1 Project Scope v2.1  (🏁 DE/AE FLAGSHIP)

> **Companion:** `DATAVAULT_1099_DATA_PLATFORM_SCOPE_v1_0_FULL_PRODUCTION.md` — the S1→S3 end-state architecture. **This document is the Stage-1 build sheet.**

## AI-Powered PII-Safe Data Intelligence for Retirement Plan Operations
## "Chat With Your Data" — Production-Grade Natural Language Analytics

**Document Version:** 2.1 (🎯 **v10.0 REALIGNMENT + STAGE-1 REFOCUS** — §1–7 rewritten from the retired "DataVault Analyst / chat-with-Excel" framing to the **1099 reconciliation core** (Matrix + Relius → normalize → reconcile → Box-7 derivation → corrections analytics). The conversational Analyst moved to **S3** in the Full-Production companion. Prior v2.0 note follows.) — v2.0 note: (🎯 **v10.0 REALIGNMENT** — reframed as the **DataVault / 1099 Data Platform**, the DE/AE flagship. The reconciliation core (Matrix + Relius → normalize → reconcile → 1099-R tax codes) is S1–S2; the PandasAI "chat with your data" Analyst is folded in as the **S3 Applied-AI layer** over the marts. 3-stage model; destination Applied AI Engineer → FDE. Prior v1.5 note archived below.)
**Last Updated:** August 10, 2026 · 🆕 December 9, 2026 (roadmap v10.0 **CORRECTION 70** — data placement & warehouse ruling — Snowflake as the second dbt target for the S2 gold marts; local-model routing annotated (C68); harness note on the project tree (C67/C69); additive, same version) · 🆕 December 13, 2026 (roadmap v10.0 **CORRECTION 73** — course take-order table re-synced (one master easy → advanced order, every roadmap course this project uses, C50/C66 fixes); BI-layer pointer (C71); target-role and ship-then-search gate note (C72); additive except the re-synced course table, same version)  
**Status:** 📋 DRAFT — Awaiting Approval  
**Author:** Manuel Reyes  
**Strategic Priority:** 🏁 DE/AE FLAGSHIP — production financial **reconciliation** platform (deployed at Daybright); dual-labeled Data Engineer / Analytics Engineer for keyword coverage.

---


## 🎯 v10.0 ROADMAP ALIGNMENT & STAGE-EVOLUTION ARC — AUTHORITATIVE

> **This block governs.** Where anything below it conflicts (old stage numbers, retired titles, pre-v10.0 portfolio lists), **this block wins.**

**Aligned to:** Career Roadmap **v10.0 (2026 Market Realignment)**.

**Governing model:** **3 stages, not 5.** The retired 14-month "ML Engineer" stage is now an **embedded ML-literacy module inside Stage 3** (earned-overlay — ships only if it beats the baseline). The destination title is **Applied AI Engineer → Forward Deployed Engineer (FDE)**; the retired "Senior LLM Engineer" title is dropped. **This project is ONE system that evolves across stages — never rebuilt per stage.**

**Portfolio role:** 🏁 **Flagship (lead)** — the **Data Engineering / Analytics Engineering flagship**; retains scheduling priority (feeds the first external move). In v10.0, **flagship vs supporting = size & emphasis, not a quality tier — every project is production-grade.** Lead projects get new tooling first and are updated continuously as skills grow.

🆕 **Target roles & search gate (roadmap v10.0 CORRECTION 72).** Public titles read **Analytics Engineer · Data Engineer · AI Engineer** — AE first, DE in parallel, AI Engineer as a third lane. The broad job search opens at a **ship-then-search gate: DataVault S2 + PolicyPulse S1 + PostCheck S1**, so this project is one of its three ships (its S2 hardening). Cold applications pause until then; referral-led conversations continue. A dated apply window or month estimate elsewhere in this document is read under the gate — a planning estimate, not a search date. Text kept as recorded.

**Stage-evolution arc:**

| Stage | Theme | This project's layer |
|---|---|---|
| **S1** | Foundation (GenAI-first core) | Reconciliation core — ingest distribution-transaction reports from **Matrix + Relius**, normalize to one transaction model, reconcile across sources, derive & validate **1099-R tax codes**, flag corrections by transaction type × week/month. |
| **S2** | DE/AE hardening | Full DE/AE platform — staging + reconciliation + tax-rule **dbt models with tests** (assert totals reconcile; quarantine unmatched) · warehouse (Postgres/DuckDB → Snowflake) · Airflow (idempotent weekly/monthly) · Docker/ECS · monitoring + postmortem · **semantic/metrics layer** (the AE story). 🆕 *(C70: Snowflake joins as a **second dbt target** for the gold marts — DuckDB stays the dev/CI engine; Full-Production §9.2.)* |
| **S3** | Applied AI (RAG/agentic + eval) | Applied-AI layer — the **folded-in DataVault *Analyst***: natural-language querying + AI-assisted corrections/exception explanation over the reconciliation marts (text-to-SQL / RAG, PII-safe, structured outputs, HITL); faithfulness ≥ 0.9 on financial answers + Phoenix tracing. |

- **Every project's S2 adds:** ingestion → **dbt-tested models (CI-gated)** → **data contracts** (Great Expectations) → warehouse/lakehouse → **Airflow** (idempotent runs) → Docker/**ECS** → monitoring + written **postmortem** → **semantic/metrics layer**.
- 🆕 **Data placement & warehouse (roadmap v10.0 CORRECTION 70).** The *warehouse/lakehouse* step above is **named per project, not assumed**: only **DataVault** runs a cloud warehouse — **Snowflake**, as a second dbt target for its S2 gold marts beside DuckDB; every other project stays on local **DuckDB / Postgres**, and its ADR says why. Three data classes decide where data lives: **synthetic** → public repo + CI · **licensed / private** (vendor terms forbid redistribution, or the owner's own personal data) → private local store — gitignored or a private repo — never committed or displayed raw · **regulated real** (participant data) → never leaves the employer's environment and never lands in a personal account or warehouse. For LLM routing, licensed and personal data run as `data_class="real"` (CORRECTION 68: Claude API or Azure OpenAI only). **This project:** the public repo is the synthetic reconstruction; real participant data never leaves Daybright. **Warehouse: one dbt project, two targets** — DuckDB for dev and PR CI, **Snowflake for the S2 gold marts** (Full-Production §9.1 trigger (c) recorded as fired; guardrails and cost in Full-Production §9.2).
- 🆕 **BI layer (roadmap v10.0 CORRECTION 71).** The S2 platform adds **one public Tableau dashboard** on the synthetic gold marts, declared as a **dbt exposure** — business logic stays in dbt, Tableau only displays it. Production patterns and guardrails: Full-Production §5.3. Course: Google Business Intelligence PC (take-order table).
- **Every project's S3 adds:** RAG/GraphRAG/agentic layer + **three-layer eval** (per-query metrics · trajectory tracing · drift vs frozen golden set) + **observability (Arize Phoenix, OTel-native, free)** + MCP + **HITL** on irreversible actions.

**Production standard (non-negotiable, ALL projects):** business-outcome headline · Mermaid diagram · **C4 Context diagram (+ Container view on lead flagships)** 🆕 · **`docs/adr/` — numbered, immutable Architecture Decision Records (context → decision → consequences)** 🆕 · Dockerfile · eval-metrics table · 15–30s demo GIF · "What I Learned" · **synthetic data only in public repos** · `pyproject.toml` + `uv.lock` + `src/` + `py.typed` + ruff + mypy · **structured logging (`structlog` over stdlib via `ProcessorFormatter`) + PII redaction processor · typed config (`pydantic-settings`, `SecretStr` credentials) · capped jittered retries (`stamina`)** · Conventional Commits · **🆕 `.pre-commit-config.yaml` — pinned hook set, enforced locally (v10.0 CORRECTION 21)**. *(🆕 C4 + ADR added per roadmap v10.0 CORRECTION 8, July 2026 — additive documentation discipline: the decision-and-defense artifacts Applied-AI/FDE interviews probe; same doc version, no structural change.)* **🆕 Toolchain (v10.0 CORRECTION 14, July 2026):** the C4 diagram and the Mermaid diagram come from **one source** — the architecture is modeled once in **Structurizr DSL** (`docs/architecture.dsl`, version-controlled) and the C4 Context/Container views are exported to **Mermaid** via `structurizr-cli` for the README, so the two never drift. Structurizr Lite is free and self-hosts in Docker (already required); model in Structurizr, render out to Mermaid. Additive; same doc version.* **🆕 Dual agentic harness (July 2026; CORRECTION 42):** every repo carries **both** harnesses — **`.opencode/`** and **`.claude/`** — generated from one shared prompt layer and governed by a single portable **`AGENTS.md`** contract, plus a **`hooks/guard.py`** `PreToolUse` guard that blocks `git commit`/`push` so every commit is human by construction. Concretely, `.opencode/` carries (`agents/` — subagent definitions where the filename becomes the agent name; `commands/` — `/`-invoked slash commands), plus **`AGENTS.md`** and **`opencode.jsonc`** at the root. This mirrors the existing `.cursor/rules/` setup rather than replacing it — OpenCode's `instructions[]` field can load `.cursor/rules/*.md` directly and combines them with `AGENTS.md`, so **one set of standards drives both harnesses** and neither drifts. Tooling discipline, not a portfolio artifact.* *🆕 (roadmap v10.0 CORRECTION 69 · ADR-0013, propagated by CORRECTION 70): `.cursor/` is retired — the shared rules now live in `.github/docs/prompts/rules/<name>.md`; OpenCode loads them through `instructions[]` and generated agent bodies, Claude Code through generated `.claude/rules/`. One set of standards still drives both harnesses. Text kept as recorded.*

> **🆕 Pre-commit standard (roadmap v10.0 CORRECTION 21, August 2026).** This repo carries a pinned `.pre-commit-config.yaml`. **Governing rule: the hook set is a strict *subset* of the CI gate — CI stays authoritative, and no check exists locally that does not also run in CI.** Hooks are pinned by `rev:`, never floating. **Tier A (this repo):** `pre-commit/pre-commit-hooks` (`trailing-whitespace`, `end-of-file-fixer`, `check-yaml`, `check-toml`, `check-added-large-files`, `check-merge-conflict`, `detect-private-key`) · `astral-sh/ruff-pre-commit` → **`ruff-check` (with `--fix`) placed *before* `ruff-format`**, because the linter's fix behaviour can emit changes that then need reformatting (note: the linter hook id is `ruff-check`; the retired bare `ruff` id is not used) · `astral-sh/uv-pre-commit` → **`uv-lock`**, which is what turns the CORRECTION 13 reproducible-build claim from an assertion into an enforced invariant · **`gitleaks`** for secret scanning. **Tier C (`commit-msg` stage):** `conventional-pre-commit` — the Conventional Commits standard above is now **enforced, not merely declared**; install with `pre-commit install --hook-type commit-msg`. **Tier B (this repo handles notebooks):** **`nbstripout`** — strips notebook output before Git sees it. This extends the CORRECTION 16 PII choke point from the *logging* boundary to the *git* boundary; combined with `detect-private-key` and `gitleaks` it is the commit-time enforcement of the **synthetic-data-only-in-public-repos** rule, which otherwise depends on remembering to clear output every single time. **DataVault-specific:** because this repo's lineage traces to live ERISA-regulated 1099 data, `nbstripout` + `detect-private-key` + `gitleaks` are the **commit-time enforcement of the ERISA deposition-test guardrail** — the point is that no participant-level value can reach a public repo even by accident, and that the control is *demonstrable* rather than asserted. This is a defensible answer to "how do you keep regulated data out of a public portfolio?", which is the question this project invites.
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
> **🆕 Language & AI last-mile standard (roadmap v10.0 CORRECTIONS 22–23, August 2026).** **Python and SQL are confirmed as the correct and sufficient primary languages** for this portfolio. **SQL is the single highest-signal language in DE postings**, and **PySpark is the capturable differentiator — reached through Python, not adopted as a separate language.** **Rust, Go, Java, Scala and standalone JavaScript were each evaluated and declined with recorded falsifiers**; JavaScript specifically as *redundant*, since TypeScript is a superset of it and the Stage-2 TypeScript sprint already covers that ground. **TypeScript is retained for the last mile only** — MCP protocol tooling and the AI application/UI layer. **This project stays Python-primary:** agent cores, retrieval, orchestration, evaluation and any long-horizon planning remain Python. ⚠️ **Falsifier:** revisit only if a target employer posts a JD naming a different primary language for the role being applied to. **No TypeScript layer in this project.** This is a Python/SQL data-platform project end to end; the last-mile TS layer belongs to PolicyPulse. Recorded so the absence is a decision, not an omission.
>
> ⚠️ **Evidence note — guardrail independently corroborated (August 2026).** The last-mile guardrail no longer rests solely on the sources that recommended the SDK. An independent practitioner review of the **AI SDK 7** release (June 2026) draws the same boundary unprompted: the SDK is strongest as a **TypeScript-first application layer**, and weaker where the core problem is multi-hour orchestration, language-agnostic workflows or deeply stateful agent planning — with the explicit note that teams deploying agents across **Python services, queues and data pipelines** should treat it as *an SDK layer, not an orchestration standard*. That is this portfolio's exact shape. Convergent and independently sourced; recorded as **directional**, per the CORRECTIONS 18–19 evidence standard.

**Fold-in note:** the former standalone *DataVault Analyst* (PandasAI "chat with your data") is now the **Stage-3 Applied-AI layer of this platform**, not a separate project — one coherent flagship arc (reconciliation → DE/AE platform → AI query/agentic layer). **Public repo = synthetic-data reconstruction**; the deployed Daybright system (real 450+ bad-tax-code catch) is the résumé line and stays private.

---

## 📋 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Strategic Positioning](#2-strategic-positioning)
3. [Business Problem](#3-business-problem)
4. [Data Architecture](#4-data-architecture)
5. [Feature Framework](#5-feature-framework)
6. [Phase 1: Data Pipeline & Traditional Analytics](#6-phase-1-data-pipeline--traditional-analytics-weeks-1-2)
7. [Stage 1 — Phase 2: Tax-Code Validation, Analytics & GenAI Explanations](#7-stage-1--phase-2-tax-code-validation-analytics--genai-explanations-weeks-3-4)
8. [AI Guardrails](#8-ai-guardrails)
9. [Tech Stack](#9-tech-stack)
10. [Project Structure](#10-project-structure)
11. [Synthetic Data Strategy](#11-synthetic-data-strategy)
12. [Success Metrics](#12-success-metrics)
13. [Timeline Summary](#13-timeline-summary)

---

## 1. Executive Summary

**The DataVault / 1099 Data Platform** is the portfolio's **Data Engineering / Analytics Engineering flagship**. It reconstructs — on synthetic data — a **distribution-transaction reconciliation platform** that runs in production at a retirement-plan recordkeeper: two independent systems of record (**Matrix** and **Relius**) are ingested, normalized to a single transaction model, reconciled against each other, and used to **derive and validate IRS Form 1099-R distribution codes**, flagging corrections by transaction type across week and month.

### Why This Is the DE/AE Flagship

| Factor | Why it earns flagship status |
|---|---|
| **Real deployed system behind it** | The production version runs at Daybright: **~$15K annual savings, ~95% reduction in manual reconciliation time**, and a **Dec-2025 catch of 450+ incorrect tax codes** before filing |
| **Genuinely messy, multi-source data** | Two recordkeeping systems that disagree — not a clean Kaggle CSV |
| **Regulated-finance domain edge** | ERISA / IRS 1099-R correctness is a compliance obligation, not a nice-to-have |
| **Full DE/AE surface** | Ingestion → normalization → reconciliation → dbt models + tests → contracts → orchestration → warehouse → semantic layer |
| **Feeds the first external move** | Stage 2 of this project *is* the evidence for the Months 12–14 DE/AE application window |

> **Public vs. private split (non-negotiable):** this repo is a **synthetic-data reconstruction**. Real participant data never leaves Daybright. The deployed system is a **résumé line and interview story**, not a public artifact.

### What Makes This Different From a Tutorial Pipeline

| Dimension | Typical portfolio ETL | This platform |
|---|---|---|
| **Source data** | One clean CSV | **Two disagreeing systems of record** (Matrix + Relius) that must be reconciled |
| **Correctness bar** | "It loaded" | **Reconciliation must balance**; unmatched rows are quarantined, never silently dropped |
| **Business rules** | None | **IRS 1099-R Box-7 distribution-code derivation** validated against participant age, distribution reason, and rollover status |
| **Failure handling** | Job fails, someone notices | **Exception queue + corrections analytics by type × week/month** — the operational feedback loop |
| **PII** | Ignored | Full PII in the production model; **synthetic in public**; guardrails block leakage into any generated output |
| **Evidence** | Screenshot | Business-outcome headline + Mermaid diagram + eval table + demo GIF + "What I Learned" |

### Stage-1 Core Capabilities (THIS SCOPE)

- **Dual-source ingestion:** Matrix + Relius distribution-transaction exports, schema-validated on read
- **Normalization:** both sources mapped to one canonical transaction model (Pydantic-frozen)
- **Reconciliation engine:** match on transaction identity; classify **matched / amount-mismatch / missing-in-source / orphan**; quarantine rather than drop
- **1099-R tax-code derivation & validation:** rules engine derives the expected Box-7 code and flags disagreements with the source system
- **Corrections analytics:** corrections by transaction type × week/month — the metric the real system exists to produce
- **Narrow GenAI layer:** LLM-generated **exception explanations** ("why did this row fail?") with Pydantic structured outputs, PII guardrails, and a blocking DeepEval gate
- **Production practices:** synthetic-data generator, Docker, GitHub Actions CI, ruff/mypy, `pyproject.toml` + `uv.lock` + `src/` + `py.typed`

> **Scope boundary:** the conversational **DataVault *Analyst*** (natural-language querying, PandasAI, chat memory, text-to-SQL over marts) is **not built here** — it is the **Stage-3 Applied-AI layer**. See the Full-Production scope. Stage 1 ships the reconciliation core plus a narrow, evaluated GenAI explanation layer.

---

## 2. Strategic Positioning

### 2.1 Portfolio Role

🏁 **Flagship (lead)** — the **DE/AE flagship**, first in build priority (**DataVault → PolicyPulse → Crucible**). It is the project that must be interview-ready by the **Months 12–14** external application window.

### 2.2 What Each Stage Proves

| Stage | The claim a reviewer can verify |
|---|---|
| **S1** | "I can take two disagreeing financial systems and produce a reconciliation that balances, with regulated tax-code rules encoded and tested." |
| **S2** | "I can turn that into a governed data platform — dbt models with tests, data contracts, idempotent orchestration, a warehouse, and a semantic layer." |
| **S3** | "I can put an evaluated AI layer on top of it that answers questions and proposes corrections **without a human losing control**." |

### 2.3 Dual-Labeling (keyword coverage)

Labeled **Data Engineer / Analytics Engineer** in the README and "Open to" fields for searchability. The AE lean is deliberate: reconciliation + tax-rule modeling + a semantic/metrics layer is analytics-engineering work, and it is where the regulated-finance domain edge is worth the most.

### 2.4 Honest Limitation

Volume here is **operational-scale, not big-data-scale**. This project does not claim Spark-scale throughput; it claims **correctness under regulatory constraint**, which is the harder and rarer signal in financial data engineering. Streaming/scale skills are demonstrated elsewhere (Crucible's market-data lakehouse).

---

## 3. Business Problem

### 3.1 Context

Retirement-plan distributions are recorded in **two systems that do not agree by default**:

- **Matrix** — the trust/custodial platform; authoritative for **money movement** (what was actually paid, when, by what method)
- **Relius** — the recordkeeping platform; authoritative for **plan/participant context** (distribution reason, vesting, loan status)

Year-end **Form 1099-R** reporting requires a single, correct view of each distribution — including the **Box-7 distribution code**, which determines the participant's tax treatment. When the two systems disagree, or when a Box-7 code is derived from stale context, the result is a **corrected 1099-R (Form 1099-R with the CORRECTED box checked)** — costly, reputationally damaging, and painful for the participant.

### 3.2 The Manual Process Being Replaced

- Export both systems to Excel; eyeball them side by side
- Sort/filter to find mismatches; no systematic quarantine
- Tax codes spot-checked, not systematically validated
- No trend view — nobody knows whether corrections are getting better or worse
- Findings live in someone's inbox; no audit trail

### 3.3 What the Platform Delivers

1. **Ingest** both exports on a schedule, schema-validated
2. **Normalize** to one canonical transaction model
3. **Reconcile** — every transaction lands in exactly one bucket: matched, amount-mismatch, missing-in-source, or orphan
4. **Derive & validate** the expected 1099-R Box-7 code; flag disagreements with the source
5. **Quantify** corrections by transaction type × week/month — so the operation can see whether it is improving
6. **Explain** exceptions in plain language (GenAI layer, structured + evaluated + PII-guarded)

### 3.4 Business Questions the Platform Answers

| Category | Example question |
|---|---|
| **Reconciliation health** | "How many transactions failed to match between Matrix and Relius last week?" |
| **Break classification** | "What share of breaks are amount mismatches vs. missing records?" |
| **Tax-code integrity** | "Which distributions have a Box-7 code that disagrees with the derived expectation?" |
| **Corrections trend** | "Are corrections by transaction type trending down month over month?" |
| **Root-cause slice** | "Which product types and payment methods generate the most breaks?" |
| **Filing readiness** | "How many unresolved exceptions remain before the 1099-R filing deadline?" |

### 3.5 Success Definition

The platform succeeds when **every transaction is accounted for** (matched or explicitly quarantined with a reason), **every Box-7 code is either confirmed or flagged**, and the **corrections trend is visible** — before the filing deadline, not after.

---

## 4. Data Architecture

### 4.1 Source A — Matrix Distribution Export (money movement)

| Column | Type | PII? | Sample | Role |
|---|---|---|---|---|
| `Transaction ID` | string | No | MTX-2025-004417 | Source key |
| `Plan ID` | string | Quasi | PLN-001 | Join key |
| `SSN` | string | ⚠️ **YES** | 123-45-6789 | Participant join key |
| `Distribution Date` | date | No | 2025-06-15 | Event date |
| `Gross Amount` | decimal | No | 25000.00 | **Reconciliation field** |
| `Federal Withholding` | decimal | No | 5000.00 | **Reconciliation field** |
| `Net Amount` | decimal | No | 20000.00 | **Reconciliation field** |
| `Payment Method` | string | No | ACH, Wire, Check | Analytics dimension |
| `Status` | string | No | Settled, Pending, Void | Filter |

### 4.2 Source B — Relius Distribution Export (plan/participant context)

| Column | Type | PII? | Sample | Role |
|---|---|---|---|---|
| `Distribution ID` | string | No | REL-2025-118842 | Source key |
| `Plan ID` | string | Quasi | PLN-001 | Join key |
| `SSN` | string | ⚠️ **YES** | 123-45-6789 | Participant join key |
| `Date of Birth` | date | ⚠️ **YES** | 1975-03-22 | **Drives age-based Box-7 logic** |
| `Distribution Reason` | string | No | Termination, Hardship, Death, Disability, RMD | **Drives Box-7 logic** |
| `Rollover Indicator` | bool | No | true / false | **Drives Box-7 logic** |
| `Loan Offset Indicator` | bool | No | true / false | **Drives Box-7 logic** |
| `Roth Indicator` | bool | No | true / false | **Drives Box-7 logic** |
| `Gross Amount` | decimal | No | 25000.00 | **Reconciliation field** |
| `Reported Box 7 Code` | string | No | 1, 2, 3, 4, 7, G, L, M | **The value under validation** |
| `Product Type` | string | No | MBDI, MBDII, PLAT | Analytics dimension |

### 4.3 Canonical Transaction Model (Pydantic — frozen contract)

Both sources map to one model. **The contract is frozen at Stage 1** — this is what lets Stage 2's dbt models and Stage 3's AI layer build on top without a rewrite.

```
CanonicalTransaction
  transaction_key      # deterministic: hash(plan_id, ssn_hash, distribution_date, gross_amount)
  plan_id
  ssn_hash             # salted hash — raw SSN never leaves the ingestion boundary
  distribution_date
  gross_amount, federal_withholding, net_amount
  distribution_reason, rollover_flag, loan_offset_flag, roth_flag
  participant_age_at_distribution   # derived from DOB; drives the 59½ rule
  reported_box7                      # from Relius
  derived_box7                       # computed by the rules engine
  source_system_present              # {matrix, relius, both}
  recon_status                       # matched | amount_mismatch | missing_in_source | orphan
  break_reason                       # populated when recon_status != matched
```

### 4.4 The 1099-R Box-7 Rules Engine

Box 7 tells the IRS how a distribution is taxed. The engine derives the **expected** code from participant age and distribution context, then compares it to what Relius reported.

| Derived code | Condition (illustrative — the engine encodes the authoritative rule set) |
|---|---|
| `7` — Normal distribution | Participant **age ≥ 59½** at distribution date, no rollover/offset |
| `1` — Early distribution, no known exception | Age **< 59½**, no qualifying exception |
| `2` — Early distribution, exception applies | Age **< 59½**, qualifying exception present |
| `3` — Disability | Distribution reason = Disability |
| `4` — Death | Distribution reason = Death (beneficiary distribution) |
| `G` — Direct rollover | Rollover indicator true |
| `L` — Loan treated as distribution | Deemed-distribution loan |
| `M` — Qualified plan loan offset | Loan offset indicator true |

> ⚠️ **Correctness discipline:** the code table above is **illustrative of the pattern, not a substitute for the IRS instructions**. The engine's rule set must be sourced from the **current-year IRS Instructions for Forms 1099-R and 5498** and **version-pinned per tax year** — Box-7 rules change. Every rule carries a test with a worked example, and the **59½ boundary is tested explicitly** (the single highest-value edge case, and the source of the real system's Dec-2025 catch).

### 4.5 Reconciliation Rules

| Bucket | Condition | Disposition |
|---|---|---|
| **matched** | Present in both; all reconciliation fields within tolerance | Pass through to marts |
| **amount_mismatch** | Present in both; gross/withholding/net differ beyond tolerance | **Quarantine** + break_reason |
| **missing_in_source** | Present in one system only, expected in both | **Quarantine** + break_reason |
| **orphan** | Cannot be keyed to a plan/participant | **Quarantine** + break_reason |

**Non-negotiable:** quarantined rows are **never dropped**. Totals must reconcile: `matched + quarantined == total ingested`. This assertion is a **blocking test**.

### 4.6 PII Classification & Handling

```yaml
pii_handling:
  ingestion_boundary:              # raw PII exists only here
    - SSN                          # hashed with a per-environment salt immediately on read
    - First Name / Last Name       # dropped — not needed downstream
    - Date of Birth                # converted to participant_age_at_distribution, then dropped

  never_downstream:                # nothing past ingestion sees raw PII
    - raw SSN, names, DOB

  genai_guardrails:                # exception-explanation layer
    - SSN pattern  -> BLOCKED from any generated output (regex scan pre-display)
    - Names        -> BLOCKED (known-values scan)
    - DOB pattern  -> BLOCKED (date pattern scan)
    - Explanations reference transaction_key + break_reason ONLY

  public_repo:                     # GitHub / demo
    - 100% Faker-generated; realistic distributions, zero real records
    - Age/reason/rollover mixes tuned to exercise every Box-7 branch

  safe_columns:
    - transaction_key, plan_id (anonymized), amounts, dates, product type, payment method
```

> **Design note:** hashing SSN at the ingestion boundary — rather than carrying PII through and guarding it at the output — is the stronger pattern. Downstream layers **cannot** leak what they never received.

### 4.7 Synthetic Data Strategy

The generator must produce data that **exercises the failure modes**, not just happy paths: deliberate amount mismatches, records missing from one system, orphans, participants on both sides of the 59½ boundary, and every Box-7 branch. A pipeline that only ever sees clean data proves nothing.

---

## 5. Feature Framework

### 5.1 Reconciliation Engine (core — no API key required)

| Feature | Implementation | Why it matters |
|---|---|---|
| **Dual-source ingestion** | Schema-validated readers for Matrix + Relius exports | Fails loudly on schema drift instead of corrupting downstream |
| **Canonical normalization** | Both sources → frozen Pydantic model; SSN hashed at boundary | The contract Stage 2/3 build on |
| **Deterministic matching** | `transaction_key` hash; tolerance-based amount comparison | Reproducible — same inputs, same buckets |
| **Break classification** | matched / amount_mismatch / missing_in_source / orphan + reason | The operational output |
| **Balance assertion** | `matched + quarantined == total ingested` — blocking test | Proves nothing is silently dropped |

### 5.2 Tax-Code Validation

| Feature | Implementation | Why it matters |
|---|---|---|
| **Box-7 derivation** | Rules engine over age + reason + rollover/offset/Roth flags | Encodes the regulated logic as tested code |
| **Disagreement flagging** | `derived_box7 != reported_box7` → exception | **This is the 450+ catch, reproduced** |
| **Tax-year pinning** | Rule set versioned per tax year | Box-7 rules change; silent staleness is the failure mode |
| **59½ boundary tests** | Explicit worked examples either side of the threshold | Highest-value edge case in the domain |

### 5.3 Corrections Analytics Dashboard

| Page | Visualizations | Filters |
|---|---|---|
| **📊 Reconciliation Health** | KPI cards (total ingested, matched %, open breaks), match-rate trend | Date range, source system |
| **🧾 Tax-Code Integrity** | Box-7 disagreements by code, derived-vs-reported confusion matrix | Date range, product type |
| **📈 Corrections Trend** | Corrections by transaction type × week/month, direction-of-travel | Transaction type, date range |
| **🔍 Exception Queue** | Break list with reason, drill-through to the transaction, explanation | Break reason, status |

### 5.4 GenAI Exception-Explanation Layer (narrow, evaluated)

| Feature | Implementation | Why it matters |
|---|---|---|
| **Plain-language break explanation** | LLM SDK (provider-agnostic) → Pydantic-validated `ExceptionExplanation` | Turns a break code into something an ops lead can act on |
| **Structured outputs only** | Frozen response schema; no free-text blobs | Testable, renderable, non-hallucinatory by construction |
| **PII guardrails** | Output scanned before display; inputs never contain raw PII | Defense in depth |
| **Blocking eval gate** | DeepEval faithfulness + answer-relevancy on a frozen golden set | **Ships only if it passes — eval-first** |
| **Graceful degradation** | Everything above works with no API key; explanations are additive | The platform is never AI-dependent |

> **Deliberately NOT in Stage 1:** conversational chat, PandasAI, chat memory, chart generation from prompts, text-to-SQL. Those are the **Stage-3 Analyst layer**.

### 5.5 User Flow

```
Matrix export ─┐
               ├─→ validate → normalize (hash SSN) → reconcile → derive Box-7 → classify
Relius export ─┘                                          │
                                                          ├─→ matched   → marts → dashboard
                                                          └─→ breaks    → exception queue
                                                                              └─→ GenAI explanation (evaluated, PII-guarded)
```

---

## 6. Stage 1 — Phase 1: Ingestion, Normalization & Reconciliation (Weeks 1-2)

### 6.1 Week 1: Scaffold, Dual-Source Ingestion & Synthetic Data

| Task | Details | Output |
|---|---|---|
| **Project scaffold** | Repo, CI/CD, README, `pyproject.toml` + `uv.lock` + `src/` + `py.typed`, ruff, mypy, LICENSE, Makefile | Green CI pipeline |
| **Matrix reader** | Schema-validated loader (expected columns, types, row counts) | `src/ingest/matrix.py` |
| **Relius reader** | Schema-validated loader | `src/ingest/relius.py` |
| **PII boundary** | Salted SSN hashing, DOB → age derivation, name drop — **at read time** | `src/ingest/pii.py` |
| **Canonical model** | Frozen Pydantic `CanonicalTransaction` + normalizers from both sources | `src/models/transaction.py` |
| **Synthetic generator** | Faker-based; **injects breaks and spans every Box-7 branch** | `scripts/generate_synthetic_data.py` |
| **Schema-drift tests** | Missing column / renamed column / wrong dtype → fails loudly | `tests/test_ingest.py` |

### 6.2 Week 2: Reconciliation Engine & Balance Assertions

| Task | Details | Output |
|---|---|---|
| **Transaction keying** | Deterministic `transaction_key` hash | `src/recon/keys.py` |
| **Matching + tolerance** | Amount comparison with configured tolerance | `src/recon/match.py` |
| **Break classification** | matched / amount_mismatch / missing_in_source / orphan + reason | `src/recon/classify.py` |
| **Balance assertion** | `matched + quarantined == total ingested` — **blocking** | `tests/test_balance.py` |
| **Quarantine store** | Breaks persisted with reason + provenance; never dropped | `src/recon/quarantine.py` |
| **Golden-set fixtures** | Hand-built cases per break type — the regression spine | `tests/fixtures/` |

---

## 7. Stage 1 — Phase 2: Tax-Code Validation, Analytics & GenAI Explanations (Weeks 3-4)

### 7.1 Week 3: Box-7 Rules Engine & Corrections Analytics

| Task | Details | Output |
|---|---|---|
| **Box-7 rules engine** | Derive expected code from age + reason + flags; **tax-year-pinned rule set** | `src/tax/box7.py` |
| **Rule provenance** | Each rule cites the IRS instruction it encodes; version-pinned per tax year | `config/box7_rules_{tax_year}.yaml` |
| **59½ boundary tests** | Worked examples either side of the threshold | `tests/test_box7.py` |
| **Disagreement flagging** | `derived != reported` → exception with both values | `src/tax/validate.py` |
| **Corrections analytics** | Corrections by transaction type × week/month | `src/analytics/corrections.py` |
| **Dashboard** | Reconciliation Health, Tax-Code Integrity, Corrections Trend, Exception Queue | `app/` (Streamlit + Plotly) |

### 7.2 Week 4: GenAI Explanation Layer, Eval Gate & Ship

| Task | Details | Output |
|---|---|---|
| **Provider abstraction** | Provider-agnostic LLM layer (config-selected; local Ollama option for sensitive runs) | `src/ai/provider.py` 🆕 *(superseded — roadmap v10.0 CORRECTION 68 · ADR-0012, propagated by C70: real data → Claude API or Azure OpenAI only, failing closed; Gemini, OpenRouter and local models → synthetic or public data only. Text kept as recorded.)* |
| **Structured outputs** | Frozen `ExceptionExplanation` Pydantic schema | `src/ai/schemas.py` |
| **Explanation generator** | Break → plain-language cause + suggested next action | `src/ai/explain.py` |
| **PII guardrails** | Output scan (SSN/name/DOB patterns) before display | `src/ai/guardrails.py` |
| **Eval gate (blocking)** | DeepEval faithfulness + answer-relevancy vs. **frozen golden set**; CI-blocking | `tests/test_eval.py` |
| **Observability** | Token/cost/latency per call, structured logging | `src/ai/telemetry.py` |
| **Ship evidence** | Business-outcome README headline, **Mermaid diagram**, Dockerfile, eval-metrics table, **15–30s demo GIF**, "What I Learned" | Repo root |

### 7.3 Stage-1 Exit Criteria

- [ ] Balance assertion green: `matched + quarantined == total ingested`
- [ ] Every Box-7 branch covered by a test, including **both sides of 59½**
- [ ] Rule set **version-pinned to a tax year** with IRS-instruction provenance per rule
- [ ] Breaks quarantined with reasons — **zero silent drops**
- [ ] Corrections-by-type × week/month reproduced on synthetic data
- [ ] GenAI explanations pass the **blocking** DeepEval gate, or the layer ships disabled
- [ ] Zero PII in any generated output (guardrail tests green)
- [ ] Production standard complete (Mermaid, Dockerfile, eval table, GIF, "What I Learned")

---

## 8. AI Guardrails

### 8.1 PII Leak Prevention (Critical)

```yaml
pii_scan:
  patterns:
    - ssn: "\\b\\d{3}-\\d{2}-\\d{4}\\b"
    - phone: "\\b\\d{3}[-.]?\\d{3}[-.]?\\d{4}\\b"
    - email: "\\b[\\w.-]+@[\\w.-]+\\.\\w+\\b"
    - dob_pattern: "\\b(0[1-9]|1[0-2])/(0[1-9]|[12]\\d|3[01])/(19|20)\\d{2}\\b"

  action: "BLOCK response, return safe error message"
  logging: "Log blocked query + reason (no PII in logs)"
  test_coverage: ">90% on guardrail functions"
```

### 8.2 Query Scope Validation

```yaml
scope_validation:
  allowed_operations:
    - SELECT (read queries only)
    - Aggregations (count, sum, mean, max, min)
    - Filtering and grouping
    - Visualization generation

  blocked_operations:
    - Data modification (INSERT, UPDATE, DELETE)
    - File system access
    - Network requests
    - Code execution outside pandas scope

  action: "Return friendly message explaining limitation"
```

### 8.3 AI Response Validation

```yaml
response_validation:
  schema: "Pydantic v2 model — every response validated"
  fallback: "If validation fails, return raw text with warning"
  code_review: "Generated code displayed for user inspection"
```

### 8.4 Cost Controls

```yaml
cost_controls:
  caching: "1 hour TTL for identical queries"
  token_limits: "4000 tokens per request"
  rate_limits: "50 queries per session"
  provider_fallback: "If primary fails, try secondary provider"
```

### 8.5 Disclaimer

```yaml
disclaimer:
  text: |
    ⚠️ AI insights are generated responses — verify important findings manually.
    PII columns (SSN, names, DOB) are present in the dataset but blocked from AI responses.
    Generated code is shown for transparency and reproducibility.
  location: "Footer of every AI response"
```

---

## 9. Tech Stack

### Data Pipeline

| Category | Technology |
|----------|------------|
| Language | Python 3.14+ |
| Data Processing | **S1: pandas, numpy** (shipped, frozen as the *before*) · ⬆️ **S2 OPTIONAL UPGRADE — Polars** (CORRECTION 35): ingestion, schema enforcement and bulk normalization move to Polars; pandas retained at the `openpyxl` template write and the plotting hand-off. **Not an S1 rewrite** — the shipped pandas pipeline stays as the measured baseline, and the Polars/dbt delta becomes the S2 headline metric. Reviewable artifact = the engine ADR + a `.explain()` query plan, never a speed number on a small frame |
| Excel Handling | openpyxl |
| Storage | Parquet (processed), CSV (synthetic) |
| Synthetic Data | Faker |
| Validation | Pydantic v2 |
| Testing | pytest |
| Linting | Ruff, mypy |
| CI/CD | GitHub Actions |

### Dashboard

| Category | Technology |
|----------|------------|
| Web Framework | Streamlit |
| Charts | Plotly |
| **AI (Primary)** | **LLM SDK — provider-agnostic (config-selected; local Ollama option for sensitive runs)** 🆕 *(superseded — roadmap v10.0 CORRECTION 68 · ADR-0012, propagated by C70: real data → Claude API or Azure OpenAI only, failing closed; Gemini, OpenRouter and local models → synthetic or public data only. Text kept as recorded.)* |
| **AI Scope (S1)** | **Exception explanations only — structured, evaluated, PII-guarded. Conversational/PandasAI querying is the S3 Analyst layer (see Full-Production scope)** |
| **Structured Outputs** | **Pydantic v2 (response validation)** |
| **AI Observability** | **Python logging + token/cost/latency tracking** |
| Hosting | Streamlit Cloud (FREE) |
| **AI Evaluation** | **DeepEval (answer relevancy, faithfulness, hallucination metrics)** |
| **Containerization** | **Docker (Dockerfile + reproducible deployment)** |

---

## 10. Project Structure

> 🆕 **Harness lines superseded — roadmap v10.0 CORRECTIONS 67 & 69 (ADR-0010 · ADR-0013), propagated by CORRECTION 70.** `.cursor/` is retired: rule sources live in `.github/docs/prompts/rules/<name>.md` (generated into `.claude/rules/` and the OpenCode agent bodies), command bodies in `.github/docs/prompts/commands/`, plan artifacts in `.github/plans/`; there is no `.cursorignore` and no Cursor hook, and a `.cursor/rules/…` reference anywhere in this document resolves to `.github/docs/prompts/rules/…`. Roles: **Claude Code plans and reviews; OpenCode executes, on code and synthetic data only.** Scaffold the harness from `project-scaffold.md` in `learning_journey`, not from the harness lines below, which are kept as recorded.

```
datavault-analyst/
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
│   └── workflows/ci.yml          # GitHub Actions CI
├── config/
│   ├── settings.yaml             # App configuration
│   └── # (no logging.yaml — 🆕 CORRECTION 16: logging is configured in
│                                 #  src/observability/logging.py, not YAML dictConfig)
├── data/
│   ├── raw/                      # gitignored — user uploads
│   ├── processed/                # gitignored — production data (contains PII)
│   ├── synthetic/                # ✅ In Git — demo data
│   │   └── sample_operations.csv
│   └── outputs/                  # gitignored — exports
├── logs/                         # gitignored — application logs
│   ├── evaluation/               # ⭐ DeepEval evaluation results
│   ├── pipeline.log              # Data ingestion logs
│   ├── ai.log                    # ⭐ AI observability (tokens, cost, latency)
│   └── app.log                   # Streamlit app logs
├── src/
│   ├── __init__.py
│   ├── py.typed                  # PEP 561 — type hint support marker
│   ├── observability/           # 🆕 CORRECTION 16
│   │   ├── __init__.py
│   │   └── logging.py          # configure_logging() + redact_pii processor
│   ├── ingest/
│   │   ├── __init__.py
│   │   ├── loader.py             # Excel loading + validation
│   │   ├── anonymizer.py         # Demo-mode PII replacement (synthetic swap)
│   │   └── validator.py          # Schema validation + PII column detection
│   ├── models/
│   │   ├── __init__.py
│   │   └── transaction.py        # Frozen canonical Pydantic contract
│   ├── recon/                    # ⭐ Reconciliation engine (the S1 core)
│   │   ├── __init__.py
│   │   ├── keys.py               # Deterministic transaction_key hashing
│   │   ├── match.py              # Tolerance-based amount matching
│   │   ├── classify.py           # matched | amount_mismatch | missing | orphan
│   │   └── quarantine.py         # Break persistence — never drop
│   ├── tax/                      # ⭐ 1099-R Box-7 rules engine
│   │   ├── __init__.py
│   │   ├── box7.py               # Tax-year-pinned derivation rules
│   │   └── validate.py           # derived vs reported disagreement flagging
│   ├── analytics/
│   │   ├── __init__.py
│   │   └── corrections.py        # Corrections by type x week/month
│   ├── ai/                       # Narrow GenAI layer (S1: explanations only)
│   │   ├── __init__.py
│   │   ├── provider.py           # Provider-agnostic LLM abstraction
│   │   ├── explain.py            # Break -> plain-language cause + next action
│   │   ├── schemas.py            # Frozen ExceptionExplanation schema
│   │   ├── guardrails.py         # PII leak prevention (output scan)
│   │   └── telemetry.py          # Token/cost/latency tracking
│   └── utils/
│       ├── __init__.py
│       ├── helpers.py            # Shared utilities
│       └── logger.py             # Logging configuration
├── app/
│   ├── main.py                   # Streamlit entry point
│   ├── pages/
│   │   ├── 1_📊_Overview.py      # KPIs + volume summary
│   │   ├── 2_📈_Trends.py        # Time series analysis
│   │   ├── 3_🔄_Breakdown.py     # Product/payment/plan drill-down
│   │   ├── 4_💰_Amounts.py       # Amount distribution analysis
│   │   └── 5_🤖_AI_Chat.py       # Natural language chat interface
│   └── components/
│       ├── filters.py            # Shared filter widgets
│       ├── charts.py             # Reusable Plotly chart builders
│       └── upload.py             # File upload + PII processing widget
├── scripts/
│   └── generate_synthetic_data.py  # Faker-based synthetic generator
├── tests/
│   ├── conftest.py               # Shared fixtures, mock LLM providers, test data
│   ├── test_ingest.py            # Loader, anonymizer, validator tests
│   ├── test_analytics.py         # Metrics calculation tests
│   ├── test_ai_guardrails.py     # ⭐ PII leak + scope guardrail tests
│   ├── test_eval.py              # ⭐ DeepEval AI quality evaluation tests
│   ├── test_synthetic.py         # Synthetic data quality tests
│   └── eval_dataset.json         # ⭐ 30+ query-response pairs for evaluation
├── Dockerfile                    # Container definition for deployment
├── .dockerignore                 # Excludes .git, logs, data/raw, tests from image
├── .env.example                  # Required environment variables template
├── .gitignore
├── LICENSE                       # MIT License
├── Makefile                      # make test, make lint, make eval, make docker-build
├── .pre-commit-config.yaml       # pinned hook set + nbstripout (PII choke point at the git boundary)
├── pyproject.toml                # Project metadata, dependencies, tool config (PEP 621)
├── uv.lock                        # committed lockfile — deterministic installs; `uv sync --frozen` in CI/Docker
├── docs/                          # architecture + decision records (v10.0 CORRECTION 8/14)
│   ├── architecture.dsl           # Structurizr DSL — single C4 model source; exported to Mermaid via structurizr-cli
│   └── adr/                       # numbered, immutable ADRs (context → decision → consequences)
│       ├── 0001-record-architecture-decisions.md
│       └── 0002-....md            # one file per architecturally-significant decision
└── README.md                     # Professional README with GIF demo
```

---

## 11. Synthetic Data Strategy

### 11.1 Generation Approach

```python
# scripts/generate_synthetic_data.py (simplified preview)

from faker import Faker
import pandas as pd
import random

fake = Faker()

def generate_synthetic_dataset(n_rows: int = 5000) -> pd.DataFrame:
    """Generate realistic retirement plan operations data."""

    plan_names = [f"Plan {chr(65+i)}" for i in range(20)]  # Plan A through Plan T
    product_types = ["MBDI", "MBDII", "PLAT"]
    payment_methods = ["ACH", "Wire", "Check"]
    document_types = ["Distribution", "Loan"]
    statuses = ["Completed", "Pending", "In Review"]

    records = []
    for i in range(n_rows):
        doc_date = fake.date_between(start_date="-8M", end_date="today")
        records.append({
            "Document Handle": f"DH-{doc_date.year}-{i+1:05d}",
            "Document Type": random.choices(document_types, weights=[75, 25])[0],
            "Document Date": doc_date,
            "Date Stored": doc_date,
            "Time Stored": fake.time(),
            "Plan ID": f"PLN-{random.randint(1, 20):03d}",
            "Plan Name": random.choice(plan_names),
            "Product Type": random.choices(product_types, weights=[50, 35, 15])[0],
            "SSN": fake.ssn(),                    # Fake PII for demo mode
            "First Name": fake.first_name(),      # Fake PII for demo mode
            "Last Name": fake.last_name(),        # Fake PII for demo mode
            "Date of Birth": fake.date_of_birth(minimum_age=25, maximum_age=75),
            "Amount": round(random.lognormvariate(9.5, 1.2), 2),  # Realistic distribution
            "Payment Method": random.choices(payment_methods, weights=[60, 25, 15])[0],
            "Status": random.choices(statuses, weights=[80, 15, 5])[0],
        })

    return pd.DataFrame(records)
```

### 11.2 Why Synthetic Data Matters for Portfolio

| Aspect | Benefit |
|--------|---------|
| **Privacy compliance** | Zero risk of real PII on GitHub |
| **Demonstrates skill** | Shows understanding of data governance best practices |
| **Realistic for demos** | Distributions match real-world patterns |
| **Full demo experience** | Fake PII columns let demo mode showcase the complete app including guardrails |
| **Reproducible** | Seeded random generation for consistent demo experience |

---

## 12. Success Metrics

### Phase 1 (Pipeline + Dashboard)

| Metric | Target |
|--------|--------|
| Excel file loads correctly | ✅ Any valid Excel with expected columns |
| PII columns loaded | ✅ SSN, names, DOB available in production DataFrame |
| Validation pass rate | >98% |
| All pre-built metrics working | DV01-DV10 |
| Dashboard pages rendering | 4/4 |
| Test coverage | >80% |
| CI pipeline | Green |

### Phase 2 (AI Chat)

| Metric | Target |
|--------|--------|
| AI chat page working | ✅ |
| Code transparency | 100% — every answer shows generated code |
| Structured outputs | 100% Pydantic-validated |
| Provider switching | Gemini ↔ OpenAI works via config |
| AI observability | Token/cost/latency logged per query |
| PII leak guardrails | >90% test coverage |
| Graceful degradation | Dashboard works without API key |
| Deployment | Live on Streamlit Cloud |
| Page load time | <3 seconds |
| Demo GIF | In README |
| Demo video | 3-5 minutes |


### AI Evaluation Metrics

| Metric | Target |
|--------|--------|
| DeepEval test suite passing | ✅ All evaluation tests green |
| Answer Relevancy score | > 0.8 |
| Faithfulness score | > 0.85 |
| Hallucination rate | < 0.15 |
| Dockerfile builds successfully | ✅ |

### Portfolio Impact

| Platform | Goal |
|----------|------|
| GitHub | Professional README with GIF, live demo link, architecture diagram |
| LinkedIn | Project launch post with screenshots, demo link |
| Streamlit Cloud | Live public demo (synthetic data) |
| Resume | "Built AI-powered PII-safe data analysis tool with natural language interface" |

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
Makefile
tests/
notebooks/
logs/
data/raw/
data/processed/
data/outputs/
__pycache__/
*.pyc
.pytest_cache/
.venv/
```

**Run locally:**
```bash
docker build -t datavault-analyst .
docker run -p 8501:8501 --env-file .env datavault-analyst
```

**Why This Matters for Portfolio:**
Docker appears in 60%+ of AI/ML job postings. Including a Dockerfile
shows deployment readiness — critical for Junior AI Engineer applications.


---

## 13. Timeline Summary

```
Week 1 ──────── Week 2 ──────── Week 3 ──────── Week 4
  │                │                │                │
  ▼                ▼                ▼                ▼
Scaffold         Reconcile        Box-7 Rules      GenAI + Ship
Matrix reader    Keying           Derivation       Explanations
Relius reader    Matching         59.5 tests       Eval gate
PII boundary     Classify         Disagreements    Guardrails
Canonical model  Balance assert   Corrections      Demo GIF
Synthetic gen    Quarantine       Dashboard        README

├──── Phase 1: Pipeline ────┼──── Phase 2: AI Chat ────┤
     + Traditional Analytics        + AI-Powered Interface
```

### Key Milestones

| Week | Milestone |
|------|-----------|
| **Week 1** | ✅ PII pipeline working, synthetic data generated, CI green |
| **Week 2** | ✅ All 4 dashboard pages rendering with charts and filters |
| **Week 3** | ✅ AI chat answering questions with code transparency |
| **Week 4** | ✅ Deployed to Streamlit Cloud, README with GIF, demo recorded |

---

## ✅ Approval Checklist

- [ ] Data schema correctly defined (15 columns)
- [ ] PII handling strategy approved (SSN/names/DOB loaded in production, AI guardrails block leakage)
- [ ] Two-mode data strategy confirmed (production vs demo)
- [ ] Dashboard pages scoped (4 analytics + 1 AI chat)
- [ ] AI architecture aligned with Operations-Demand-Intelligence and Attention-Flow Catalyst
- [ ] Timeline realistic (4 weeks at 25 hrs/week)
- [ ] Scope focused on Stage 1 (reconciliation core + narrow GenAI; Analyst layer deferred to S3)

---

## Quick Reference

```
┌─────────────────────────────────────────────────────────────┐
│            DATAVAULT ANALYST v1.0                            │
│     ⭐ FIRST AI PROJECT — GenAI Portfolio Launchpad          │
│     PII-Safe Natural Language Data Intelligence              │
├─────────────────────────────────────────────────────────────┤
│  🔐 PII HANDLING                                             │
│     • SSN, names, DOB loaded in production DataFrame         │
│     • AI guardrails block PII from AI responses              │
│     • Regex + known-value scanning before display            │
│     • Synthetic data for GitHub/deploy (Faker library)       │
├─────────────────────────────────────────────────────────────┤
│  📊 TRADITIONAL ANALYTICS (No API Key Required)              │
│     • 4 dashboard pages with Plotly charts                   │
│     • 10 pre-built metrics (DV01-DV10)                       │
│     • Filters: date range, workflow, product, payment        │
│     • Export capability                                       │
├─────────────────────────────────────────────────────────────┤
│  🤖 GENAI LAYER (S1 — narrow, evaluated, PII-guarded)        │
│     • LLM SDK, provider-agnostic (local Ollama option)        │
│     • Exception explanations ONLY (not conversational chat)   │
│     • Frozen Pydantic ExceptionExplanation schema             │
│     • Blocking DeepEval gate vs frozen golden set             │
│     • Governance as code (PII leak prevention guardrails)     │
│     • AI observability (tokens, cost, latency per call)       │
│     • Conversational/text-to-SQL querying -> S3 Analyst layer │
│     • Session-based conversation memory                       │
├─────────────────────────────────────────────────────────────┤
│  🔧 ENGINEERING                                              │
│     • Python logging for debugging + AI observability         │
│     • GitHub Actions CI                                       │
│     • Parquet storage (processed), CSV (synthetic)            │
│     • Streamlit Cloud deployment (FREE)                       │
│     • Test coverage >80%                                      │
├─────────────────────────────────────────────────────────────┤
│  ⏱️ TIMELINE                                                 │
│     • 4 weeks total (25 hrs/week)                            │
│     • Phase 1: Pipeline + Dashboard (Weeks 1-2)              │
│     • Phase 2: AI Chat + Deploy (Weeks 3-4)                  │
├─────────────────────────────────────────────────────────────┤
│  🎯 PORTFOLIO STRATEGY                                       │
│     • FIRST AI project published (before ODI and AFC)        │
│     • Establishes SDK patterns reused in all future projects │
│     • Live demo on Streamlit Cloud for recruiter access       │
│     • README with GIF demo (30-second recruiter test)         │
└─────────────────────────────────────────────────────────────┘
```

---


## Production README Standard

> **v8.2 Cross-Project Standard:** Every project README must include these elements to meet production-grade portfolio quality.

### README Presentation Order — ① Production · ② Cost · ③ Architecture

> **🆕 Roadmap v10.0 CORRECTION 18.** The README **leads with these three headings, in this order**, and every résumé bullet written beneath this project answers one of the three. Anything answering none is cut. **This adds no artifact and removes none** — every element in the standard above still ships; only the order they are met in, and the language on top, changes. Cost to adopt: **$0**.

> 🔒 **Regulated-data rule (binding, overrides everything below):** synthetic data only in the public repo; financial figures never recorded in public documents. No figure ships that has not cleared the *"would I say this in a deposition"* test.

| # | Heading | What goes under it | What does *not* |
|---|---------|--------------------|-----------------|
| **①** | **Production** | 🟢 **The strongest Production claim available to this portfolio — lead with it.** A live, depended-upon pipeline inside an ERISA-regulated environment: reconciliation success rate, freshness/SLA, quarantine and retry behaviour, schema-contract enforcement, and the on-call reality. Most applicants cannot claim a deployed system at all. | A stack list is not a production claim. If nothing depends on it and nothing watches it, it is not in production — say so and move the content to Architecture. |
| **②** | **Cost** | 🟡 **Deliberately constrained — this is correct, not a gap.** Permitted: the *mechanism* (partitioning, sizing, caching, incremental strategy), non-identifying **relative** deltas (runtime reduction, manual hours removed, test coverage, reconciliation success rate). Prohibited: absolute dollar amounts, participant or plan data, client identifiers, and any record volume that could identify the employer or its clients. The compensating strength is Production above. | A number with no mechanism. And never a speed/cost win without its reliability disclosure — state the SLA the change held to. A win that hides a regression is the bait-and-switch reviewers watch for. |
| **③** | **Architecture** | ADRs on the **ERISA-driven constraints that shaped the design** — retention, auditability, reconciliation guarantees, the PII boundary (hash SSN, DOB→age). That constraint set is itself the scarce signal. C4 Context + Container; contracts and tests. | Diagrams shown without the decision behind them. The ADR is what turns a diagram into evidence of judgement. |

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
    A1[📁 Matrix export] --> B[Schema validation]
    A2[📁 Relius export] --> B
    B --> P[🔒 PII boundary: hash SSN, DOB→age]
    P --> N[Canonical transaction model]
    N --> R{Reconcile}
    R -->|matched| T[1099-R Box-7 derivation]
    R -->|break| Q[🗄️ Quarantine + reason]
    T --> V{derived == reported?}
    V -->|yes| M[📊 Marts]
    V -->|no| Q
    Q --> X[📋 Exception queue]
    X --> G[🤖 GenAI explanation]
    G --> S[🔒 PII output scan]
    S --> E[✅ DeepEval gate]
    M --> D[📊 Corrections dashboard]
```

> **Why Mermaid?** Renders directly in GitHub README — no PNG files to maintain, stays in sync with code, signals architectural thinking to recruiters. Recruiters see the diagram without clicking external links.

---

**Date:** May 07, 2026  
**Total Timeline:** 4 weeks  
**Strategic Role:** First AI project to publish — GenAI portfolio launchpad

*"PII-safe data access + SDK-first AI + Structured outputs + Code transparency = Production-grade 'Chat With Your Data' that recruiters actually remember"* 🚀 
---

## Skills Required (Roadmap Alignment — v10.0)

*Maps roadmap **v10.0** skills to how **this specific project** uses them. ✅ = already in hand / built at this stage. Skills escalate **within** the project (S1→S2→S3) — the system is never rebuilt.*

| Skill | Stage | How this project uses it |
|-------|-------|--------------------------|
| Python 3.14+, pandas, numpy, openpyxl | S1 ✅ | Ingest Matrix + Relius distribution reports (Excel/CSV); normalize to one transaction model |
| **Polars** | ⬆️ **S2 optional upgrade** | Ingestion + schema enforcement + bulk normalization; pandas kept at the `openpyxl` write and plotting boundaries (CORRECTION 35) |
| SQL | S1 ✅ | Reconciliation queries across sources; tax-code derivation logic |
| Pydantic v2 | S1 ✅ | Transaction + 1099-R tax-code schema validation (frozen contract) |
| Faker / synthetic-data generation | S1 ✅ | **Public-repo synthetic reconstruction** — real Daybright data never leaves private |
| Parquet / DuckDB | S1 ✅ | Processed storage layer |
| Streamlit + Plotly | S1 ✅ | Reconciliation + corrections-by-type dashboard |
| LLM SDK (provider-agnostic) | S1 ✅ | **S1: structured exception explanations only.** PandasAI / NL querying = the folded-in *Analyst*, built at **S3** |
| DeepEval | S1 ✅ | Faithfulness / answer-relevancy gates on financial answers |
| Docker, pytest, ruff, mypy, GitHub Actions | S1 ✅ | Production standard (non-negotiable) |
| **dbt + tests** | **S2** | **Staging + reconciliation + tax-rule models; assert totals reconcile; quarantine unmatched** |
| **Data contracts (Great Expectations)** | **S2** | **Quality gates on ingested reports — blocking in CI** |
| **Airflow** | **S2** | **Idempotent weekly/monthly reconciliation runs** |
| **Warehouse (PostgreSQL/DuckDB → Snowflake)** | **S2** | **Marts serving reconciliation + corrections analytics** 🆕 *(C70: Snowflake target for gold — Full-Production §9.2)* |
| **Semantic / metrics layer** | **S2** | **The Analytics-Engineering story — governed definitions of "correction", "exception"** |
| **Terraform + AWS (S3, RDS, ECS/Fargate)** | **S2** | **Reproducibly-provisioned, containerized deployment** |
| **Monitoring + written postmortem** | **S2** | **Failure handling evidence — what broke, what you changed** |
| **Text-to-SQL / RAG over marts** | **S3** | **Natural-language querying of the reconciliation marts (PII-safe)** |
| **MCP** | **S3** | **Expose reconciliation/query tools to an agent** |
| **HITL approval** | **S3** | **AI-assisted corrections are advisory — a human approves every write** |
| **Three-layer eval + Arize Phoenix** | **S3** | **Per-query metrics · trajectory tracing · drift vs frozen golden set** |


> **Domain edge:** ERISA-regulated reconciliation is the differentiator — the skills above are ordinary DE/AE skills applied to a domain most candidates can't speak to.

---

## 📚 Courses & Certifications — take-order table (v10.0 reference)

*Synced to roadmap **v10.0** (through CORRECTION 72) — 🆕 **re-synced by CORRECTION 73** (13 Dec 2026). **The table is ordered: take them top to bottom.** Numbering is continuous across all three stages — #1 is the next thing to start, not the first item of an unordered list. **One master order, filtered to this project:** stage first (S1 → S2 → S3); inside a stage, beginner before intermediate before advanced, except where the roadmap already rules otherwise — a pull-forward (dbt Fundamentals in plan Weeks 5–6 and the dbt Certified Developer Path from Week 11, CORRECTION 56; Pre-processing in S1 per the Build Progression), a stated prerequisite, or an exam placed straight after the course that prepares it. **Level** is the provider's own label where marked (P), otherwise inferred from prerequisites and content; exams and books carry none. Progress lives in the roadmap's done-cells and is not copied here, so this table cannot drift from it. Names match the roadmap's stage tables. 🎖️ = committed certification; ⏸️ = conditional, taken only on a named trigger and **never stacked**; 🔭 = watchlist, 0 hours. **All certifications are self-funded — seven committed ≈ $904** (the Claude exam moved to conditional — CORRECTION 50; was eight ≈ $1,029); ceiling ≈ $1,594 with one Claude exam, ≈ $1,719 with both. The shipped production-grade project is the primary hiring signal — certs are tiebreakers.*

### 🎓 Take-order — the 1099 / DataVault DE-AE flagship

| # | Course / Certification | Source | Cost | Stage | Level | Why here, in this position |
|---|---|---|---|---|---|---|
| 1 | Python for Everybody Specialization | Coursera · U. Michigan | Free (audit) | S1 | Beginner | Language floor before anything is written for a regulated pipeline. |
| 2 | Mode Analytics SQL Tutorial | Mode | Free | S1 | Beginner | SQL fluency — the ingest/reconcile logic is expressed in SQL before it becomes dbt. |
| 3 | Introduction to Git and GitHub | Coursera · Google | Free (audit) | S1 | Beginner | Branch → PR → self-review. Solo-repo fluency is proven; team workflow is the untested skill. |
| 4 | uv — Python Packaging & Environments | Astral docs + Sweigart quickstart | Free | S1 | Beginner | **Take before the first commit** — every repo standard downstream assumes `uv.lock` exists. |
| 5 | Pre-Commit Hooks — Molin four-part series | Blog series | Free | S1 | Beginner | Immediately after uv: hooks must exist before there is history to protect. |
| 6 | Architecture Documentation: C4 + ADR | c4model.com + AWS Prescriptive Guidance | Free | S1 | Intermediate | Before the first architecture decision, so ADR-001 is written properly rather than back-filled. |
| 7 | Docker for Beginners with Hands-on Labs | KodeKloud | Free | S1 | Beginner | Containerize before deploy work begins. |
| 8 | dbt Fundamentals | dbt Labs | Free | S2 row 5 · taken in S1, plan Weeks 5–6 (C56) | Beginner | The core AE skill; the reconciliation rules move into tested models here. |
| 9 | CS50: Introduction to Computer Science | edX · Harvard | Free | S1 | Beginner | CS fundamentals (algorithms, data structures) and OMSCS admission evidence; runs in the background. |
| 10 | CS50P — Introduction to Programming with Python | HarvardX | Free | S1 | Beginner | Unit tests and debugging; the reconciliation gate is only trustworthy if it is tested. |
| 11 | AI Python for Beginners | DeepLearning.AI | Free | S1 | Beginner | LLM basics ahead of the S1 exception-explanation layer. |
| 12 | 30 Days of Streamlit | Streamlit | Free | S1 | Beginner | Thin review surface for reconciliation exceptions. |
| 13 | Building with the Claude API | Anthropic Academy | Free | S1 | Intermediate | Structured outputs — the exception explainer must return typed objects, not prose. |
| 14 | MCP: Build Rich-Context AI Apps — primer | DeepLearning.AI / Anthropic Academy | Free | S1 | Intermediate | Primer before MCP — Advanced; the S3 Analyst exposes its tools through MCP. |
| 15 | dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)* | dbt Labs | Free | S2 row 6 · starts plan Week 11 (C56) | Advanced | After Fundamentals — the Analytics-Engineer differentiator. |
| 16 | ⏸️ **dbt Analytics Engineering** | dbt Labs | ~$200 — **CONDITIONAL** | S2 · conditional (C37) | — | Only if the apply-list names it; the tested dbt project is the real signal. 🆕 *C66: ~$200 stands — no individual voucher route.* |
| 17 | Improving Accuracy of LLM Applications | DeepLearning.AI | Free | S1 | Intermediate | Eval from scratch for the S1 exception explainer's gate; revisited at depth once the S3 Analyst has a real eval set. |
| 18 | Building & Evaluating Advanced RAG | DeepLearning.AI | Free | S1 | Intermediate | RAG Triad vocabulary for the S3 Analyst's grounding over metric definitions. |
| 19 | Pre-processing Unstructured Data for LLM Apps | DeepLearning.AI | Free | S2 row 13 · taken in S1 (Build Progression) | Intermediate | Exception-document parsing. |
| 20 | MITx 6.00.1x — CS & Programming with Python | edX · MIT | Free (audit) | S1 | Intermediate | CS foundations; runs in the background, no dependency blocks on it. |
| 21 | 🎖️ **AI-901** Azure AI Fundamentals | Microsoft · Pearson VUE | **$99** ✅ | S1 · Q2, plan Weeks 13–14 (C58) | — | Cheapest committed exam; take once S1 build work is underway. 🆕 *C58: exam in Q2, plan Weeks 13–14.* |
| 22 | ⏸️ **AB-620** AI Agent Builder Associate | Microsoft | ~$165 — **CONDITIONAL** | S1–S2 | — | **Do not take by default.** Single trigger: a deliberate Microsoft-ecosystem specialization. |
| 23 | Data Engineering Foundations Specialization | Coursera · IBM | Coursera Plus | S2 | Beginner | Opens S2 — the DE lifecycle vocabulary the platform is built on. |
| 24 | SQL for Data Science | Coursera · UC Davis | Coursera Plus | S2 | Beginner | Advanced SQL before the reconciliation rules deepen in dbt. |
| 25 | PostgreSQL for Everybody + use-the-index-luke.com | Coursera · U. Michigan + web | Free (audit) | S2 | Intermediate | Warehouse modelling and query plans under the dbt models. |
| 26 | ⚡ Dataframe Engine Boundary — Polars-first pipelines | Polars User Guide (roadmap S2 row 6.5) | Free | S2 | Intermediate | **The course behind the S2 optional engine upgrade.** Take before touching ingestion. |
| 27 | Astronomer Academy — Airflow 101 + DAG Authoring | Astronomer | Free | S2 | Intermediate | Orchestration once there are tested models worth scheduling. |
| 28 | Apache Kafka 101 | Confluent Developer | Free | S2 | Beginner | Streaming literacy for the ingestion story. |
| 29 | Terraform Fundamentals | HashiCorp Developer | Free | S2 | Beginner | Infrastructure as code ahead of the ECS deploy. |
| 30 | 🎖️ **DP-700** Fabric Data Engineer | Microsoft | **$165** ✅ | S2 | — | After the dbt + Airflow work exists to talk about. |
| 31 | BigQuery for Data Analysts | Google Cloud | Free | S2 | Intermediate | Awareness only — enough to speak to a GCP stack. |
| 32 | Snowflake Data Engineering PC | Coursera · Snowflake | Coursera Plus | S2 | Beginner (P) | The one warehouse taken deep, paired with dbt. 🆕 *C70: take the labs on a fresh 30-day trial timed with the first Snowflake build.* |
| 33 | Google Business Intelligence PC | Coursera · Google | Coursera Plus | S2 · after the dbt path (C71) | Advanced (P) | **The BI layer (C71):** one public Tableau dashboard on the synthetic gold marts, declared as a dbt exposure (Full-Production §5.3). Courses 1–2 fast; course 3 once the gold marts and contracts exist. |
| 34 | ⏸️ Tableau BI Analyst PC — courses 4, 5, 8 only (fallback) | Coursera · Tableau | Coursera Plus — **CONDITIONAL** | S2 | Intermediate | Only if Google course 3 leaves the dashboard short of Tableau depth (filters and actions, LOD expressions, layout) — the one course that covers the gap (C71). |
| 35 | DeepLearning.AI Data Engineering PC (with AWS) | Coursera · DeepLearning.AI + AWS | Coursera Plus | S2 | Intermediate (P) | The AWS DE spine behind the S2 deploy (S3, Glue, ECS); DEA-C01 follows it. |
| 36 | 🎖️ **AWS DEA-C01** Data Engineer Associate | AWS | **$150** ✅ | S2 | — | Straight after the DL.AI Data Engineering coursework; the S3/Glue/Kinesis surface is the deploy target. |
| 37 | Docker & Kubernetes Masterclass | Coursera · Packt | Coursera Plus | S2 | Intermediate | Production deployment for the ECS/Fargate target. |
| 38 | Databricks Academy — Data Engineering with Spark | Databricks | Free | S2 | Intermediate | Spark literacy; lakehouse breadth. |
| 39 | ⏸️ Lakehouse slot — **take exactly ONE**: DP-750 / SnowPro Core / Databricks DE | Microsoft / Snowflake / Databricks | $165–200 — **CONDITIONAL** | S2 | — | Deferred on purpose — the deciding input is the target employer's stack. |
| 40 | Retrieval Augmented Generation (RAG) — Production Ready | DeepLearning.AI | Free | S2 | Intermediate | Production RAG for the S3 Analyst — RAG over metric definitions and rule provenance. |
| 41 | 🆕 IBM AI-Native Data Engineering PC | Coursera · IBM (CORRECTION 43) | Coursera Plus | S2 | Intermediate | All three gap-filling courses land here: PII-safe corpora, vector schemas + retrieval governance for the S3 analyst layer, reproducible ML-ready datasets. |
| 42 | 🔭 Rust for Data Engineering | Coursera · Pragmatic AI Labs | Coursera Plus — **WATCHLIST** | S2 | — | 🔭 Trigger (1) only: a reconciliation rule that cannot be expressed in native Polars (pyo3-polars plugin). |
| 43 | Agentic AI (Andrew Ng) | DeepLearning.AI | Free | S3 | Intermediate | Opens S3 — agent patterns behind the Analyst's text-to-SQL loop, before any framework. |
| 44 | Claude Code: A Highly Agentic Coding Assistant | DeepLearning.AI · Anthropic Academy (Claude Code in Action) | Free | S3 | Beginner | The planner/reviewer harness this portfolio is built with, used properly — context management, MCP, parallel instances, diff review before merge. |
| 45 | MCP — Advanced Topics (full) | Anthropic Academy | Free | S3 | Intermediate | Text-to-SQL / RAG-over-marts exposed as tools. |
| 46 | Evaluating AI Agents | DeepLearning.AI | Free | S3 | Intermediate | Trajectory tracing for the Analyst — the middle layer of the three-layer eval. |
| 47 | AI Agents in LangGraph | DeepLearning.AI | Free | S3 | Intermediate | The HITL pattern behind gated AI corrections. |
| 48 | LangChain Academy (LangGraph + LangSmith) | LangChain | Free | S3 | Intermediate | Tracing and evaluation for the analyst layer. |
| 49 | Automated Testing for LLMOps | DeepLearning.AI | Free | S3 | Intermediate | Regression gates on the NL-query surface. |
| 50 | AI-103 Learning Path — Foundry & Azure AI Agents | Microsoft Learn | Free | S3 | Intermediate | The path behind the AI-103 exam, which follows it. |
| 51 | 🎖️ **AI-103** Azure AI Apps & Agents Developer | Microsoft | **$165** ✅ | S3 | — | Code-first Azure/Foundry — the committed Microsoft credential. |
| 52 | 🎖️ **Databricks GenAI Engineer Associate** | Databricks | **$200** ✅ | S3 | — | Optional; reads as both a GenAI and a DE cert. |
| 53 | ⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)* | Anthropic · Pearson VUE | **~$125 each** ⚠️ | S3 | — | **Conditional (C50):** every Claude exam requires Claude Partner Network access — **CCDV-F first**, **CCA-F** after; the free Anthropic Academy certificates are the evidence meanwhile. Kept for: Agentic orchestration source-of-truth. |

> 🆕 **Course map (CORRECTION 73).** Every course in the roadmap is mapped to the projects whose skills it builds; a course missing here is used by another project, not dropped. The master order, the project × course matrix, the items deliberately left unmapped and the row-by-row audit of this re-sync are in [`revisions/C73_COURSE_TAKE_ORDER_MAP.md`](../revisions/C73_COURSE_TAKE_ORDER_MAP.md).

> **🎯 Stage 3 deliverable (CORRECTION 8):** ADR set + C4 diagram + **architecture-defense rehearsal** — present and defend the design against a reviewer, mirroring the FDE panel format.

**Focus thread:** Matrix + Relius ingest → dbt reconciliation + tax-code models (tests, contracts) → marts + semantic layer → NL query / AI-assisted corrections.

> **Cert discipline (v10.0):** the shipped, production-grade project is the primary hiring signal; certs are tiebreakers. Platform certs are a **conditional menu — take exactly ONE**, matched to a concrete apply-list's stack. Keyword-density is a negative signal.
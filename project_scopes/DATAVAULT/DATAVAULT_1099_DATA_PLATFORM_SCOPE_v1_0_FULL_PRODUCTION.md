# 🔐 DATAVAULT / 1099 DATA PLATFORM — Full Production Scope v1.0  (🏁 DE/AE FLAGSHIP)

## From Reconciliation Script to Governed Financial Data Platform
## "Every distribution accounted for, every tax code defensible, every correction trending down"

> **Companion:** `DATAVAULT_1099_DATA_PLATFORM_SCOPE_v2_1_STAGE1.md` — the Stage-1 build sheet (what you build first, with code and week-by-week tasks). **This document is the end-state architecture** for the full S1 → S3 arc. It is design-level, not code-level.

**Document Version:** 1.0 (new — created under roadmap v10.0. Absorbs the retired standalone "DataVault Analyst" as the **Stage-3 Applied-AI layer**.)
**Status:** 📋 DRAFT — v10.0-aligned. S2–S3 layers build progressively; nothing here is speculative beyond the earned-overlay rule.
**Last aligned:** v10.0 (2026 Market Realignment).
**Last Updated:** August 10, 2026 (CORRECTION 26 propagation). · 🆕 December 9, 2026 (roadmap v10.0 **CORRECTION 70** — §9.1 trigger (c) recorded as fired; new §9.2 Snowflake second target & cost guardrails; local-model routing annotated (C68); harness sentence annotated (C69); additive, same version) · 🆕 December 13, 2026 (roadmap v10.0 **CORRECTION 73** — course take-order re-synced and grouped by stage (every roadmap course this project uses, easy → advanced inside each stage, C50/C66 fixes); new §5.3 BI layer and its stack/skills rows (C71); target-role and ship-then-search gate note (C72); additive except the re-synced course table, same version)

---

## 🎯 v10.0 ROADMAP ALIGNMENT & STAGE-EVOLUTION ARC — AUTHORITATIVE

> **This block governs.** Where anything below it conflicts, **this block wins.**

**Aligned to:** Career Roadmap **v10.0 (2026 Market Realignment)**.

**Governing model:** **3 stages, not 5.** The retired 14-month "ML Engineer" stage is now an **embedded ML-literacy module inside Stage 3** (earned-overlay — ships only if it beats the baseline). The destination title is **Applied AI Engineer → Forward Deployed Engineer (FDE)**; the retired "Senior LLM Engineer" title is dropped. **This project is ONE system that evolves across stages — never rebuilt per stage.**

**Portfolio role:** 🏁 **Flagship (lead)** — the **Data Engineering / Analytics Engineering flagship**; retains scheduling priority (it feeds the first external move at Months 12–14). In v10.0, **flagship vs supporting = size & emphasis, not a quality tier — every project is production-grade.**

🆕 **Target roles & search gate (roadmap v10.0 CORRECTION 72).** Public titles read **Analytics Engineer · Data Engineer · AI Engineer** — AE first, DE in parallel, AI Engineer as a third lane. The broad job search opens at a **ship-then-search gate: DataVault S2 + PolicyPulse S1 + PostCheck S1**, so this project is one of its three ships (its S2 hardening). Cold applications pause until then; referral-led conversations continue. A dated apply window or month estimate elsewhere in this document is read under the gate — a planning estimate, not a search date. Text kept as recorded.

**Stage-evolution arc:**

| Stage | Theme | This project's layer |
|---|---|---|
| **S1** | Foundation (GenAI-first core) | Reconciliation core — Matrix + Relius ingest → canonical model → reconcile → **1099-R Box-7 derivation & validation** → corrections analytics + narrow evaluated GenAI explanation layer. |
| **S2** | DE/AE hardening | **Governed data platform** — medallion bronze/silver/gold, dbt models with tests, data contracts, idempotent Airflow orchestration, warehouse, **semantic/metrics layer**, ECS/Terraform, monitoring + postmortem. |
| **S3** | Applied AI (RAG/agentic + eval) | **The DataVault *Analyst*** — natural-language querying + AI-assisted correction proposals over the marts (text-to-SQL / RAG, PII-safe, structured outputs, **HITL on every write**) + three-layer eval + Arize Phoenix. |

- **Every project's S2 adds:** ingestion → **dbt-tested models (CI-gated)** → **data contracts** (Great Expectations) → warehouse/lakehouse → **Airflow** (idempotent runs) → Docker/**ECS** → monitoring + written **postmortem** → **semantic/metrics layer**.
- 🆕 **Data placement & warehouse (roadmap v10.0 CORRECTION 70).** The *warehouse/lakehouse* step above is **named per project, not assumed**: only **DataVault** runs a cloud warehouse — **Snowflake**, as a second dbt target for its S2 gold marts beside DuckDB; every other project stays on local **DuckDB / Postgres**, and its ADR says why. Three data classes decide where data lives: **synthetic** → public repo + CI · **licensed / private** (vendor terms forbid redistribution, or the owner's own personal data) → private local store — gitignored or a private repo — never committed or displayed raw · **regulated real** (participant data) → never leaves the employer's environment and never lands in a personal account or warehouse. For LLM routing, licensed and personal data run as `data_class="real"` (CORRECTION 68: Claude API or Azure OpenAI only). **This project:** the public repo is the synthetic reconstruction; real participant data never leaves Daybright. **Warehouse: one dbt project, two targets** — DuckDB for dev and PR CI, **Snowflake for the S2 gold marts** (Full-Production §9.1 trigger (c) recorded as fired; guardrails and cost in Full-Production §9.2).
- 🆕 **BI layer (roadmap v10.0 CORRECTION 71).** The S2 platform adds **one public Tableau dashboard** on the synthetic gold marts, declared as a **dbt exposure** — business logic stays in dbt, Tableau only displays it. Production patterns and guardrails: §5.3.
- **Every project's S3 adds:** RAG/agentic layer + **three-layer eval** (per-query metrics · trajectory tracing · drift vs frozen golden set) + **observability (Arize Phoenix, OTel-native, free)** + MCP + **HITL** on irreversible actions.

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

**Fold-in note:** the former standalone *DataVault Analyst* (PandasAI "chat with your data") is the **S3 layer of this platform**, not a separate project. **Public repo = synthetic-data reconstruction**; the deployed Daybright system (real 450+ bad-tax-code catch, ~$15K/yr, ~95% manual-time reduction) is the résumé line and stays private.

---

## 1. Executive Summary

The end state is a **governed financial data platform** that a reviewer can audit end to end: two disagreeing systems of record land in an immutable raw layer, get conformed into a trustworthy canonical layer, and surface as reconciliation and tax-integrity marts with **governed metric definitions** — orchestrated idempotently, contract-tested in CI, deployed on containers, monitored, and finally queryable in natural language by an AI layer that **cannot act without a human**.

**The one-sentence claim:** *"I built the platform that makes year-end 1099-R filing defensible — and then put an evaluated AI layer on top of it that proposes corrections without ever taking the decision away from a human."*

### What the End State Proves

| Capability | Evidence a reviewer can check |
|---|---|
| **System design under constraint** | Medallion layering with explicit ownership boundaries; raw layer is append-only and replayable |
| **Trade-off awareness** | Documented choices: DuckDB→Snowflake trigger, batch vs. streaming, tolerance thresholds, when the graph/ML overlay is *rejected* |
| **Failure handling** | Quarantine-not-drop; balance assertions; contract violations block the run; written postmortem on a real incident |
| **Clarity of communication** | Mermaid architecture, README business headline, metric definitions in a semantic layer instead of buried in SQL |
| **Regulated-domain judgment** | Tax-year-pinned Box-7 rules with IRS provenance; PII hashed at the ingestion boundary, not guarded at the output |

---

## 2. Vision: From Reconciliation Script to Governed Platform

| | **Stage 1 (build sheet)** | **End state (this document)** |
|---|---|---|
| **Storage** | Parquet files | **Medallion bronze/silver/gold** on object storage + warehouse |
| **Transformation** | Python functions | **dbt models with tests + lineage**, layer-scoped references |
| **Quality** | pytest assertions | **Data contracts** at every layer boundary, CI-blocking |
| **Scheduling** | Run it manually | **Airflow, idempotent, backfillable**, replay from bronze |
| **Definitions** | Metrics in code | **Semantic/metrics layer** — one governed definition of "correction" |
| **Deployment** | Local Docker | **ECS/Fargate via Terraform**, monitored |
| **AI** | Exception explanations | **NL querying + AI-proposed corrections, HITL-gated, three-layer eval** |

---

## 3. Why This Architecture (grounded, not fashionable)

The medallion pattern is the default organization for lakehouse implementations across Databricks, Microsoft Fabric, and Azure. Two properties make it the right call *here* specifically — and both are about the reconciliation problem, not about following a trend:

1. **Bronze is an audit trail.** Raw data is configured append-only with no in-place updates, because overwriting removes the ability to reprocess history when a transformation bug surfaces months later. For a system whose output is an **IRS filing**, replayability is not a nicety — if a Box-7 rule is found wrong in March, every prior run must be reproducible from raw.
2. **The layers are an ownership contract, not a folder convention.** The failure mode is treating medallion as a storage convention when it is actually a shared agreement about who is responsible for data quality at each stage — engineers own bronze→silver (ingestion, dedup, schema enforcement), analytics engineers own silver→gold (aggregations, dimensional models). Most medallion failures happen before a single pipeline runs, from skipping layer-boundary design.

**The honest trade-off:** this platform is **operational-scale, not big-data-scale**. Delta/Iceberg table formats buy ACID, time travel, and schema evolution; plain Parquet works for read-heavy archives but lacks the transaction log needed for reliable incremental loads. At this volume, DuckDB + Parquet is genuinely sufficient — and **saying so, with the migration trigger written down, is a stronger engineering signal than over-building**.

---

## 4. Platform Architecture

```mermaid
flowchart TB
    subgraph SRC[Sources]
      M[Matrix export<br/>money movement]
      R[Relius export<br/>plan/participant context]
    end

    subgraph ING[Ingestion — PII boundary]
      V[Schema validation<br/>contract check]
      H[🔒 Hash SSN · DOB→age · drop names]
    end

    subgraph BRONZE[🥉 Bronze — raw, append-only]
      B1[(matrix_raw)]
      B2[(relius_raw)]
    end

    subgraph SILVER[🥈 Silver — conformed]
      S1[(canonical_transaction)]
      S2[(reconciliation_result)]
      S3[(box7_derivation)]
    end

    subgraph GOLD[🥇 Gold — business marts]
      G1[(fct_reconciliation)]
      G2[(fct_tax_code_integrity)]
      G3[(fct_corrections_by_type)]
      G4[(dim_plan · dim_product)]
    end

    SEM[📐 Semantic layer<br/>governed metric definitions]
    AI[🤖 S3 Analyst<br/>NL query + correction proposals]
    HITL{👤 Human approval}
    DASH[📊 Dashboard]

    M --> V --> H --> B1
    R --> V --> H --> B2
    B1 --> S1
    B2 --> S1
    S1 --> S2 --> S3
    S3 --> G1 & G2 & G3
    G4 --> G1
    G1 & G2 & G3 --> SEM
    SEM --> DASH
    SEM --> AI
    AI --> HITL
    HITL -->|approved| G3
    HITL -->|rejected| AI
```

### 4.1 Layer Responsibilities & Ownership

| Layer | Contents | Owner lens | Guarantee to the next layer |
|---|---|---|---|
| **Bronze** | Matrix + Relius exports exactly as received, plus provenance columns (`_source_file`, `_ingested_at`, `_batch_id`). **Append-only. No transformations.** | Data Engineer | "Nothing was lost or altered; you can replay any historical run." |
| **Silver** | Canonical transaction model, deduped, typed, conformed. Reconciliation results. Box-7 derivations. | Data Engineer | "One clean, non-duplicated version of each transaction, keyed deterministically." |
| **Gold** | Reconciliation facts, tax-integrity facts, corrections-by-type facts, conformed plan/product dimensions. | Analytics Engineer | "Business-ready, definition-stable, safe to put in front of an ops lead or an auditor." |

> **Boundary rule (enforced in dbt):** models reference only their own layer or the one below. Bronze reads sources; silver reads bronze; gold reads silver. Violations fail CI.

> **PII exception to the append-only rule:** bronze holds hashed SSN only — hashing happens **before** the bronze write, at the ingestion boundary. This deliberately trades a small amount of replay fidelity (you cannot re-derive a raw SSN) for the guarantee that **no downstream layer can leak what it never received**. That trade is correct for this domain and is documented as such.

---

## 5. dbt Project Design

```
models/
├── bronze/          # source definitions + light standardization
│   ├── _sources.yml            # freshness + schema contracts on raw
│   ├── br_matrix_transactions.sql
│   └── br_relius_distributions.sql
├── silver/
│   ├── _silver__models.yml     # contracts, tests, docs
│   ├── sv_canonical_transaction.sql    # union + normalize both sources
│   ├── sv_reconciliation.sql           # matched | mismatch | missing | orphan
│   └── sv_box7_derivation.sql          # rules-engine output, tax-year pinned
├── gold/
│   ├── _gold__models.yml
│   ├── dim_plan.sql
│   ├── dim_product.sql
│   ├── fct_reconciliation.sql
│   ├── fct_tax_code_integrity.sql
│   └── fct_corrections_by_type.sql
└── metrics/
    └── metrics.yml             # semantic layer: the governed definitions
```

### 5.1 The Tests That Matter (blocking, not decorative)

| Test | Layer | Why it exists |
|---|---|---|
| `dbt_utils.expression_is_true`: `matched + quarantined = total_ingested` | silver | **The balance assertion.** Nothing silently dropped — the single most important test in the project |
| `unique` + `not_null` on `transaction_key` | silver | Deterministic keying holds; dedup worked |
| `relationships`: every fact → `dim_plan` | gold | No orphan facts in the marts |
| `accepted_values` on `derived_box7` | silver | Rules engine can only emit codes from the pinned tax-year set |
| `not_null` on `break_reason` where `recon_status != 'matched'` | silver | Every quarantined row has a documented cause |
| Freshness on `_sources.yml` | bronze | Stale export detected **before** it silently under-reports |

### 5.2 Semantic / Metrics Layer (the AE story)

The point of the metrics layer is that **"correction rate" means exactly one thing** across the dashboard, the AI layer, and any ad-hoc question — and that the definition is version-controlled and reviewable rather than re-derived in each query.

| Metric | Definition (governed) |
|---|---|
| `match_rate` | `matched / total_ingested`, by period |
| `break_rate_by_type` | `quarantined / total_ingested`, sliced by `break_reason` |
| `box7_disagreement_rate` | `count(derived_box7 != reported_box7) / count(box7_evaluated)` |
| `corrections_by_type` | corrections grouped by transaction type × week/month — **the metric the real system exists to produce** |
| `unresolved_exceptions` | open breaks with no disposition, aged against the filing deadline |

### 5.3 BI Layer — one public Tableau dashboard (🆕 roadmap v10.0 CORRECTION 71)

The metrics layer above is what makes a BI tool safe to add: **every KPI on the dashboard is a tested column in a gold model**, so the dashboard cannot disagree with the warehouse. **Tableau** is the BI tool of record; Streamlit keeps its own job (the Python app layer). Built in **S2 hardening**; it does not gate S2.

| Piece | What ships | Why |
|---|---|---|
| Reporting model | One model at the dashboard's grain (e.g. `rpt_reconciliation_dashboard`) with an **enforced model contract** and grain tests | The extract's schema cannot drift silently |
| dbt exposure | `type: dashboard`, the Tableau Public `url`, `depends_on` the reporting model, an `owner` | The dashboard appears in dbt-docs lineage; `dbt build --select +exposure:reconciliation_dashboard` rebuilds and tests everything it reads |
| Extract script | A `uv run` script: `COPY (…) TO '…csv' (HEADER)` from DuckDB → columns checked against the contract and a non-zero row count → `data_as_of` stamped → written to a gitignored `exports/`. CI runs it as a smoke step, never as a publish | Desktop Public Edition reads files, not databases — the extract is the boundary |
| Publish runbook | `docs/runbooks/publish_dashboard.md`: rebuild → export → refresh → Save to Tableau Public → update the exposure `url` and the README GIF | Publishing is a manual Desktop step; the runbook makes it repeatable |
| On the dashboard | "Data as of" stamp · "Synthetic data" banner · at most five KPI tiles · one question per view · colour-blind-safe palette | Honest and readable in a 40-second review |
| README spec | Audience · the questions it answers · KPI → column map · grain · filters | Reviewable without opening Tableau |

**Logic stays in dbt.** Tableau calculated fields are limited to display (labels, formatting, colour rules); every KPI maps to a §5.2 metric.

**Suggested views** (the marts that exist set the final list): reconciliation match rate · exceptions by bucket · Box-7 distribution-code mix · exceptions by plan type · monthly trend · open-exception aging.

**Guardrails.** Tableau Public is public by design — a hidden viz stays reachable by its URL, and deleting is the only takedown — so **only the synthetic gold marts are ever published** (CORRECTION 70 data classes). Desktop **Public** Edition publishes but reads files only; Desktop **Free** Edition connects to databases but cannot publish. An optional **private rehearsal** connects the Free Edition live to the Snowflake gold marts (§9.2: key-pair auth, the read-only `REPORTER` role) — screenshots only, never published.

**Course:** Google Business Intelligence PC, after the dbt Certified Developer Path (take-order table below). **Fallback:** one Tableau BI Analyst PC course (4, 5 or 8), only if course 3 leaves a gap. **Power BI stays awareness** — if half of a 10-posting sample of target AE postings names Power BI and not Tableau, the same dashboard is rebuilt in Power BI Desktop on the same reporting model and exposure.

**ADR owed:** Tableau over Power BI; reporting model + exposure + file extract over a live database connection for the public dashboard.

---

## 6. Orchestration (Airflow)

| Property | Design |
|---|---|
| **Cadence** | Weekly reconciliation; monthly corrections roll-up; ad-hoc backfill on demand |
| **Idempotency** | Every task keyed by `logical_date` + `batch_id`; re-running a date produces identical output — **no double-counting** |
| **Replay** | Any historical run reproducible from bronze (this is why bronze is append-only) |
| **Failure policy** | Contract violation or balance-assertion failure → **fail the DAG, alert, do not publish to gold**. A wrong number that reaches an ops lead is worse than a late one |
| **Dependency shape** | ingest → contracts → dbt silver → balance assert → dbt gold → freshness check → publish |
| **Backfill discipline** | Bounded concurrency; backfills never race the scheduled run |

---

## 7. Data Contracts (Great Expectations)

Validation checks at each layer boundary — Great Expectations at bronze-in and silver-out.

| Boundary | Expectations |
|---|---|
| **Bronze in** | Expected columns present; dtypes correct; row count within a sane band vs. trailing weeks; no unexpected nulls in join keys; **schema drift fails loudly** |
| **Silver out** | `transaction_key` unique; amounts non-negative; `distribution_date` within the tax year; `participant_age_at_distribution` plausible (0–120); `derived_box7` ∈ pinned set |
| **Gold out** | Referential integrity to dims; no nulls in metric inputs; period totals tie to silver |

> **Contract violations block the run.** They do not warn. For an IRS-filing input, "publish anyway and flag it" is the wrong default.

---

## 8. The Stage-3 Applied-AI Layer (the DataVault *Analyst*)

This is where the retired standalone project lives now — as a layer on top of governed marts, **not** a chat wrapper over a raw DataFrame. That distinction is the entire point: the AI answers from **modeled, tested, definition-stable data**.

### 8.1 Capabilities

| Capability | Design |
|---|---|
| **Natural-language querying** | Text-to-SQL **against the semantic layer**, not raw tables — so "correction rate" resolves to the governed definition |
| **Retrieval grounding** | RAG over metric definitions, break-reason taxonomy, and tax-year rule provenance — the model retrieves *what the terms mean* before answering |
| **AI-assisted correction proposals** | For a flagged Box-7 disagreement: propose the corrected code **with the rule citation and the evidence** that supports it |
| **Structured outputs** | Frozen Pydantic schemas; no free-text blobs |
| **PII safety** | The marts contain no raw PII (hashed at ingestion). The AI layer physically cannot surface an SSN |
| **Provider routing** | Local Ollama for any sensitive run; cloud APIs for public/synthetic work only 🆕 *(superseded — roadmap v10.0 CORRECTION 68 · ADR-0012, propagated by C70: real data → Claude API or Azure OpenAI only, failing closed; Gemini, OpenRouter and local models → synthetic or public data only. Text kept as recorded.)* |

### 8.2 The HITL Boundary (non-negotiable)

```
AI proposes  →  human reviews (evidence + rule citation shown)  →  human approves/rejects  →  write
```

- The AI **never writes a correction**. It drafts one.
- Every proposal renders **the derived code, the reported code, the rule that fired, and the participant-age/reason inputs** — enough for a human to disagree.
- Rejections are captured as **eval signal**, not discarded.
- **Rationale:** a wrong 1099-R correction is a regulatory event affecting a real person's taxes. This is an irreversible-consequence path in the human sense even though the database write is technically reversible.

### 8.3 Three-Layer Eval + Observability

| Layer | Implementation | Gate |
|---|---|---|
| **Per-query metrics** | RAGAS / DeepEval — faithfulness, answer relevancy, context precision | **faithfulness ≥ 0.9** (financial answers), answer-relevancy ≥ 0.85 |
| **Trajectory tracing** | **Arize Phoenix** (OTel-native, open-source, free) — full call trace, retrieved context, tool calls | Every trace inspectable; no black-box answers |
| **Drift vs. frozen golden set** | Frozen Q&A set built at S1; re-run on every model/prompt change | Regression blocks merge |

Plus a **correction-proposal accuracy** metric: of proposals a human approved, what share exactly matched the expert-labeled correct code? This is the number that decides whether the layer ships at all.

> **Earned-overlay applies.** If the AI layer's proposals are not measurably better than the deterministic rules engine alone, **it does not ship**. The rules engine is the baseline it must beat.

---

## 9. Infrastructure & DevOps

| Concern | Choice | Rationale |
|---|---|---|
| **Compute** | Docker → **ECS/Fargate** | No servers to patch; matches the roadmap's committed AWS DEA-C01 surface |
| **IaC** | **Terraform** | Reviewable, reproducible; "it works on my laptop" is not evidence |
| **Storage** | S3 (bronze/silver Parquet) + **DuckDB → Snowflake** (gold) | Start cheap; migration trigger documented below |
| **Secrets** | AWS Secrets Manager; **never** in env files committed anywhere | |
| **CI** | GitHub Actions — ruff, mypy, pytest, **dbt build + tests**, GE contracts, eval gate | Every gate that matters runs on every PR |
| **Monitoring** | Structured logs → CloudWatch; DAG SLA alerts; freshness alerts; **cost tracking** | |

### 9.1 The Snowflake Migration Trigger (written down in advance)

Move gold to Snowflake when **any** of: (a) concurrent readers exceed what DuckDB serves comfortably, (b) the semantic layer needs to serve BI tools directly, (c) a target employer's stack makes it the demonstration that matters. **Until one fires, DuckDB is the correct answer and the trade-off is documented** — Snowflake pairs canonically with dbt and is the AE-primary "one warehouse deep" choice when it's time.

> 🆕 **Trigger (c) recorded as fired — December 9, 2026 (roadmap v10.0 CORRECTION 70).** Snowflake is the most-named warehouse in 2026 data-engineering postings (one May 2026 analysis of 6,877 postings: 31%; a November 2026 count over 36,543 tool-naming postings: about 10%, level with Databricks — directional, the methods differ) and the roadmap's AE-primary "one warehouse deep". Triggers (a) and (b) have **not** fired, so DuckDB stays the dev and CI engine and Snowflake is added as a **second target, not a migration**. §9.2 records how.

### 9.2 🆕 Snowflake second target & cost guardrails *(roadmap v10.0 CORRECTION 70)*

**Ruling.** One dbt project, two targets. `dev` (the default) is DuckDB: local work and every PR's CI, on synthetic data, at $0. `snowflake` is a private Snowflake account holding the **gold marts**; its job runs on merge to `main`, on a weekly schedule and by `workflow_dispatch`, never on every PR. Same models, same tests: a model that builds on one engine only is a finding.

| Control | Setting | Why |
|---|---|---|
| Warehouse | One **X-Small standard** warehouse; never an Interactive warehouse | X-Small uses 1 credit an hour, billed per second with a 60-second minimum per resume; Interactive warehouses bill a 60-minute minimum |
| Idle cost | `AUTO_SUSPEND = 60`, `AUTO_RESUME = TRUE`, `INITIALLY_SUSPENDED = TRUE` | Idle time, not query count, is the real cost risk |
| Runaway queries | `STATEMENT_TIMEOUT_IN_SECONDS = 600` on the warehouse | A bad join fails in ten minutes instead of running all night |
| Hard cap | Account resource monitor: `CREDIT_QUOTA = 10`, monthly, notify at 50 % and 80 %, `SUSPEND_IMMEDIATE` at 100 % | Warehouse spend cannot pass ~10 credits a month |
| Serverless / AI | An account **budget** as well; no Snowpipe, tasks or Cortex functions | Resource monitors cover warehouses only |
| CI scope | Slim CI: `dbt build --select state:modified+ --defer` against the last `main` manifest | Only changed models run |
| Access | Key-pair auth for the CI service user; a `TRANSFORMER` role owns the `DATAVAULT` database; `REPORTER` reads the marts only; grants as dbt `grants:` config | Least privilege — and the roadmap's dbt *Grants* lesson lands here |
| Secrets | GitHub Actions secrets → `env_var()` in `profiles.yml`; never committed | `SecretStr` discipline, unchanged |
| Data | Synthetic only — real participant data never leaves Daybright | ERISA constraint, unchanged |

The guardrails live as code in `infra/snowflake/guardrails.sql`, applied once by a human with `ACCOUNTADMIN`:

```sql
CREATE WAREHOUSE IF NOT EXISTS DATAVAULT_WH
  WAREHOUSE_SIZE = 'XSMALL' AUTO_SUSPEND = 60 AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE STATEMENT_TIMEOUT_IN_SECONDS = 600;

CREATE OR REPLACE RESOURCE MONITOR PORTFOLIO_CAP
  WITH CREDIT_QUOTA = 10 FREQUENCY = MONTHLY START_TIMESTAMP = IMMEDIATELY
  TRIGGERS ON 50 PERCENT DO NOTIFY
           ON 80 PERCENT DO NOTIFY
           ON 100 PERCENT DO SUSPEND_IMMEDIATE;

ALTER ACCOUNT SET RESOURCE_MONITOR = PORTFOLIO_CAP;
```

**Edition.** Standard ($2.00 per credit on demand, AWS US East, December 2026) unless the masking-policy demonstration is wanted — dynamic data masking needs Enterprise ($3.00). Decided at account creation and recorded in the ADR.

**Cost — an estimate, not a measurement.** ~20 Snowflake CI runs × ~2 min plus ~8 dev sessions × ~30 min active ≈ 4.7 credits ≈ **$9–14 a month**; storage at $23 per TB-month is cents at this size; the hard ceiling is 10 credits (≈ $20 Standard, ≈ $30 Enterprise). The README **② Cost** section reports the measured cost per run and per month with its mechanism (X-Small, 60-second suspend, slim CI) — never a number without one.

**Account timing.** The 30-day, $400 trial that ran the dbt Fundamentals labs has ended. The next fresh trial is timed with the Snowflake Data Engineering PC labs (roadmap Stage 2 row 16.5) and this target's first build; the account then converts to pay-as-you-go behind the cap above. Everything is code (dbt models, `guardrails.sql`), so nothing is lost between accounts.

**ADR owed:** `docs/adr/00NN-snowflake-second-target-and-cost-guardrails.md`. **Rejected alternatives:** DuckDB only (no warehouse evidence for the Analytics Engineer door) · Snowflake for everything, as a migration (no speed gain at operational scale; every PR metered) · MotherDuck (a generous free tier, but absent from the 2026 posting analyses above — a third engine for no hiring signal) · BigQuery sandbox ($0, but tables expire after 60 days; kept as awareness, roadmap Stage 2 row 16).

**Falsifiers.** (1) The Snowflake job reaches the 10-credit cap two months running → cut its cadence; never raise the cap. (2) The Q1 2027 apply list 🆕 *(C72: read as the apply list at the ship-then-search gate)* skews to BigQuery or Databricks shops → swap the second target (dbt adapters port), not the first. (3) Trigger (a) or (b) fires → revisit moving gold to Snowflake under §9.1.

---

## 10. Security, Compliance & Governance

| Control | Implementation |
|---|---|
| **PII minimization** | SSN hashed at ingestion boundary; names dropped; DOB → age then dropped. Downstream layers never receive raw PII |
| **Public-repo safety** | 100% Faker-generated synthetic data; generator tuned to exercise every break type and Box-7 branch |
| **Audit trail** | Bronze append-only + provenance columns; every correction proposal + human decision logged with actor and timestamp |
| **Rule provenance** | Each Box-7 rule cites the IRS instruction it encodes; **rule set version-pinned per tax year** |
| **Lineage** | dbt-generated lineage — any gold number traceable to the raw rows that produced it |
| **Access** | Least-privilege IAM; marts readable, raw restricted |

> ⚠️ **Tax-rule staleness is the top compliance risk.** Box-7 rules change between tax years. The mitigation is structural: rules live in `config/box7_rules_{tax_year}.yaml`, the tax year is an explicit pipeline parameter, and **an unpinned or unknown tax year fails the run** rather than defaulting to last year's rules.

---

## 11. Tech Stack: Production

| Layer | Technology |
|---|---|
| Language | Python 3.14+, SQL |
| Ingestion | **Polars** (default engine from S2 — ingestion, schema enforcement, bulk normalization) · pandas *(boundary-scoped: `openpyxl` template writes + plotting hand-off)* · openpyxl · Pydantic v2 (frozen contracts). Business logic lives in **dbt**, not in either engine — CORRECTION 35 |
| Storage | S3 + Parquet (bronze/silver), DuckDB → Snowflake (gold) 🆕 *(C70: Snowflake active as a second target in S2 — §9.2)* |
| Transformation | **dbt** (models, tests, docs, lineage) |
| Contracts | **Great Expectations** |
| Orchestration | **Apache Airflow** (idempotent, backfillable) |
| Semantic layer | dbt metrics |
| Infra | **Docker → ECS/Fargate**, **Terraform**, GitHub Actions |
| Dashboard | Streamlit + Plotly · 🆕 **Tableau Public** — one dashboard on the synthetic gold marts, a dbt exposure *(C71 — §5.3)* |
| AI (S3) | Provider-agnostic LLM SDK (local **Ollama** for sensitive; cloud for synthetic), text-to-SQL over the semantic layer, RAG over definitions 🆕 *(superseded — roadmap v10.0 CORRECTION 68 · ADR-0012, propagated by C70: real data → Claude API or Azure OpenAI only, failing closed; Gemini, OpenRouter and local models → synthetic or public data only. Text kept as recorded.)* |
| Structured outputs | Pydantic v2 (frozen schemas) |
| Eval | RAGAS, DeepEval — CI-blocking |
| Observability | **Arize Phoenix** (OTel-native, free), CloudWatch, token/cost/latency tracking |

---

## 12. Project Structure (end state)

```
datavault-1099-platform/
├── src/
│   ├── ingest/        # matrix.py, relius.py, pii.py, contracts.py
│   ├── models/        # transaction.py (frozen canonical contract)
│   ├── recon/         # keys.py, match.py, classify.py, quarantine.py
│   ├── tax/           # box7.py, validate.py
│   ├── analytics/     # corrections.py
│   └── ai/            # provider.py, explain.py (S1), analyst.py (S3),
│                      # schemas.py, guardrails.py, telemetry.py
├── dbt/               # models/{bronze,silver,gold}, metrics/, tests/
├── airflow/dags/      # reconciliation_weekly.py, corrections_monthly.py
├── great_expectations/
├── terraform/         # ecs, s3, iam, secrets
├── config/            # box7_rules_2025.yaml, box7_rules_2026.yaml, tolerances.yaml
├── scripts/           # generate_synthetic_data.py
├── tests/             # unit, contracts, eval, fixtures/ (golden set)
├── docs/              # architecture.md (Mermaid), postmortem.md, what-i-learned.md
│   ├── architecture.dsl   # Structurizr DSL — single C4 model source; exported to Mermaid via structurizr-cli
│   └── adr/               # numbered, immutable ADRs (context → decision → consequences)
├── .opencode/         # OpenCode side of the dual harness — agents/ (docs-fix, docs-sync, eval-guardian,
├── .claude/                      # Claude Code side — generated from the same shared prompt layer
├── hooks/guard.py                # PreToolUse — blocks git commit/push; commits stay human
│                      # learn, pattern-scout, security-auditor), commands/ (commit-msg, draft-issue,
│                      # eval, labels, pr-prep, readme, review, task-brief, test),
│                      # .gitignore · package.json · package-lock.json
├── AGENTS.md          # standing instructions; combined with opencode.jsonc instructions[]
├── opencode.jsonc     # harness config — model routing, permissions, instructions[]
├── Dockerfile
├── .pre-commit-config.yaml
├── pyproject.toml
└── uv.lock            # committed lockfile — deterministic installs; `uv sync --frozen` in CI/Docker
```

---

## 13. Success Metrics

| Stage | Metric | Target |
|---|---|---|
| **S1** | Balance assertion | `matched + quarantined == total_ingested`, always |
| **S1** | Box-7 branch coverage | 100% of branches tested, **both sides of 59½** |
| **S1** | Silent drops | **Zero** |
| **S2** | dbt test pass rate in CI | 100% — failures block merge |
| **S2** | Contract violations reaching gold | **Zero** |
| **S2** | Pipeline idempotency | Re-run of any `logical_date` → byte-identical gold |
| **S2** | Replay | Any historical run reproducible from bronze |
| **S2** | Postmortem | ≥1 written, on a real failure, with the fix |
| **S3** | Faithfulness (financial answers) | **≥ 0.9** |
| **S3** | Answer relevancy | ≥ 0.85 |
| **S3** | Correction-proposal accuracy vs. expert labels | Must **beat the rules-engine baseline** or the layer does not ship |
| **S3** | Autonomous writes | **Zero** — 100% HITL-gated |
| **S3** | PII in generated output | **Zero** (structurally impossible + guardrail-tested) |

---

## 14. Risk Mitigation

| Risk | Severity | Mitigation |
|---|---|---|
| **Tax rules go stale between years** | 🔴 High | Rule set pinned per tax year with IRS provenance; unknown tax year **fails the run** |
| **Silent data loss in reconciliation** | 🔴 High | Balance assertion as a blocking dbt test; quarantine-not-drop |
| **PII leakage** | 🔴 High | Hash at ingestion boundary — downstream cannot leak what it never received; plus output guardrails as defense in depth |
| **AI proposes a wrong correction** | 🔴 High | **HITL on every write**; evidence + rule citation shown; earned-overlay (must beat the rules baseline) |
| **Schema drift from source exports** | 🟡 Med | Contracts at bronze-in fail loudly; freshness checks catch stale exports |
| **Over-engineering for scale that isn't there** | 🟡 Med | Documented migration triggers; DuckDB until a trigger fires — and the reasoning is the signal |
| **Real data leaking into the public repo** | 🔴 High | Synthetic-only generator; CI check rejects any file matching PII patterns; real system stays private |
| **Scope creep from the Analyst layer** | 🟡 Med | S3 is explicitly gated behind S2 completion; S1 ships without it |

---

## 15. Development Phases

| Phase | Stage | Deliverable | Exit criteria |
|---|---|---|---|
| **1** | S1 | Reconciliation core + Box-7 engine + corrections analytics + narrow GenAI explanations | Balance assertion green; Box-7 branches tested; eval gate passed or layer disabled |
| **2** | S2 | Medallion + dbt + contracts + Airflow + warehouse + semantic layer + ECS/Terraform | Contracts enforced in CI; idempotent re-runs; replay from bronze; postmortem written |
| **3** | S3 | Analyst layer — NL query + correction proposals, HITL-gated, three-layer eval + Phoenix | Faithfulness ≥ 0.9; proposals beat the rules baseline; zero autonomous writes |

---

## 16. Project Evolution (3 Stages — v10.0)

| Stage | Role (v10.0) | Layer & production deliverables | Exit criteria |
|---|---|---|---|
| **S1** | Foundation (GenAI-first core) | Matrix + Relius ingest → PII boundary → canonical model → reconcile → Box-7 derivation/validation → corrections analytics → narrow evaluated GenAI explanations. Synthetic data only. | Balance assertion green; every Box-7 branch tested incl. 59½; zero silent drops; eval gate green or layer off. |
| **S2** | DE/AE hardening | Medallion bronze/silver/gold; dbt models + blocking tests; Great Expectations contracts; idempotent Airflow; DuckDB→Snowflake; **semantic/metrics layer**; Docker→ECS via Terraform; monitoring + written postmortem. | Contracts block bad runs; re-runs idempotent; replay from bronze works; postmortem published. 🆕 *(C71: + one public Tableau dashboard as a dbt exposure — §5.3)* |
| **S3** | Applied AI (RAG/agentic + eval) | The **Analyst**: text-to-SQL over the semantic layer + RAG over definitions/rule provenance + AI-proposed corrections, **HITL on every write** + three-layer eval + Arize Phoenix + privacy-routed providers. | Faithfulness ≥ 0.9; correction proposals beat the rules-engine baseline; zero autonomous writes; zero PII in output. |

> **Optional beyond-portfolio extensions (earned-overlay gated, not required):** anomaly detection on break patterns (must beat a rules baseline); multi-recordkeeper support beyond Matrix/Relius; a graph layer over plan/participant relationships (**currently rejected** — the problem is tabular, not graph-shaped; GraphRAG belongs to PolicyPulse/AFC).

---

## Skills Required (Roadmap Alignment — v10.0)

*Maps roadmap **v10.0** skills to how **this specific project** uses them. ✅ = built at Stage 1. Skills escalate **within** the project (S1→S3) — the system is never rebuilt.*

| Skill | Stage | How this project uses it |
|-------|-------|--------------------------|
| Python 3.14+, pandas, numpy, openpyxl | S1 ✅ | Matrix + Relius ingestion; normalization to the canonical model |
| **Polars** | ⬆️ S2 | Default dataframe engine — ingestion, schema enforcement, bulk normalization (CORRECTION 35) |
| SQL | S1 ✅ | Reconciliation logic; tax-code derivation queries |
| Pydantic v2 | S1 ✅ | **Frozen canonical transaction contract** — what S2/S3 build on without a rewrite |
| Faker / synthetic-data generation | S1 ✅ | Public-repo reconstruction that **exercises every break type and Box-7 branch** |
| Parquet / DuckDB | S1 ✅ | Processed storage |
| **Regulated business-rule engineering** | **S1 ✅** | **IRS 1099-R Box-7 derivation, tax-year-pinned, IRS-cited — the domain edge** |
| **PII boundary engineering** | **S1 ✅** | **Hash-at-ingestion; downstream cannot leak what it never received** |
| Streamlit + Plotly | S1 ✅ | Reconciliation health, tax integrity, corrections trend, exception queue |
| LLM SDK (provider-agnostic) + Pydantic structured outputs | S1 ✅ | Narrow exception-explanation layer (not conversational) |
| DeepEval | S1 ✅ | Blocking gate on the explanation layer |
| Docker, pytest, ruff, mypy, GitHub Actions | S1 ✅ | Production standard |
| **dbt + tests** | **S2** | **Bronze/silver/gold models; the balance assertion as a blocking test; lineage** |
| **Data contracts (Great Expectations)** | **S2** | **Layer-boundary validation; contract violations fail the run** |
| **Medallion lakehouse design** | **S2** | **Append-only replayable bronze; conformed silver; business-ready gold** |
| **Airflow** | **S2** | **Idempotent, backfillable weekly/monthly runs; replay from bronze** |
| **Warehouse (DuckDB → Snowflake)** | **S2** | **Gold marts; migration trigger documented in advance** 🆕 *(C70: trigger (c) fired — §9.2)* |
| **Semantic / metrics layer** | **S2** | **One governed definition of "correction rate" — the AE story** |
| 🆕 **BI layer — Tableau dashboard as a dbt exposure** | **S2** | **One public dashboard on the synthetic gold marts; every KPI a tested gold column (C71, §5.3)** |
| **Terraform + AWS (S3, ECS/Fargate, Secrets Manager)** | **S2** | **Reproducible, containerized deployment** |
| **Monitoring + written postmortem** | **S2** | **Failure-handling evidence — what broke, what changed** |
| **Text-to-SQL over a semantic layer** | **S3** | **NL querying that resolves to governed definitions, not raw tables** |
| **RAG** | **S3** | **Grounding over metric definitions + break taxonomy + rule provenance** |
| **HITL approval workflow** | **S3** | **AI drafts corrections; a human decides. Zero autonomous writes** |
| **Three-layer eval + Arize Phoenix** | **S3** | **Per-query (faithfulness ≥ 0.9) · trajectory tracing · drift vs frozen golden set** |
| MCP | S3 | Expose reconciliation/query tools to the agent |
| Anomaly detection (ML) | S3 | Break-pattern detection — **earned-overlay only**; must beat the rules baseline |

> **Domain edge:** these are ordinary DE/AE skills applied to a domain most candidates cannot speak to. The differentiator is not the tooling — it is that the output is an **IRS filing**, and the engineering reflects that.

> **Honest gap:** 1099-R domain rules have **no matching roadmap certification**. The tested rules engine with IRS provenance *is* the evidence.

---

## ✅ Approval Checklist

- [ ] End-state architecture matches the v10.0 DE/AE flagship claim
- [ ] Medallion layering + ownership boundaries are explicit
- [ ] Balance assertion is the headline blocking test
- [ ] Tax-year pinning + IRS provenance is structural, not aspirational
- [ ] PII is minimized at the boundary, not guarded at the output
- [ ] S3 Analyst is HITL-gated with zero autonomous writes
- [ ] Earned-overlay applied: AI layer must beat the rules baseline or not ship
- [ ] Migration/over-engineering trade-offs documented rather than hand-waved
- [ ] Stage-1 companion (`v2_1_STAGE1`) remains the build sheet; no duplication of code-level detail here

---

## Production README Standard

> **Cross-Project Standard:** Every project README includes a Mermaid architecture diagram, a **C4 Context diagram (+ Container on lead flagships)**, a **`docs/adr/` ADR set**, a Dockerfile, an evaluation-metrics table, a 15–30s demo GIF, and a "What I Learned" section.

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

---

## 📚 Courses & Certifications — take-order table (v10.0 reference)

*Synced to roadmap **v10.0** (through CORRECTION 72) — 🆕 **re-synced by CORRECTION 73** (13 Dec 2026). **Every course this project uses, grouped by the stage in which the project uses it — take them top to bottom.** Numbering is continuous across the stages. A course the roadmap schedules earlier for another project sits in the stage where this project first uses it, and its Stage cell says so (dbt, for example, is taken in Stage 1 for DataVault and used by most projects in Stage 2). **The Stage 1 build sheet carries the Stage 1 rows only.** Order inside a stage, the roadmap's master order, beginner before intermediate before advanced, except where the roadmap already rules otherwise — a pull-forward, a stated prerequisite, a timing ruling (dbt Fundamentals in plan Weeks 5–6 and the dbt Certified Developer Path from Week 11, CORRECTION 56; AI-901 in plan Weeks 13–14, CORRECTION 58), or an exam placed straight after the course that prepares it. **Level** is the provider's own label where marked (P), otherwise inferred from prerequisites and content; exams and books carry none. Progress lives in the roadmap's done-cells and is not copied here, so this table cannot drift from it. Names match the roadmap's stage tables. 🎖️ = committed certification; ⏸️ = conditional, taken only on a named trigger and **never stacked**; 🔭 = watchlist, 0 hours. **All certifications are self-funded — seven committed ≈ $904** (the Claude exam moved to conditional — CORRECTION 50; was eight ≈ $1,029); ceiling ≈ $1,594 with one Claude exam, ≈ $1,719 with both. The shipped production-grade project is the primary hiring signal — certs are tiebreakers.*

### 🎓 Take-order — the 1099 / DataVault DE-AE flagship

🆕 **Courses per stage (CORRECTION 73):** Stage 1: **18** · Stage 2: **23** · Stage 3: **12** — **53 rows** in all (courses, certifications). The Stage 1 build sheet carries rows 1–18 only.

#### Stage 1 — Internal AI Builder (Months 1–8) · 18 rows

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
| 14 | dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)* | dbt Labs | Free | S2 row 6 · starts plan Week 11 (C56) | Advanced | After Fundamentals — the Analytics-Engineer differentiator. |
| 15 | Improving Accuracy of LLM Applications | DeepLearning.AI | Free | S1 | Intermediate | Eval from scratch for the S1 exception explainer's gate; revisited at depth once the S3 Analyst has a real eval set. |
| 16 | MITx 6.00.1x — CS & Programming with Python | edX · MIT | Free (audit) | S1 | Intermediate | CS foundations; runs in the background, no dependency blocks on it. |
| 17 | 🎖️ **AI-901** Azure AI Fundamentals | Microsoft · Pearson VUE | **$99** ✅ | S1 · Q2, plan Weeks 13–14 (C58) | — | Cheapest committed exam; take once S1 build work is underway. 🆕 *C58: exam in Q2, plan Weeks 13–14.* |
| 18 | ⏸️ **AB-620** AI Agent Builder Associate | Microsoft | ~$165 — **CONDITIONAL** | S1–S2 | — | **Do not take by default.** Single trigger: a deliberate Microsoft-ecosystem specialization. |

#### Stage 2 — Analytics / Data Engineer (Months 9–20) · 23 rows

| # | Course / Certification | Source | Cost | Stage | Level | Why here, in this position |
|---|---|---|---|---|---|---|
| 19 | Data Engineering Foundations Specialization | Coursera · IBM | Coursera Plus | S2 | Beginner | Opens S2 — the DE lifecycle vocabulary the platform is built on. |
| 20 | SQL for Data Science | Coursera · UC Davis | Coursera Plus | S2 | Beginner | Advanced SQL before the reconciliation rules deepen in dbt. |
| 21 | PostgreSQL for Everybody + use-the-index-luke.com | Coursera · U. Michigan + web | Free (audit) | S2 | Intermediate | Warehouse modelling and query plans under the dbt models. |
| 22 | ⚡ Dataframe Engine Boundary — Polars-first pipelines | Polars User Guide (roadmap S2 row 6.5) | Free | S2 | Intermediate | **The course behind the S2 optional engine upgrade.** Take before touching ingestion. |
| 23 | Astronomer Academy — Airflow 101 + DAG Authoring | Astronomer | Free | S2 | Intermediate | Orchestration once there are tested models worth scheduling. |
| 24 | Apache Kafka 101 | Confluent Developer | Free | S2 | Beginner | Streaming literacy for the ingestion story. |
| 25 | Terraform Fundamentals | HashiCorp Developer | Free | S2 | Beginner | Infrastructure as code ahead of the ECS deploy. |
| 26 | ⏸️ **dbt Analytics Engineering** | dbt Labs | ~$200 — **CONDITIONAL** | S2 · conditional (C37) | — | Only if the apply-list names it; the tested dbt project is the real signal. 🆕 *C66: ~$200 stands — no individual voucher route.* |
| 27 | 🎖️ **DP-700** Fabric Data Engineer | Microsoft | **$165** ✅ | S2 | — | After the dbt + Airflow work exists to talk about. |
| 28 | BigQuery for Data Analysts | Google Cloud | Free | S2 | Intermediate | Awareness only — enough to speak to a GCP stack. |
| 29 | Snowflake Data Engineering PC | Coursera · Snowflake | Coursera Plus | S2 | Beginner (P) | The one warehouse taken deep, paired with dbt. 🆕 *C70: take the labs on a fresh 30-day trial timed with the first Snowflake build (§9.2).* |
| 30 | Google Business Intelligence PC | Coursera · Google | Coursera Plus | S2 · after the dbt path (C71) | Advanced (P) | **The BI layer (C71):** one public Tableau dashboard on the synthetic gold marts, declared as a dbt exposure (§5.3). Courses 1–2 fast; course 3 once the gold marts and contracts exist. |
| 31 | ⏸️ Tableau BI Analyst PC — courses 4, 5, 8 only (fallback) | Coursera · Tableau | Coursera Plus — **CONDITIONAL** | S2 | Intermediate | Only if Google course 3 leaves the dashboard short of Tableau depth (filters and actions, LOD expressions, layout) — the one course that covers the gap (C71). |
| 32 | DeepLearning.AI Data Engineering PC (with AWS) | Coursera · DeepLearning.AI + AWS | Coursera Plus | S2 | Intermediate (P) | The AWS DE spine behind the S2 deploy (S3, Glue, ECS); DEA-C01 follows it. |
| 33 | 🎖️ **AWS DEA-C01** Data Engineer Associate | AWS | **$150** ✅ | S2 | — | Straight after the DL.AI Data Engineering coursework; the S3/Glue/Kinesis surface is the deploy target. |
| 34 | Docker & Kubernetes Masterclass | Coursera · Packt | Coursera Plus | S2 | Intermediate | Production deployment for the ECS/Fargate target. |
| 35 | Databricks Academy — Data Engineering with Spark | Databricks | Free | S2 | Intermediate | Spark literacy; lakehouse breadth. |
| 36 | ⏸️ Lakehouse slot — **take exactly ONE**: DP-750 / SnowPro Core / Databricks DE | Microsoft / Snowflake / Databricks | $165–200 — **CONDITIONAL** | S2 | — | Deferred on purpose — the deciding input is the target employer's stack. |
| 37 | Building & Evaluating Advanced RAG | DeepLearning.AI | Free | Roadmap S1 · used here from S2 (prep for the S3 Analyst) | Intermediate | RAG Triad vocabulary for the S3 Analyst's grounding over metric definitions. |
| 38 | Retrieval Augmented Generation (RAG) — Production Ready | DeepLearning.AI | Free | S2 | Intermediate | Production RAG for the S3 Analyst — RAG over metric definitions and rule provenance. |
| 39 | Pre-processing Unstructured Data for LLM Apps | DeepLearning.AI | Free | Roadmap S1 (Build Progression) · used here from S2 | Intermediate | Exception-document parsing. |
| 40 | 🆕 IBM AI-Native Data Engineering PC | Coursera · IBM (CORRECTION 43) | Coursera Plus | S2 | Intermediate | All three gap-filling courses land here: PII-safe corpora, vector schemas + retrieval governance for the S3 analyst layer, reproducible ML-ready datasets. |
| 41 | 🔭 Rust for Data Engineering | Coursera · Pragmatic AI Labs | Coursera Plus — **WATCHLIST** | S2 | — | 🔭 Trigger (1) only: a reconciliation rule that cannot be expressed in native Polars (pyo3-polars plugin). |

#### Stage 3 — Applied AI Engineer → FDE track (Months 21–32) · 12 rows

| # | Course / Certification | Source | Cost | Stage | Level | Why here, in this position |
|---|---|---|---|---|---|---|
| 42 | Agentic AI (Andrew Ng) | DeepLearning.AI | Free | S3 | Intermediate | Opens S3 — agent patterns behind the Analyst's text-to-SQL loop, before any framework. |
| 43 | Claude Code: A Highly Agentic Coding Assistant | DeepLearning.AI · Anthropic Academy (Claude Code in Action) | Free | S3 | Beginner | The planner/reviewer harness this portfolio is built with, used properly — context management, MCP, parallel instances, diff review before merge. |
| 44 | MCP: Build Rich-Context AI Apps — primer | DeepLearning.AI / Anthropic Academy | Free | Roadmap S1 · used here in S3 | Intermediate | Primer before MCP — Advanced; the S3 Analyst exposes its tools through MCP. |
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

---

**Document Status:** 📋 DRAFT — v10.0-aligned Full-Production companion. Stages: S1 (built first) → S2 (DE/AE) → S3 (Applied AI → FDE). One evolving system.
**Last aligned:** v10.0 (2026 Market Realignment).
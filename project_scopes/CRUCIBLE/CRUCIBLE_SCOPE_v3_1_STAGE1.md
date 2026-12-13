# 🔥 CRUCIBLE — Stage 1 Project Scope v3.1 (OFFICIAL)

> **Companion:** `CRUCIBLE_SCOPE_v1_0_FULL_PRODUCTION.md` — the S1→S3 end-state architecture (market-data lakehouse, paper→live agent, HITL + kill-switch safety architecture). **This document is the Stage-1 build sheet: Phase 1 (backtest engine + integrity spine).** Phases 2–3 are retained here as forward context; the Full-Production scope is authoritative for their architecture.

## Strategy-Agnostic Multi-Timeframe Research-to-Execution Platform
## AI-Assisted backtest → paper → live, where strategies earn their way to real capital

**Document Version:** 3.1 (🎯 **STAGE-1 REFOCUS** — repositioned as the Stage-1 build sheet; Phase 1 (backtest engine + integrity spine) is the S1 deliverable. S2 lakehouse and S3 paper→live agent architecture move to the Full-Production companion. Prior v3.0 note follows.) — v3.0 note: (🎯 **v10.0 REALIGNMENT** — restored **lead Flagship**; 3-stage arc (S1 backtest/integrity → S2 market-data lakehouse + signalcore-as-library → S3 paper→live agent w/ HITL + kill-switch). Destination Applied AI Engineer → FDE. "First project" framing retired; intraday-vs-swing identity flagged for roadmap reconciliation. Prior v2.6 note archived below.)
**Last Updated:** August 10, 2026 · 🆕 October 1, 2026 (roadmap v10.0 **CORRECTION 45** propagation — `SAR-on-stop` backlog hypothesis §4.1 + order-intent pointers; additive, same version) · 🆕 follow-up: Rule 201 exclusion sourced from `signalcore.shortsale`; boundary-spec references made explicit (`_v1_5`) · 🆕 October 2, 2026 (AFC review cross-project fixes X-01, X-02 — harness tree nesting; Wikipedia knowledge time) · 🆕 October 13, 2026 (roadmap v10.0 **CORRECTION 63** — free-tier data-source verification: §5 table rows, §5.1–§5.3 notes, new §5.4, deliverables #2/#4/#5, tech stack, skills row; locked decision #9 ($0 Phase 1) unchanged; additive, same version) · 🆕 December 9, 2026 (roadmap v10.0 **CORRECTION 70** — data placement & warehouse ruling; local-model routing annotated as superseded (C68); skills-layer pointer; harness note on the project tree (C67/C69); additive, same version) · 🆕 December 13, 2026 (roadmap v10.0 **CORRECTION 73** — course take-order table re-synced (one master easy → advanced order, every roadmap course this project uses, C50/C66 fixes); §17 archived references annotated; additive except the re-synced course table, same version)
**Status:** ✅ APPROVED
**Author:** Manuel Reyes
**Codename:** **Crucible** — the vessel where raw material is subjected to extreme heat until only what's pure survives. Every strategy must survive the crucible of backtest → paper → live before it touches real money.

---


## 🎯 v10.0 ROADMAP ALIGNMENT & STAGE-EVOLUTION ARC — AUTHORITATIVE

> **This block governs.** Where anything below it conflicts (old stage numbers, retired titles, pre-v10.0 portfolio lists), **this block wins.**

**Aligned to:** Career Roadmap **v10.0 (2026 Market Realignment)**.

**Governing model:** **3 stages, not 5.** The retired 14-month "ML Engineer" stage is now an **embedded ML-literacy module inside Stage 3** (earned-overlay — ships only if it beats the baseline). The destination title is **Applied AI Engineer → Forward Deployed Engineer (FDE)**; the retired "Senior LLM Engineer" title is dropped. **This project is ONE system that evolves across stages — never rebuilt per stage.**

**Portfolio role:** 🏁 **Flagship (lead)** — autonomous **execution-safety** flagship for NY-fintech FDE demand. In v10.0, **flagship vs supporting = size & emphasis, not a quality tier — every project is production-grade.** Lead projects get new tooling first and are updated continuously as skills grow.

**Stage-evolution arc:**

| Stage | Theme | This project's layer |
|---|---|---|
| **S1** | Foundation (GenAI-first core) | Backtest engine + integrity spine — The Wall, sealed OOS vault, overfitting ledger, PIT data, walk-forward CV, engine-parity gate, 3-gate pipeline (swing-first on-ramp). |
| **S2** | DE/AE hardening | Market-data lakehouse — PIT ingestion → medallion layers → feature/universe **dbt models with tests** + contracts + Airflow; **signalcore** as a versioned, tested primitives library (the DE/AE evidence under the trading system). |
| **S3** | Applied AI (RAG/agentic + eval) | Paper → live agent — mandatory **human sign-off + kill-switch**, **"LLM behind the Wall"**, verifier agent before the HITL gate, published agentic evals (Tool Correctness = 1.0, Task Completion > 0.8) + Phoenix trajectory tracing. |

- **Every project's S2 adds:** ingestion → **dbt-tested models (CI-gated)** → **data contracts** (Great Expectations) → warehouse/lakehouse → **Airflow** (idempotent runs) → Docker/**ECS** → monitoring + written **postmortem** → **semantic/metrics layer**.
- 🆕 **Data placement & warehouse (roadmap v10.0 CORRECTION 70).** The *warehouse/lakehouse* step above is **named per project, not assumed**: only **DataVault** runs a cloud warehouse — **Snowflake**, as a second dbt target for its S2 gold marts beside DuckDB; every other project stays on local **DuckDB / Postgres**, and its ADR says why. Three data classes decide where data lives: **synthetic** → public repo + CI · **licensed / private** (vendor terms forbid redistribution, or the owner's own personal data) → private local store — gitignored or a private repo — never committed or displayed raw · **regulated real** (participant data) → never leaves the employer's environment and never lands in a personal account or warehouse. For LLM routing, licensed and personal data run as `data_class="real"` (CORRECTION 68: Claude API or Azure OpenAI only). **This project:** price bars (Tiingo Starter — internal use only; Alpaca), SSGA holdings snapshots (§5.2) and broker paper/live account data are licensed or private → **private local DuckDB + Parquet lakehouse**; the public repo ships code, schema, tests and synthetic fixtures; **no cloud warehouse** — walk-forward and Optuna loops re-read the same bars, so local Parquet is faster and free at this size. No P&L, returns or account figures in any public artifact.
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
> **🆕 Language & AI last-mile standard (roadmap v10.0 CORRECTIONS 22–23, August 2026).** **Python and SQL are confirmed as the correct and sufficient primary languages** for this portfolio. **SQL is the single highest-signal language in DE postings**, and **PySpark is the capturable differentiator — reached through Python, not adopted as a separate language.** **Rust, Go, Java, Scala and standalone JavaScript were each evaluated and declined with recorded falsifiers**; JavaScript specifically as *redundant*, since TypeScript is a superset of it and the Stage-2 TypeScript sprint already covers that ground. **TypeScript is retained for the last mile only** — MCP protocol tooling and the AI application/UI layer. **This project stays Python-primary:** agent cores, retrieval, orchestration, evaluation and any long-horizon planning remain Python. ⚠️ **Falsifier:** revisit only if a target employer posts a JD naming a different primary language for the role being applied to.
>
> ⚠️ **Evidence note — guardrail independently corroborated (August 2026).** The last-mile guardrail no longer rests solely on the sources that recommended the SDK. An independent practitioner review of the **AI SDK 7** release (June 2026) draws the same boundary unprompted: the SDK is strongest as a **TypeScript-first application layer**, and weaker where the core problem is multi-hour orchestration, language-agnostic workflows or deeply stateful agent planning — with the explicit note that teams deploying agents across **Python services, queues and data pipelines** should treat it as *an SDK layer, not an orchestration standard*. That is this portfolio's exact shape. Convergent and independently sourced; recorded as **directional**, per the CORRECTIONS 18–19 evidence standard.
>
> **🆕 AI SDK 7 tool approvals — evaluated, explicitly NOT adopted on the live path (roadmap v10.0 CORRECTIONS 22–23, August 2026).** AI SDK 7 (June 2026) added agent-level **tool approvals**: per-tool `user-approval`, approval functions that can auto-approve / auto-deny / forward to a human, opt-in **HMAC-signed approvals to prevent forged approvals**, revalidation of tool inputs and policies before resuming, and **`WorkflowAgent` durability** so a run survives process restarts and deploys while waiting on a delayed approval. On paper this is a close match for this project's HITL gate. **It is deliberately not adopted as that gate.**
>
> 🛑 **The invariant is unchanged.** **The mandatory human sign-off and the kill-switch live in the Python core, behind the Wall, and are the authoritative control.** A TypeScript approval UI is a *presentation* of that gate — never the gate itself. **An approval mechanism reachable from the agent's own application layer is not a control that survives the threat model this project exists to demonstrate.** The claim being sold here is *"the agent can do everything except the one thing that matters, and I can prove the sign-off and kill-switch hold"* — that proof requires the gate to sit somewhere the agent's runtime cannot reach, which a same-process SDK approval callback does not satisfy. **Crucible remains Python-primary and TypeScript-free on the execution path.**
>
> 📌 **Corroboration.** The AI SDK 7 documentation and independent review are themselves explicit that **the SDK does not solve agent security** — tool allowlists, approval gates, prompt-injection defences, logging policy and rollback paths remain the implementer's responsibility. This decline is consistent with the vendor's own framing, not opposed to it.
>
> ⚠️ **Falsifier (two conditions, both required).** Revisit only if **(a)** the human sign-off and kill-switch remain fully enforced **server-side in Python**, with the TS layer strictly a display and request surface, **and (b)** the adversarial kill-switch suite is extended to demonstrate the TS layer **cannot bypass, forge or replay an approval** — with HMAC-signed approvals treated as *defence in depth, never as the primary control*. **Decided by ADR at that point, not by SDK capability now.**

**Identity note (v10.0):** roadmap v10.0 labels Crucible an *intraday* execution platform; this scope's v2.0 **multi-timeframe, swing-first** on-ramp is retained as the lower-risk Phase-1 path, with intraday plugins as later phases. Recommend reconciling the roadmap wording to **"multi-timeframe (swing → intraday)"** (see roadmap-change note). **Priority order:** DataVault → PolicyPulse → Crucible (Crucible is a lead flagship, not the first build).

**🆕 Environment & packaging (v10.0 CORRECTION 13):** **uv (Astral)** is the default package/env manager here as in every project — a committed `uv.lock` and `uv sync --frozen` in CI/Docker give byte-reproducible installs. **Conda is a conditional for Crucible *only*:** adopt it **only if** the research/execution stack grows heavy compiled numerical or GPU backends (e.g. TA-Lib, CUDA/cuDF, MKL/BLAS-linked scientific wheels) where Conda's binary channels resolve more cleanly than PyPI wheels. If that trigger never fires, stay uv-only. Learn it from Anaconda's own free *Conda Basics* (the *certification* is paid-gated — learning evidence, not a recruiter credential). Never mix the two resolvers in one environment.

---

## Changelog — v1.0 → v2.0

This version reorients Crucible from intraday-first to **multi-timeframe (swing + intraday), starting with swing**, locks the Phase 1 data layer to a **free-first** stack, adds the **cross-sectional/universe stage** the swing strategies require, and adds a **sequenced sentiment/attention research feature**.

| Area | v1.0 | v2.0 |
|---|---|---|
| Platform identity | Intraday platform | **Multi-timeframe** (swing + intraday) |
| Phase 1 strategies | IT-1 ORB + VWAP Reclaim (intraday) | **SW-A v3 + SW-B (swing pair)**; intraday becomes later plugins *(reopens locked Decision #6)* |
| Strategy abstraction | Per-symbol `on_bar` | + **cross-sectional `CrossSection` context** and optional `universe_filter()`; `timeframe` + `holding_model` fields |
| Primary data resolution | 1-minute, QQQ-aligned | **Daily/weekly-primary, SPY-benchmarked**; 1m deferred to intraday plugins |
| Data sources / cost | Alpaca/Polygon (paid) | **Free-first, $0 Phase 1**: Stooq/Alpha Vantage/Finnhub (prices+earnings), SEC EDGAR (dilution), self-built PIT GICS from SPDR holdings |
| Sentiment | none | **New research feature** — Wikipedia/Trends in backtest (confirmation-only); social forward-captured in paper; promotion-gated; never a trigger |
| AFC differentiator | timeframe (AFC swing / Crucible intraday) | **liquidity + execution** (AFC illiquid sub-$5 read-only / Crucible liquid, executes, swing+intraday) |
| Execution cadence | sub-second fast loop + EOD flatten | + **swing mode**: EOD decision cadence, multi-day holds, no flatten; PDT largely moot |

> The v1.0 integrity spine is unchanged and remains the foundation: The Wall, sealed OOS vault, logged overfitting budget, point-in-time data, walk-forward CV, engine-parity gate, and the three-gate backtest→paper→live pipeline.

**v2.0 → v2.1 (prior revision):** adds (1) **factor-importance ranking** as an explicit analyst output (which factors carry the OOS edge); (2) an explicit **deterministic-scores-and-executes / LLM-analyzes-and-improves** split for live factor monitoring (§9); and (3) a **Prediction Engine** (§6.5) — a *deterministic* conditional base-rate / calibrated-probability research metric (LLM analyzes, does not predict), promotion-gated like every other signal. None of these move the LLM into the trade loop; Principle #2 stands.

**v2.1 → v2.2 (prior revision):** adds a **logging & observability standard** (§12.1) and a per-workflow `logs/` layout — separating *operational logs* (gitignored, structured, for debugging) from *audit/provenance artifacts* (durable, for proving reproducibility and no-leakage).

**v2.2 → v2.3 (prior revision):** adds (1) the **ML / model-training policy** (§6.9) — ML is an *earned overlay, never a foundation*; and (2) a quarantined **Forecasting research wing** (§19) for Stage-3 next-day return/volatility prediction — air-gapped from live capital and able to trade only by clearing the full crucible as a plugin.

**v2.3 → v2.4 (prior revision):** adds a **§Courses & Certifications** reference (ordered by attendance, synced to roadmap v8.4) — quick-reference course map for the project; no functional scope changes.

**v2.4 → v2.5 (prior revision):** re-synced the **§Courses & Certifications** reference to roadmap v8.6; confirmed GraphRAG/Neo4j is **N/A for Crucible** (liquid universe — no graph retrieval); v8.5 local-first toolchain already reflected. No functional scope changes.

**v2.5 → v2.6 (this revision):** added the **Agentic Loop Spec** (§2 intro) per roadmap v8.8's Loop Engineering addition — names the two-speed execution loop, its verifier (3-gate/parity/OOS-vault/overfitting-ledger), and the **mandatory human sign-off + kill-switch on the LIVE path** (irreversible action). No other functional scope changes.

**v3.1 additive (October 2026 — roadmap v10.0 CORRECTION 45, same version):** adds (1) **`SAR-on-stop`** as strategy-roadmap row 7 with a **pre-registered hypothesis spec** (§4.1) — stop-and-reverse is tested as a *strategy*, never adopted as a safeguard; (2) pointers from the Phase-2 risk gate's brackets and the Phase-3 guardrails to the Full-Production **order-intent classification** (§6.1a there) — bracket legs are signed with the entry and can never open or flip a position; (3) short-side regulatory notes (Rule 201, borrow/locates, the paper-gate blind spot) in §9; (4) a §13 risk row, a Phase-3 success metric and Locked Decision #15. **Phase-1 build scope unchanged.**

**v3.1 additive follow-up (October 2026 — CORRECTION 45, same version):** the Rule 201 check is now a shared primitive, **`signalcore.shortsale.rule201_state`** (`Shared_SignalCore_Boundary_Spec_v1_5.md` §2); the §4.1 exclusion consumes it, with `unknown` treated as restricted (fail-safe, matching the kill-switch's *on ambiguity, halt*). Generic "Boundary Spec" references now name the file. No functional scope change.

**v3.1 additive (October 2, 2026 — AFC review cross-project items, same version):** (X-01) the harness tree in §12 is corrected — `agents/` and `commands/` sit under `.opencode/`, and `hooks/guard.py` stands alone; (X-02) §6.4 gains a knowledge-time rule for Wikipedia pageviews. No functional scope change.

---

## 0. How to Read This Document

This scope describes **one flagship project with three build phases**:

| Build Phase | What it produces | Real money? |
|---|---|---|
| **Phase 1 — Backtest Engine** | Strategy-agnostic backtesting + AI research loop. **SW-A v3 + SW-B** as the first two strategies (swing). | No |
| **Phase 2 — Paper Agent** | Autonomous multi-agent system trading an *approved* strategy on a paper account. | No |
| **Phase 3 — Live Agent** | The same agent system trading live at micro size, autonomously. | Yes (small) |

> ⚠️ **Terminology guard.** "Phase 1/2/3" here are *build phases of this project*. They are **not** the same as your career-roadmap **Stages 1–5**. Section 17 maps the two so they don't collide.

> 🧭 **Coaching note (read once, then move on).** In v10.0 this is a **lead flagship** built in priority order **DataVault → PolicyPulse → Crucible** (not the first build); its supporting courses are pulled forward per phase. That's your call and I respect it. This document is written to *support* that decision while protecting you from the two ways it can go wrong: (1) building something fragile because the fundamentals aren't in place yet, and (2) being fooled by an overfit backtest. The architecture below is designed specifically to de-risk both. Starting with **swing** lowers the Phase 1 engineering burden (daily data, EOD cadence, no sub-second loop, PDT moot) — your instinct to start there is the lower-risk on-ramp. Section 17 tells you which roadmap courses to pull forward.

---

## 1. Executive Summary

**Crucible** is a platform — not a single strategy. Its job is to answer one question, repeatedly and honestly, for *any* rules-based strategy (swing or intraday) you give it:

> *"Does this strategy, with these parameters, have a real edge that survives out-of-sample validation in the current market regime — and if so, can an autonomous agent trade it without me babysitting it?"*

**SW-A v3 (Trend Pullback & Base Breakout)** is **strategy #1** and **SW-B (Trend Continuation / VCP)** is **strategy #2**, both loaded as plugins in Phase 1 — chosen together specifically to prove the plugin abstraction works *and* to exercise the new cross-sectional stage (both rely on sector ranking and RS percentile). They share that cross-sectional spine but differ in entry mechanic — SW-A v3 buys the **pullback reclaim**, SW-B buys the **VCP pivot breakout** — so registering both is the cleanest proof the abstraction is real. The intraday playbooks (IT-1 ORB, VWAP Reclaim/Rejection, Trap, Anchored-VWAP) become strategies #3+ later, **without touching the engine**. The platform then ranks all strategies against each other on validated metrics to surface the best approach for current conditions.

### What Makes This Project Different

| Dimension | Typical "AI trading bot" repo | Crucible |
|---|---|---|
| **Strategy coupling** | Hard-coded to one strategy | Plugin architecture (Protocol + ABC + registry); strategies are swappable |
| **Timeframe coupling** | One timeframe | Multi-timeframe: same abstraction runs swing (daily) and intraday (1m) |
| **Role of the LLM** | In the trade loop (slow, non-deterministic, leakage-prone) | *Around* the engine — research analyst whose ideas are validated by deterministic backtests |
| **Backtest honesty** | Optimize and report on the same data | Sealed out-of-sample vault + logged overfitting budget |
| **Backtest ↔ live gap** | Rewritten for live; silent skew | Phase 1 own harness, Phase 2–3 NautilusTrader (same strategy code runs backtest, paper, and live) |
| **Execution model** | LLM decides trades in real time | Two-speed: deterministic core trades; agentic slow loop oversees |
| **Validation path** | Backtest → live (skips reality check) | Backtest → paper-parity → live micro-sizing, each a gate |
| **Headline claim** | "It made X%" (unverifiable, overfit-suspect) | "Validated process with documented controls" (defensible) |

### Core Capabilities
- **Strategy-agnostic, multi-timeframe backtesting** with point-in-time data, walk-forward CV, transaction costs, and bias controls.
- **Cross-sectional universe stage** — per-timestamp, past-only ranking of sectors and stock relative strength, enabling top-down swing strategies (sector → stock → setup).
- **AI research loop** where an LLM analyst reads aggregated results, proposes hypotheses, diagnoses where edges live and die, and translates winning configs into human-readable rules — never touching the out-of-sample vault.
- **Strategy comparison engine** that ranks plugins on out-of-sample, regime-aware expectancy.
- **Sentiment/attention research feature** (sequenced, opt-in, confirmation-only) — Wikipedia/Trends attention in backtest; social platforms forward-captured in paper.
- **Multi-agent execution oversight** (analyst → researcher → risk manager → trader → fund-manager review), modeled on the TradingAgents pattern, around a *deterministic* execution core.
- **One strategy code path** from backtest to paper to live, minimizing the implementation gap that secretly inflates backtests.
- **Financial-grade evaluation and observability** for every AI component.

---

> 🔁 **Agentic Loop Spec (roadmap v8.8):**
> - **Loop type:** *two-speed execution loop* — research/backtest loop (Phase 1) → autonomous paper-trading agent (Phase 2) → live execution (Phase 3).
> - **Verifier:** the **3-gate promotion pipeline**, engine-parity gate, sealed OOS vault, and overfitting-budget ledger (a strategy must *earn* its way to real capital).
> - **Autonomy:** **paper** may run unattended; **LIVE execution keeps a mandatory human-in-the-loop sign-off + kill-switch.** A live trade is irreversible, so per loop-engineering safety guidance autonomous loops must **not** run the live path without a human gate — this is the **"behind the Wall"** governance applied to execution.

## 2. Design Principles (Non-Negotiable)

These are the spine. Everything else is plumbing.

1. **The Wall.** The LLM and the optimizer touch *only* in-sample data. The out-of-sample vault is opened **once** per finalized hypothesis and never re-tuned against.
2. **Deterministic owns the trade.** The strategy engine generates every entry/exit signal, in backtest and live. The LLM never places or times a trade.
3. **Aggregates, not rows.** The LLM sees derived statistics (hit-rate by sector tier, expectancy by RS bucket, MAE/MFE distributions), never raw "TICKER on DATE returned X." This keeps it in analysis mode and shrinks the leakage surface.
4. **The overfitting budget is a logged artifact.** Every out-of-sample peek is recorded with a run ID; significance is discounted for the number of looks. The ledger ships in the repo.
5. **No vibe coding.** Every line is intentionally written, understood, and reviewed before merge — including AI-suggested code.
6. **Structure first, indicators last; signals earn their place.** Trend/sector/RS structure gates before momentum confirmation. RSI, MACD, **and sentiment** are confirmation-only inputs — **never triggers** — and every added signal (sector gate, sentiment) is *tagged and measured* before it is trusted, then dropped if it doesn't add out-of-sample expectancy.

---

## 3. Architecture — The AI-Assisted Research Loop (Phase 1)

This is the approved loop. It governs how a strategy goes from "idea" to "validated."

```
┌──────────────────────────────────────────────────────────────────┐
│                    POINT-IN-TIME DATA LAYER                        │
│  Daily/weekly OHLCV · SPY + 11 SPDR sectors · free-first sources    │
│  survivorship-aware · earnings + dilution (EDGAR) · PIT GICS        │
│  (optional) PIT attention tag: Wikipedia pageviews / Google Trends  │
│  Split ONCE, by date, deterministically:                           │
└───────────────────────────┬──────────────────────┬────────────────┘
                            │                      │
              IN-SAMPLE (train + validation)   OUT-OF-SAMPLE
              walk-forward CV lives here        (SEALED VAULT)
              ── iterate freely ──              ── opened once ──
                            │                      │
                            ▼                      │
         ┌──────────────────────────────────┐     │   ║ THE WALL ║
    ┌───▶│ ⓪ CROSS-SECTIONAL RANKING        │     │   LLM never
    │    │    sector RS + stock RS, per t    │     │   sees the
    │    │    past-only · PIT GICS           │     │   vault. Ever.
    │    └──────────────┬───────────────────┘     │
    │                   ▼                          │
    │    ┌──────────────────────────────────┐     │
    │    │ ① DETERMINISTIC ENGINE           │     │
    │    │    strategy plugin (SW-A v3, SW-B)│     │
    │    │    no look-ahead · reproducible   │     │
    │    └──────────────┬───────────────────┘     │
    │                   │ trade logs + equity      │
    │                   ▼                          │
    │    ┌──────────────────────────────────┐     │
    │    │ ② OPTIMIZER (deterministic)      │     │
    │    │    Optuna / walk-forward grid     │     │
    │    └──────────────┬───────────────────┘     │
    │                   ▼                          │
    │    ┌──────────────────────────────────┐     │
    │    │ ③ RESULTS STORE (DuckDB/Parquet) │     │
    │    │    AGGREGATED stats only          │     │
    │    └──────────────┬───────────────────┘     │
    │                   │ aggregated stats          │
    │                   ▼                          │
    │    ┌──────────────────────────────────┐     │
    │    │ ④ LLM RESEARCH ANALYST           │     │
    │    │    hypotheses · diagnosis ·       │     │
    │    │    rule translation · report      │     │
    │    └──────────────┬───────────────────┘     │
    │                   │ ranked hypotheses + why   │
    │                   ▼                          │
    │    ┌──────────────────────────────────┐     │
    │    │ ⑤ HUMAN GATE (you)               │     │
    │    └──────────────┬───────────────────┘     │
    │   new ideas       │ finalized hypothesis      │
    └───────────────────┤                          ▼
       (in-sample only) │       ┌──────────────────────────────────┐
                        └──────▶│ ⑥ OOS CONFIRMATION (open ONCE)   │
                                │    log it in the OVERFITTING      │
                                │    BUDGET ledger                  │
                                └──────────────┬───────────────────┘
                                               │ survives?
                                       ┌───────┴────────┐
                                     YES                NO
                                       ▼                 ▼
                              → PHASE 2 (paper)    archive + reason
```

> 🔑 **Walk-forward CV ≠ the OOS vault.** Walk-forward lives inside in-sample and is how you iterate robustly. The vault is a separate, later, contiguous holdout you never touch during iteration.

```mermaid
flowchart TD
    D[Point-in-time data layer: daily/weekly, SPY + 11 SPDR sectors, free-first] --> X[0. Cross-sectional ranking: sector RS + stock RS, PIT]
    X --> IS[In-sample: train + validation]
    D --> OOS[(Out-of-sample vault SEALED)]
    IS --> E[1. Deterministic engine - strategy plugin SW-A v3 / SW-B]
    E --> O[2. Optimizer - Optuna / walk-forward]
    O --> R[3. Results store - DuckDB/Parquet aggregates]
    R --> L[4. LLM research analyst]
    L --> H{5. Human gate}
    H -->|new ideas, in-sample only| E
    H -->|finalized hypothesis| C[6. OOS confirmation - open once]
    OOS -.opened once.-> C
    C -->|survives| P2[Phase 2: paper agent]
    C -->|fails| A[Archive + reason]
    L -. never sees .-> OOS
```

---

## 4. The Strategy Abstraction (why this isn't "the SW-A v3 project")

Strategies are **plugins**, using the same Protocol + ABC + registry pattern from your CS50 Speller reimplementation. Adding a strategy means writing one class and registering it — the engine, optimizer, data layer, results store, and AI loop are untouched.

v2.0 extends the Protocol so it can express **cross-sectional** strategies (rank a stock against the universe — sector RS, stock RS percentile), which the per-symbol v1.0 abstraction could not. Both additions are **optional**, so intraday plugins are unaffected.

```python
# src/crucible/strategies/base.py
from typing import Protocol, runtime_checkable
from crucible.types import Bar, Signal, StrategyContext, ParamSpace


@runtime_checkable
class Strategy(Protocol):
    """A strategy emits deterministic signals from data available at `ctx.t`."""

    name: str
    timeframe: str  # "1d" | "1w" | "1m"  — drives data + fill model
    holding_model: str  # "multiday_hold" (swing) | "intraday_flat"

    def param_space(self) -> ParamSpace: ...
    def universe_filter(self, ctx: StrategyContext) -> set[str] | None:
        """Top-down funnel Stages 1-2 (regime + sector rank + stock RS).
        Return None to consider the full universe (intraday plugins do this)."""
        ...

    def on_bar(self, bar: Bar, ctx: StrategyContext) -> Signal | None: ...

    # No look-ahead: ctx (incl. ctx.cross_section) exposes only data through ctx.t.


# ctx.cross_section: universe-wide, point-in-time rankings as of ctx.t
#   .sector_rank(symbol) -> int (1..11, PIT GICS-mapped)
#   .sector_rs_rising(symbol) -> bool
#   .rs_percentile(symbol) -> float (vs SPY, 0..100)


# src/crucible/strategies/swa_v3.py
@register
class SWA_v3_TrendPullback(_BaseStrategy):
    name = "swa_v3"
    timeframe = "1d"
    holding_model = "multiday_hold"
    # universe_filter: regime + top-third sector + RS>=70 ; on_bar: pullback reclaim / base breakout


# src/crucible/strategies/swb.py
@register
class SWB_TrendContinuation(_BaseStrategy):
    name = "swb"
    timeframe = "1d"
    holding_model = "multiday_hold"
    # Second strategy — proves the abstraction: shared cross-sectional spine, VCP pivot-breakout entry
```

**Why these two strategies in Phase 1:** building SW-A v3 *and* SW-B together is the test that the plugin architecture (and the new cross-sectional stage) is real. They share the funnel — regime → sector rank → RS percentile — but enter differently (pullback reclaim vs. VCP breakout). If adding strategy #2 requires touching the engine, the abstraction failed and we fix it now.

**Strategy roadmap (plugins, not engine changes):**

| # | Strategy | Source | When |
|---|---|---|---|
| 1 | SW-A v3 — Trend Pullback & Base Breakout | SW-A v3 doc (ready) | **Phase 1 first build** |
| 2 | SW-B — Trend Continuation (VCP) | SW-B v2 playbook | **Phase 1 first build (proves abstraction)** |
| 3 | IT-1 Opening Range Breakout | IT-1 machine spec | After Phase 1 validated (intraday) |
| 4 | VWAP Reclaim / Rejection | System v2 playbooks | Later (intraday) |
| 5 | Failed Breakout (Trap) | System v2 (4/5 confirmations) | Later (intraday) |
| 6 | Anchored-VWAP (Earnings-gap) | System v2 pilot | Later (intraday) |
| 7 | **SAR-on-stop** — reversal overlay on a parent's stop-out 🆕 | CORRECTION 45 evaluation (§4.1) | **Backlog** — only after its parent strategy holds a validated OOS verdict; **never Phase 1** |

The **comparison engine** runs all registered strategies through the identical harness and ranks them on out-of-sample, regime-tagged expectancy. Each strategy must clear the crucible **independently** (a playbook doesn't go live just because another one did).

> **Anti-drift bright line (carried from the SW-A v3 / SW-B docs):** one ticker = one playbook per trade. A mandatory-VCP + RS ≥ 80 pivot breakout logs as **SW-B**; a pullback-to-MA reclaim or non-VCP base breakout with RS 70–79 logs as **SW-A v3**. The leaderboard must not double-count the same chart in both.

### 4.1 `SAR-on-stop` — pre-registered hypothesis (backlog) 🆕 *(roadmap v10.0 CORRECTION 45, October 2026)*

**Origin.** Proposed as a "safeguard": if the original buy/short decision is wrong and price runs the other way, fire an order in the opposite direction to capture the move. **Ruling (CORRECTION 45):** the **protective stop** is adopted — bracket legs signed with the entry (Full-Production §6.1a). The **reversal** is not a safeguard but a **second bet**, so it is specified here as a hypothesis that must earn its way through the crucible like any other plugin. A rejected verdict is a legitimate, publishable outcome — it goes to the overfitting ledger.

```yaml
sar_on_stop:
  type: overlay plugin              # wraps a registered parent; the parent's own logic is untouched
  parents: [swa_v3, swb]            # each parent tested independently; never pooled
  hypothesis: >
    On a parent stop-out, opening the opposite position produces higher out-of-sample
    expectancy, after costs, than the parent's exit-to-flat on the identical entry set.
  baseline: "parent strategy, exit-to-flat, identical signals"   # the only comparison that matters
  trigger: "parent stop-loss fill only (not target, not time exit)"
  reversal_leg:
    entry: "next bar open after the stop fill"   # daily bars: no intrabar fills; gap-through modeled
    size: "<= parent position size"              # no doubling
    exits: "own stop + target/time exit, fixed in config BEFORE the run"
    chain: "one reversal per parent trade; a stopped reversal exits to flat and never re-reverses"
  exclusions:                       # pre-registered
    - "Rule 201 restricted: signalcore.shortsale.rule201_state(...).restricted (low <= 0.90 x prior close -> that day + next session); unknown => excluded (fail-safe)"
    - "not shortable / not easy-to-borrow at decision time (unmodeled in backtest; see notes)"
  costs:
    - "standard slippage/spread model"
    - "borrow cost modeled on the short leg; ETB vs HTB recorded"
  pass_criteria:                    # same bar as §7 "validated", plus the marginal test
    - ">= 30 reversal trades per scenario; bootstrap 95% CI"
    - "parent+SAR beats parent exit-to-flat on OOS expectancy after costs; CI of the difference excludes 0"
    - "max drawdown not worse than baseline beyond a tolerance fixed before the run"
  falsifier: "fails any criterion OOS -> logged dead at the backtest gate in the overfitting ledger; never re-tuned"
```

**Integrity notes.**
- **Regime is reported, never retro-fitted.** The evidence says reversal logic pays only in trending regimes and bleeds in chop. Results are *reported* by regime tag; adding a regime gate after seeing results is a **new hypothesis** and spends overfitting budget.
- **Historical borrow status is not in the free data stack**, so the backtest cannot honestly know whether a past short was locatable. The verdict must state this limitation, and the paper gate cannot close it (Alpaca paper does not simulate locates or borrow fees). **A live borrow-status check is a precondition of any short leg reaching the paper gate.**
- **Squeeze context is not a default exclusion here.** Crucible's liquid universe (ADV ≥ 1M) imports nothing from `signalcore.shortinterest` (`Shared_SignalCore_Boundary_Spec_v1_5.md` §4). It *does* import `signalcore.shortsale` for the Rule 201 exclusion above — a different module with a different purpose. *Falsifier:* if `SAR-on-stop` is ever run on a lower-liquidity universe, add a short-interest exclusion — a new `signalcore` consumer, recorded by ADR.
- **Engine prerequisite.** SW-A v3 and SW-B are long-side; a reversal needs short-position support in the harness (side on `Signal`, short fills, a borrow-cost field). If the Phase-1 harness lacks it, adding it is an **engine change decided by ADR when SAR is scheduled** — not a plugin-level change, and not a Phase-1 task.
- **Execution path.** Every reversal entry is a **new risk-increasing proposal** → pre-checks → verifier → 👤 sign-off. It never auto-fires and never inherits the stopped trade's signature (Full-Production §6.1a / §6.5).
- **Ledger hygiene.** Reversal trades log under `sar_on_stop:<parent>`, preserving the one-ticker-one-playbook bright line — the parent's losing trade is never re-labeled.
- **Upstream evidence (optional).** AFC §5.6 reports what happens after failed small-cap catalysts. It is **directional only** — a different universe — and never substitutes for this test.

---

## 5. Data Architecture (free-first, daily-primary)

Phase 1 runs entirely on **free-tier APIs + self-built pipelines — $0 subscription cost.** The cost is engineering labor, which doubles as roadmap-relevant data-engineering work.

| Data need | Source (confirmed) | Cost | Build / Buy | Point-in-time handling |
|---|---|---|---|---|
| Daily OHLCV — stocks, **SPY**, 11 SPDR sector ETFs | 🆕 **Chosen at the data spike (§5.4, CORRECTION 63)** from: Stooq bulk CSV (backfill, if retrievals work) · Tiingo Starter (free) · Alpaca Basic (free, history from 2016). Alpha Vantage free = `TIME_SERIES_DAILY` *compact* (latest 100 bars) top-up only; `TIME_SERIES_DAILY_ADJUSTED` and full history are premium. Finnhub `/stock/candle` is not on the free plan | Free | Buy (free API) | Adjusted; store as-of; **survivorship caveat below**; 🆕 if a source is unadjusted, apply split/dividend factors in our own layer and keep the raw bar |
| Weekly bars | Resampled from daily | Free | Build | Derived |
| Forward earnings calendar (live gate) | Finnhub `/calendar/earnings` — 🆕 free-plan access **verify at spike** (§5.4) | Free (to verify) | Buy (free) | Naturally PIT (announcement dates) |
| Historical earnings dates (backtest) | Alpha Vantage `EARNINGS` (`reportedDate`) — 🆕 free-plan access **verify at spike**; free limit is 25 requests/day, so cache once over several days (§5.4) | Free (to verify) | Buy (free) | Naturally PIT; cache once |
| Earnings cross-check | SEC EDGAR 8-K (Item 2.02) | Free | Build | PIT by filing date |
| Dilution filings (424B5 / S-3 / S-1) | SEC EDGAR full-text + submissions API | Free | Build | PIT by filing date |
| Sector membership (PIT GICS proxy) | SPDR 11 sector ETF daily holdings (State Street) — 🆕 snapshots kept in a **private** store (SSGA terms, §5.2) | Free | **Build** | Forward-snapshot + hard-coded reclassification discontinuities (§5.2) |
| RS percentile, RVOL, MAs, slopes | Computed from daily OHLCV | Free | Build | Recompute as-of, past-only (The Wall) |
| (Optional) attention tag | Wikimedia Pageviews API; Google Trends | Free | Build | PIT-clean, reproducible — see §6 |

| Concern | Decision |
|---|---|
| **Resolution** | **Daily primary + weekly** for swing. 1-minute deferred to the intraday plugins (Phase 3+). |
| **Benchmark** | **SPY** for RS and sector ranking (common yardstick). QQQ retained as the intraday tech proxy only. |
| **Storage** | Partitioned Parquet lakehouse + DuckDB (same spine as AFC; reuse the pattern). |
| **Splits** | One deterministic date split: in-sample (walk-forward inside) / out-of-sample vault. |
| **Caching** | All raw pulls land once; never re-pulled. Free-tier rate limits only bite on initial backfill. |

### 5.1 ⚠️ The survivorship landmine (top integrity risk of going all-free)
Most free price sources serve **currently-listed** tickers only — delisted/merged names silently vanish, which can reintroduce the exact survivorship bias the OOS discipline exists to prevent. **Mitigation:** seed a delisted-ticker list from the EDGAR pipeline (filer coverage is survivorship-free), **or** explicitly scope Phase 1 backtests to a survivorship-limited universe and **flag it in results metadata**. Do not let "free daily" smuggle the bias back in unannounced.

🆕 *(roadmap v10.0 CORRECTION 63)* The data spike (§5.4) records, for each candidate price source, whether delisted tickers are served. That answer decides between the two mitigations above before any backtest runs.

### 5.2 PIT GICS — built from SPDR holdings (confirmed: Built)
You are not licensing GICS (proprietary to S&P/MSCI). You build **point-in-time sector membership consistent with how you trade it** — the 11 Select Sector SPDR ETFs *are* the investable sectors, so their holdings are ground truth. Pipeline: (1) snapshot the 11 ETF holdings daily, accumulating a true PIT history from project start; (2) for the pre-snapshot backtest window, approximate with coarse periodic membership and **hard-code the known reclassification discontinuities** (2015 Real Estate split; 2018 Communication Services; 2023 payments/retail moves); (3) validate a sample against current holdings. Forward snapshots are PIT-perfect; the historical window is a documented approximation — tolerable because the sector gate is judged at **tier level** (top/middle/bottom-third), robust to minor membership noise.

🆕 *(roadmap v10.0 CORRECTION 63)* **Storage rule.** State Street's holdings pages say their content may not be reproduced, copied or transmitted without consent. Raw holdings snapshots therefore live in a **private** store (private repo or local lakehouse), never in the public repo. The public repo ships the snapshotter code, the schema, tests and a small **synthetic** fixture only. Derived outputs that are published (e.g., a tier label per sector per date) are aggregates, not the holdings files.

### 5.3 When to revisit paid data
Stay free until one trigger fires: (a) free historical depth too thin for the backtest window; (b) the survivorship gap materially distorts results and a clean delisted universe isn't reconstructable for free; (c) you need **deep fundamentals** (margins, cash-vs-burn) for SW-A v3's fundamental gate — a separate, genuinely-buy need from earnings dates. A single ~$30/mo tier (e.g., Tiingo, which offers point-in-time fundamentals) would collapse several of these at once. Let the crucible's own results tell you when free is the binding constraint.

🆕 *(roadmap v10.0 CORRECTION 63)* Tiingo's **free Starter tier** is now a Phase 1 *price* candidate (§5.4). The ~$30/mo trigger above still applies to paid fundamentals and higher limits. Locked decision #9 ($0 Phase 1) is unchanged.

### 5.4 🆕 Data-source corrections and the data spike (roadmap v10.0 CORRECTION 63)

A source check on 13 Oct 2026 found that three of the original free-tier assumptions no longer hold. The $0 decision stands; the price sources change.

| Original assumption | What the provider says now | Consequence |
|---|---|---|
| Alpha Vantage `TIME_SERIES_DAILY_ADJUSTED` is free | It is a **premium** function. On `TIME_SERIES_DAILY`, `outputsize=full` is premium; `compact` (latest 100 bars) is free. Free usage is **25 requests/day** | AV becomes a short top-up and a cross-check only. It cannot backfill |
| Finnhub candles are a free top-up | Finnhub staff: the free plan *never* had `/stock/candle` (GitHub issue #546) | Finnhub is removed from the price path. Its earnings calendar stays a candidate, to verify |
| Stooq bulk CSV is a dependable backfill | Users report empty historical retrievals since late March 2026. Cause unconfirmed; reports mixed | Stooq stays a candidate, tested at the spike, not assumed |
| *(new)* Tiingo Starter (free) | 50 requests/hour, 1,000/day, 500 unique symbols/month, 30+ years of daily history. Licence: **internal use only** — no display or redistribution | Strong backfill candidate. 500 symbols/month caps how fast the stock universe can load; ETFs + SPY fit easily |
| *(new)* Alpaca Basic (free market data) | IEX real-time only; historical bars **from 2016**; most recent 15 minutes not available; 200 historical calls/min | Good for 2016+ daily bars and top-ups; already the paper broker (one vendor, one key set) |
| State Street holdings are free to snapshot | Files are free to download; the site says content may not be reproduced or transmitted without consent | Snapshots stay private (§5.2) |

**The spike (before deliverable #2 is built).** Pull the same 12 symbols (SPY + 11 SPDR ETFs) plus 5 stocks that were delisted or merged in the backtest window from each candidate. Record per source:

1. Rows returned and earliest date.
2. Adjusted vs raw, and whether split/dividend actions are available.
3. Delisted tickers served (yes/no) — feeds §5.1.
4. Rate-limit behaviour on a 12-symbol backfill.
5. Licence line in one sentence (what may be published).
6. Close-price agreement between sources on 20 random dates (tolerance stated in the ADR).

Also verify the free status of Finnhub `/calendar/earnings` and Alpha Vantage `EARNINGS`. If either is gated, earnings dates fall back to SEC EDGAR 8-K Item 2.02 (already deliverable #3).

**Output:** one ADR naming the primary and fallback price source, with the spike table attached. **No vendor price rows are committed to any repo** — the repo carries loaders, schemas, tests and synthetic fixtures only.

**Falsifier for this correction.** If neither Tiingo Starter nor Alpaca Basic plus Stooq can give at least the backtest window for SPY + 11 ETFs at $0, trigger (a) in §5.3 fires and the paid-tier question returns to the roadmap.

---

## 6. Derived Research Signals — Sentiment, Attention & Prediction (sequenced, confirmation-only, promotion-gated)

Sentiment is added the disciplined way: **the order is backtest-clean-sources-only → forward-capture-the-rest → promote only what earns it**, and it is **always confirmation-only, never a trigger** (Principle #6). This protects the system from the single least-reproducible data in the stack.

### 6.1 Why the obvious approach is wrong
Scraped **Reddit** and **X/Twitter** history cannot be backtested honestly: Reddit's public historical archive (Pushshift) closed in 2023 and its commercial API is ~$12,000/mo; X moved to pay-per-use with no real free tier and enterprise pricing for history, and scraping violates ToS. Beyond cost, scraped social history is **not point-in-time** (deleted/edited posts, banned accounts), **not reproducible** (violates The Wall), survivorship-biased, regime-contaminated (meme-stock era dominates), and the documented edge is strongest on small/illiquid/meme names over **short, mean-reverting** horizons — the opposite of SW-A v3's liquid, near-52-week-high, multi-day-continuation universe.

### 6.2 What goes where

| Source | Phase | Role | Rationale |
|---|---|---|---|
| **Wikipedia pageviews** (+ optional Google Trends) | **Backtest → paper → live** | Confirmation-only attention tag | Free, historical, **PIT-clean & reproducible** via Wikimedia Pageviews API. *Carried into paper and live only if it improves OOS expectancy in backtest.* |
| **Reddit / X / StockTwits** sentiment | **Paper (forward-capture) → live** | Confirmation-only tag, then optional overlay | Cannot be backtested honestly. Capture in real time (PIT-by-construction), tag every paper trade, promote to live only if it earns expectancy. |

### 6.3 Promotion ladder (how a sentiment signal earns its place)
1. **Backtest (Wikipedia/Trends only):** include as a tagged, confirmation-only feature using the **parallel-tag** method (run the strategy with sentiment recorded but not gating; compare expectancy across sentiment buckets). **If it improves OOS expectancy after the overfitting-budget discount → it is promoted into paper and live as a confirmation-only input. If not → dropped.**
2. **Paper (social forward-capture):** begin logging Reddit/X/StockTwits in real time, building your own PIT dataset; tag every paper trade. No live use yet.
3. **Live (promotion-gated):** a social signal goes live **only** if the forward-captured paper data shows it adds expectancy over a meaningful sample — and even then **confirmation-only, never a trigger**. Most defensible role: a **contrarian exhaustion guard** (euphoric attention spike = "don't chase"), reinforcing the existing climax-volume / no-chase rules.

### 6.4 Integrity rules for sentiment
- Sentiment never gates entry alone and never overrides a structural NO-TRADE.
- Backtest uses **only** PIT-clean sources (Wikipedia/Trends); scraped social is **never** backtested.
- 🆕 **Knowledge time for attention data (review X-02).** Wikipedia daily pageviews close on the **UTC** day boundary and are published after a lag; each record carries `available_at`, and an attention tag may inform an EOD decision for session *S* only if `available_at` precedes that decision. Record the measured publication lag; never assume same-day availability.
- Forward-captured social data is stored immutably with capture timestamps (PIT-by-construction).
- Every sentiment input is logged in the overfitting budget like any other peek; it is dropped if it doesn't pay for itself out-of-sample.

> **Net:** Wikipedia/Trends can flow backtest→paper→live if the backtest says it matters; social rides along as a forward-captured tag and only reaches live if it earns it. Sentiment is the *last* and *lightest* input, not a foundation.

### 6.5 Prediction Engine (conditional base-rate / calibrated probability — research metric)

A **separate, deterministic module** that takes the deterministic engine's factor vector + PIT history and outputs, for each A+/A setup, a **probability and forward-return distribution** for the next move in the trade's direction (P(up)/P(down) **and expected R**), shown as a **metric** beside the setup. The question it answers: *does a data-driven probability add information over the rules alone?*

> **Critical — the LLM is NOT the predictor.** "This factor profile has occurred N times and X% went up" is a *statistical computation*, not an LLM task. An LLM producing a price-move probability from numbers would hallucinate, be non-reproducible, and carry no calibration. The predictor is **deterministic stats/ML**; the **LLM analyzes** the predictor's calibration and where it works or fails — the same division of labor as everywhere else (deterministic predicts; LLM diagnoses).

### 6.6 Two implementations (start simple, earn complexity)

- **(a) Conditional base-rate / analogue cohort (start here).** Encode each setup as its factor vector; find historical analogues (k-NN or binned cohort) using **only past, PIT data**; compute the empirical forward-return distribution, hit rate, **sample size, and confidence interval**. Transparent and directly testable. **Pool cross-sectionally across the universe for statistical power** — per-ticker counts are far too small.
- **(b) Calibrated classifier (later).** Logistic regression first (interpretable baseline), then gradient-boosted trees; output a **calibrated** P(up) (Platt/isotonic); SHAP for factor importance (ties directly to the "most important factor" question). Walk-forward trained; never sees the OOS vault.

### 6.7 The traps this must survive (blunt)

- **"90% in this ticker" is almost always noise.** A narrow per-ticker slice has n ≈ 3–8; 9-of-10 is sampling noise, not edge. **Require a minimum sample (e.g., n ≥ 30) and report the CI**; pool across the universe to get there.
- **Win-rate ≠ edge.** 90% up with tiny wins and rare large losses is negative expectancy. The prediction must be tied to the **R-distribution / expectancy**, not bare direction — otherwise it builds a high-win-rate, money-losing trap.
- **Point-in-time analogue search.** The cohort must use only data available as of each historical date, or it leaks.
- **Calibration, not just accuracy.** Measure Brier score + reliability curves: when it says 70%, it must happen ~70% of the time.
- **Multiple comparisons.** Scanning many factor cohorts for high-probability slices is data dredging — every prediction run is logged in the overfitting budget like any other peek.
- **Regime dependence.** Report base rates by regime; a pre-2022 cohort may not hold.

### 6.8 Promotion ladder (same discipline as sentiment)

1. **Backtest:** compute the prediction as a **tag only** (non-binding); measure calibration and whether conditioning on it improves OOS expectancy (parallel-tag).
2. **Promote** to influence trades **only if validated** — and then as a **sizing modifier / confirmation input** (scale toward the tier cap when probability + expectancy are high; stand down when the cohort says the edge has decayed), **never the sole trigger**. The deterministic factor stack still gates entry.
3. The LLM reports on the predictor's health and factor importance; it never produces or overrides the number live.

> **Net:** the prediction engine answers "what has this factor profile done historically, and how confident/expectant should we be?" as a *measured, validated metric* — deterministic to compute, LLM to analyze, promotion-gated like every other signal, and always subordinate to "deterministic owns the trade."

### 6.9 ML / Model-Training Policy (governance)

Machine learning is an **overlay you earn, never a foundation you need.** The deterministic rules engine is already a trading model; ML only enters where it demonstrably beats that baseline.

- **The rules engine is the baseline.** Any model must beat it **out-of-sample, after costs, after the overfitting-budget discount**, or it is not used.
- **Data ≠ mandate.** A large dataset is *not* a reason to train a model. What matters is independent samples (markets give few), signal-to-noise (very low), and stationarity (markets shift). Forward/paper data is for **validation**, not for feeding hungry learners.
- **Permitted in the trading core:** calibrated probability over the factor vector (§6.5); factor-importance (SHAP); **meta-labeling** (ML sizes/filters the rules' trades — never decides direction); regime/volatility classification.
- **Not permitted in the trading core:** black-box models that decide direction autonomously; replacing the rules engine; anything that breaks interpretability, reproducibility, or the parity gates.
- **No side door to live.** Anything that would actually place trades — including a forecasting model (§19) — must be wrapped as a **strategy plugin** and clear the same backtest → paper → live crucible as SW-A v3 / SW-B.
- **Simple beats complex in low-signal domains.** The edge lives in the features (your factors) and the validation discipline, not in model capacity.

---

## 7. Stage 1 — Phase 1: Backtesting Engine + AI Research Loop  ⭐ THIS SCOPE

**Goal:** A strategy-agnostic, multi-timeframe engine producing *trustworthy* out-of-sample verdicts, with **SW-A v3 and SW-B** as the first two validated (or rejected) strategies, proving the plugin abstraction and exercising the cross-sectional stage.

**Engine for Phase 1: your own harness**, built line-by-line. Highest-learning, lowest-risk, best portfolio artifact. NautilusTrader enters in Phase 2.

### Deliverables
| # | Deliverable | Acceptance criteria |
|---|---|---|
| 1 | Project setup | `src/` layout, `pyproject.toml` + `uv.lock` (uv), `py.typed`, pre-commit, CI green |
| 2 | Data layer (free-first) | 🆕 Daily loaders for the **spike-selected** primary + fallback sources (§5.4 ADR; candidates Stooq / Tiingo Starter / Alpaca Basic; AV compact top-up only); SPY + 11 SPDR ETFs; Parquet/DuckDB; survivorship handling + metadata flag; no vendor rows committed |
| 3 | EDGAR pipeline | Dilution filings (424B5/S-3/S-1) + 8-K earnings cross-check, PIT by filing date |
| 4 | Earnings dates | Finnhub forward calendar + Alpha Vantage historical `reportedDate`, cached; 🆕 free access confirmed at the spike, else EDGAR 8-K Item 2.02 dates (§5.4) |
| 5 | PIT GICS builder | SPDR holdings snapshotter + historical approximation + discontinuity hard-codes (§5.2); 🆕 raw snapshots in a private store, synthetic fixture in the public repo |
| 6 | Cross-sectional ranking | Per-timestamp, past-only sector RS + stock RS percentile exposed via `ctx.cross_section` |
| 7 | Strategy abstraction | Protocol + `_BaseStrategy` ABC + registry; **SW-A v3 and SW-B both registered** |
| 8 | SW-A v3 implementation | Funnel (regime→sector→RS→setup); pullback reclaim + base breakout; look-ahead audit passes |
| 9 | SW-B implementation | Added with **zero engine changes** — the abstraction proof; VCP + RS≥80 pivot breakout |
| 10 | Backtest harness (own) | Event-driven; next-bar (or next-open) fills; cost/slippage model; `multiday_hold` (no EOD flatten) |
| 11 | Walk-forward CV | In-sample only; rolling train→validate |
| 12 | Optimizer | Optuna/grid over each strategy's open-parameter table |
| 13 | Results store | Aggregated stats; per-trade log schema; **sector-tier + sentiment-bucket tags** for attribution |
| 14 | Sentiment attention tag | Wikipedia/Trends ingested PIT; parallel-tag attribution wired (§6) |
| 15 | LLM research analyst | Pydantic structured outputs; reads aggregates only; guardrails; observability; **factor-importance ranking** (which factors carry the OOS edge) |
| 16 | Overfitting budget ledger | Every OOS peek logged with run ID + look-count discount |
| 17 | OOS confirmation harness | Sealed; one-shot per finalized hypothesis |
| 18 | Strategy comparison/leaderboard | OOS, regime-tagged, ≥30 trades/scenario, bootstrap CI; ranks SW-A v3 vs SW-B |
| 19 | Eval suite | DeepEval + pytest on the analyst (faithfulness ≥ 0.9) |
| 20 | Docs + demo | README w/ Mermaid diagram, "What I Learned", 60s demo GIF |
| 21 | Prediction engine (base-rate) | Conditional base-rate cohort over the factor vector (PIT, cross-sectional, min sample + CI); calibration test (Brier/reliability); **metric-only**, parallel-tag for OOS lift |

### What "validated" means (the per-strategy verdict)
- ≥30 trades per scenario; bootstrap 95% CI; transaction costs applied.
- Train→test rank stability (Spearman > 0.5) before a config is eligible.
- Expectancy ≥ **+0.20R** on the out-of-sample vault after costs.
- A documented overfitting budget showing how many looks it took.
- **Sector gate and sentiment tag judged by parallel-tag attribution** — kept only if they improve OOS expectancy, dropped if they merely cut trade count.

> A perfectly legitimate Phase 1 outcome is **"SW-A v3 and/or SW-B do not show a validated edge."** That is a *successful, honest* project result — exactly the kind of negative result that signals maturity to a hiring manager.

---

## 8. Phase 2 — Autonomous Paper-Trading Agent  *(S3 — see Full-Production scope)*

**Goal:** An autonomous multi-agent system trades an *approved* strategy on a **paper account**; confirm paper results match backtest within tolerance before any real money.

**Engine: migrate to NautilusTrader** (LGPL-3.0, free). Backtest and live run the *same* strategy code — research-to-live parity. Plugins port because they sit behind the `Strategy` Protocol.

> 🔁 **Engine-parity gate.** Re-run a fixed historical window through **both** the Phase 1 harness and NautilusTrader; confirm trade logs + equity curves match within tolerance before trusting Phase 2. A strong portfolio artifact in itself.

### Two-Speed Architecture — swing cadence
For swing, the deterministic core runs **once per day on the close**, not sub-second:

- **Decision loop (deterministic, EOD):** the cross-sectional stage re-ranks sectors/RS; the strategy plugin generates signals; a rules-based risk gate sizes and brackets orders (🆕 bracket legs are signed *with* the entry and are risk-reducing by definition — Full-Production §6.1a, CORRECTION 45). **No LLM here.** Positions are held multi-day (`multiday_hold`) — **no EOD flatten**; overnight/weekend gap risk is part of the risk gate.
- **Slow loop (agentic, daily/weekly):** the LLM crew operates around it:

| Agent | Cadence | Job (never overrides risk limits) |
|---|---|---|
| **Regime / Sector-Rank** | Weekend + daily | Reads market context; refreshes the sector ranking and which approved strategy fits the regime |
| **Risk Manager** | Per-decision (rules) | Veto only — block or downsize, never upsize beyond limits |
| **Trade Journalist** | Post-trade | Logs MAE/MFE, confirmations, sector tier, **sentiment tag**, mistake/insight |
| **Fund-Manager Review** | Weekly | Compares paper-vs-backtest expectancy; flags drift; writes the report |

This mirrors the **TradingAgents** pattern, with agents in oversight roles and the deterministic engine owning execution. (The sub-second fast loop returns later for intraday plugins.)

### Factor monitoring — who decides what (the line that must not blur)

The live behavior of "monitor A+/A setups by factor, drop the decayed ones, execute the ready ones" is **deterministic** — it is rules, re-scored each EOD, and it must match the backtest exactly. The LLM **analyzes** that process; it never decides entries. Putting the LLM in the drop/execute decision would make live results non-deterministic and break the engine-parity gates (Principle #2).

| Action | Owner |
|---|---|
| Compute each setup's total factor score (the 4-of-6 stack + any validated prediction/sentiment modifier) | **Deterministic engine** |
| Drop setups whose factor score decayed (sector left top-third, RS < 70, structure broke) | **Deterministic engine** (re-scored each EOD) |
| Execute setups still valid + trigger-ready; manage exits | **Deterministic engine** + rules-based risk gate |
| Watch which factors hold vs. decay; flag live-vs-backtest drift; rank factor importance; write the review; propose adjustments → human gate → research loop | **LLM / agent crew** |

> Factor *weights and importance* are established in backtest/research and applied deterministically live. The LLM tells you when it is *time to re-establish them in research* — it does not re-decide them on the fly (that would chase noise).

### Deliverables & Gates
- **Alpaca paper** integration (API paper = live parity); same strategy code path via Nautilus.
- Engine-parity gate passed.
- **Parity check:** paper expectancy vs. backtest expectancy within tolerance after the 25% haircut.
- **Sentiment forward-capture begins** — log Reddit/X/StockTwits + Wikipedia/Trends in real time; tag every paper trade (§6).
- Agent crew (LangGraph) with structured outputs, guardrails, observability, DeepEval gates in CI.
- Minimum 50 paper trades per strategy before any promotion decision.
- **Kill switch** + daily-max-loss + max-trades enforced in code, not prompts.
- 🆕 **Order-intent classifier** (risk-reducing vs risk-increasing; deterministic flip test) enforced in code from the first paper trade, so the live gate inherits a tested control (Full-Production §6.1a — CORRECTION 45).

---

## 9. Phase 3 — Autonomous Live Agent (Micro-Sizing)  *(S3 — see Full-Production scope; HITL + kill-switch mandatory)*

**Goal:** The *same* agent system trades live at **micro size**, autonomously — a final real-world validation, explicitly **not** an income plan.

**Engine: NautilusTrader. Live venues: Alpaca live and/or Schwab/TOS** (§11.2).

### Promotion rule
Live status is earned per strategy, independently, after Phase 2 parity holds. Go live at **25% of normal risk**, run 30–50 live trades, compare live vs. paper expectancy after the haircut, then consider scaling. **Sentiment promotion:** Wikipedia/Trends carries to live if it earned OOS edge in backtest; social goes live only if forward-captured paper data earned it — confirmation-only, never a trigger. **Prediction-engine promotion:** the probability/expectancy metric influences trades (as a sizing/confirmation modifier) only after it passes calibration + OOS-lift validation — never as the sole trigger.

### Live-specific engineering
- Hard, code-enforced guardrails: daily max loss, max trades, two-loss rule, per-position cap, global kill switch.
- Real-time monitoring dashboard + alerting (fills, slippage vs. modeled, drift, agent-cost).
- Reconciliation: live fills vs. modeled fills, logged daily.
- Idempotent order management; crash-safe state; no duplicate orders on restart.
- 🆕 Order-intent classification enforced in the Python core: exits can never open or flip a position; any reversal is a new signed proposal (Full-Production §6.1a — CORRECTION 45).

### ⚠️ Regulatory & Risk Notes (verify before Phase 3 — not legal/financial advice)
- **PDT is largely moot for swing.** Swing trades are not day trades, so the Pattern Day Trader framework rarely binds the Phase 1 swing strategies. (Separately, the SEC approved eliminating the $25k PDT minimum effective June 4, 2026, replaced by a risk-based intraday margin standard, with broker compliance phasing through Oct 20, 2027 — relevant later for the intraday plugins. Verify your broker's status before any intraday live trading.)
- **Real capital can be lost.** This project makes **no claim of positive expectancy**; size so a total loss is tolerable.
- **Personal capital only.** Managing others' money would likely trigger investment-adviser registration. Keep it personal.
- **Broker API terms.** Confirm automated trading is permitted under Alpaca's and Schwab's API ToS.
- **Social-data ToS.** Forward-capture must respect each platform's API terms; do not build live execution on ToS-violating scraped data.
- **Leakage caveat carries through.** A clean backtest that wasn't reproducible live is the #1 sign of hidden look-ahead — the parity gates exist to catch this.
- 🆕 **Short-side frictions (CORRECTION 45).** Any short leg — including a `SAR-on-stop` reversal (§4.1) — is subject to the **SEC Rule 201** circuit breaker (after a ≥10% decline from the prior close, short sales are restricted to prices above the national best bid for the rest of that day and the next trading day), to borrow availability (locates for hard-to-borrow names) and to borrow fees. Alpaca's paper environment does not simulate locates or borrow fees, so paper results for short legs overstate live executability. Verify the broker's current shorting rules before Phase 3.

---

## 10. AI Integration Summary (all phases "powered by AI")

| Phase | AI role | Pattern | Why it's safe |
|---|---|---|---|
| 1 | Research analyst | Single agent, structured outputs | Reads in-sample aggregates only; behind the Wall |
| 2 | Oversight crew | Multi-agent (LangGraph), slow loop | Agents advise/veto; deterministic engine executes |
| 3 | Same crew, hardened | Multi-agent + code guardrails | Limits enforced in code, not prompts |

**Cross-cutting AI standards:** provider-agnostic abstraction with local-first default and a cloud fallback chain (§11.1). Pydantic v2 structured outputs; governance-as-code guardrails; token/cost/latency observability per call; DeepEval + pytest with **faithfulness ≥ 0.9** and hallucination < 0.10.

**Provider policy (decided):**
- **Default: local Qwen3 via Ollama** — no per-token fee, data stays local. Handles aggregate-stats analysis well.
- **Cloud fallback when frontier reasoning is wanted:** **Gemini (largest free tier) → Anthropic → OpenAI**, all behind one interface, config-selected.
- Advances roadmap Stage 3 "Local LLM Specialist" skills (double duty).

> 🆕 **Provider policy superseded — roadmap v10.0 CORRECTION 68 (ADR-0012), propagated by CORRECTION 70.** Local-model routing is retired from the projects (the local models failed the planning-fitness test and were removed — CORRECTION 67). The research analyst reads aggregates derived from licensed price data, so it runs as `data_class="real"`: **Claude API (primary) → Azure OpenAI**, failing closed. Gemini, OpenRouter, OpenAI-direct and any local model see synthetic or public data only, and the free Gemini tier never sees project data. *LLM behind the Wall* is unchanged: the Wall is what the model may see (in-sample aggregates only), not where the model runs. The Stage-3 "Local LLM Specialist" double duty no longer applies here. Text above kept as recorded.
>
> 🆕 **Skills layer (CORRECTION 70):** the analyst's review procedure becomes a first-party Agent Skill in Phase 2 — see Full-Production §6.3a. Nothing changes in Phase 1.

---

## 11. Tech Stack

| Layer | Choice | Notes |
|---|---|---|
| Language | Python 3.14+, SQL | Your primary stack |
| Backtest engine — **Phase 1** | **Your own harness** | + cross-sectional stage + `holding_model`; you own fill/look-ahead logic |
| Backtest+live engine — **Phase 2–3** | **NautilusTrader** (LGPL-3.0, free) | Event-driven; backtest→live, no code change; supports daily bars + multi-day holds |
| Param sweeps (optional) | VectorBT | Fast vectorized exploration |
| Optimizer | Optuna | Walk-forward grid wrapper |
| Storage | DuckDB + partitioned Parquet | Reuse AFC spine |
| Price data | 🆕 **Spike-selected free source** — candidates Stooq (bulk), Tiingo Starter, Alpaca Basic; Alpha Vantage compact top-up (§5.4) | Daily/weekly; SPY + 11 SPDR ETFs |
| Fundamentals/events | **SEC EDGAR** (dilution + 8-K) + Finnhub/AV earnings (🆕 free access verified at spike; 8-K fallback) | Paid tier deferred (§5.3) |
| Sector map | **SPDR ETF holdings snapshots** (self-built PIT GICS) | Free |
| Sentiment/attention | **Wikimedia Pageviews API + Google Trends** (backtest); Reddit/X/StockTwits (paper forward-capture) | Free; sequenced per §6 |
| Prediction / ML | **scikit-learn, statsmodels** (+ SHAP for factor importance) | Base-rate cohort → calibrated classifier; deterministic; LLM analyzes only (§6.5) |
| Broker (paper) | **Alpaca** (API paper) | Paper and live share one API — true parity |
| Broker (live) | **Alpaca live + Schwab Trader API (TOS)** | Both wired as live targets; §11.2 |
| Agents | LangGraph | Phases 2–3 |
| AI providers | **Ollama/Qwen3 (default) → Gemini → Anthropic → OpenAI** | Provider-agnostic; config-selected 🆕 *(superseded — CORRECTION 68, via C70; see the §10 provider note)* |
| Validation | Pydantic v2 | Structured outputs + config |
| Eval | DeepEval + pytest | CI gate |
| Infra | Docker, GitHub Actions CI | Production standard |
| Dashboard | Streamlit | Research + live monitor |

### 11.1 Local & Open-Source LLM Option (decided: local-first)
Run on local, open-weight models by default — no per-token fee, data never leaves your machine. The provider abstraction makes this a config choice; `ai/provider.py` exposes one interface with multiple backends (Ollama default | Gemini | Anthropic | OpenAI), all returning Pydantic-validated outputs. Default pick **Qwen3 14B/30B via Ollama**; use 4-bit (Q4_K_M) quantization to fit VRAM. Verify model versions at build time — the local landscape moves monthly. 🆕 *(superseded — CORRECTION 68, via C70; see the §10 provider note. Text kept as recorded.)*

### 11.2 Broker Options — Alpaca + Schwab/TOS (decided)
Alpaca for the Phase 2 paper gate and a Phase 3 live venue; Schwab/TOS also a Phase 3 live venue. The **Schwab Trader API** is live-only (TOS paperMoney is desktop-only, not API-accessible), so the automated paper gate runs on Alpaca (API paper mirrors live) and Schwab/TOS joins at the live stage. `execution/` is a pluggable adapter layer:

| Adapter | Use | Why |
|---|---|---|
| `AlpacaPaperBroker` | **Phase 2 (paper gate)** | API paper + live share one interface → true parity; free |
| `AlpacaLiveBroker` | **Phase 3 live** | Same code path as its own paper |
| `SchwabLiveBroker` (TOS) | **Phase 3 live** | Your existing account; live-only, inherits parity from Alpaca paper |
| `LocalSimBroker` | Fallback | Replays data through the engine's fill model |

> Swing makes the TOS live target more natural (slower cadence, PDT moot).

---

## 12. Project Structure

> 🆕 **Harness lines superseded — roadmap v10.0 CORRECTIONS 67 & 69 (ADR-0010 · ADR-0013), propagated by CORRECTION 70.** `.cursor/` is retired: rule sources live in `.github/docs/prompts/rules/<name>.md` (generated into `.claude/rules/` and the OpenCode agent bodies), command bodies in `.github/docs/prompts/commands/`, plan artifacts in `.github/plans/`; there is no `.cursorignore` and no Cursor hook, and a `.cursor/rules/…` reference anywhere in this document resolves to `.github/docs/prompts/rules/…`. Roles: **Claude Code plans and reviews; OpenCode executes, on code and synthetic data only.** Scaffold the harness from `project-scaffold.md` in `learning_journey`, not from the harness lines below, which are kept as recorded.

```
crucible/
├── .cursor/rules/                  # git-workflow, learning-mode, python-production-standards (always-on);
│                                   # strategy-plugin, backtest-integrity, ai-sdk-patterns, evaluation (auto-attach)
├── .opencode/                      # OpenCode side of the dual harness (mirrors .cursor/; portable across editors)
│   ├── agents/                     # subagent defs — filename = agent name (per OpenCode spec)
│   │   ├── docs-fix.md             # repairs drift in README / scope docs
│   │   ├── docs-sync.md            # keeps the 3 public docs aligned to the roadmap
│   │   ├── eval-guardian.md        # guards the eval-first blocking gates
│   │   ├── learn.md                # explain-before-merge; enforces "no vibe coding"
│   │   ├── pattern-scout.md        # finds prior art in-repo before new code
│   │   └── security-auditor.md     # secrets / dependency / config audit
│   ├── commands/                   # slash commands — /review, /test, /commit-msg, ...
│   │   ├── commit-msg.md
│   │   ├── draft-issue.md
│   │   ├── eval.md
│   │   ├── labels.md
│   │   ├── pr-prep.md
│   │   ├── readme.md
│   │   ├── review.md
│   │   ├── task-brief.md
│   │   └── test.md
│   ├── .gitignore                  # ignores node_modules/ (harness deps installed, not committed)
│   ├── package.json                # pinned OpenCode plugin dependencies
│   └── package-lock.json           # committed — reproducible harness
├── .claude/                      # Claude Code side — generated from the same shared prompt layer
├── hooks/
│   └── guard.py                  # PreToolUse — blocks git commit/push; commits stay human  🆕 (tree nesting corrected — review X-01)
├── AGENTS.md                       # standing instructions; combined with opencode.jsonc instructions[]
├── opencode.jsonc                  # harness config — model routing, permissions, instructions[]
├── .github/workflows/ci.yml        # lint, type-check, test, eval gate on every PR
├── .env.example                    # API/broker key placeholders (never commit .env)
├── .gitignore                      # ignores .env, logs/*, data caches, __pycache__, etc.
├── .pre-commit-config.yaml
├── pyproject.toml                  # single source of config (uv-managed; NO requirements.txt)
├── uv.lock                         # committed lockfile — deterministic, reproducible installs
├── Dockerfile · docker-compose.yml # reproducible run (+ optional Ollama + DuckDB volume)
├── LICENSE · CHANGELOG.md
├── README.md                       # Mermaid diagram + metrics table + What I Learned + demo GIF
├── docs/
│   ├── architecture.dsl            # Structurizr DSL — single C4 model source; exported to Mermaid via structurizr-cli
│   ├── adr/                        # numbered, immutable ADRs (context → decision → consequences)
│   ├── architecture.md             # research-loop + cross-sectional stage + two-speed execution
│   ├── strategies/SWA_v3_spec.md   # version-controlled in-repo
│   ├── strategies/SWB_spec.md
│   ├── data_layer.md               # free-first sources, PIT GICS build, survivorship policy
│   ├── sentiment.md                # the §6 promotion ladder + integrity rules
│   ├── overfitting_budget.md
│   ├── observability.md            # the §12.1 logging standard + audit-vs-operational split
│   ├── engine_parity.md
│   └── runbook.md
├── src/crucible/
│   ├── py.typed · types.py         # Bar, Signal, StrategyContext (+CrossSection), ParamSpace
│   ├── observability/           # 🆕 CORRECTION 16
│   │   ├── __init__.py
│   │   └── logging.py          # configure_logging() + redact_pii processor
│   ├── config.py                   # Pydantic v2 settings (SecretStr)
│   ├── data/                       # free-first loaders, universe screen, EDGAR, SPDR snapshots, lakehouse
│   ├── crosssection/               # ⭐ sector RS + stock RS percentile, PIT, per-timestamp
│   ├── sentiment/                  # Wikipedia/Trends ingest (backtest); social forward-capture (paper)
│   ├── predict/                    # ⭐ base-rate cohort + calibrated classifier; calibration tests; deterministic
│   ├── forecast/                   # 🧪 Stage-3 research wing (QUARANTINED): return/vol forecasting, purged-CV,
│   │                               #    own OOS vault + overfitting ledger, to_plugin() adapter (§19)
│   ├── strategies/                 # base.py (Protocol+ABC), registry.py, swa_v3.py, swb.py
│   ├── engine/                     # Phase 1 harness: event loop, fills, costs, holding_model
│   ├── engine_nautilus/            # Phase 2-3 adapter
│   ├── optimize/ · validation/ · results/
│   ├── ai/ · agents/ · execution/
│   ├── obs/                        # ⭐ structured logging, per-workflow loggers, run_id, run-manifests, reconciliation
│   └── utils/                      # calendar, async, io helpers
├── app/                            # Streamlit research dashboard + live monitor
├── tests/                          # ⭐ test_lookahead_audit, test_crosssection_pit, test_engine_parity,
│                                   #    test_oos_vault, test_swa_v3, test_swb, test_prediction_calibration,
│                                   #    test_prediction_pit, test_logging_no_secrets, test_ai_guardrails, test_eval
├── logs/                           # ⭐ runtime logs — GITIGNORED (.gitkeep only); per-workflow JSON streams:
│   ├── .gitkeep                    #   data/ · backtest/ · optimize/ · crosssection/ · predict/ · ai/ · agents/ · live/
├── runs/                           # ⭐ run-manifests (run_id, git SHA, config hash, data version, seeds) — provenance
├── notebooks/                      # exploration only; never source of truth
└── scripts/                        # backfill data, build SPDR/universe snapshots
```

**Production-grade checklist (carried over):** Mermaid diagram ✅ · Dockerfile ✅ · eval metrics table ✅ · demo GIF ✅ · "What I Learned" ✅ · CI ✅ · `pyproject.toml` + `uv.lock` (uv-managed) ✅ · `src/` + `py.typed` ✅ · `.cursor/rules/` ✅ · structured logging + run-manifests ✅.

### 12.1 Logging & Observability Standard

Every engine and workflow logs — but two streams are deliberately kept separate, because in a research-integrity system they serve different masters.

**(A) Operational logs — one stdout stream, filtered by field.** 🆕 **CORRECTION 16:** logging is `structlog` over stdlib via `ProcessorFormatter`, configured once in `src/observability/logging.py`. Every workflow binds a `run_id` through `structlog.contextvars`, so a single backtest, optimizer sweep, ranking pass, agent session, or live session is traceable end-to-end **by querying one stream** rather than by opening one of seven files. The per-workflow "streams" below are now *derived views*:

| Stream | Captures |
|---|---|
| `logs/data/` | ingestion, EDGAR pulls, SPDR snapshots, universe build, cache hits/misses |
| `logs/crosssection/` | sector + stock-RS ranking per timestamp |
| `logs/backtest/` | engine run: signals, fills, costs, exits (per `run_id`) |
| `logs/optimize/` | Optuna trials, params, scores |
| `logs/predict/` | base-rate cohort / calibration runs |
| `logs/ai/` | analyst + agent calls — tokens, cost, latency, guardrail hits |
| `logs/live/` | order lifecycle, fills, slippage-vs-modeled, kill-switch events (Phase 3) |

Standard: **`structlog` over stdlib `logging`** via `ProcessorFormatter` (not "or" — `structlog` is now the named standard, and `ProcessorFormatter` is what pulls NautilusTrader's, Alpaca's and httpx's own loggers into the same format); levels DEBUG/INFO/WARN/ERROR; **UTC timestamps** (`TimeStamper(fmt="iso", utc=True)`); **never log secrets** — config is `pydantic-settings` with `SecretStr` credentials, the `redact_pii` processor is the enforcing choke point, and `test_logging_no_secrets` asserts it via `structlog.testing.capture_logs`. Retries use `stamina`, which auto-instruments through `structlog` so broker-API retry storms are visible.

> ⏸️ **Opt-in file sink (this project qualifies).** Crucible backtests and optimizer sweeps are long unattended *local* runs, which is precisely the exception the standard allows: a `WatchedFileHandler` may be attached behind an explicit `log_file=` argument for these. It is never the default and never enabled inside a container. Rotation, when a local sink is used, is `logrotate`'s job — not Python's.

**(B) Audit / provenance artifacts — durable, NOT throwaway logs.** These are *evidence*, not debug output, and they persist (some version-controlled):
- **Overfitting-budget ledger** — every OOS peek with `run_id` + look-count discount (ships in repo).
- **Run manifests** (`runs/`) — `run_id`, git SHA, config/params hash, **data-snapshot version**, random seeds, timestamps. This is what makes a run *reproducible* and ties a result back to the exact code+data that produced it.
- **Live reconciliation record** — modeled vs. actual fills, logged daily (the slippage truth-check from §9).

> **Why the split matters:** operational logs help you *debug what happened*; provenance artifacts *prove the science* (reproducibility, no-leakage, parity). Conflating them — e.g., putting the overfitting ledger in gitignored `logs/` — would quietly destroy the audit trail that is the entire point of Crucible. Keep `logs/` disposable and `runs/` + the ledger durable.

---

## 13. Risk Mitigation

| Risk | Mitigation |
|---|---|
| Overfitting / data-snooping | The Wall + sealed OOS vault + logged overfitting budget |
| Look-ahead bias | Per-timestamp recomputation + automated look-ahead audit test |
| **Survivorship bias (free data)** | EDGAR-seeded delisted list **or** scoped-and-flagged universe (§5.1) |
| **PIT sector leakage** | Built PIT GICS + hard-coded reclassification discontinuities (§5.2) |
| LLM leakage | Aggregates not rows; LLM behind the Wall; deterministic signals |
| **Sentiment leakage / irreproducibility** | Backtest only PIT-clean attention; social forward-captured; never a trigger; logged in overfitting budget (§6) |
| **Prediction-engine overfitting / tiny-sample base rates** | Minimum sample + CI; cross-sectional pooling; PIT cohort; calibration test (Brier/reliability); tied to R/expectancy not bare win-rate; metric-first, promotion-gated, never sole trigger (§6.5) |
| Backtest↔live skew | Own harness → Nautilus (same code); engine-parity gate; Alpaca API-paper parity; live-vs-modeled reconciliation |
| Capital loss (Phase 3) | Micro-sizing, code-enforced limits, kill switch, tolerable-loss budget |
| Scope creep (first-project risk) | Strict phase gates; Phase 1 must fully clear before Phase 2 |
| Building above current skill | Section 17 front-loads supporting courses per phase |
| AI cost overruns | Local-first (Qwen3) default; slow-loop cadence; caching; observability 🆕 *(superseded — CORRECTION 68, via C70; see the §10 provider note)* |
| Silent failure / no provenance | Per-workflow structured logs + run manifests (git SHA, config + data-version hash, seeds); reconciliation record; secrets never logged (§12.1) |
| Forecasting-wing false discovery | Quarantined / air-gapped from live; separate OOS vault + overfitting ledger; purged-CV + embargo; economic (not just statistical) metrics; deflated Sharpe; trades only by clearing the full crucible as a plugin (§19) |
| **Stop-and-reverse whipsaw** 🆕 | Not a safeguard — backlog hypothesis only (§4.1); baseline = exit-to-flat on identical entries; one reversal per trade; size ≤ parent; regime reported, not retro-fitted; HITL on every reversal entry (CORRECTION 45) |

---

## 14. Success Metrics (process, not P&L)

> The headline metric is **a trustworthy verdict**, not a return number.

**Phase 1:** look-ahead + cross-sectional-PIT audits pass; ≥80% test coverage; CI green; every leaderboard entry ≥30 trades + bootstrap CI; overfitting budget present; **both SW-A v3 and SW-B carried to a documented OOS verdict**; sector gate and sentiment tag judged by parallel-tag attribution.
**Phase 2:** engine-parity gate passed; paper-vs-backtest parity within tolerance over ≥50 trades; sentiment forward-capture running; agent crew passes DeepEval gates; kill switch + limits enforced.
**Phase 3:** live-vs-paper parity over 30–50 micro trades; reconciliation clean; zero limit breaches; full observability; works against both Alpaca and TOS live adapters; 🆕 zero order-intent misclassifications (Full-Production §6.1a).

---

## 15. Timeline (indicative, 25 hrs/week)

| Phase | Rough duration | Notes |
|---|---|---|
| Phase 1 — Backtest + AI loop | ~10–14 weeks | Own harness + Wall + cross-sectional stage + SW-A v3 & SW-B verdicts. (Daily data + EOD cadence offset the new cross-sectional work vs. the intraday-first plan.) |
| Phase 2 — Paper agent | ~6–8 weeks | Nautilus migration + parity gate + multi-agent + paper parity + sentiment forward-capture |
| Phase 3 — Live micro | ~4–6 weeks + runtime | Gated on Phase 2 parity; Alpaca + TOS live |

Treat durations as gates, not deadlines.

---

## 16. Relationship to AFC (decided: sequence; liquidity/execution split)

**Sequence as siblings — no merge.** With Crucible now multi-timeframe, the differentiator is **liquidity + execution, not timeframe**: **AFC** = illiquid, sub-$5, **research-only/read-only**; **Crucible** = liquid (ADV ≥ 1M), **executes** (paper→live), swing + intraday. They still share ~70% of an engineering spine (point-in-time data, lakehouse, walk-forward backtest, bias controls, eval, Docker/CI, agents); extracting a shared internal library remains a reasonable later optimization, not a Phase 1 concern.

---

## 17. Career-Roadmap Alignment (your "learn alongside" plan)

| This project | Skills it exercises | Roadmap courses to pull forward |
|---|---|---|
| Phase 1 engine + data | Production Python, OOP/Protocols, pandas, SQL/DuckDB, **API ingestion (EDGAR, SPDR, free APIs)**, testing, CI, Docker | CS50 (in progress), IBM Data Analyst, **Docker for Beginners** (pull early), Statistics w/ Python 🆕 *(CORRECTION 73: the IBM Data Analyst PC was archived from Stage 1 — the take-order table's SQL and data rows cover this phase.)* |
| Phase 1 cross-sectional + stats | Cross-sectional ranking, walk-forward, bootstrap CI, multiple-comparisons, **parallel-tag attribution** | Statistics with Python Specialization (Michigan) |
| Phase 1 AI loop | LLM SDK, structured outputs, evaluation, guardrails | IBM GenAI Engineering, Building & Evaluating Advanced RAG, DeepEval docs |
| Phase 1 local LLM | Ollama, quantization, running Qwen3 locally | Stage 3 "Local LLM Specialist" (pulled forward — bonus) 🆕 *(superseded — CORRECTION 68, via C70; see the §10 provider note)* |
| Phase 2 agents | Multi-agent orchestration, LangGraph | S3 agentic courses (pulled way forward — hardest stretch) |
| Phase 2 engine | Event-driven systems, NautilusTrader | Self-driven + Nautilus docs |
| Phase 2–3 infra / live | Orchestration, monitoring, reconciliation, real-time systems | Stage 2 DE material, Docker/K8s; self-driven |
| Forecasting wing (Stage 3) | Applied ML, time-series/purged CV, deep learning, financial-ML methodology | Statistics w/ Python → ML Specialization → DL Specialization; López de Prado *Advances in Financial ML* 🆕 *(CORRECTION 73: the Deep Learning Specialization stays archived and López de Prado was evaluated, not selected — both CORRECTION 48; the ML Specialization is the one ML course, in the take-order table.)* |

> **Honest recommendation: fully complete and ship Phase 1 first** (squarely Stage 1–2 + a Stage-3 taste, genuinely high-value alone, and now lighter because swing-first removes the sub-second engineering), then decide whether to push into the agentic phases or let them wait until your Stage 3–4 skills catch up.

---

## 18. Codename (decided)

**Crucible.** The vessel where heat burns away everything impure — mapping directly to the three-gate survival pipeline (backtest → paper → live) where only strategies with a real edge make it through. Repo and package: `crucible`.

---

## 19. Research Wing — Next-Day Return Forecasting (Stage 3, quarantined)

> **Status: exploratory research, air-gapped from live capital.** This wing tests *whether* next-day market movement is predictable for your setup. A rigorous **negative result is a success** and a strong portfolio artifact. It may never place a live trade — and that is an acceptable outcome.

**Reconciliation with §6.9:** end-to-end price prediction is barred from the *trading core*. As a *separate, quarantined feasibility study* — to build production-ML skills and honestly test the market — it is legitimate, provided it stays air-gapped and can reach live only by clearing the full crucible as a plugin.

### 19.1 Reframe the target (the single most important decision)
- **Do not predict the price level.** Prices are near-random-walk and non-stationary; "tomorrow ≈ today" scores a high R² and is useless.
- **Predict the *return*, not the price** — and prefer **direction as a calibrated probability** (P(up) over horizon *h*) plus an expected-magnitude distribution.
- **Know the easier cousin: volatility is far more predictable than direction** (it clusters; GARCH / realized-vol models work). If you want a target where ML genuinely succeeds, forecast volatility/regime — useful for sizing even if direction stays unpredictable.

### 19.2 Data & features (reuse the Crucible spine)
- **Targets:** next-day (and *h*-day) forward **return sign** (classification) and **magnitude** (regression); a **volatility** target as the high-probability comparison.
- **Features:** lagged returns, your factor vector, cross-sectional RS/sector, realized vol, volume, calendar, macro context (VIX, rates); attention/sentiment later.
- **Stationarity:** model **returns, not prices**; consider **fractional differentiation** (López de Prado) to retain memory while achieving stationarity.
- **Point-in-time, with its own seals:** same lakehouse and Wall, but a **separate OOS vault and overfitting ledger** for this wing (it is a heavy multiple-testing risk).

### 19.3 Model progression (simple → complex; never skip the baseline)
1. **Baselines to beat:** random-walk / last-sign / always-majority-class. If you can't beat these out-of-sample, **stop — that's the answer.**
2. **Linear / logistic regression** — interpretable baseline.
3. **Gradient-boosted trees (XGBoost / LightGBM)** — the practical workhorse for tabular financial features; usually your best real shot.
4. **Sequence models (LSTM/GRU/Temporal CNN → Transformers)** — the "deep learning" experiment; excellent for skills, but they rarely beat well-tuned GBMs on next-day tabular data and overfit fast. Do these **last**, for learning.

### 19.4 Validation (where most price-prediction projects fool themselves)
- **Time-aware CV only** — walk-forward, and **purged k-fold with an embargo** (López de Prado) to kill leakage from overlapping labels. **Never random k-fold.**
- **Statistical metrics:** accuracy vs. base rate, AUC, and **calibration (Brier / reliability)** — calibration matters more than raw accuracy.
- **Economic metrics decide it:** predictive accuracy ≠ profit. A 55%-accurate model can lose after costs; a 51% model can win. Judge by a **cost-aware strategy's OOS expectancy, by regime.**
- **Deflated / Probabilistic Sharpe** + a logged trial count to discount multiple testing — this wing is a false-discovery machine if uncontrolled.

### 19.5 Path to (possibly) trading — only through the crucible
If, and only if, a model beats the baselines OOS, is calibrated, and a cost-aware strategy on it shows positive expectancy across regimes, it is **wrapped as a strategy plugin** (signal = the model's call) and must clear the *same* backtest → paper → live gates as SW-A v3 / SW-B (25% haircut, +0.20R live gate). Even then, the most defensible role is **meta-labeling / sizing** on top of the rules, or a regime/volatility input — not an autonomous direction-caller. **No side door to live.**

### 19.6 Roadmap & skills (Stage 3+)
- **Timing fits Stage 3:** you'll have Python + statistics + intro ML by then.
- **Course sequence:** Statistics with Python → applied ML (scikit-learn / a hands-on ML specialization) → time-series forecasting → Deep Learning Specialization (for the LSTM/Transformer experiments). **Domain bible: López de Prado, *Advances in Financial Machine Learning*** (purged CV, meta-labeling, fractional differentiation, deflated Sharpe).
- **Tools:** scikit-learn, XGBoost/LightGBM, statsmodels → PyTorch for sequence models.
- **Structure:** `src/crucible/forecast/` — feature store, labeling, models, purged-CV validation, **its own** OOS vault + overfitting ledger, and a `to_plugin()` adapter exposing a validated model as a registrable strategy.

### 19.7 Honest expectation
The base rate for retail next-day **direction** prediction beating costs is **low**. Treat this as a feasibility study whose primary deliverable is *evidence* — it works or it doesn't, shown rigorously — not profit. If it fails, you've produced a credible, well-documented negative result and learned production ML: a genuine roadmap win. If it surprises you, the crucible gates ensure you find out *honestly* before any capital is at risk.

---

## 20. Approval & Locked Decisions

**Status:** ✅ APPROVED — v2.3.

| # | Decision | Locked choice |
|---|---|---|
| 1 | Codename | **Crucible** |
| 2 | AFC relationship | **Sequence** (siblings; no merge); **liquidity/execution split**, not timeframe |
| 3 | AI providers | **Local Qwen3/Ollama default**; cloud chain **Gemini → Anthropic → OpenAI** 🆕 *(superseded — CORRECTION 68, via C70; see the §10 provider note)* |
| 4 | Brokers | **Alpaca** paper + live; **Schwab/TOS** also live (PDT moot for swing) |
| 5 | Engine | **Own harness Phase 1** (+ cross-sectional stage + `holding_model`); **NautilusTrader Phase 2–3** (with engine-parity gate) |
| 6 | **Phase 1 strategies** | **SW-A v3 + SW-B** (swing pair; proves the abstraction) — *reopened from v1.0's IT-1 + VWAP Reclaim* |
| 7 | **Platform identity** | **Multi-timeframe** (swing + intraday); **swing first** |
| 8 | **Primary data resolution** | **Daily/weekly-primary**; 1m deferred to intraday plugins |
| 9 | **Data layer cost** | **$0 free-tier + self-built** for Phase 1 (paid deferred per §5.3) |
| 10 | **PIT GICS** | **Built** from SPDR ETF holdings snapshots |
| 11 | **Sentiment/attention** | **Wikipedia/Trends** backtested (confirmation-only; promote to paper/live if it earns OOS edge); **social** forward-captured in paper, promote to live if earned; **never a trigger** |
| 12 | **Prediction engine** | Deterministic conditional base-rate / calibrated ML as a **research metric**; LLM **analyzes, does not predict**; promotion-gated; sizing/confirmation only, **never the sole trigger** |
| 13 | **Live factor monitoring** | Deterministic engine **scores, drops, and executes**; LLM **analyzes and proposes** — LLM is never in the trade loop (Principle #2) |
| 14 | **Forecasting wing** | Stage-3, **quarantined** return/volatility-prediction research; air-gapped from live; trades only by clearing the full crucible as a plugin; a rigorous negative result is an acceptable outcome |
| 15 | **Stop-and-reverse** 🆕 | Protective stop = **bracket leg signed with the entry** (risk-reducing); **reversal = backlog strategy hypothesis `SAR-on-stop` (§4.1), never a safeguard**; every reversal entry requires **HITL** (CORRECTION 45) |

Intraday strategies (IT-1, VWAP, Trap, AVWAP) remain in scope as later plugins. Nothing in your roadmap or AFC scope is modified by this document.

---

*Educational/operational specification only. Not investment, financial, or legal advice. This document defines process and execution logic; it makes no claim that any strategy has positive expectancy — that is what the crucible is for.*
---

## Skills Required (Roadmap Alignment — v10.0)

*Maps roadmap **v10.0** skills to how **this specific project** uses them. ✅ = already in hand / built at this stage. Skills escalate **within** the project (S1→S2→S3) — the system is never rebuilt.*

| Skill | Stage | How this project uses it |
|-------|-------|--------------------------|
| Python 3.14+, SQL | S1 ✅ | Core engine + research queries |
| pandas, numpy | S1 ✅ | Bar data, signal computation |
| **Polars** | ⬆️ S2 | Default engine for **offline** bar ingestion, PIT-safe joins and Parquet IO. ⚠️ Scope limit: numpy stays the signal-computation layer and the backtest engine keeps its own data model — Polars is the *ingestion and lakehouse* engine here, not a rewrite of the harness (CORRECTION 35) |
| Own backtest harness | S1 ✅ | You own fill/look-ahead logic — the integrity story you can defend in interview |
| **PIT data discipline, walk-forward CV, engine-parity gate** | **S1 ✅** | **The Wall, sealed OOS vault, overfitting ledger — the anti-overfitting spine** |
| DuckDB + partitioned Parquet | S1 ✅ | Data spine (shared with AFC) |
| Free-first data (🆕 spike-selected: Stooq / Tiingo Starter / Alpaca Basic; Alpha Vantage, Finnhub, SEC EDGAR) | S1 ✅ | Price, fundamentals, dilution/8-K events; 🆕 vendor-licence and source-verification discipline (§5.4) |
| Pydantic v2 | S1 ✅ | Config + structured LLM outputs |
| Streamlit | S1 ✅ | Research dashboard + live monitor |
| Ollama / local open-weight LLM | S1 ✅ | **Privacy routing — "LLM behind the Wall"; trading data never leaves the machine** 🆕 *(superseded — CORRECTION 68, via C70; see the §10 provider note)* |
| DeepEval + pytest | S1 ✅ | CI eval gate |
| Docker, GitHub Actions | S1 ✅ | Production standard |
| **dbt + tests** | **S2** | **Feature/universe models over PIT market data** |
| **Data contracts (Great Expectations)** | **S2** | **Quality gates on ingested market/fundamental data** |
| **Airflow** | **S2** | **Idempotent PIT ingestion → medallion layers** |
| **`signalcore` versioned, tested primitives library** | **S2** | **The DE/AE evidence beneath the trading system (shared with AFC)** |
| **Medallion lakehouse (bronze→silver→gold)** | **S2** | **Market-data platform architecture** |
| **Terraform + AWS** | **S2** | **Reproducible infra** |
| NautilusTrader (LGPL-3.0) | S2 → S3 | Event-driven engine; backtest→live with no code change (true parity) |
| **FIX protocol** 🆕 | **S2** | **`FixBroker` adapter vs. a local simulator; session + application layer; interface-parity with the REST brokers (§5.5)** |
| **Time-series database (ONE of QuestDB / TimescaleDB / ClickHouse)** 🆕 | **S2** | **Backend behind `signalcore.data`; benchmarked vs. DuckDB with the decision recorded in an ADR. kdb+/q = reading literacy only (§5.5)** |
| **Bitemporal PIT storage (valid time + transaction time)** 🆕 | **S2** | **Look-ahead enforced as a storage constraint; restatement-replay test asserts historical results are bit-identical (§5.5) — the highest-value item of the four** |
| **Event-driven design + measured latency budgets** 🆕 | **S2** | **Per-hop budget with p50/p95/p99, backpressure policy, replay determinism, idempotent order handling. ⚠️ Swing/intraday cadence — NOT HFT, never presented as such (§5.5)** |
| scikit-learn, statsmodels, SHAP | S3 | Calibrated classifier / factor importance — **earned-overlay only** (ships only if it beats base-rate) |
| Alpaca (paper → live), Schwab/TOS | S3 | Execution adapters; paper and live share one API |
| **LangGraph** | **S3** | **Paper → live agent orchestration + verifier agent before the gate** |
| **HITL sign-off + kill-switch** | **S3** | **MANDATORY — the one genuinely irreversible path in the portfolio** |
| **Agentic evals (Tool Correctness = 1.0, Task Completion > 0.8) + Arize Phoenix** | **S3** | **Published trajectory tracing — the execution-safety proof** |


> **Honest gap:** trading/backtesting infrastructure has **no matching roadmap certification** — the defensible artifact (integrity spine + published evals + kill-switch) *is* the signal. Build it; don't look for a cert.

> **🆕 Amendment (roadmap v10.0 CORRECTION 15):** confirmed by a dedicated research pass — live trading-systems postings gate on **FIX · a time-series database · event-driven design · Linux · Python/C++ · Terraform**, and **no finance certification appears as a requirement**. The four 🆕 S2 rows above are the market-infrastructure layer that opens that lane; their architecture is specified in `CRUCIBLE_SCOPE_v1_0_FULL_PRODUCTION.md` §5.5, which is authoritative. The only credential worth taking here is **OMSCS `CS 7646 — Machine Learning for Trading`** as a $0-marginal free elective — a transcript line, not a badge.

> **🆕 Positioning (v10.0 CORRECTION 15):** Crucible is **systematic-trading systems engineering, not quantitative research.** It carries genuine quant-research *hygiene* (sealed OOS vault, walk-forward CV, purged k-fold + embargo, overfitting ledger) but its signals are rule-based technical setups, not statistically derived factors. Lead with **execution-safety and market-data engineering**; never let it be entered into a quant-research comparison it does not claim.

---

## Production README Standard

> **Cross-Project Standard:** Every project README includes a Mermaid architecture diagram, a **C4 Context diagram (+ Container on lead flagships)**, a **`docs/adr/` ADR set**, a Dockerfile, an evaluation-metrics table, a 15–30s demo GIF, and a "What I Learned" section.

### README Presentation Order — ① Production · ② Cost · ③ Architecture

> **🆕 Roadmap v10.0 CORRECTION 18.** The README **leads with these three headings, in this order**, and every résumé bullet written beneath this project answers one of the three. Anything answering none is cut. **This adds no artifact and removes none** — every element in the standard above still ships; only the order they are met in, and the language on top, changes. Cost to adopt: **$0**.

> ⚠️ **No P&L, no returns, no account figures, no equity curves — ever.** Methodology and risk control only, per the standing rule that financial figures are never recorded in public documents. A backtest chart that implies performance is a performance claim.

| # | Heading | What goes under it | What does *not* |
|---|---------|--------------------|-----------------|
| **①** | **Production** | The paper→live execution path with kill switches, monitoring, and reconciliation of *intended vs filled*. State what runs unattended, what halts it, and what is watched. | A stack list is not a production claim. If nothing depends on it and nothing watches it, it is not in production — say so and move the content to Architecture. |
| **②** | **Cost** | Compute cost per backtest sweep, data-feed cost, and sweep efficiency (results per compute-hour). This is the honest Cost axis for a research system — not trading outcomes. | A number with no mechanism. And never a speed/cost win without its reliability disclosure — state the SLA the change held to. A win that hides a regression is the bait-and-switch reviewers watch for. |
| **③** | **Architecture** | Multi-timeframe design, execution and risk-control ADRs, C4 Context + Container, and the `signalcore` boundary (primitives in, strategy logic out — see `Shared_SignalCore_Boundary_Spec_v1_5.md`). | Diagrams shown without the decision behind them. The ADR is what turns a diagram into evidence of judgement. |

**Everything else in the standard follows these three** — evaluation-metrics table, 15–30s demo GIF, "What I Learned", Conventional Commit history. Order changes; content does not.

**Résumé bullets beneath this project:** `Action + What + Outcome + Proof`, carrying the three senior components — *a named metric against a baseline · the method · the scope*. Cap at **4–6 bullets**; if a bullet cannot answer *"so what?"* quickly, cut it.

> **Honesty discipline (binds above the formula).** Use numbers **only when they can be defended in an interview**. Where a metric cannot be shared, substitute scale and reliability outcomes — tables, jobs, refresh cadence, incidents, users. **Never invent a figure to fill the shape**; a fabricated metric is a failed technical screen with extra steps.

> **📄 Diagrams stay in the repo.** The Mermaid and C4 diagrams render natively on GitHub and belong in this README. They must **never** be pasted onto a résumé — ATS parsers skip images entirely, which is a documented failure mode on data-engineering résumés. The résumé carries the *text* of the architecture (named components, deploy path, contracts) and a link here.

---

## 📚 Courses & Certifications — take-order table (v10.0 reference)

*Synced to roadmap **v10.0** (through CORRECTION 72) — 🆕 **re-synced by CORRECTION 73** (13 Dec 2026). **The table is ordered: take them top to bottom.** Numbering is continuous across all three stages — #1 is the next thing to start, not the first item of an unordered list. **One master order, filtered to this project:** stage first (S1 → S2 → S3); inside a stage, beginner before intermediate before advanced, except where the roadmap already rules otherwise — a pull-forward (dbt Fundamentals in plan Weeks 5–6 and the dbt Certified Developer Path from Week 11, CORRECTION 56; Pre-processing in S1 per the Build Progression), a stated prerequisite, or an exam placed straight after the course that prepares it. **Level** is the provider's own label where marked (P), otherwise inferred from prerequisites and content; exams and books carry none. Progress lives in the roadmap's done-cells and is not copied here, so this table cannot drift from it. Names match the roadmap's stage tables. 🎖️ = committed certification; ⏸️ = conditional, taken only on a named trigger and **never stacked**; 🔭 = watchlist, 0 hours. **All certifications are self-funded — seven committed ≈ $904** (the Claude exam moved to conditional — CORRECTION 50; was eight ≈ $1,029); ceiling ≈ $1,594 with one Claude exam, ≈ $1,719 with both. The shipped production-grade project is the primary hiring signal — certs are tiebreakers.*

### 🎓 Take-order — Crucible (autonomous execution research)

| # | Course / Certification | Source | Cost | Stage | Level | Why here, in this position |
|---|---|---|---|---|---|---|
| 1 | Python for Everybody Specialization | Coursera · U. Michigan | Free (audit) | S1 | Beginner | Language floor. |
| 2 | Mode Analytics SQL Tutorial | Mode | Free | S1 | Beginner | SQL over DuckDB — the lakehouse is queried in SQL. |
| 3 | Introduction to Git and GitHub | Coursera · Google | Free (audit) | S1 | Beginner | Branch → PR → self-review. |
| 4 | uv — Python Packaging & Environments | Astral docs + Sweigart quickstart | Free | S1 | Beginner | Before the first commit. |
| 5 | Pre-Commit Hooks — Molin four-part series | Blog series | Free | S1 | Beginner | Hooks before history. |
| 6 | Architecture Documentation: C4 + ADR | c4model.com + AWS Prescriptive Guidance | Free | S1 | Intermediate | Before the execution and risk-control ADRs are written. |
| 7 | Docker for Beginners with Hands-on Labs | KodeKloud | Free | S1 | Beginner | Reproducible backtest environment. |
| 8 | dbt Fundamentals | dbt Labs | Free | S2 row 5 · taken in S1, plan Weeks 5–6 (C56) | Beginner | Modelling the PIT lakehouse. |
| 9 | CS50: Introduction to Computer Science | edX · Harvard | Free | S1 | Beginner | CS fundamentals behind the event-driven engine (§17); runs in the background. |
| 10 | CS50P — Introduction to Programming with Python | HarvardX | Free | S1 | Beginner | **Testing discipline first** — an integrity spine that isn't tested isn't an integrity spine. |
| 11 | AI Python for Beginners | DeepLearning.AI | Free | S1 | Beginner | LLM basics for the research loop. |
| 12 | Building with the Claude API | Anthropic Academy | Free | S1 | Intermediate | Structured outputs — the analyst returns typed objects, never free text. |
| 13 | MCP: Build Rich-Context AI Apps — primer | DeepLearning.AI / Anthropic Academy | Free | S1 | Intermediate | Primer before MCP — Advanced. |
| 14 | dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)* | dbt Labs | Free | S2 row 6 · starts plan Week 11 (C56) | Advanced | AE depth on the same lakehouse. |
| 15 | IBM Generative AI Engineering PC (16 courses) | Coursera · IBM | Coursera Plus | S1 · starts Month 4 (C56) | Beginner (P) | Phase 1 AI loop (§17) — LLM SDK, structured outputs, evaluation. |
| 16 | Improving Accuracy of LLM Applications | DeepLearning.AI | Free | S1 | Intermediate | Eval-from-scratch, ahead of the agentic eval targets. |
| 17 | Building & Evaluating Advanced RAG | DeepLearning.AI | Free | S1 | Intermediate | Faithfulness vocabulary for the analyst's reports (§17). |
| 18 | MITx 6.00.1x — CS & Programming with Python | edX · MIT | Free (audit) | S1 | Intermediate | CS foundations; background track. |
| 19 | Statistics with Python Specialization — Inferential module first | Coursera · U. Michigan | Coursera Plus | S1 (elective) | Intermediate | Elective, needed here — walk-forward, bootstrap CIs and multiple-comparison control (§17). |
| 20 | 🆕 **Machine Learning Specialization (Andrew Ng)** — full *(CORRECTION 48)* | Coursera · DeepLearning.AI / Stanford Online | Coursera Plus | S1 (AFC-scoped, C48) | Beginner | Only for the S3 ML overlay (Full-Production §8, earned-overlay) — the same course AFC takes; no second ML course. |
| 21 | ⏸️ Conda Basics + official conda intro | Anaconda Learning | Free — **CONDITIONAL** | S1 | Beginner | Only if Crucible grows heavy numerical / CUDA / compiled dependencies; every other project stays uv-only. |
| 22 | 🎖️ **AI-901** Azure AI Fundamentals | Microsoft · Pearson VUE | **$99** ✅ | S1 · Q2, plan Weeks 13–14 (C58) | — | Take once S1 build work is underway. 🆕 *C58: exam in Q2, plan Weeks 13–14.* |
| 23 | ⏸️ **AB-620** AI Agent Builder Associate | Microsoft | ~$165 — **CONDITIONAL** | S1–S2 | — | **Not by default.** |
| 24 | SQL for Data Science | Coursera · UC Davis | Coursera Plus | S2 | Beginner | SQL depth for the market-data lakehouse. |
| 25 | PostgreSQL for Everybody + use-the-index-luke.com | Coursera · U. Michigan + web | Free (audit) | S2 | Intermediate | The PIT market-data lakehouse. |
| 26 | ⚡ Dataframe Engine Boundary — Polars-first pipelines | Polars User Guide (roadmap S2 row 6.5) | Free | S2 | Intermediate | **Before the lakehouse migration** — PIT-safe joins and Parquet IO are its first job. |
| 27 | Astronomer Academy — Airflow 101 + DAG Authoring | Astronomer | Free | S2 | Intermediate | Scheduling sweeps and paper runs. |
| 28 | Apache Kafka 101 | Confluent Developer | Free | S2 | Beginner | Streaming literacy for the real-time live path (§17, Phase 2–3). |
| 29 | Terraform Fundamentals | HashiCorp Developer | Free | S2 | Beginner | Infrastructure for the paper/live path. |
| 30 | 🎖️ **DP-700** Fabric Data Engineer | Microsoft | **$165** ✅ | S2 | — | After the S2 lakehouse exists. |
| 31 | DeepLearning.AI Data Engineering PC (with AWS) | Coursera · DeepLearning.AI + AWS | Coursera Plus | S2 | Intermediate (P) | The AWS DE spine; DEA-C01 follows it. |
| 32 | 🎖️ **AWS DEA-C01** Data Engineer Associate | AWS | **$150** ✅ | S2 | — | Deploy-target credential. |
| 33 | Docker & Kubernetes Masterclass | Coursera · Packt | Coursera Plus | S2 | Intermediate | Phase 2–3 infrastructure — the multi-service paper/live stack (§17). |
| 34 | Databricks Academy — Data Engineering with Spark | Databricks | Free | S2 | Intermediate | Spark literacy for sweep-scale work. |
| 35 | ⏸️ Lakehouse slot — **take exactly ONE**: DP-750 / SnowPro Core / Databricks DE | Microsoft / Snowflake / Databricks | $165–200 — **CONDITIONAL** | S2 | — | Deferred — target-employer stack decides. |
| 36 | 🆕 IBM AI-Native Data Engineering PC | Coursera · IBM (CORRECTION 43) | Coursera Plus | S2 | Intermediate | ***Reproducible Training Data and ML-Ready Data Pipelines* is the single most on-target course in the roadmap for this project** — point-in-time correctness, leakage and contamination detection, dataset versioning and release control. The sealed OOS vault and overfitting-budget ledger stated as curriculum. |
| 37 | Finance-domain optionality — SIE (FINRA) · BMC (Bloomberg) | FINRA · Bloomberg | $100 · $149 — optional | S2 (optional, never canon) | — | Optional: SIE covers market structure and the short-sale rules behind `signalcore`'s Rule 201 check. |
| 38 | 🔭 Rust for Data Engineering | Coursera · Pragmatic AI Labs | Coursera Plus — **WATCHLIST** | S2 | — | 🔭 Trigger (4) only: the live path shows a real latency or memory-safety requirement. |
| 39 | Agentic AI (Andrew Ng) | DeepLearning.AI | Free | S3 | Intermediate | Opens S3 — agent patterns before the Phase 2 paper agent. |
| 40 | Claude Code: A Highly Agentic Coding Assistant | DeepLearning.AI · Anthropic Academy (Claude Code in Action) | Free | S3 | Beginner | The planner/reviewer harness this portfolio is built with, used properly — context management, MCP, parallel instances, diff review before merge. |
| 41 | Agent Skills with Anthropic | Anthropic Academy | Free | S3 | Beginner | Reusable analyst capability. 🆕 *C70: lands as this project's first-party S3 skills layer — see Full-Production §6.3a.* |
| 42 | MCP — Advanced Topics (full) | Anthropic Academy | Free | S3 | Intermediate | Tool exposure with a hard write boundary. |
| 43 | Evaluating AI Agents | DeepLearning.AI | Free | S3 | Intermediate | Powers the published agentic gates — Tool Correctness = 1.0, Task Completion > 0.8. |
| 44 | AI Agents in LangGraph | DeepLearning.AI | Free | S3 | Intermediate | **The HITL pattern behind the mandatory sign-off gate**. |
| 45 | LangChain Academy (LangGraph + LangSmith) | LangChain | Free | S3 | Intermediate | Tracing the paper-trading crew. |
| 46 | Automated Testing for LLMOps | DeepLearning.AI | Free | S3 | Intermediate | Regression gates on the research loop. |
| 47 | 🎖️ **Databricks GenAI Engineer Associate** | Databricks | **$200** ✅ | S3 | — | Optional. |
| 48 | ⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)* | Anthropic · Pearson VUE | **~$125 each** ⚠️ | S3 | — | Every Claude exam requires Claude Partner Network access. If it arrives (incl. an employer joining): **CCDV-F first**, **CCA-F** after — the natural pick when working at an Anthropic partner. **Domain 1 maps directly to the workflow-vs-agent distinction this project turns on.** |
| 49 | OMSCS CS 7646 — Machine Learning for Trading | Georgia Tech OMSCS (degree elective) | OMSCS tuition — $0 marginal | Degree track · Spring 2028+ | Advanced | Degree track, Spring 2028+: the accredited finance-ML layer (C48) — $0 marginal. |

> 🆕 **Course map (CORRECTION 73).** Every course in the roadmap is mapped to the projects whose skills it builds; a course missing here is used by another project, not dropped. The master order, the project × course matrix, the items deliberately left unmapped and the row-by-row audit of this re-sync are in [`revisions/C73_COURSE_TAKE_ORDER_MAP.md`](../revisions/C73_COURSE_TAKE_ORDER_MAP.md).

> **🎯 Stage 3 deliverable (CORRECTION 8):** ADR set + C4 diagram + **architecture-defense rehearsal** — present and defend the design against a reviewer, mirroring the FDE panel format.

**Focus thread:** PIT lakehouse → `signalcore` tested library → backtest behind The Wall → pre-registered gates → paper → live agent with verifier + human sign-off + tested kill-switch.

> **Honest gap:** trading/backtesting methodology has no matching roadmap certification — the repo, the sealed-vault discipline and the published eval results are the signal.

> **Cert discipline (v10.0):** the shipped, production-grade project is the primary hiring signal; certs are tiebreakers. Platform certs are a **conditional menu — take exactly ONE**, matched to a concrete apply-list's stack. Keyword-density is a negative signal.
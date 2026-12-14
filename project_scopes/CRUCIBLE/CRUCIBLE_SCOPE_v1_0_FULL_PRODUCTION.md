# 🔥 CRUCIBLE — Full Production Scope v1.0  (🏁 EXECUTION-SAFETY FLAGSHIP)

## Strategy-Agnostic Multi-Timeframe Research-to-Execution Platform
## "Strategies earn their way to real capital — and a human always holds the last switch"

> **Companion:** `CRUCIBLE_SCOPE_v3_1_STAGE1.md` — the Stage-1 build sheet (Phase 1: backtest engine + integrity spine, with code and week-by-week tasks). **This document is the end-state architecture** for the full S1 → S3 arc. It is design-level, not code-level, and is **authoritative for the S2 lakehouse and the S3 paper→live agent architecture**.

**Document Version:** 1.0 (new — created under roadmap v10.0.)
**Status:** 📋 DRAFT — v10.0-aligned. S2–S3 layers build progressively; the live-execution path is gated behind everything else.
**Last aligned:** v10.0 (2026 Market Realignment).
**Last Updated:** August 10, 2026 (CORRECTION 26 propagation). · 🆕 October 1, 2026 (roadmap v10.0 **CORRECTION 45** — §6.1a order-intent classification + §6.5 stop-and-reverse ruling; additive, same version) · 🆕 follow-up: boundary-spec references repointed to `_v1_5`; Rule 201 check sourced from `signalcore.shortsale`. · 🆕 October 13, 2026 (roadmap v10.0 **CORRECTION 63** — free price sources corrected per Stage-1 v3.1 §5.4: data-flow node, data-sources row, skills row; SPDR snapshots private; additive, same version) · 🆕 December 9, 2026 (roadmap v10.0 **CORRECTION 70** — data placement & warehouse ruling; §6.3 and provider rows annotated (C68); new §6.3a skills layer; harness sentence annotated (C69); additive, same version) · 🆕 December 13, 2026 (roadmap v10.0 **CORRECTION 73** — course take-order re-synced and grouped by stage (every roadmap course this project uses, easy → advanced inside each stage, C50/C66 fixes); additive except the re-synced course table, same version)

---

## 🎯 v10.0 ROADMAP ALIGNMENT & STAGE-EVOLUTION ARC — AUTHORITATIVE

> **This block governs.** Where anything below it conflicts, **this block wins.**

**Aligned to:** Career Roadmap **v10.0 (2026 Market Realignment)**.

**Governing model:** **3 stages, not 5.** The retired 14-month "ML Engineer" stage is now an **embedded ML-literacy module inside Stage 3** (earned-overlay — ships only if it beats the baseline). The destination title is **Applied AI Engineer → Forward Deployed Engineer (FDE)**; the retired "Senior LLM Engineer" title is dropped. **This project is ONE system that evolves across stages — never rebuilt per stage.**

**Portfolio role:** 🏁 **Flagship (lead)** — the **execution-safety flagship**, aimed at NY-fintech FDE demand. In v10.0, **flagship vs supporting = size & emphasis, not a quality tier — every project is production-grade.** **Build priority: DataVault → PolicyPulse → Crucible.** Crucible is a lead flagship, *not* the first build.

**Stage-evolution arc:**

| Stage | Theme | This project's layer |
|---|---|---|
| **S1** | Foundation (GenAI-first core) | Backtest engine + **integrity spine** — The Wall, sealed OOS vault, overfitting ledger, PIT data, walk-forward CV, engine-parity gate, 3-gate pipeline (swing-first on-ramp) + AI research loop behind The Wall. |
| **S2** | DE/AE hardening | **Market-data lakehouse** — PIT ingestion → medallion layers → feature/universe **dbt models with tests** + contracts + Airflow; **`signalcore`** as a versioned, tested primitives library (the DE/AE evidence beneath the trading system). |
| **S3** | Applied AI (agentic + eval) | **Paper → live agent** — mandatory **human sign-off + kill-switch**, "LLM behind the Wall", verifier agent before the HITL gate, published agentic evals (Tool Correctness = 1.0, Task Completion > 0.8) + Phoenix trajectory tracing. |

- **Every project's S2 adds:** ingestion → **dbt-tested models (CI-gated)** → **data contracts** (Great Expectations) → warehouse/lakehouse → **Airflow** (idempotent runs) → Docker/**ECS** → monitoring + written **postmortem** → **semantic/metrics layer**.
- 🆕 **Data placement & warehouse (roadmap v10.0 CORRECTION 70).** The *warehouse/lakehouse* step above is **named per project, not assumed**: only **DataVault** runs a cloud warehouse — **Snowflake**, as a second dbt target for its S2 gold marts beside DuckDB; every other project stays on local **DuckDB / Postgres**, and its ADR says why. Three data classes decide where data lives: **synthetic** → public repo + CI · **licensed / private** (vendor terms forbid redistribution, or the owner's own personal data) → private local store — gitignored or a private repo — never committed or displayed raw · **regulated real** (participant data) → never leaves the employer's environment and never lands in a personal account or warehouse. For LLM routing, licensed and personal data run as `data_class="real"` (CORRECTION 68: Claude API or Azure OpenAI only). **This project:** price bars (Tiingo Starter — internal use only; Alpaca), SSGA holdings snapshots (§5.2) and broker paper/live account data are licensed or private → **private local DuckDB + Parquet lakehouse**; the public repo ships code, schema, tests and synthetic fixtures; **no cloud warehouse** — walk-forward and Optuna loops re-read the same bars, so local Parquet is faster and free at this size. No P&L, returns or account figures in any public artifact.
- **Every project's S3 adds:** RAG/agentic layer + **three-layer eval** (per-query metrics · trajectory tracing · drift vs frozen golden set) + **observability (Arize Phoenix, OTel-native, free)** + MCP + **HITL** on irreversible actions.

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

**Identity note (v10.0):** roadmap v10.0 labels Crucible an *intraday* execution platform; this scope's **multi-timeframe, swing-first** on-ramp is retained as the lower-risk Phase-1 path, with intraday plugins as later phases. Recommend reconciling the roadmap wording to **"multi-timeframe (swing → intraday)"**.

**Relationship to AFC:** AFC = **read-only** small-cap swing *research* (epistemic safety — faithfulness). Crucible = liquid *execution* (consequential safety — money moves). ~70% shared engineering spine via **`signalcore`**; see `Shared_SignalCore_Boundary_Spec_v1_5.md`. *(🆕 reference updated from `_v1_3`, October 2026)*

**🆕 Environment & packaging (v10.0 CORRECTION 13):** **uv (Astral)** is the default package/env manager across every project — committed `uv.lock`, `uv sync --frozen` in CI/Docker for byte-reproducible installs. **Conda is a conditional for Crucible *only*:** adopt it **only if** the stack grows heavy compiled numerical / GPU backends (TA-Lib, CUDA/cuDF, MKL/BLAS-linked scientific wheels) where Conda's binary channels beat PyPI wheels; otherwise stay uv-only. Source: Anaconda's free *Conda Basics* (the *cert* is paid-gated — learning evidence, not a recruiter credential). Never mix resolvers in one environment.

---

## 1. Executive Summary

Crucible is the portfolio's answer to the hardest question an Applied-AI/FDE interviewer can ask: **"What happens when your agent is wrong and the action can't be undone?"**

Every other project in the portfolio has a reversible failure mode. A bad RAG answer gets corrected. A bad extraction gets re-run. A bad reconciliation gets quarantined. **Crucible's live path spends real money in a market that will not give it back.** That asymmetry is the entire point of the project: it exists to demonstrate that the builder knows the difference between an agentic *workflow* and an autonomous agent with consequences — and engineers accordingly.

**The one-sentence claim:** *"I built an autonomous trading system where the agent can do everything except the one thing that matters — and I can prove, with published evals and a trace, that the human sign-off and the kill-switch actually hold."*

### What the End State Proves

| Capability | Evidence a reviewer can check |
|---|---|
| **Trade-off awareness** | Own harness (S1) → NautilusTrader (S2/S3) with the migration rationale written down; swing-before-intraday sequencing justified by risk, not preference |
| **Failure handling** | Kill-switch tested under adversarial conditions; engine-parity gate; sealed OOS vault opened exactly once |
| **Intellectual honesty** | **Overfitting ledger** — a public record of every strategy that *failed* its gates. Rare, and the most credible artifact in the repo |
| **Safety engineering** | Mandatory HITL on the live path; verifier agent; "LLM behind the Wall" (the model never sees OOS data) |
| **Data engineering** | PIT market-data lakehouse + `signalcore` as a tested, versioned library |

> **The counter-intuitive selling point:** a portfolio trading project that reports **losses honestly and documents rejected strategies** is far more credible than one showing a suspiciously smooth equity curve. Success here is measured in **process, not P&L**.

---

## 2. Vision: From Backtest Harness to Governed Execution Platform

| | **Stage 1 (build sheet)** | **End state (this document)** |
|---|---|---|
| **Engine** | Own harness — you own fill/look-ahead logic | **NautilusTrader** — event-driven, backtest→live with no code change |
| **Data** | Parquet + DuckDB, free-first sources | **PIT medallion lakehouse**, contract-tested, Airflow-orchestrated |
| **Primitives** | Functions in the repo | **`signalcore`** — versioned, tested, semver'd library shared with AFC |
| **Strategies** | Swing (SW-A/SW-B) | Strategy-agnostic plugins; **intraday added only after swing clears all gates** |
| **AI** | Research loop behind The Wall | **Agent proposes → verifier checks → human signs → execution**, fully traced |
| **Execution** | None | Paper (Alpaca) → **live, micro-sized, kill-switched** |
| **Safety** | The Wall + OOS vault | **Defense in depth**: verifier + HITL + kill-switch + position/loss limits |

---

## 3. The Integrity Spine (S1 — carried through every stage)

This is the part most portfolio trading projects skip, and it is the reason this one is credible.

| Control | What it does | Why it matters |
|---|---|---|
| **The Wall** | Strict separation between research data and out-of-sample data. **The LLM never sees OOS data** — not in a prompt, not in a summary, not in a metric | An LLM that has seen the test set has invalidated the test. This is the single most common silent failure in AI-assisted trading research |
| **Sealed OOS vault** | Out-of-sample period is cryptographically sealed and opened **exactly once**, at the end, on the record | Prevents the "just one more look" iteration that turns OOS into in-sample |
| **Overfitting ledger** | Public, append-only record of every strategy tested — **including the failures** — with the gate it died at | Turns survivorship bias into a published artifact. This is the anti-cherry-picking control |
| **PIT (point-in-time) data** | Every input as it was known *at that moment* — self-built PIT GICS sector map, restated fundamentals handled | Look-ahead bias is the default failure of naive backtests |
| **Walk-forward CV** | Rolling train/validate windows, never a single split | Single-split results are noise |
| **Engine-parity gate** | Own harness and NautilusTrader must agree on the same strategy within tolerance before migration | Proves the migration didn't silently change semantics |
| **3-gate pipeline** | Backtest gate → paper gate → live gate; each has explicit, pre-registered pass criteria | Strategies **earn** their way to capital; nothing is promoted on vibes |

> **Pre-registration discipline:** gate criteria are written down **before** the test runs. Moving the goalposts after seeing results is the failure mode this controls for.

---

## 4. Platform Architecture (end state)

```mermaid
flowchart TB
    subgraph DATA[S2 — PIT Market-Data Lakehouse]
      SRC[Free price source chosen at spike<br/>Stooq · Tiingo · Alpaca · AV top-up<br/>SEC EDGAR · SPDR holdings private]
      BR[(🥉 Bronze — raw, append-only, PIT-stamped)]
      SI[(🥈 Silver — conformed bars, corp actions,<br/>PIT GICS map)]
      GO[(🥇 Gold — feature/universe marts)]
      SC[[signalcore<br/>versioned tested primitives]]
    end

    subgraph RESEARCH[S1 — Research, behind The Wall]
      W{{🧱 The Wall}}
      BT[Backtest engine]
      LEDGER[(📓 Overfitting ledger)]
      VAULT[(🔒 Sealed OOS vault)]
      LLM[🤖 AI research loop<br/>analyzes IS results only]
    end

    subgraph EXEC[S3 — Execution]
      AG[🤖 Agent — proposes orders]
      VER[✅ Verifier agent<br/>checks against rules + limits]
      HITL{{👤 MANDATORY human sign-off}}
      KS[[🛑 Kill-switch]]
      PAPER[Alpaca paper]
      LIVE[Alpaca live · Schwab/TOS<br/>micro-sized]
    end

    PHX[🔭 Arize Phoenix<br/>trajectory tracing]

    SRC --> BR --> SI --> GO --> SC
    SC --> BT
    GO --> W
    W -->|in-sample only| BT
    W -.->|NEVER| LLM
    BT --> LEDGER
    BT -->|passed all gates| VAULT
    BT --> LLM
    LLM --> BT

    SC --> AG
    AG --> VER --> HITL
    HITL -->|approved| PAPER
    PAPER -->|paper gate passed| LIVE
    HITL -->|rejected| AG
    KS -.->|halts| AG
    KS -.->|halts| LIVE
    AG --> PHX
    VER --> PHX
```

---

## 5. S2 — The Market-Data Lakehouse (the DE/AE evidence)

This layer is what makes Crucible legible to a **data-engineering** interviewer, not just a quant one.

### 5.1 Medallion Layers

| Layer | Contents | Guarantee |
|---|---|---|
| **Bronze** | Raw vendor payloads exactly as received, **stamped with the wall-clock time they were retrieved**. Append-only. | Replayable: any historical research run can be reproduced from raw |
| **Silver** | Conformed OHLCV bars, corporate-action adjustments, **self-built PIT GICS sector map** from SPDR holdings snapshots, restated-fundamental handling | One clean, PIT-correct view — "as known on date T" |
| **Gold** | Feature marts, universe-membership marts, cross-sectional rankings as of `ctx.t` | Business-ready for strategies; no look-ahead by construction |

> **PIT is the whole point of the bronze layer here.** A vendor that silently restates history will destroy a backtest. Retrieval-time stamping plus append-only bronze means you can always answer *"what did we actually know on that date?"* — which is exactly the question a look-ahead-bias audit asks.

### 5.2 dbt Models & Blocking Tests

| Test | Why it exists |
|---|---|
| No bar timestamped after its retrieval stamp | **The look-ahead assertion** — the most important test in the lakehouse |
| Universe membership is PIT-correct (no future constituents) | Survivorship-bias control, enforced in CI |
| Corporate actions applied exactly once (no double-adjustment) | Silent double-adjustment is a classic returns-inflation bug |
| Bar continuity / gap detection per symbol | Missing bars silently change signals |
| `accepted_values` on sector codes | PIT GICS map integrity |

### 5.3 `signalcore` — Primitives as a Library

The shared spine with AFC (~70% overlap). Treated as a **real library**, not a folder:

- Semantic versioning; breaking changes are breaking releases
- Its own test suite, `py.typed`, ruff/mypy, published changelog
- **Boundary contract** defined in `Shared_SignalCore_Boundary_Spec_v1_5.md` — status-neutral, ownership-explicit *(🆕 reference updated from `_v1_3`, October 2026)*
- Consumers (AFC, Crucible) pin versions; neither reaches into the other's internals

> **Why this reads as senior:** extracting shared primitives into a versioned, tested library — rather than copy-pasting between two projects — is exactly the "system design + trade-off awareness" signal that separates a portfolio from a pile of scripts.

### 5.4 Orchestration & Contracts

| Concern | Design |
|---|---|
| **Airflow** | Idempotent daily ingest; bounded-concurrency backfills; replay from bronze |
| **Great Expectations** | Contracts at bronze-in (schema, freshness, sane ranges) and silver-out (PIT invariants) |
| **Failure policy** | Contract violation → **fail the DAG, do not publish to gold**. A silently-wrong bar poisons every downstream backtest |
| **Monitoring** | Data freshness alerts, gap alerts, cost tracking; written postmortem on ≥1 real incident |

### 5.5 Market-Infrastructure Layer 🆕 *(roadmap v10.0 CORRECTION 15)*

**Why this subsection exists.** S5.1–5.4 make Crucible legible to a *data-engineering* interviewer. This layer makes it legible to a **trading-technology** interviewer — hedge funds, proprietary trading firms, and market-infrastructure fintechs. Live 2026 postings for trading-systems and market-data engineering roles gate on a consistent, narrow stack: **FIX protocol · KDB+ or another time-series database · low-latency messaging and event-driven design · Linux · Python/C++ · Terraform.** Notably, **no finance certification appears as a requirement** — the gate is the technical stack plus domain fluency. These four additions are what convert Crucible from *"a well-engineered backtester"* into **market-data infrastructure evidence**.

> **This is an additive layer on work already scheduled — not a new project and not new spend.** Each item attaches to a component that already exists in S2.

| # | Skill | What Crucible actually builds | The artifact that proves it |
|---|---|---|---|
| **1** | **FIX protocol** *(Financial Information eXchange)* | A `FixBroker` adapter implementing the **same `Broker` interface** as `AlpacaPaperBroker` / `SchwabLiveBroker`, exercised against a **local FIX simulator/acceptor** — never a production venue. Session layer (logon, heartbeat, sequence numbers, gap-fill, resend) and application layer (NewOrderSingle · ExecutionReport · OrderCancelRequest · reject handling). | A passing adapter-conformance suite proving **interface parity with the REST brokers**, plus an ADR on *"why FIX for venue connectivity and REST for retail brokerage."* The point is protocol literacy and interface discipline, **not** connecting real money over FIX. |
| **2** | **Time-series database** | Add a **dedicated TSDB** (QuestDB · TimescaleDB · ClickHouse — pick **exactly one**) behind the existing `signalcore.data` accessor, benchmarked head-to-head against the incumbent DuckDB + Parquet path on the project's real bar/tick volumes. Separately, acquire **kdb+/q reading literacy** — enough to read a `q` expression and discuss the columnar/time-series model in interview, not to build in it. | A published **benchmark table** (ingest throughput, as-of-join latency, storage footprint, query p95) and an ADR recording the decision *and the case for keeping DuckDB where it wins*. "I measured it and kept the simpler thing" is a stronger sentence than an unmotivated migration. |
| **3** | **Market-data ingestion with PIT correctness enforced at the storage layer** | Promote point-in-time correctness from a *test-and-accessor* guarantee to a **storage-level invariant**: **bitemporal modelling** — every record carries both a **valid time** (when the fact was true in the market) and a **transaction time** (when we learned it). Vendor restatements become new rows, never overwrites; `as_of(t)` becomes a property of the schema rather than a convention the caller must respect. | The existing **look-ahead assertion upgraded to a storage constraint**, plus a **restatement-replay test**: inject a vendor restatement, re-run a historical research window, and assert the original result is bit-identical. This is the highest-value item of the four — it is the exact failure mode that destroys backtests, and almost nobody demonstrates it. |
| **4** | **Event-driven design + measured latency budgets** | NautilusTrader already supplies the event-driven *engine*; this makes the **discipline explicit and owned** rather than inherited. Documented **latency budget per hop** (data-in → signal → risk check → order-out), **backpressure policy** under burst load, **replay determinism** (same event stream → identical decisions), and **idempotent order handling** on reconnect/duplicate ExecutionReports. | A **latency-budget table with measured p50/p95/p99**, an adversarial **replay-determinism test** in CI, and an ADR on the two-speed loop. ⚠️ **Honest scope:** this is *event-driven correctness at swing/intraday cadence* — it is **not** HFT, and must never be presented as low-latency trading engineering. Overclaiming here is worse than silence. |

**Sequencing.** All four are **S2**, layered onto components that already exist — the broker interface (5.x), the medallion lakehouse (5.1), the `signalcore.data` accessor, and the NautilusTrader migration. **Priority within S2, if hours are scarce: #3 → #4 → #1 → #2.** Item 3 strengthens the integrity spine that everything else rests on; item 4 is nearly free because the engine already provides the substrate; items 1 and 2 are the two that add genuinely new surface area.

**Boundary note.** None of these four belong in `signalcore`. FIX, the event loop, and latency budgets are **execution concerns — Crucible only**; AFC is read-only and never executes. The TSDB is a **backend behind** the `signalcore.data` accessor, never a dependency of it. The bitemporal contract *is* `signalcore.data`'s job and is specified there. See `Shared_SignalCore_Boundary_Spec_v1_5.md` (header version v1.5 — filename and header now match) §2, §4 and §7. *(🆕 reference updated from `_v1_3`, October 2026)*

---

## 6. S3 — The Execution Agent & Safety Architecture

### 6.1 The Layered Safety Model (defense in depth)

```
Agent proposes  →  Verifier checks  →  👤 HUMAN SIGN-OFF  →  Broker adapter  →  Market
                        ↓                     ↓                    ↓
                   rules + limits        can always say no     🛑 kill-switch
                                                                (halts everything)
```

| Layer | Control | Failure it catches |
|---|---|---|
| **1. Deterministic pre-checks** | Position limits, max daily loss, universe membership, market-hours check, duplicate-order guard | Agent proposes something structurally invalid |
| **2. Verifier agent** | Independent check of the proposal against the strategy's stated rules **before** the human sees it | Agent hallucinates a rationale or drifts from the strategy |
| **3. 👤 Human sign-off** | **MANDATORY on the live path. No exceptions, no "auto-approve if confidence > X."** | Everything the machine layers missed |
| **4. Kill-switch** | Single control that halts proposals and flattens/blocks execution. **Tested, not assumed** | The situation nobody modeled |
| **5. Micro-sizing** | Live starts at a size where being wrong is tuition, not damage | Bounds the blast radius of the unknown-unknown |

> **Why HITL is not negotiable here:** the roadmap's own taxonomy (per Anthropic's *Building Effective Agents*) distinguishes agentic **workflows** — control flow in predefined code — from **autonomous agents** with consequences. FormSense and AFC are workflows. **Crucible's live path is the one genuinely irreversible path in the entire portfolio.** Treating it identically to the others would be the single most damaging judgment error the portfolio could display.

### 6.1a Order-Intent Classification — risk-reducing vs risk-increasing 🆕 *(roadmap v10.0 CORRECTION 45, October 2026 — additive, same version)*

**Why this subsection exists.** A protective stop that fires while the human is away is an order nobody signed *at that moment*. Without a rule, that either violates "zero unsigned live orders" or forces a human to babysit every stop — and the obvious "safeguard" extension (reverse the position when the stop hits) would turn the agent's exit path into an unsigned *entry* path. This subsection closes the gap by classifying every order by **what it does to exposure**, not by who or what generated it.

| Class | What qualifies | Authorization | Examples |
|---|---|---|---|
| **Risk-reducing** | Moves the position **toward flat** and **can never open or flip** one: `abs(position_after) < abs(position_before)` and the sign never changes | **Pre-authorized** — signed *with* the parent entry (bracket legs) or by the kill-switch actor | The entry's bracket stop-loss and take-profit (one-cancels-other); a time-exit defined in the signed proposal; tightening a stop; kill-switch flatten-all |
| **Risk-increasing** | Opens, adds to, or flips a position, **or loosens an existing protection** | **Always a new proposal** → deterministic pre-checks → verifier → 👤 **human sign-off** | Any new entry; scaling in; **any reversal / stop-and-reverse**; widening or cancelling a stop |

**Binding rules.**
1. **Signature inheritance.** A signed entry proposal carries its bracket (stop, target, any time-exit) as part of the *same* signed object. When a bracket leg fires, it inherits the parent's signature — it is not an unsigned order. The §10 metric *"Unsigned live orders: Zero. Ever."* is measured on this definition: **every live order traces to a human signature — entries directly, protective legs through their parent.**
2. **The flip test is deterministic and lives in Layer 1.** An order classified risk-reducing whose quantity would take the position past zero is **rejected, not resized**. A sell of 200 against a 100-share long is a 100-share exit *plus* a 100-share short entry; the second half needs its own signature. The check runs in the Python core behind the Wall — never in an LLM, never in a UI layer (consistent with the AI SDK 7 decline above).
3. **Loosening is risk-increasing.** Moving a stop further from price, cancelling a bracket leg, or converting a stop into a reversal re-opens the sign-off requirement. Tightening a stop is risk-reducing — logged, not gated.
4. **Reversal is a strategy, never a safeguard** (§6.5). It is always risk-increasing.

**Testing (joins the adversarial suite — §6.2, §7):** inject an "exit" whose quantity exceeds the position → rejected; loosen a stop without sign-off → blocked; attempt a reversal through the exit path → blocked and logged; kill-switch flatten during an open bracket → bracket legs cancelled, position flat, no residual orders.

**ADR obligation:** recorded as its own numbered ADR in `docs/adr/` — *context:* the unsigned-stop gap and the stop-and-reverse proposal → *decision:* classify by exposure effect + signature inheritance → *consequences:* bracket legs may fire unattended; reversals never can. *Falsifier: revisit only if a live broker adapter cannot attach protective legs atomically to the entry (no native bracket/OCO support) — the ADR must then specify how those legs are submitted under the parent signature without a window of unprotected exposure.*

### 6.2 The Kill-Switch (design detail — because "we have one" is not evidence)

| Property | Requirement |
|---|---|
| **Reachability** | Triggerable without the agent's cooperation — the agent cannot veto or intercept it |
| **Scope** | Halts new proposals **and** blocks the broker adapter; optional flatten-all |
| **Persistence** | Survives process restart — a crash-loop must not reset it to "armed" |
| **Testing** | **Adversarial test suite**: kill during proposal, during human review, mid-order-submit, during a broker timeout |
| **Auditability** | Every activation logged with actor, timestamp, state at halt |
| **Default** | Fail-safe: on ambiguity, halt. Never fail-open |

### 6.3 "LLM Behind The Wall"

The agent uses an LLM for reasoning and explanation, **never** for unsupervised discovery on unseen data:

- The model analyzes **in-sample results only**; OOS is sealed from it
- Local **Ollama** by default — trading data and positions never leave the machine
- Provider-agnostic; cloud APIs only for public/synthetic scaffolding
- All outputs Pydantic-validated; no free-text order instructions ever reach a broker adapter

> 🆕 *(superseded — roadmap v10.0 CORRECTION 68 · ADR-0012, propagated by CORRECTION 70)* The in-sample aggregates come from licensed price data, so the model runs as `data_class="real"`: **Claude API (primary) → Azure OpenAI**, failing closed — not local Ollama, which is retired from the projects. "Cloud APIs only for public/synthetic scaffolding" now reads: Gemini, OpenRouter and OpenAI-direct only on public or synthetic data. The Wall itself — in-sample results only, OOS sealed — is unchanged. Text above kept as recorded.

### 6.3a 🆕 Skills layer — the analyst's procedure as a first-party skill *(roadmap v10.0 CORRECTION 70)*

Anthropic's 2025–26 guidance — *don't build a bespoke agent per use case; run one general agent loop and load domain expertise on demand* — applies to the research-analyst role, **never to the execution path**.

- **What becomes a skill:** the analyst's review procedure — how to read the in-sample aggregate report, which robustness checks to request, the overfitting-budget ledger rules, the structured-output format (`skills/strategy-review/`: `SKILL.md` + `references/` + `scripts/` that call the deterministic engine's report functions).
- **What never becomes a skill:** the Wall (what data the model may see), the kill-switch, the HITL sign-off, order-intent classification (§6.1a) and every limit. Those stay in code, permissions and the LangGraph state machine — a skill is instructions; instructions persuade, code enforces (CORRECTION 39 §11).
- **Measured:** the analyst eval runs skill-on vs skill-off on the frozen set, with faithfulness ≥ 0.9 either way. **Falsifier:** no measurable lift after one revision → the skill is removed.
- **Supply chain:** first-party only; an external skill is reviewed like a dependency and pinned by commit SHA (CORRECTION 65).
- **Provider boundary:** `ai/provider.py` loads skills itself (name and description up front, the body on demand) — no vendor-hosted runtime. *(Inferred from the Agent Skills spec; confirm at the Phase-2 spike.)*

### 6.4 Broker Adapters

| Adapter | Use | Rationale |
|---|---|---|
| `AlpacaPaperBroker` | **Paper gate (mandatory)** | API paper and live share one interface → true parity |
| `AlpacaLiveBroker` | Live | Same code path as its own paper |
| `SchwabLiveBroker` (TOS) | Live | Existing account; live-only (TOS paperMoney is desktop-only), inherits parity from Alpaca paper |
| `LocalSimBroker` | Fallback/testing | Replays data through the engine's fill model |

### 6.5 Stop-and-Reverse — declined as a safeguard, re-entered as a strategy hypothesis 🆕 *(roadmap v10.0 CORRECTION 45, October 2026)*

**Proposal evaluated (October 2026):** when the agent's long/short decision proves wrong and price runs the other way, automatically fire an order in the opposite direction to capture the move.

**Ruling:** the *protective* half is adopted as the bracket stop under §6.1a. The *reversal* half is **declined as a safeguard** and re-entered as a **backlog strategy hypothesis** — `SAR-on-stop`, specified in the Stage-1 build sheet §4.1 — that must clear the 3-gate pipeline like any other plugin.

**Why it is not a safeguard.**
- A reversal **adds exposure at the moment the system has just been shown wrong**. It is a second bet, commonly sized at double the original order, which works directly against Layer 5 micro-sizing.
- **The evidence is conditional.** Stop-loss rules reduce expected return when returns follow a random walk and add value only under momentum or regime-switching (Kaminski & Lo, *When Do Stop-Loss Rules Stop Losses?*, Journal of Financial Markets, 2014). A reversal is a stronger bet on that same momentum assumption; in range-bound markets every false flip is paid twice — the exit loss plus a new position facing the same chop.
- **Short-side frictions the paper gate cannot see:** the SEC **Rule 201** circuit breaker (a ≥10% decline from the prior close restricts short sales to prices above the national best bid for the rest of that day and the next — 🆕 computed once, for both projects, by `signalcore.shortsale.rule201_state`; Crucible owns what to do about it), borrow availability / locates, and borrow fees. Alpaca's paper environment does not simulate locates or borrow fees, so **a short-side strategy's paper gate is not, on its own, evidence of live executability** (see §11).

**If `SAR-on-stop` ever reaches the execution path:** every reversal entry is a **new risk-increasing proposal** → pre-checks → verifier → 👤 sign-off. It never auto-fires, never inherits the stopped trade's signature, and is never sized above the parent position.

> **Falsifier for the safeguard decline:** none — an automatic risk-increasing order contradicts the §6.1 HITL invariant by definition. The *strategy* hypothesis carries its own falsifier (Stage-1 build sheet §4.1). **Positioning:** consistent with the Skills note — the story is *"I evaluated a reversal rule and here is the ledger entry"*, never *"it generates gains."*

---

## 7. Agentic Evaluation (published, not claimed)

| Metric | Target | What it proves |
|---|---|---|
| **Tool Correctness** | **1.0** | The agent never called a tool it shouldn't have. On an execution path, anything below 1.0 is a defect, not a score |
| **Task Completion** | **> 0.8** | The agent reliably does the job it was given |
| **Verifier catch rate** | Measured on injected faults | The verifier layer actually earns its place |
| **Kill-switch latency** | Measured, adversarially | The safety claim is tested, not asserted |
| **HITL rejection rate** | Tracked over time | Honest signal about agent quality; a *rising* rate is information, not embarrassment |
| **Order-intent misclassification** 🆕 | **0** on the adversarial suite | No exit-path order ever opens, adds to, or flips a position (§6.1a — CORRECTION 45) |
| **Trajectory tracing** | **Arize Phoenix** (OTel-native, free) | Every decision inspectable end to end — no black-box execution |
| **Drift vs. frozen golden set** | Regression blocks merge | Prompt/model changes cannot silently degrade behavior |

> **Publishing the evals is the artifact.** Anyone can claim their agent is safe. Showing Tool Correctness = 1.0 with a Phoenix trace and an adversarial kill-switch suite is what a fintech FDE interviewer actually wants to see.

---

## 8. ML Overlay (S3 — earned-overlay, may never ship)

| Component | Baseline it must beat | Rule |
|---|---|---|
| Calibrated classifier (scikit-learn / statsmodels) | **Base-rate cohort performance** | If it doesn't beat base rates out-of-sample, **it does not ship** |
| SHAP factor importance | — | Explanation only; never a trading signal on its own |
| Sentiment/attention features (Wikimedia Pageviews, Google Trends; Reddit/X forward-capture) | Strategy without them | **Confirmation-only, promotion-gated** — never a primary entry trigger |

> **The discipline:** ML here is deterministic and auditable, and the LLM **analyzes only** — it never generates signals. "We tried ML, it didn't beat the base rate, so we cut it" is a stronger portfolio sentence than a fragile model that survives only in-sample.

---

## 9. Tech Stack: Production

| Layer | Technology |
|---|---|
| Language | Python 3.14+, SQL |
| Engine — S1 | Own harness (you own fill/look-ahead logic) |
| Engine — S2/S3 | **NautilusTrader** (LGPL-3.0) — event-driven; backtest→live, no code change |
| Param sweeps | VectorBT (exploration only), Optuna (walk-forward wrapper) |
| Storage | DuckDB + partitioned Parquet (medallion); S3 for bronze archive |
| **Time-series store** 🆕 | **ONE of QuestDB / TimescaleDB / ClickHouse** behind the `signalcore.data` accessor — benchmarked against DuckDB, decision recorded in an ADR (§5.5). **kdb+/q = reading literacy only**, not a build target |
| **PIT storage model** 🆕 | **Bitemporal** (valid time + transaction time); vendor restatements append, never overwrite; look-ahead enforced as a storage constraint, not a convention (§5.5) |
| Transformation | **dbt** (feature/universe models, tests, lineage) |
| Contracts | **Great Expectations** (PIT invariants) |
| Orchestration | **Airflow** (idempotent, backfillable) |
| Primitives | **`signalcore`** (semver'd, tested, shared with AFC) |
| Data sources | 🆕 Spike-selected free price source (Stage-1 v3.1 §5.4: Stooq bulk / Tiingo Starter / Alpaca Basic; Alpha Vantage compact top-up; Finnhub earnings calendar if free), **SEC EDGAR** (dilution + 8-K), SPDR holdings (PIT GICS, private store) — all free-first; no vendor rows in any repo |
| ML (earned-overlay) | scikit-learn, statsmodels, SHAP |
| Agents | **LangGraph** (Phases 2–3) |
| AI providers | **Ollama/Qwen3 (default, local)** → Gemini → Anthropic → OpenAI (config-selected) 🆕 *(superseded — CORRECTION 68, via C70; see §6.3)* |
| Brokers | **Alpaca** (paper + live), **Schwab Trader API** (live) |
| **Wire protocol** 🆕 | **FIX** via a `FixBroker` adapter against a **local simulator/acceptor only** — session + application layer; interface-parity with the REST brokers (§5.5) |
| Validation | Pydantic v2 (structured outputs + config) |
| Eval | DeepEval + pytest (CI gate); agentic evals published |
| Observability | **Arize Phoenix** (OTel-native, free) |
| Infra | Docker, **Terraform**, GitHub Actions CI |
| Dashboard | Streamlit (research + live monitor) |

---

## 10. Success Metrics (process, not P&L)

| Stage | Metric | Target |
|---|---|---|
| **S1** | Look-ahead assertion | Green, always |
| **S1** | OOS vault openings | **Exactly one**, at the end, on the record |
| **S1** | Overfitting ledger | **Every** tested strategy logged, including failures |
| **S1** | Walk-forward CV | No single-split results published, ever |
| **S2** | PIT invariants in CI | 100% pass; violations block merge |
| **S2** | Engine-parity gate | Own harness vs. NautilusTrader agree within tolerance |
| **S2** | `signalcore` | Semver'd, tested, changelog published; consumers pin versions |
| **S2** | Postmortem | ≥1 written, on a real incident |
| **S3** | **Tool Correctness** | **1.0** |
| **S3** | Task Completion | > 0.8 |
| **S3** | Kill-switch adversarial suite | 100% pass, latency measured |
| **S3** | **Unsigned live orders** | **Zero. Ever.** *(measured per §6.1a: protective legs inherit the parent entry's signature)* |
| **S3** | **Order-intent flip test** 🆕 | **100% pass**; zero exposure-increasing orders via the exit path (§6.1a) |
| **S3** | Live sizing | Micro — bounded blast radius |
| **S3** | Trajectory coverage | 100% of decisions traced in Phoenix |

> **Explicitly NOT a success metric: profit.** A portfolio project that claims alpha invites the interviewer to disbelieve everything else. This project claims **process integrity**, and process integrity is measurable.

---

## 11. Risk Mitigation

| Risk | Severity | Mitigation |
|---|---|---|
| **Agent executes an unintended order** | 🔴 Critical | Deterministic pre-checks + verifier + **mandatory HITL** + kill-switch + micro-sizing |
| **Kill-switch doesn't work when needed** | 🔴 Critical | Adversarial test suite; persists across restart; fail-safe default; agent cannot intercept it |
| **Protective exit becomes a disguised reversal or entry** 🆕 | 🔴 Critical | §6.1a order-intent classification; deterministic flip test in Layer 1; adversarial tests; reversal only as a signed new proposal (§6.5) |
| **LLM contaminated by OOS data** | 🔴 Critical | **The Wall** — architectural, not procedural; sealed vault; the model sees in-sample only |
| **Look-ahead bias inflates results** | 🔴 High | PIT lakehouse + retrieval-stamped bronze + the look-ahead assertion in CI |
| **Overfitting via iteration** | 🔴 High | Pre-registered gate criteria + overfitting ledger + one-shot OOS |
| **Broker API change breaks execution** | 🟡 Med | Pluggable adapter layer; parity tests; `LocalSimBroker` fallback |
| **Real capital loss** | 🟡 Med | Micro-sizing; max-daily-loss limit; kill-switch; **paper gate mandatory before live** |
| **Short-side paper results overstate live** 🆕 | 🟡 Med | Alpaca paper does not simulate locates or borrow fees → any short leg needs a live borrow-status check, modeled borrow cost and a Rule 201 exclusion before its paper gate counts (§6.5) |
| **Scope creep into intraday too early** | 🟡 Med | Swing-first on-ramp; intraday only after swing clears all three gates |
| **Project reads as "trading hobby"** | 🟡 Med | Lead with **safety engineering + DE evidence**, never with returns |

---

## 12. Development Phases

| Phase | Stage | Deliverable | Exit criteria |
|---|---|---|---|
| **1** | S1 | Backtest engine + integrity spine + AI research loop behind The Wall | Look-ahead assertion green; ledger populated; ≥1 strategy through the backtest gate |
| **2** | S2 | PIT market-data lakehouse + dbt/contracts/Airflow + `signalcore` library + NautilusTrader migration | PIT invariants in CI; engine-parity gate passed; `signalcore` semver'd + published; postmortem written |
| **3a** | S3 | Paper-trading agent + verifier + Phoenix tracing + published agentic evals | Tool Correctness = 1.0; Task Completion > 0.8; paper gate passed |
| **3b** | S3 | Live agent, micro-sized, **HITL + kill-switch** | Adversarial kill-switch suite green; **zero unsigned orders**; order-intent flip test green (§6.1a); live gate criteria pre-registered and met |

> **Phase 3b is the last thing built in the entire portfolio.** It requires skills from every prior project and is the only path with irreversible consequences.

---

## 13. Project Evolution (3 Stages — v10.0)

| Stage | Role (v10.0) | Layer & production deliverables | Exit criteria |
|---|---|---|---|
| **S1** | Foundation (GenAI-first core) | Backtest engine + integrity spine (The Wall, sealed OOS vault, overfitting ledger, PIT data, walk-forward CV, 3-gate pipeline) + AI research loop; swing-first. | Look-ahead assertion green; ledger public incl. failures; OOS unopened. |
| **S2** | DE/AE hardening | PIT medallion lakehouse; feature/universe **dbt models + blocking tests**; Great Expectations contracts; idempotent Airflow; **`signalcore`** semver'd tested library; NautilusTrader + engine-parity gate; Docker/Terraform; monitoring + postmortem. **🆕 Market-infrastructure layer (§5.5): FIX adapter · time-series store · bitemporal PIT storage · measured latency budgets.** | PIT invariants CI-enforced **at the storage layer**; parity gate passed; `signalcore` published; postmortem written; **restatement-replay test green; latency-budget table published.** |
| **S3** | Applied AI (agentic + eval) | Paper → live agent; deterministic pre-checks + **verifier agent** + **mandatory HITL** + **tested kill-switch** + micro-sizing; "LLM behind the Wall"; published agentic evals + **Arize Phoenix** trajectory tracing. | Tool Correctness = 1.0; Task Completion > 0.8; adversarial kill-switch suite green; **zero unsigned live orders**; order-intent flip test green (§6.1a). |

> **Optional beyond-portfolio extensions (earned-overlay gated, not required):** intraday strategy plugins (only after swing clears all gates); additional venues; multi-strategy capital allocation. **Not planned:** anything that weakens the HITL gate.

---

## Skills Required (Roadmap Alignment — v10.0)

*Maps roadmap **v10.0** skills to how **this specific project** uses them. ✅ = built at Stage 1. Skills escalate **within** the project (S1→S3) — the system is never rebuilt.*

| Skill | Stage | How this project uses it |
|-------|-------|--------------------------|
| Python 3.14+, SQL | S1 ✅ | Core engine + research queries |
| pandas, numpy | S1 ✅ | Bar data, signal computation |
| **Polars** | ⬆️ S2 | Offline bar ingestion, PIT-safe joins, Parquet IO. ⚠️ numpy remains the signal-computation layer; NautilusTrader owns its own data model — Polars does not cross into the engine (CORRECTION 35) |
| **Own backtest harness** | **S1 ✅** | **You own fill/look-ahead logic — the integrity story you can defend under questioning** |
| **PIT data discipline, walk-forward CV** | **S1 ✅** | **The Wall, sealed OOS vault, overfitting ledger — the anti-overfitting spine** |
| DuckDB + partitioned Parquet | S1 ✅ | Data spine (shared with AFC) |
| Free-first data sourcing (🆕 spike-selected: Stooq / Tiingo / Alpaca; AV, Finnhub, SEC EDGAR, SPDR) | S1 ✅ | Price, fundamentals, dilution/8-K, PIT GICS map; 🆕 source verification + licence discipline |
| Pydantic v2 | S1 ✅ | Config + structured LLM outputs; no free-text ever reaches a broker |
| Ollama / local open-weight LLM | S1 ✅ | **Privacy routing — trading data never leaves the machine** 🆕 *(superseded — CORRECTION 68, via C70; see §6.3)* |
| Streamlit | S1 ✅ | Research dashboard + live monitor |
| DeepEval + pytest | S1 ✅ | CI eval gate |
| Docker, ruff, mypy, GitHub Actions | S1 ✅ | Production standard |
| **dbt + blocking tests** | **S2** | **Feature/universe models; the look-ahead assertion; PIT invariants** |
| **Data contracts (Great Expectations)** | **S2** | **Bronze-in schema/freshness; silver-out PIT invariants; violations fail the DAG** |
| **Medallion lakehouse (retrieval-stamped bronze)** | **S2** | **"What did we know on date T?" — replayable research** |
| **Airflow** | **S2** | **Idempotent daily ingest; bounded backfills; replay from bronze** |
| **`signalcore` semver'd tested library** | **S2** | **Shared spine with AFC — the DE/AE evidence beneath the trading system** |
| **Terraform + AWS** | **S2** | **Reproducible infra** |
| **NautilusTrader** | **S2 → S3** | **Event-driven engine; backtest→live parity; migration proven by the engine-parity gate** |
| **FIX protocol** 🆕 | **S2** | **`FixBroker` adapter vs. a local simulator; session + application layer; interface-parity with the REST brokers (§5.5)** |
| **Time-series database (ONE of QuestDB / TimescaleDB / ClickHouse)** 🆕 | **S2** | **Backend behind `signalcore.data`; benchmarked vs. DuckDB with the decision recorded in an ADR. kdb+/q = reading literacy only (§5.5)** |
| **Bitemporal PIT storage (valid time + transaction time)** 🆕 | **S2** | **Look-ahead enforced as a storage constraint; restatement-replay test asserts historical results are bit-identical (§5.5) — the highest-value item of the four** |
| **Event-driven design + measured latency budgets** 🆕 | **S2** | **Per-hop budget with p50/p95/p99, backpressure policy, replay determinism, idempotent order handling. ⚠️ Swing/intraday cadence — NOT HFT, never presented as such (§5.5)** |
| scikit-learn, statsmodels, SHAP | S3 | Calibrated classifier / factor importance — **earned-overlay; must beat base-rate or be cut** |
| Alpaca (paper → live), Schwab/TOS | S3 | Execution adapters; paper and live share one API |
| **LangGraph** | **S3** | **Agent orchestration + verifier agent before the HITL gate** |
| **HITL sign-off + tested kill-switch** | **S3** | **MANDATORY — the one genuinely irreversible path in the portfolio** |
| **Agentic evals + Arize Phoenix** | **S3** | **Tool Correctness = 1.0, Task Completion > 0.8, published trajectory traces** |
| MCP | S3 | Market/broker tools exposed under the verifier + HITL boundary |

> **Honest gap:** trading/backtesting infrastructure has **no matching roadmap certification** — the defensible artifact (integrity spine + published evals + tested kill-switch) *is* the signal. Build it; don't look for a cert.

> **🆕 Amendment (roadmap v10.0 CORRECTION 15):** the gap is real and remains — *no proctored finance or trading-technology certification is worth buying for this trajectory*, and practitioners who screen these CVs say so directly. The one exception is **not a certification**: **Georgia Tech OMSCS `CS 7646 — Machine Learning for Trading`**, taken as a free elective at **$0 marginal cost**, which produces a graduate transcript line instead of a badge. Everything else in this lane is earned by shipping §5.5.

> **Positioning note:** lead with **safety engineering and data engineering**, never with returns. The interview story is *"here's how I made an irreversible system safe"* — not *"here's my Sharpe ratio."*

---

## ✅ Approval Checklist

- [ ] End-state architecture matches the v10.0 execution-safety flagship claim
- [ ] Integrity spine (Wall, vault, ledger, PIT, walk-forward, parity gate) is structural
- [ ] Gate criteria pre-registered before tests run
- [ ] `signalcore` boundary consistent with `Shared_SignalCore_Boundary_Spec_v1_5.md` *(🆕 reference updated from `_v1_3`, October 2026)*
- [ ] **HITL mandatory on the live path — no confidence-threshold auto-approve anywhere**
- [ ] Kill-switch adversarially tested, persists across restart, fail-safe default
- [ ] 🆕 Order-intent classification (§6.1a): bracket legs signed with the entry; flip test deterministic in Layer 1; ADR recorded
- [ ] 🆕 Stop-and-reverse never auto-fires — strategy hypothesis only (Stage-1 §4.1), HITL on every reversal entry (§6.5)
- [ ] LLM never sees OOS data (architectural, not procedural)
- [ ] Earned-overlay applied to the ML layer (beat base-rate or cut)
- [ ] Success metrics are process-based; **P&L is not a claim**
- [ ] Build priority respected: **DataVault → PolicyPulse → Crucible**; Phase 3b last in the portfolio
- [ ] Stage-1 companion (`v3_1_STAGE1`) remains the build sheet; no duplication of code-level detail here
- [ ] Roadmap reconciliation pending: "intraday" → **"multi-timeframe (swing → intraday)"**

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
| **③** | **Architecture** | Multi-timeframe design, execution and risk-control ADRs, C4 Context + Container, and the `signalcore` boundary (primitives in, strategy logic out — see the Shared SignalCore Boundary Spec). | Diagrams shown without the decision behind them. The ADR is what turns a diagram into evidence of judgement. |

**Everything else in the standard follows these three** — evaluation-metrics table, 15–30s demo GIF, "What I Learned", Conventional Commit history. Order changes; content does not.

**Résumé bullets beneath this project:** `Action + What + Outcome + Proof`, carrying the three senior components — *a named metric against a baseline · the method · the scope*. Cap at **4–6 bullets**; if a bullet cannot answer *"so what?"* quickly, cut it.

> **Honesty discipline (binds above the formula).** Use numbers **only when they can be defended in an interview**. Where a metric cannot be shared, substitute scale and reliability outcomes — tables, jobs, refresh cadence, incidents, users. **Never invent a figure to fill the shape**; a fabricated metric is a failed technical screen with extra steps.

> **📄 Diagrams stay in the repo.** The Mermaid and C4 diagrams render natively on GitHub and belong in this README. They must **never** be pasted onto a résumé — ATS parsers skip images entirely, which is a documented failure mode on data-engineering résumés. The résumé carries the *text* of the architecture (named components, deploy path, contracts) and a link here.

---

## 📚 Courses & Certifications — take-order table (v10.0 reference)

*Synced to roadmap **v10.0** (through CORRECTION 72) — 🆕 **re-synced by CORRECTION 73** (13 Dec 2026). **Every course this project uses, grouped by the stage in which the project uses it — take them top to bottom.** Numbering is continuous across the stages. A course the roadmap schedules earlier for another project sits in the stage where this project first uses it, and its Stage cell says so (dbt, for example, is taken in Stage 1 for DataVault and used by most projects in Stage 2). **The Stage 1 build sheet carries the Stage 1 rows only.** Order inside a stage, the roadmap's master order, beginner before intermediate before advanced, except where the roadmap already rules otherwise — a pull-forward, a stated prerequisite, a timing ruling (dbt Fundamentals in plan Weeks 5–6 and the dbt Certified Developer Path from Week 11, CORRECTION 56; AI-901 in plan Weeks 13–14, CORRECTION 58), or an exam placed straight after the course that prepares it. **Level** is the provider's own label where marked (P), otherwise inferred from prerequisites and content; exams and books carry none. Progress lives in the roadmap's done-cells and is not copied here, so this table cannot drift from it. Names match the roadmap's stage tables. 🎖️ = committed certification; ⏸️ = conditional, taken only on a named trigger and **never stacked**; 🔭 = watchlist, 0 hours. **All certifications are self-funded — seven committed ≈ $904** (the Claude exam moved to conditional — CORRECTION 50; was eight ≈ $1,029); ceiling ≈ $1,594 with one Claude exam, ≈ $1,719 with both. The shipped production-grade project is the primary hiring signal — certs are tiebreakers.*

### 🎓 Take-order — Crucible (autonomous execution research)

🆕 **Courses per stage (CORRECTION 73):** Stage 1: **19** · Stage 2: **17** · Stage 3: **12** · Degree track (OMSCS elective: **1** — **49 rows** in all (courses, certifications). The Stage 1 build sheet carries rows 1–19 only.

#### Stage 1 — Internal AI Builder (Months 1–8) · 19 rows

| # | Course / Certification | Source | Cost | Stage | Level | Why here, in this position |
|---|---|---|---|---|---|---|
| 1 | Python for Everybody Specialization | Coursera · U. Michigan | Free (audit) | S1 | Beginner | Language floor. |
| 2 | Mode Analytics SQL Tutorial | Mode | Free | S1 | Beginner | SQL over DuckDB — the lakehouse is queried in SQL. |
| 3 | Introduction to Git and GitHub | Coursera · Google | Free (audit) | S1 | Beginner | Branch → PR → self-review. |
| 4 | uv — Python Packaging & Environments | Astral docs + Sweigart quickstart | Free | S1 | Beginner | Before the first commit. |
| 5 | Pre-Commit Hooks — Molin four-part series | Blog series | Free | S1 | Beginner | Hooks before history. |
| 6 | Architecture Documentation: C4 + ADR | c4model.com + AWS Prescriptive Guidance | Free | S1 | Intermediate | Before the execution and risk-control ADRs are written. |
| 7 | Docker for Beginners with Hands-on Labs | KodeKloud | Free | S1 | Beginner | Reproducible backtest environment. |
| 8 | CS50: Introduction to Computer Science | edX · Harvard | Free | S1 | Beginner | CS fundamentals behind the event-driven engine (Stage 1 doc §17); runs in the background. |
| 9 | CS50P — Introduction to Programming with Python | HarvardX | Free | S1 | Beginner | **Testing discipline first** — an integrity spine that isn't tested isn't an integrity spine. |
| 10 | AI Python for Beginners | DeepLearning.AI | Free | S1 | Beginner | LLM basics for the research loop. |
| 11 | Building with the Claude API | Anthropic Academy | Free | S1 | Intermediate | Structured outputs — the analyst returns typed objects, never free text. |
| 12 | IBM Generative AI Engineering PC (16 courses) | Coursera · IBM | Coursera Plus | S1 · starts Month 4 (C56) | Beginner (P) | Phase 1 AI loop (Stage 1 doc §17) — LLM SDK, structured outputs, evaluation. |
| 13 | Improving Accuracy of LLM Applications | DeepLearning.AI | Free | S1 | Intermediate | Eval-from-scratch, ahead of the agentic eval targets. |
| 14 | Building & Evaluating Advanced RAG | DeepLearning.AI | Free | S1 | Intermediate | Faithfulness vocabulary for the analyst's reports (Stage 1 doc §17). |
| 15 | MITx 6.00.1x — CS & Programming with Python | edX · MIT | Free (audit) | S1 | Intermediate | CS foundations; background track. |
| 16 | Statistics with Python Specialization — Inferential module first | Coursera · U. Michigan | Coursera Plus | S1 (elective) | Intermediate | Elective, needed here — walk-forward, bootstrap CIs and multiple-comparison control (Stage 1 doc §17). |
| 17 | ⏸️ Conda Basics + official conda intro | Anaconda Learning | Free — **CONDITIONAL** | S1 | Beginner | Only if Crucible grows heavy numerical / CUDA / compiled dependencies; every other project stays uv-only. |
| 18 | 🎖️ **AI-901** Azure AI Fundamentals | Microsoft · Pearson VUE | **$99** ✅ | S1 · Q2, plan Weeks 13–14 (C58) | — | Take once S1 build work is underway. 🆕 *C58: exam in Q2, plan Weeks 13–14.* |
| 19 | ⏸️ **AB-620** AI Agent Builder Associate | Microsoft | ~$165 — **CONDITIONAL** | S1–S2 | — | **Not by default.** |

#### Stage 2 — Analytics / Data Engineer (Months 9–20) · 17 rows

| # | Course / Certification | Source | Cost | Stage | Level | Why here, in this position |
|---|---|---|---|---|---|---|
| 20 | SQL for Data Science | Coursera · UC Davis | Coursera Plus | S2 | Beginner | SQL depth for the market-data lakehouse. |
| 21 | PostgreSQL for Everybody + use-the-index-luke.com | Coursera · U. Michigan + web | Free (audit) | S2 | Intermediate | The PIT market-data lakehouse. |
| 22 | dbt Fundamentals | dbt Labs | Free | Roadmap: taken in S1, plan Weeks 5–6 (C56, for DataVault) · used here in S2 | Beginner | Modelling the PIT lakehouse. |
| 23 | dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)* | dbt Labs | Free | Roadmap: starts plan Week 11 (C56, for DataVault) · used here in S2 | Advanced | AE depth on the same lakehouse. |
| 24 | ⚡ Dataframe Engine Boundary — Polars-first pipelines | Polars User Guide (roadmap S2 row 6.5) | Free | S2 | Intermediate | **Before the lakehouse migration** — PIT-safe joins and Parquet IO are its first job. |
| 25 | Astronomer Academy — Airflow 101 + DAG Authoring | Astronomer | Free | S2 | Intermediate | Scheduling sweeps and paper runs. |
| 26 | Apache Kafka 101 | Confluent Developer | Free | S2 | Beginner | Streaming literacy for the real-time live path (Stage 1 doc §17, Phase 2–3). |
| 27 | Terraform Fundamentals | HashiCorp Developer | Free | S2 | Beginner | Infrastructure for the paper/live path. |
| 28 | 🎖️ **DP-700** Fabric Data Engineer | Microsoft | **$165** ✅ | S2 | — | After the S2 lakehouse exists. |
| 29 | DeepLearning.AI Data Engineering PC (with AWS) | Coursera · DeepLearning.AI + AWS | Coursera Plus | S2 | Intermediate (P) | The AWS DE spine; DEA-C01 follows it. |
| 30 | 🎖️ **AWS DEA-C01** Data Engineer Associate | AWS | **$150** ✅ | S2 | — | Deploy-target credential. |
| 31 | Docker & Kubernetes Masterclass | Coursera · Packt | Coursera Plus | S2 | Intermediate | Phase 2–3 infrastructure — the multi-service paper/live stack (Stage 1 doc §17). |
| 32 | Databricks Academy — Data Engineering with Spark | Databricks | Free | S2 | Intermediate | Spark literacy for sweep-scale work. |
| 33 | ⏸️ Lakehouse slot — **take exactly ONE**: DP-750 / SnowPro Core / Databricks DE | Microsoft / Snowflake / Databricks | $165–200 — **CONDITIONAL** | S2 | — | Deferred — target-employer stack decides. |
| 34 | Finance-domain optionality — SIE (FINRA) · BMC (Bloomberg) | FINRA · Bloomberg | $100 · $149 — optional | S2 (optional, never canon) | — | Optional: SIE covers market structure and the short-sale rules behind `signalcore`'s Rule 201 check. |
| 35 | 🆕 IBM AI-Native Data Engineering PC | Coursera · IBM (CORRECTION 43) | Coursera Plus | S2 | Intermediate | ***Reproducible Training Data and ML-Ready Data Pipelines* is the single most on-target course in the roadmap for this project** — point-in-time correctness, leakage and contamination detection, dataset versioning and release control. The sealed OOS vault and overfitting-budget ledger stated as curriculum. |
| 36 | 🔭 Rust for Data Engineering | Coursera · Pragmatic AI Labs | Coursera Plus — **WATCHLIST** | S2 | — | 🔭 Trigger (4) only: the live path shows a real latency or memory-safety requirement. |

#### Stage 3 — Applied AI Engineer → FDE track (Months 21–32) · 12 rows

| # | Course / Certification | Source | Cost | Stage | Level | Why here, in this position |
|---|---|---|---|---|---|---|
| 37 | Agentic AI (Andrew Ng) | DeepLearning.AI | Free | S3 | Intermediate | Opens S3 — agent patterns before the Phase 2 paper agent. |
| 38 | Claude Code: A Highly Agentic Coding Assistant | DeepLearning.AI · Anthropic Academy (Claude Code in Action) | Free | S3 | Beginner | The planner/reviewer harness this portfolio is built with, used properly — context management, MCP, parallel instances, diff review before merge. |
| 39 | Agent Skills with Anthropic | Anthropic Academy | Free | S3 | Beginner | Reusable analyst capability. 🆕 *C70: lands as this project's first-party S3 skills layer — see §6.3a.* |
| 40 | MCP: Build Rich-Context AI Apps — primer | DeepLearning.AI / Anthropic Academy | Free | Roadmap S1 · used here in S3 | Intermediate | Primer before MCP — Advanced. |
| 41 | MCP — Advanced Topics (full) | Anthropic Academy | Free | S3 | Intermediate | Tool exposure with a hard write boundary. |
| 42 | Evaluating AI Agents | DeepLearning.AI | Free | S3 | Intermediate | Powers the published agentic gates — Tool Correctness = 1.0, Task Completion > 0.8. |
| 43 | AI Agents in LangGraph | DeepLearning.AI | Free | S3 | Intermediate | **The HITL pattern behind the mandatory sign-off gate**. |
| 44 | LangChain Academy (LangGraph + LangSmith) | LangChain | Free | S3 | Intermediate | Tracing the paper-trading crew. |
| 45 | Automated Testing for LLMOps | DeepLearning.AI | Free | S3 | Intermediate | Regression gates on the research loop. |
| 46 | 🆕 **Machine Learning Specialization (Andrew Ng)** — full *(CORRECTION 48)* | Coursera · DeepLearning.AI / Stanford Online | Coursera Plus | Roadmap S1 (AFC-scoped, C48) · used here in S3 | Beginner | Only for the S3 ML overlay (§8, earned-overlay) — the same course AFC takes; no second ML course. |
| 47 | 🎖️ **Databricks GenAI Engineer Associate** | Databricks | **$200** ✅ | S3 | — | Optional. |
| 48 | ⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)* | Anthropic · Pearson VUE | **~$125 each** ⚠️ | S3 | — | Every Claude exam requires Claude Partner Network access. If it arrives (incl. an employer joining): **CCDV-F first**, **CCA-F** after — the natural pick when working at an Anthropic partner. **Domain 1 maps directly to the workflow-vs-agent distinction this project turns on.** |

#### Degree track (OMSCS elective — outside the stage plan) · 1 rows

| # | Course / Certification | Source | Cost | Stage | Level | Why here, in this position |
|---|---|---|---|---|---|---|
| 49 | OMSCS CS 7646 — Machine Learning for Trading | Georgia Tech OMSCS (degree elective) | OMSCS tuition — $0 marginal | Degree track · Spring 2028+ | Advanced | Degree track, Spring 2028+: the accredited finance-ML layer (C48) — $0 marginal. |

> 🆕 **Course map (CORRECTION 73).** Every course in the roadmap is mapped to the projects whose skills it builds; a course missing here is used by another project, not dropped. The master order, the project × course matrix, the items deliberately left unmapped and the row-by-row audit of this re-sync are in [`revisions/C73_COURSE_TAKE_ORDER_MAP.md`](../revisions/C73_COURSE_TAKE_ORDER_MAP.md).

> **🎯 Stage 3 deliverable (CORRECTION 8):** ADR set + C4 diagram + **architecture-defense rehearsal** — present and defend the design against a reviewer, mirroring the FDE panel format.

**Focus thread:** PIT lakehouse → `signalcore` tested library → backtest behind The Wall → pre-registered gates → paper → live agent with verifier + human sign-off + tested kill-switch.

> **Honest gap:** trading/backtesting methodology has no matching roadmap certification — the repo, the sealed-vault discipline and the published eval results are the signal.

> **Cert discipline (v10.0):** the shipped, production-grade project is the primary hiring signal; certs are tiebreakers. Platform certs are a **conditional menu — take exactly ONE**, matched to a concrete apply-list's stack. Keyword-density is a negative signal.

---

**Document Status:** 📋 DRAFT — v10.0-aligned Full-Production companion. Stages: S1 (built first) → S2 (DE/AE) → S3 (Applied AI → FDE). One evolving system.
**Last aligned:** v10.0 (2026 Market Realignment).
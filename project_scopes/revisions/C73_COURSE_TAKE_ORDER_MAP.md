# CORRECTION 73 — Course take-order map (roadmap v10.0)

**Date:** December 13, 2026 · **Status:** recorded with the CORRECTION 73 scope re-sync · **Scope:** the 📚 take-order table in 14 scope documents, AFC Stage 1 §17, Crucible Stage 1 §17.

This file is the record behind the re-synced course tables: the one master order, which project uses which course, the roadmap items left unmapped on purpose, and a row-by-row audit showing where every existing row landed. **No existing row was removed.**

## 1. Ordering rule

1. **Stage first** — S1 → S2 → S3 → degree track.
2. **Inside a stage, beginner before intermediate before advanced** — unless the roadmap already rules otherwise:
   - **pull-forwards:** dbt Fundamentals in plan Weeks 5–6 and the dbt Certified Developer Path from Week 11 (CORRECTION 56); Pre-processing in S1 (Build Progression); Document AI pulled into S1 for PostCheck and FormSense; Neo4j GraphAcademy straight after Knowledge Graphs for RAG for AFC and PolicyPulse (their existing rulings);
   - **stated prerequisites:** uv before the first commit, pre-commit after uv, C4 + ADR before the first decision, Docker intro before the masterclass, the MCP primer before MCP — Advanced, KG for RAG before Neo4j;
   - **timing rulings:** the IBM GenAI PC starts Month 4 (C56); AI-901 in Q2, plan Weeks 13–14 (C58); the Google BI PC after the dbt path (C71);
   - **exams straight after the course that prepares them** (DEA-C01 after the DL.AI DE PC, Neo4j CP after GraphAcademy, AI-103 after its path, NCA-GENL after its prep). Conditional exams sit at that point but are taken only on their trigger.
3. **Level** — the provider's label where marked (P); otherwise inferred from prerequisites and content.
4. **Mapping** — a course is listed for a project when the project's build uses the skill it teaches. Shared spine (Python, SQL, Git, uv, pre-commit, C4 + ADR, Docker, CS50P, AI Python, the Claude API, the Claude Code course, AI-901, AB-620, the Claude exam) is listed everywhere.

## 2. Master order × projects

| # | Course / Certification | Stage | Level | DV | PC | PP | CR | AFC | FS | ODI | SS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Python for Everybody Specialization | S1 | Beginner | ● | ● | ● | ● | ● | ● | ● | ● |
| 2 | Mode Analytics SQL Tutorial | S1 | Beginner | ● | ● | ● | ● | ● | ● | ● | ● |
| 3 | Introduction to Git and GitHub | S1 | Beginner | ● | ● | ● | ● | ● | ● | ● | ● |
| 4 | uv — Python Packaging & Environments | S1 | Beginner | ● | ● | ● | ● | ● | ● | ● | ● |
| 5 | Pre-Commit Hooks — Molin four-part series | S1 | Beginner | ● | ● | ● | ● | ● | ● | ● | ● |
| 6 | Architecture Documentation: C4 + ADR | S1 | Intermediate | ● | ● | ● | ● | ● | ● | ● | ● |
| 7 | Docker for Beginners with Hands-on Labs | S1 | Beginner | ● | ● | ● | ● | ● | ● | ● | ● |
| 8 | dbt Fundamentals | S2 row 5 · taken in S1, plan Weeks 5–6 (C56) | Beginner | ● | ● | ● | ● | ● | ● | ● | ● |
| 9 | CS50: Introduction to Computer Science | S1 | Beginner | ● | ● | ● | ● | ● |  |  |  |
| 10 | CS50P — Introduction to Programming with Python | S1 | Beginner | ● | ● | ● | ● | ● | ● | ● | ● |
| 11 | AI Python for Beginners | S1 | Beginner | ● | ● | ● | ● | ● | ● | ● | ● |
| 12 | AI Prompting for Everyone | S1 | Beginner |  |  | ● |  |  | ● |  |  |
| 13 | 30 Days of Streamlit | S1 | Beginner | ● |  | ● |  |  | ● | ● | ● |
| 14 | 30 Days of AI Challenge | S1 | Beginner |  |  | ● |  |  |  |  | ● |
| 15 | Building with the Claude API | S1 | Intermediate | ● | ● | ● | ● | ● | ● | ● | ● |
| 16 | MCP: Build Rich-Context AI Apps — primer | S1 | Intermediate | ● | ● | ● | ● |  | ● |  |  |
| 17 | dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)* | S2 row 6 · starts plan Week 11 (C56) | Advanced | ● | ● | ● | ● | ● | ● | ● |  |
| 18 | ⏸️ **dbt Analytics Engineering** certification | S2 · conditional (C37) | — | ● | ● |  |  |  |  |  |  |
| 19 | IBM Generative AI Engineering PC (16 courses) | S1 · starts Month 4 (C56) | Beginner (P) |  | ● | ● | ● | ● | ● |  |  |
| 20 | Improving Accuracy of LLM Applications | S1 | Intermediate | ● | ● | ● | ● | ● | ● |  |  |
| 21 | Building & Evaluating Advanced RAG | S1 | Intermediate | ● |  | ● | ● | ● |  |  |  |
| 22 | Pre-processing Unstructured Data for LLM Apps | S2 row 13 · taken in S1 (Build Progression) | Intermediate | ● | ● | ● |  | ● | ● |  |  |
| 23 | MITx 6.00.1x — CS & Programming with Python | S1 | Intermediate | ● | ● | ● | ● | ● |  |  |  |
| 24 | Statistics with Python Specialization — Inferential module first | S1 (elective) | Intermediate |  | ● | ● | ● | ● |  | ● |  |
| 25 | Machine Learning Specialization (Andrew Ng) | S1 (AFC-scoped, C48) | Beginner |  |  |  | ● | ● |  |  |  |
| 26 | 📗 *Machine Learning for Trading* (Jansen, Packt 3rd ed., 2026) — committed buy *(CORRECTION 51)* | S1 (Phase 2) | — |  |  |  |  | ● |  |  |  |
| 27 | ⏸️ Conda Basics + official conda intro | S1 | Beginner |  |  |  | ● |  |  |  |  |
| 28 | 🎖️ **AI-901** Azure AI Fundamentals | S1 · Q2, plan Weeks 13–14 (C58) | — | ● | ● | ● | ● | ● | ● | ● | ● |
| 29 | ⏸️ **AB-620** AI Agent Builder Associate | S1–S2 | — | ● | ● | ● | ● | ● | ● | ● | ● |
| 30 | Data Engineering Foundations Specialization | S2 | Beginner | ● | ● |  |  |  |  |  |  |
| 31 | SQL for Data Science | S2 | Beginner | ● | ● | ● | ● | ● | ● | ● |  |
| 32 | PostgreSQL for Everybody + use-the-index-luke.com | S2 | Intermediate | ● | ● | ● | ● | ● | ● | ● |  |
| 33 | ⚡ Dataframe Engine Boundary — Polars-first pipelines | S2 | Intermediate | ● | ● | ● | ● | ● | ● | ● | ● |
| 34 | Astronomer Academy — Airflow 101 + DAG Authoring | S2 | Intermediate | ● | ● | ● | ● | ● | ● | ● | ● |
| 35 | Apache Kafka 101 | S2 | Beginner | ● | ● |  | ● |  |  |  | ● |
| 36 | Terraform Fundamentals | S2 | Beginner | ● | ● | ● | ● | ● | ● | ● | ● |
| 37 | 🎖️ **DP-700** Fabric Data Engineer | S2 | — | ● | ● | ● | ● | ● | ● | ● | ● |
| 38 | BigQuery for Data Analysts | S2 | Intermediate | ● |  |  |  |  |  |  |  |
| 39 | Snowflake Data Engineering PC | S2 | Beginner (P) | ● | ● |  |  |  |  |  |  |
| 40 | Google Business Intelligence PC | S2 · after the dbt path (C71) | Advanced (P) | ● |  |  |  |  |  |  |  |
| 41 | ⏸️ Tableau BI Analyst PC — courses 4, 5, 8 only (fallback) | S2 | Intermediate | ● |  |  |  |  |  |  |  |
| 42 | DeepLearning.AI Data Engineering PC (with AWS) | S2 | Intermediate (P) | ● | ● | ● | ● | ● | ● | ● | ● |
| 43 | 🎖️ **AWS DEA-C01** Data Engineer Associate | S2 | — | ● | ● | ● | ● | ● | ● | ● | ● |
| 44 | Docker & Kubernetes Masterclass | S2 | Intermediate | ● | ● | ● | ● |  |  |  | ● |
| 45 | Databricks Academy — Data Engineering with Apache Spark | S2 | Intermediate | ● |  |  | ● |  |  |  |  |
| 46 | ⏸️ Platform slot — **take exactly ONE**: SnowPro Core / DP-750 / Databricks DE | S2 | — | ● | ● | ● | ● |  |  |  |  |
| 47 | Vector Databases: from Embeddings to Applications | S2 | Beginner |  |  | ● |  | ● | ● |  |  |
| 48 | Retrieval Augmented Generation (RAG) — Production Ready | S2 | Intermediate | ● |  | ● |  | ● |  |  |  |
| 49 | Retrieval Augmented Generation (RAG) — Full Course | S2 | Intermediate (P) |  |  | ● |  | ● |  |  |  |
| 50 | IBM AI-Native Data Engineering PC (targeted courses ③⑤⑥) | S2 | Intermediate | ● | ● | ● | ● | ● | ● | ● |  |
| 51 | Knowledge Graphs for RAG | S2 | Intermediate |  |  | ● |  | ● |  |  |  |
| 52 | TypeScript + MCP Server Sprint — HF MCP Course · Total TypeScript + Zod · MCP TS SDK | S2 | Intermediate |  |  | ● |  |  |  |  | ● |
| 53 | Vercel AI SDK — AI last-mile build | S2 (inside the sprint's 2 weeks) | Intermediate |  |  | ● |  |  |  |  | ● |
| 54 | Finance-domain optionality — SIE (FINRA) · BMC (Bloomberg) | S2 (optional, never canon) | — |  |  |  | ● | ● |  |  |  |
| 55 | 🔭 Rust for Data Engineering | S2 | — | ● | ● |  | ● |  |  |  |  |
| 56 | Agentic AI (Andrew Ng) | S3 | Intermediate | ● | ● | ● | ● | ● | ● | ● | ● |
| 57 | Claude Code: A Highly Agentic Coding Assistant | S3 | Beginner | ● | ● | ● | ● | ● | ● | ● | ● |
| 58 | Agent Skills with Anthropic | S3 | Beginner |  | ● | ● | ● | ● | ● |  |  |
| 59 | MCP — Advanced Topics (full) | S3 | Intermediate | ● | ● | ● | ● |  | ● |  | ● |
| 60 | Evaluating AI Agents | S3 | Intermediate | ● | ● | ● | ● | ● | ● |  |  |
| 61 | AI Agents in LangGraph | S3 | Intermediate | ● | ● | ● | ● | ● | ● | ● | ● |
| 62 | LangChain Academy (LangGraph + LangSmith) | S3 | Intermediate | ● | ● | ● | ● | ● | ● | ● | ● |
| 63 | Long-Term Agentic Memory with LangGraph | S3 | Advanced |  | ● |  |  |  |  |  | ● |
| 64 | Document AI: From OCR to Agentic Doc Extraction | S3 | Intermediate |  | ● |  |  |  | ● |  |  |
| 65 | Automated Testing for LLMOps | S3 | Intermediate | ● | ● | ● | ● | ● | ● | ● | ● |
| 66 | Generative AI with Large Language Models | S3 | Intermediate |  |  | ● |  | ● |  |  |  |
| 67 | ⏸️ 📕 *Generative AI for Trading and Asset Management* (Chan & Medina) — optional *(CORRECTION 51)* | S3 | — |  |  |  |  | ● |  |  |  |
| 68 | HuggingFace LLM Course | S3 | Intermediate |  |  | ● |  | ● |  |  |  |
| 69 | Finetuning Large Language Models | S3 | Intermediate |  |  | ● |  |  |  |  |  |
| 70 | Fast & Efficient LLM Inference with vLLM | S3 | Advanced |  |  | ● |  |  |  |  |  |
| 71 | Neo4j GraphAcademy — Knowledge Graphs & GraphRAG path | S3 | Intermediate |  |  | ● |  | ● |  |  |  |
| 72 | 🎖️ **Neo4j Certified Professional** | S3 | — |  |  | ● |  | ● |  |  |  |
| 73 | AI-103 Learning Path — Foundry & Azure AI Agents | S3 | Intermediate | ● | ● | ● |  |  | ● | ● |  |
| 74 | 🎖️ **AI-103** Azure AI Apps & Agents Developer | S3 | — | ● | ● | ● |  |  | ● | ● |  |
| 75 | Build Custom Engine Agents with the M365 Agents SDK | S3 | Intermediate |  | ● |  |  |  |  |  |  |
| 76 | NCA-GENL prep — NVIDIA DLI ① Building RAG Agents with LLMs · ② prompt-engineering + RAG blueprint pair · ③ transformer NLP only if needed | S3 | Intermediate |  | ● | ● |  | ● |  |  |  |
| 77 | 🎖️ **NVIDIA NCA-GENL** | S3 | — |  | ● | ● |  | ● |  |  |  |
| 78 | 🎖️ **Databricks GenAI Engineer Associate** | S3 | — | ● | ● | ● | ● | ● | ● |  |  |
| 79 | ⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)* | S3 | — | ● | ● | ● | ● | ● | ● | ● | ● |
| 80 | OMSCS CS 7646 — Machine Learning for Trading | Degree track · Spring 2028+ | Advanced |  |  |  | ● | ● |  |  |  |

Per-project counts: DataVault 53 · PostCheck 54 · PolicyPulse 62 · Crucible 49 · AFC 54 · FormSense 43 · ODI 33 · StreamSmart 33.

## 3. Roadmap items deliberately not mapped to a project

| Item | Why it has no project row |
|---|---|
| 🔭 IBM AI Engineering PC (S3 row 16) | watchlist, 0 hrs (C43) — the ML / deep-learning re-entry slot; no project's build needs it |
| ⏸️ CodeSignal — Mastering Algorithms and Data Structures in Python (S3 row 17) | conditional pre-apply refresher (C60) — interview readiness, not a project skill |
| CU Boulder DSA pathway + OMSCS core courses | degree track (C44) — general CS, not project skills; CS 7646 is the one elective mapped |
| Employer domain-credential track (RPF · QKA · CEBS) | employer program — not a project skill |

Every other course, certification and book in the roadmap's stage tables appears in at least one project table.

## 4. Row-by-row audit

### DataVault — `DATAVAULT_1099_DATA_PLATFORM_SCOPE_v1_0_FULL_PRODUCTION.md`

38 rows → 53 rows · 15 added · 0 removed.

| Old # | Course (key) | New # |
|---|---|---|
| 1 | `py4e` | 1 |
| 2 | `mode_sql` | 2 |
| 3 | `cs50p` | 10 |
| 4 | `uv` | 4 |
| 5 | `precommit` | 5 |
| 6 | `git` | 3 |
| 7 | `c4adr` | 6 |
| 8 | `ai_python` | 11 |
| 9 | `claude_api` | 13 |
| 10 | `preproc` | 19 |
| 11 | `docker_intro` | 7 |
| 12 | `streamlit30` | 12 |
| 13 | `mitx` | 20 |
| 14 | `ai901` | 21 |
| 15 | `ab620` | 22 |
| 16 | `postgres` | 25 |
| 17 | `dbt_fund` | 8 |
| 18 | `dbt_path` | 15 |
| 19 | `polars` | 26 |
| 20 | `airflow` | 27 |
| 21 | `kafka` | 28 |
| 22 | `terraform` | 29 |
| 23 | `ibm_ainative` | 41 |
| 24 | `snowflake` | 32 |
| 25 | `databricks` | 38 |
| 26 | `bigquery` | 31 |
| 27 | `dp700` | 30 |
| 28 | `dea` | 36 |
| 29 | `lakehouse` | 39 |
| 30 | `dbt_ae` | 16 |
| 31 | `langgraph` | 47 |
| 32 | `langchain_acad` | 48 |
| 33 | `llmops` | 49 |
| 34 | `mcp_full` | 45 |
| 35 | `accuracy` | 17 |
| 36 | `claude` | 53 |
| 37 | `ai103` | 51 |
| 38 | `dbx_genai` | 52 |

**Added:** `cs50` (#9), `mcp_primer` (#14), `adv_rag` (#18), `ibm_de` (#23), `sql_ds` (#24), `google_bi` (#33), `tableau_fb` (#34), `dlai_de` (#35), `dockerk8s` (#37), `rag_prod` (#40), `rust` (#42), `agentic` (#43), `claude_code` (#44), `eval_agents` (#46), `ai103_path` (#50).

**Wording changed (position or ruling):**

- mode_sql: “long before dbt” → “before it becomes dbt”
- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- dbt_path: “Straight after Fundamentals — this is” → “After Fundamentals —”
- dbt_ae: appended “🆕 *C66: ~$200 stands — no individual voucher route.*”
- accuracy: “Revisited at depth once there is a real eval set.” → “Eval from scratch for the S1 exception explainer's gate; revisited at depth once the S3 Analyst has a real eval set.”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — warehouse modelling and query plans before dbt is introduced.” → “Warehouse modelling and query plans under the dbt models.”
- dea: “Immediately after DP-700;” → “Straight after the DL.AI Data Engineering coursework;”
- langgraph: “Opens S3 — the” → “The”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### DataVault — `DATAVAULT_1099_DATA_PLATFORM_SCOPE_v2_1_STAGE1.md`

38 rows → 53 rows · 15 added · 0 removed.

| Old # | Course (key) | New # |
|---|---|---|
| 1 | `py4e` | 1 |
| 2 | `mode_sql` | 2 |
| 3 | `cs50p` | 10 |
| 4 | `uv` | 4 |
| 5 | `precommit` | 5 |
| 6 | `git` | 3 |
| 7 | `c4adr` | 6 |
| 8 | `ai_python` | 11 |
| 9 | `claude_api` | 13 |
| 10 | `preproc` | 19 |
| 11 | `docker_intro` | 7 |
| 12 | `streamlit30` | 12 |
| 13 | `mitx` | 20 |
| 14 | `ai901` | 21 |
| 15 | `ab620` | 22 |
| 16 | `postgres` | 25 |
| 17 | `dbt_fund` | 8 |
| 18 | `dbt_path` | 15 |
| 19 | `polars` | 26 |
| 20 | `airflow` | 27 |
| 21 | `kafka` | 28 |
| 22 | `terraform` | 29 |
| 23 | `ibm_ainative` | 41 |
| 24 | `snowflake` | 32 |
| 25 | `databricks` | 38 |
| 26 | `bigquery` | 31 |
| 27 | `dp700` | 30 |
| 28 | `dea` | 36 |
| 29 | `lakehouse` | 39 |
| 30 | `dbt_ae` | 16 |
| 31 | `langgraph` | 47 |
| 32 | `langchain_acad` | 48 |
| 33 | `llmops` | 49 |
| 34 | `mcp_full` | 45 |
| 35 | `accuracy` | 17 |
| 36 | `claude` | 53 |
| 37 | `ai103` | 51 |
| 38 | `dbx_genai` | 52 |

**Added:** `cs50` (#9), `mcp_primer` (#14), `adv_rag` (#18), `ibm_de` (#23), `sql_ds` (#24), `google_bi` (#33), `tableau_fb` (#34), `dlai_de` (#35), `dockerk8s` (#37), `rag_prod` (#40), `rust` (#42), `agentic` (#43), `claude_code` (#44), `eval_agents` (#46), `ai103_path` (#50).

**Wording changed (position or ruling):**

- mode_sql: “long before dbt” → “before it becomes dbt”
- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- dbt_path: “Straight after Fundamentals — this is” → “After Fundamentals —”
- dbt_ae: appended “🆕 *C66: ~$200 stands — no individual voucher route.*”
- accuracy: “Revisited at depth once there is a real eval set.” → “Eval from scratch for the S1 exception explainer's gate; revisited at depth once the S3 Analyst has a real eval set.”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — warehouse modelling and query plans before dbt is introduced.” → “Warehouse modelling and query plans under the dbt models.”
- dea: “Immediately after DP-700;” → “Straight after the DL.AI Data Engineering coursework;”
- langgraph: “Opens S3 — the” → “The”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### PostCheck — `POSTCHECK_QA_AGENT_SCOPE_v1_0_FULL_PRODUCTION.md`

39 rows → 54 rows · 15 added · 0 removed.

| Old # | Course (key) | New # |
|---|---|---|
| 1 | `uv` | 4 |
| 2 | `precommit` | 5 |
| 3 | `git` | 3 |
| 4 | `c4adr` | 6 |
| 5 | `claude_api` | 12 |
| 6 | `ibm_genai` | 16 |
| 7 | `docai` | 19 |
| 8 | `preproc` | 18 |
| 9 | `accuracy` | 17 |
| 10 | `mcp_primer` | 13 |
| 11 | `docker_intro` | 7 |
| 12 | `cs50p` | 10 |
| 13 | `mitx` | 20 |
| 14 | `ai901` | 22 |
| 15 | `ab620` | 23 |
| 16 | `postgres` | 26 |
| 17 | `dbt_fund` | 8 |
| 18 | `dbt_path` | 14 |
| 19 | `polars` | 27 |
| 20 | `airflow` | 28 |
| 21 | `terraform` | 30 |
| 22 | `ibm_ainative` | 37 |
| 23 | `dp700` | 31 |
| 24 | `dea` | 34 |
| 25 | `lakehouse` | 36 |
| 26 | `dbt_ae` | 15 |
| 27 | `eval_agents` | 43 |
| 28 | `llmops` | 47 |
| 29 | `langgraph` | 44 |
| 30 | `langchain_acad` | 45 |
| 31 | `skills` | 41 |
| 32 | `mcp_full` | 42 |
| 33 | `ai103_path` | 48 |
| 34 | `m365` | 50 |
| 35 | `nvidia_prep` | 51 |
| 36 | `claude` | 54 |
| 37 | `ai103` | 49 |
| 38 | `ncagenl` | 52 |
| 39 | `dbx_genai` | 53 |

**Added:** `py4e` (#1), `mode_sql` (#2), `cs50` (#9), `ai_python` (#11), `stats` (#21), `ibm_de` (#24), `sql_ds` (#25), `kafka` (#29), `snowflake` (#32), `dlai_de` (#33), `dockerk8s` (#35), `rust` (#38), `agentic` (#39), `claude_code` (#40), `memory` (#46).

**Wording changed (position or ruling):**

- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- dbt_ae: appended “🆕 *C66: ~$200 stands — no individual voucher route.*”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — the” → “The”
- eval_agents: “**Opens S3 — carries” → “**Carries”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### PostCheck — `POSTCHECK_QA_AGENT_SCOPE_v1_1_STAGE1.md`

39 rows → 54 rows · 15 added · 0 removed.

| Old # | Course (key) | New # |
|---|---|---|
| 1 | `uv` | 4 |
| 2 | `precommit` | 5 |
| 3 | `git` | 3 |
| 4 | `c4adr` | 6 |
| 5 | `claude_api` | 12 |
| 6 | `ibm_genai` | 16 |
| 7 | `docai` | 19 |
| 8 | `preproc` | 18 |
| 9 | `accuracy` | 17 |
| 10 | `mcp_primer` | 13 |
| 11 | `docker_intro` | 7 |
| 12 | `cs50p` | 10 |
| 13 | `mitx` | 20 |
| 14 | `ai901` | 22 |
| 15 | `ab620` | 23 |
| 16 | `postgres` | 26 |
| 17 | `dbt_fund` | 8 |
| 18 | `dbt_path` | 14 |
| 19 | `polars` | 27 |
| 20 | `airflow` | 28 |
| 21 | `terraform` | 30 |
| 22 | `ibm_ainative` | 37 |
| 23 | `dp700` | 31 |
| 24 | `dea` | 34 |
| 25 | `lakehouse` | 36 |
| 26 | `dbt_ae` | 15 |
| 27 | `eval_agents` | 43 |
| 28 | `llmops` | 47 |
| 29 | `langgraph` | 44 |
| 30 | `langchain_acad` | 45 |
| 31 | `skills` | 41 |
| 32 | `mcp_full` | 42 |
| 33 | `ai103_path` | 48 |
| 34 | `m365` | 50 |
| 35 | `nvidia_prep` | 51 |
| 36 | `claude` | 54 |
| 37 | `ai103` | 49 |
| 38 | `ncagenl` | 52 |
| 39 | `dbx_genai` | 53 |

**Added:** `py4e` (#1), `mode_sql` (#2), `cs50` (#9), `ai_python` (#11), `stats` (#21), `ibm_de` (#24), `sql_ds` (#25), `kafka` (#29), `snowflake` (#32), `dlai_de` (#33), `dockerk8s` (#35), `rust` (#38), `agentic` (#39), `claude_code` (#40), `memory` (#46).

**Wording changed (position or ruling):**

- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- dbt_ae: appended “🆕 *C66: ~$200 stands — no individual voucher route.*”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — the” → “The”
- eval_agents: “**Opens S3 — carries” → “**Carries”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### PolicyPulse — `POLICYPULSE_HR_RAG_SCOPE_v2_0_FULL_PRODUCTION.md`

42 rows → 62 rows · 20 added · 0 removed.

| Old # | Course (key) | New # |
|---|---|---|
| 1 | `uv` | 4 |
| 2 | `precommit` | 5 |
| 3 | `git` | 3 |
| 4 | `c4adr` | 6 |
| 5 | `claude_api` | 15 |
| 6 | `ibm_genai` | 18 |
| 7 | `adv_rag` | 20 |
| 8 | `accuracy` | 19 |
| 9 | `mcp_primer` | 16 |
| 10 | `docker_intro` | 7 |
| 11 | `streamlit30` | 13 |
| 12 | `cs50p` | 10 |
| 13 | `mitx` | 22 |
| 14 | `ai901` | 24 |
| 15 | `ab620` | 25 |
| 16 | `postgres` | 27 |
| 17 | `dbt_fund` | 8 |
| 18 | `dbt_path` | 17 |
| 19 | `polars` | 28 |
| 20 | `airflow` | 29 |
| 21 | `terraform` | 30 |
| 22 | `ibm_ainative` | 39 |
| 23 | `vectordb` | 36 |
| 24 | `preproc` | 21 |
| 25 | `kg_rag` | 40 |
| 26 | `dp700` | 31 |
| 27 | `dea` | 33 |
| 28 | `lakehouse` | 35 |
| 29 | `mcp_full` | 48 |
| 30 | `langgraph` | 50 |
| 31 | `langchain_acad` | 51 |
| 32 | `skills` | 47 |
| 33 | `llmops` | 52 |
| 34 | `hf_llm` | 54 |
| 35 | `neo4j` | 41 |
| 36 | `nvidia_prep` | 59 |
| 37 | `ai103_path` | 57 |
| 38 | `neo4j_cp` | 42 |
| 39 | `ncagenl` | 60 |
| 40 | `ai103` | 58 |
| 41 | `claude` | 62 |
| 42 | `dbx_genai` | 61 |

**Added:** `py4e` (#1), `mode_sql` (#2), `cs50` (#9), `ai_python` (#11), `ai_prompting` (#12), `ai30` (#14), `stats` (#23), `sql_ds` (#26), `dlai_de` (#32), `dockerk8s` (#34), `rag_prod` (#37), `rag_full` (#38), `ts_mcp` (#43), `vercel` (#44), `agentic` (#45), `claude_code` (#46), `eval_agents` (#49), `genai_llm` (#53), `finetune` (#55), `vllm` (#56).

**Wording changed (position or ruling):**

- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- preproc: “Same — the 1-hour version of what AI-Native teaches in 24.” → “Short — the 1-hour version of what the IBM AI-Native PC teaches in 24 hours; skim if hours are tight.”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — metadata” → “Metadata”
- vectordb: “the AI-Native course above” → “the IBM AI-Native PC later in S2”
- mcp_full: “Opens S3 — read” → “Read”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### PolicyPulse — `POLICYPULSE_HR_RAG_SCOPE_v1_6_STAGE1.md`

42 rows → 62 rows · 20 added · 0 removed.

| Old # | Course (key) | New # |
|---|---|---|
| 1 | `uv` | 4 |
| 2 | `precommit` | 5 |
| 3 | `git` | 3 |
| 4 | `c4adr` | 6 |
| 5 | `claude_api` | 15 |
| 6 | `ibm_genai` | 18 |
| 7 | `adv_rag` | 20 |
| 8 | `accuracy` | 19 |
| 9 | `mcp_primer` | 16 |
| 10 | `docker_intro` | 7 |
| 11 | `streamlit30` | 13 |
| 12 | `cs50p` | 10 |
| 13 | `mitx` | 22 |
| 14 | `ai901` | 24 |
| 15 | `ab620` | 25 |
| 16 | `postgres` | 27 |
| 17 | `dbt_fund` | 8 |
| 18 | `dbt_path` | 17 |
| 19 | `polars` | 28 |
| 20 | `airflow` | 29 |
| 21 | `terraform` | 30 |
| 22 | `ibm_ainative` | 39 |
| 23 | `vectordb` | 36 |
| 24 | `preproc` | 21 |
| 25 | `kg_rag` | 40 |
| 26 | `dp700` | 31 |
| 27 | `dea` | 33 |
| 28 | `lakehouse` | 35 |
| 29 | `mcp_full` | 48 |
| 30 | `langgraph` | 50 |
| 31 | `langchain_acad` | 51 |
| 32 | `skills` | 47 |
| 33 | `llmops` | 52 |
| 34 | `hf_llm` | 54 |
| 35 | `neo4j` | 41 |
| 36 | `nvidia_prep` | 59 |
| 37 | `ai103_path` | 57 |
| 38 | `neo4j_cp` | 42 |
| 39 | `ncagenl` | 60 |
| 40 | `ai103` | 58 |
| 41 | `claude` | 62 |
| 42 | `dbx_genai` | 61 |

**Added:** `py4e` (#1), `mode_sql` (#2), `cs50` (#9), `ai_python` (#11), `ai_prompting` (#12), `ai30` (#14), `stats` (#23), `sql_ds` (#26), `dlai_de` (#32), `dockerk8s` (#34), `rag_prod` (#37), `rag_full` (#38), `ts_mcp` (#43), `vercel` (#44), `agentic` (#45), `claude_code` (#46), `eval_agents` (#49), `genai_llm` (#53), `finetune` (#55), `vllm` (#56).

**Wording changed (position or ruling):**

- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- preproc: “Same — the 1-hour version of what AI-Native teaches in 24.” → “Short — the 1-hour version of what the IBM AI-Native PC teaches in 24 hours; skim if hours are tight.”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — metadata” → “Metadata”
- vectordb: “the AI-Native course above” → “the IBM AI-Native PC later in S2”
- mcp_full: “Opens S3 — read” → “Read”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### Crucible — `CRUCIBLE_SCOPE_v1_0_FULL_PRODUCTION.md`

31 rows → 49 rows · 18 added · 0 removed.

| Old # | Course (key) | New # |
|---|---|---|
| 1 | `py4e` | 1 |
| 2 | `cs50p` | 10 |
| 3 | `uv` | 4 |
| 4 | `precommit` | 5 |
| 5 | `git` | 3 |
| 6 | `c4adr` | 6 |
| 7 | `ai_python` | 11 |
| 8 | `claude_api` | 12 |
| 9 | `accuracy` | 16 |
| 10 | `docker_intro` | 7 |
| 11 | `mitx` | 18 |
| 12 | `ai901` | 22 |
| 13 | `ab620` | 23 |
| 14 | `postgres` | 25 |
| 15 | `polars` | 26 |
| 16 | `ibm_ainative` | 36 |
| 17 | `dbt_fund` | 8 |
| 18 | `dbt_path` | 14 |
| 19 | `airflow` | 27 |
| 20 | `terraform` | 29 |
| 21 | `databricks` | 34 |
| 22 | `dp700` | 30 |
| 23 | `dea` | 32 |
| 24 | `lakehouse` | 35 |
| 25 | `langgraph` | 44 |
| 26 | `langchain_acad` | 45 |
| 27 | `skills` | 41 |
| 28 | `llmops` | 46 |
| 29 | `mcp_full` | 42 |
| 30 | `claude` | 48 |
| 31 | `dbx_genai` | 47 |

**Added:** `mode_sql` (#2), `cs50` (#9), `mcp_primer` (#13), `ibm_genai` (#15), `adv_rag` (#17), `stats` (#19), `ml_spec` (#20), `conda` (#21), `sql_ds` (#24), `kafka` (#28), `dlai_de` (#31), `dockerk8s` (#33), `sie_bmc` (#37), `rust` (#38), `agentic` (#39), `claude_code` (#40), `eval_agents` (#43), `cs7646` (#49).

**Wording changed (position or ruling):**

- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — the” → “The”
- langgraph: “Opens S3 — **the” → “**The”

### Crucible — `CRUCIBLE_SCOPE_v3_1_STAGE1.md`

31 rows → 49 rows · 18 added · 0 removed.

| Old # | Course (key) | New # |
|---|---|---|
| 1 | `py4e` | 1 |
| 2 | `cs50p` | 10 |
| 3 | `uv` | 4 |
| 4 | `precommit` | 5 |
| 5 | `git` | 3 |
| 6 | `c4adr` | 6 |
| 7 | `ai_python` | 11 |
| 8 | `claude_api` | 12 |
| 9 | `accuracy` | 16 |
| 10 | `docker_intro` | 7 |
| 11 | `mitx` | 18 |
| 12 | `ai901` | 22 |
| 13 | `ab620` | 23 |
| 14 | `postgres` | 25 |
| 15 | `polars` | 26 |
| 16 | `ibm_ainative` | 36 |
| 17 | `dbt_fund` | 8 |
| 18 | `dbt_path` | 14 |
| 19 | `airflow` | 27 |
| 20 | `terraform` | 29 |
| 21 | `databricks` | 34 |
| 22 | `dp700` | 30 |
| 23 | `dea` | 32 |
| 24 | `lakehouse` | 35 |
| 25 | `langgraph` | 44 |
| 26 | `langchain_acad` | 45 |
| 27 | `skills` | 41 |
| 28 | `llmops` | 46 |
| 29 | `mcp_full` | 42 |
| 30 | `claude` | 48 |
| 31 | `dbx_genai` | 47 |

**Added:** `mode_sql` (#2), `cs50` (#9), `mcp_primer` (#13), `ibm_genai` (#15), `adv_rag` (#17), `stats` (#19), `ml_spec` (#20), `conda` (#21), `sql_ds` (#24), `kafka` (#28), `dlai_de` (#31), `dockerk8s` (#33), `sie_bmc` (#37), `rust` (#38), `agentic` (#39), `claude_code` (#40), `eval_agents` (#43), `cs7646` (#49).

**Wording changed (position or ruling):**

- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — the” → “The”
- langgraph: “Opens S3 — **the” → “**The”

### AFC — `ATTENTION_FLOW_CATALYST_SCOPE_v9_2_FULL_PRODUCTION.md`

34 rows → 54 rows · 20 added · 0 removed.

| Old # | Course (key) | New # |
|---|---|---|
| 1 | `uv` | 4 |
| 2 | `precommit` | 5 |
| 3 | `git` | 3 |
| 4 | `c4adr` | 6 |
| 5 | `claude_api` | 12 |
| 6 | `adv_rag` | 16 |
| 7 | `accuracy` | 15 |
| 8 | `ibm_genai` | 14 |
| 9 | `preproc` | 17 |
| 10 | `docker_intro` | 7 |
| 11 | `ai901` | 22 |
| 12 | `ab620` | 23 |
| 12a | `ml_spec` | 20 |
| 12b | `jansen` | 21 |
| 12c | `chan_medina` | 48 |
| 13 | `postgres` | 25 |
| 14 | `polars` | 26 |
| 15 | `ibm_ainative` | 35 |
| 16 | `dbt_fund` | 8 |
| 17 | `dbt_path` | 13 |
| 18 | `airflow` | 27 |
| 19 | `terraform` | 28 |
| 20 | `dp700` | 29 |
| 21 | `dea` | 31 |
| 22 | `kg_rag` | 36 |
| 23 | `neo4j` | 37 |
| 24 | `hf_llm` | 49 |
| 25 | `nvidia_prep` | 50 |
| 26 | `langchain_acad` | 45 |
| 27 | `llmops` | 46 |
| 28 | `neo4j_cp` | 38 |
| 29 | `ncagenl` | 51 |
| 30 | `claude` | 53 |
| 31 | `dbx_genai` | 52 |

**Added:** `py4e` (#1), `mode_sql` (#2), `cs50` (#9), `cs50p` (#10), `ai_python` (#11), `mitx` (#18), `stats` (#19), `sql_ds` (#24), `dlai_de` (#30), `vectordb` (#32), `rag_prod` (#33), `rag_full` (#34), `sie_bmc` (#39), `agentic` (#40), `claude_code` (#41), `skills` (#42), `eval_agents` (#43), `langgraph` (#44), `genai_llm` (#47), `cs7646` (#54).

**Wording changed (position or ruling):**

- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- accuracy: “Take first among the AI courses.” → “(removed)”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — the” → “The”
- kg_rag: “Opens S3 — the” → “The”

### FormSense — `FORMSENSE_DISTRIBUTION_SCOPE_v2_0_FULL_PRODUCTION.md`

31 rows → 44 rows · 13 added · 0 removed.

| Old # | Course (key) | New # |
|---|---|---|
| 1 | `uv` | 4 |
| 2 | `precommit` | 5 |
| 3 | `git` | 3 |
| 4 | `c4adr` | 6 |
| 5 | `ai_python` | 10 |
| 6 | `claude_api` | 13 |
| 7 | `preproc` | 18 |
| 8 | `docai` | 19 |
| 9 | `mcp_primer` | 14 |
| 10 | `docker_intro` | 7 |
| 11 | `streamlit30` | 12 |
| 12 | `ai901` | 20 |
| 13 | `ab620` | 21 |
| 14 | `postgres` | 23 |
| 15 | `dbt_fund` | 8 |
| 16 | `dbt_path` | 15 |
| 17 | `polars` | 24 |
| 18 | `airflow` | 25 |
| 19 | `terraform` | 26 |
| 20 | `ibm_ainative` | 31 |
| 21 | `dp700` | 27 |
| 22 | `dea` | 29 |
| 23 | `docai@revisit` | 39 |
| 24 | `langgraph` | 37 |
| 25 | `langchain_acad` | 38 |
| 26 | `skills` | 34 |
| 27 | `llmops` | 40 |
| 28 | `mcp_full` | 35 |
| 29 | `claude` | 44 |
| 30 | `ai103` | 42 |
| 31 | `dbx_genai` | 43 |

**Added:** `py4e` (#1), `mode_sql` (#2), `cs50p` (#9), `ai_prompting` (#11), `ibm_genai` (#16), `accuracy` (#17), `sql_ds` (#22), `dlai_de` (#28), `vectordb` (#30), `agentic` (#32), `claude_code` (#33), `eval_agents` (#36), `ai103_path` (#41).

**Wording changed (position or ruling):**

- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2.” → “Relational depth for the doc-ops store.”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### FormSense — `FORMSENSE_DISTRIBUTION_SCOPE_v1_8_STAGE1.md`

31 rows → 44 rows · 13 added · 0 removed.

| Old # | Course (key) | New # |
|---|---|---|
| 1 | `uv` | 4 |
| 2 | `precommit` | 5 |
| 3 | `git` | 3 |
| 4 | `c4adr` | 6 |
| 5 | `ai_python` | 10 |
| 6 | `claude_api` | 13 |
| 7 | `preproc` | 18 |
| 8 | `docai` | 19 |
| 9 | `mcp_primer` | 14 |
| 10 | `docker_intro` | 7 |
| 11 | `streamlit30` | 12 |
| 12 | `ai901` | 20 |
| 13 | `ab620` | 21 |
| 14 | `postgres` | 23 |
| 15 | `dbt_fund` | 8 |
| 16 | `dbt_path` | 15 |
| 17 | `polars` | 24 |
| 18 | `airflow` | 25 |
| 19 | `terraform` | 26 |
| 20 | `ibm_ainative` | 31 |
| 21 | `dp700` | 27 |
| 22 | `dea` | 29 |
| 23 | `docai@revisit` | 39 |
| 24 | `langgraph` | 37 |
| 25 | `langchain_acad` | 38 |
| 26 | `skills` | 34 |
| 27 | `llmops` | 40 |
| 28 | `mcp_full` | 35 |
| 29 | `claude` | 44 |
| 30 | `ai103` | 42 |
| 31 | `dbx_genai` | 43 |

**Added:** `py4e` (#1), `mode_sql` (#2), `cs50p` (#9), `ai_prompting` (#11), `ibm_genai` (#16), `accuracy` (#17), `sql_ds` (#22), `dlai_de` (#28), `vectordb` (#30), `agentic` (#32), `claude_code` (#33), `eval_agents` (#36), `ai103_path` (#41).

**Wording changed (position or ruling):**

- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2.” → “Relational depth for the doc-ops store.”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### ODI — `OPERATIONS_DEMAND_INTELLIGENCE_SCOPE_v3_0.md`

24 rows → 33 rows · 9 added · 0 removed.

| Old # | Course (key) | New # |
|---|---|---|
| 1 | `py4e` | 1 |
| 2 | `mode_sql` | 2 |
| 3 | `uv` | 4 |
| 4 | `precommit` | 5 |
| 5 | `git` | 3 |
| 6 | `c4adr` | 6 |
| 7 | `claude_api` | 12 |
| 8 | `streamlit30` | 11 |
| 9 | `ai901` | 15 |
| 10 | `ab620` | 16 |
| 11 | `postgres` | 18 |
| 12 | `dbt_fund` | 8 |
| 13 | `dbt_path` | 13 |
| 14 | `polars` | 19 |
| 15 | `airflow` | 20 |
| 16 | `terraform` | 21 |
| 17 | `ibm_ainative` | 25 |
| 18 | `dp700` | 22 |
| 19 | `dea` | 24 |
| 20 | `langgraph` | 28 |
| 21 | `langchain_acad` | 29 |
| 22 | `llmops` | 30 |
| 23 | `claude` | 33 |
| 24 | `ai103` | 32 |

**Added:** `docker_intro` (#7), `cs50p` (#9), `ai_python` (#10), `stats` (#14), `sql_ds` (#17), `dlai_de` (#23), `agentic` (#26), `claude_code` (#27), `ai103_path` (#31).

**Wording changed (position or ruling):**

- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — the” → “The”
- langgraph: “Opens S3 — agentic” → “Agentic”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### StreamSmart — `STREAMSMART_OPTIMIZER_SCOPE_v2_0_FULL_PRODUCTION.md`

19 rows → 33 rows · 14 added · 0 removed.

| Old # | Course (key) | New # |
|---|---|---|
| 1 | `uv` | 4 |
| 2 | `precommit` | 5 |
| 3 | `git` | 3 |
| 4 | `claude_api` | 13 |
| 5 | `streamlit30` | 11 |
| 6 | `docker_intro` | 7 |
| 7 | `ai901` | 14 |
| 8 | `ab620` | 15 |
| 9 | `dbt_fund` | 8 |
| 10 | `polars` | 16 |
| 11 | `airflow` | 17 |
| 12 | `kafka` | 18 |
| 13 | `terraform` | 19 |
| 14 | `dp700` | 20 |
| 15 | `dea` | 22 |
| 16 | `langgraph` | 29 |
| 17 | `langchain_acad` | 30 |
| 18 | `llmops` | 32 |
| 19 | `claude` | 33 |

**Added:** `py4e` (#1), `mode_sql` (#2), `c4adr` (#6), `cs50p` (#9), `ai_python` (#10), `ai30` (#12), `dlai_de` (#21), `dockerk8s` (#23), `ts_mcp` (#24), `vercel` (#25), `agentic` (#26), `claude_code` (#27), `mcp_full` (#28), `memory` (#31).

**Wording changed (position or ruling):**

- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- langgraph: “Opens S3 — agentic” → “Agentic”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### StreamSmart — `STREAMSMART_OPTIMIZER_SCOPE_v1_6_STAGE1.md`

19 rows → 33 rows · 14 added · 0 removed.

| Old # | Course (key) | New # |
|---|---|---|
| 1 | `uv` | 4 |
| 2 | `precommit` | 5 |
| 3 | `git` | 3 |
| 4 | `claude_api` | 13 |
| 5 | `streamlit30` | 11 |
| 6 | `docker_intro` | 7 |
| 7 | `ai901` | 14 |
| 8 | `ab620` | 15 |
| 9 | `dbt_fund` | 8 |
| 10 | `polars` | 16 |
| 11 | `airflow` | 17 |
| 12 | `kafka` | 18 |
| 13 | `terraform` | 19 |
| 14 | `dp700` | 20 |
| 15 | `dea` | 22 |
| 16 | `langgraph` | 29 |
| 17 | `langchain_acad` | 30 |
| 18 | `llmops` | 32 |
| 19 | `claude` | 33 |

**Added:** `py4e` (#1), `mode_sql` (#2), `c4adr` (#6), `cs50p` (#9), `ai_python` (#10), `ai30` (#12), `dlai_de` (#21), `dockerk8s` (#23), `ts_mcp` (#24), `vercel` (#25), `agentic` (#26), `claude_code` (#27), `mcp_full` (#28), `memory` (#31).

**Wording changed (position or ruling):**

- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- langgraph: “Opens S3 — agentic” → “Agentic”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### AFC Stage 1 §17 — `ATTENTION_FLOW_CATALYST_SCOPE_v9_1_STAGE1.md`

| Old # | Row (key) | New # |
|---|---|---|
| 1 | `uv` | 4 |
| 2 | `precommit` | 5 |
| 3 | `git` | 3 |
| 4 | `c4adr` | 6 |
| 5 | `claude_api` | 12 |
| 6 | `adv_rag` | 16 |
| 7 | `accuracy` | 15 |
| 8 | `ibm_genai` | 14 |
| 9 | `preproc` | 17 |
| 10 | `docker_intro` | 7 |
| 11 | `ai901` | 23 |
| 12 | `ab620` | 24 |
| 13 | `ml_spec` | 20 |
| 14 | `jansen` | 21 |
| 15 | `sklearn` | 22 |
| — | `kaggle` | — (optional, last) |

**Added:** `py4e`, `mode_sql`, `dbt_fund`, `cs50`, `cs50p`, `ai_python`, `dbt_path`, `mitx`, `stats`.

**Wording changed:**

- accuracy: “first among the AI courses” removed (the new order puts it after the Claude API course)

### Crucible Stage 1 §17

Two cells annotated (IBM Data Analyst archived; Deep Learning Specialization and López de Prado — CORRECTION 48). No row changed.

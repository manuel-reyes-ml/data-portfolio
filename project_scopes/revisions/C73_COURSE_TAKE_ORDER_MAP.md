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
3. **Stage per project** — each project's table is grouped by the stage in which *that project* uses the course. Default: the stage the roadmap schedules it in. Exceptions: dbt Fundamentals and the dbt Certified Developer Path are Stage 1 for DataVault only (CORRECTION 56 §2 builds DataVault's Stage 1 rules in dbt) and Stage 2 everywhere else (CORRECTION 56 keeps AFC's dbt work in S2; the other scopes already tagged both rows S2); a Stage-1 course a project first uses later moves to that stage, in front of the course it prepares (DataVault: MCP primer, Advanced RAG, Pre-processing; Crucible: MCP primer, ML Specialization; FormSense: MCP primer). **A Stage 1 build sheet carries its project's Stage 1 group only**; the Full-Production scope carries every stage.
4. **Level** — the provider's label where marked (P); otherwise inferred from prerequisites and content.
5. **Mapping** — a course is listed for a project when the project's build uses the skill it teaches. Shared spine (Python, SQL, Git, uv, pre-commit, C4 + ADR, Docker, CS50P, AI Python, the Claude API, the Claude Code course, AI-901, AB-620, the Claude exam) is listed everywhere.

## 2. Master order × projects

Each cell shows the stage in which that project uses the course (1, 2, 3, or D for the degree track); blank = not used by that project.

| # | Course / Certification | Stage | Level | DV | PC | PP | CR | AFC | FS | ODI | SS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Python for Everybody Specialization | S1 | Beginner | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 2 | Mode Analytics SQL Tutorial | S1 | Beginner | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 3 | Introduction to Git and GitHub | S1 | Beginner | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 4 | uv — Python Packaging & Environments | S1 | Beginner | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 5 | Pre-Commit Hooks — Molin four-part series | S1 | Beginner | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 6 | Architecture Documentation: C4 + ADR | S1 | Intermediate | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 7 | Docker for Beginners with Hands-on Labs | S1 | Beginner | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 8 | dbt Fundamentals | S2 row 5 · taken in S1, plan Weeks 5–6 (C56) | Beginner | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| 9 | CS50: Introduction to Computer Science | S1 | Beginner | 1 | 1 | 1 | 1 | 1 |  |  |  |
| 10 | CS50P — Introduction to Programming with Python | S1 | Beginner | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 11 | AI Python for Beginners | S1 | Beginner | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 12 | AI Prompting for Everyone | S1 | Beginner |  |  | 1 |  |  | 1 |  |  |
| 13 | 30 Days of Streamlit | S1 | Beginner | 1 |  | 1 |  |  | 1 | 1 | 1 |
| 14 | 30 Days of AI Challenge | S1 | Beginner |  |  | 1 |  |  |  |  | 1 |
| 15 | Building with the Claude API | S1 | Intermediate | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 16 | MCP: Build Rich-Context AI Apps — primer | S1 | Intermediate | 3 | 1 | 1 | 3 |  | 3 |  |  |
| 17 | dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)* | S2 row 6 · starts plan Week 11 (C56) | Advanced | 1 | 2 | 2 | 2 | 2 | 2 | 2 |  |
| 18 | IBM Generative AI Engineering PC (16 courses) | S1 · starts Month 4 (C56) | Beginner (P) |  | 1 | 1 | 1 | 1 | 1 |  |  |
| 19 | Improving Accuracy of LLM Applications | S1 | Intermediate | 1 | 1 | 1 | 1 | 1 | 1 |  |  |
| 20 | Building & Evaluating Advanced RAG | S1 | Intermediate | 2 |  | 1 | 1 | 1 |  |  |  |
| 21 | Pre-processing Unstructured Data for LLM Apps | S2 row 13 · taken in S1 (Build Progression) | Intermediate | 2 | 1 | 1 |  | 1 | 1 |  |  |
| 22 | MITx 6.00.1x — CS & Programming with Python | S1 | Intermediate | 1 | 1 | 1 | 1 | 1 |  |  |  |
| 23 | Statistics with Python Specialization — Inferential module first | S1 (elective) | Intermediate |  | 1 | 1 | 1 | 1 |  | 1 |  |
| 24 | Machine Learning Specialization (Andrew Ng) | S1 (AFC-scoped, C48) | Beginner |  |  |  | 3 | 1 |  |  |  |
| 25 | 📗 *Machine Learning for Trading* (Jansen, Packt 3rd ed., 2026) — committed buy *(CORRECTION 51)* | S1 (Phase 2) | — |  |  |  |  | 1 |  |  |  |
| 26 | ⏸️ Conda Basics + official conda intro | S1 | Beginner |  |  |  | 1 |  |  |  |  |
| 27 | 🎖️ **AI-901** Azure AI Fundamentals | S1 · Q2, plan Weeks 13–14 (C58) | — | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 28 | ⏸️ **AB-620** AI Agent Builder Associate | S1–S2 | — | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 29 | Data Engineering Foundations Specialization | S2 | Beginner | 2 | 2 |  |  |  |  |  |  |
| 30 | SQL for Data Science | S2 | Beginner | 2 | 2 | 2 | 2 | 2 | 2 | 2 |  |
| 31 | PostgreSQL for Everybody + use-the-index-luke.com | S2 | Intermediate | 2 | 2 | 2 | 2 | 2 | 2 | 2 |  |
| 32 | ⚡ Dataframe Engine Boundary — Polars-first pipelines | S2 | Intermediate | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| 33 | Astronomer Academy — Airflow 101 + DAG Authoring | S2 | Intermediate | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| 34 | Apache Kafka 101 | S2 | Beginner | 2 | 2 |  | 2 |  |  |  | 2 |
| 35 | Terraform Fundamentals | S2 | Beginner | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| 36 | ⏸️ **dbt Analytics Engineering** certification | S2 · conditional (C37) | — | 2 | 2 |  |  |  |  |  |  |
| 37 | 🎖️ **DP-700** Fabric Data Engineer | S2 | — | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| 38 | BigQuery for Data Analysts | S2 | Intermediate | 2 |  |  |  |  |  |  |  |
| 39 | Snowflake Data Engineering PC | S2 | Beginner (P) | 2 | 2 |  |  |  |  |  |  |
| 40 | Google Business Intelligence PC | S2 · after the dbt path (C71) | Advanced (P) | 2 |  |  |  |  |  |  |  |
| 41 | ⏸️ Tableau BI Analyst PC — courses 4, 5, 8 only (fallback) | S2 | Intermediate | 2 |  |  |  |  |  |  |  |
| 42 | DeepLearning.AI Data Engineering PC (with AWS) | S2 | Intermediate (P) | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| 43 | 🎖️ **AWS DEA-C01** Data Engineer Associate | S2 | — | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| 44 | Docker & Kubernetes Masterclass | S2 | Intermediate | 2 | 2 | 2 | 2 |  |  |  | 2 |
| 45 | Databricks Academy — Data Engineering with Apache Spark | S2 | Intermediate | 2 |  |  | 2 |  |  |  |  |
| 46 | ⏸️ Platform slot — **take exactly ONE**: SnowPro Core / DP-750 / Databricks DE | S2 | — | 2 | 2 | 2 | 2 |  |  |  |  |
| 47 | Finance-domain optionality — SIE (FINRA) · BMC (Bloomberg) | S2 (optional, never canon) | — |  |  |  | 2 | 2 |  |  |  |
| 48 | Vector Databases: from Embeddings to Applications | S2 | Beginner |  |  | 2 |  | 2 | 2 |  |  |
| 49 | Retrieval Augmented Generation (RAG) — Production Ready | S2 | Intermediate | 2 |  | 2 |  | 2 |  |  |  |
| 50 | Retrieval Augmented Generation (RAG) — Full Course | S2 | Intermediate (P) |  |  | 2 |  | 2 |  |  |  |
| 51 | IBM AI-Native Data Engineering PC (targeted courses ③⑤⑥) | S2 | Intermediate | 2 | 2 | 2 | 2 | 2 | 2 | 2 |  |
| 52 | Knowledge Graphs for RAG | S2 | Intermediate |  |  | 2 |  | 2 |  |  |  |
| 53 | TypeScript + MCP Server Sprint — HF MCP Course · Total TypeScript + Zod · MCP TS SDK | S2 | Intermediate |  |  | 2 |  |  |  |  | 2 |
| 54 | Vercel AI SDK — AI last-mile build | S2 (inside the sprint's 2 weeks) | Intermediate |  |  | 2 |  |  |  |  | 2 |
| 55 | 🔭 Rust for Data Engineering | S2 | — | 2 | 2 |  | 2 |  |  |  |  |
| 56 | Agentic AI (Andrew Ng) | S3 | Intermediate | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| 57 | Claude Code: A Highly Agentic Coding Assistant | S3 | Beginner | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| 58 | Agent Skills with Anthropic | S3 | Beginner |  | 3 | 3 | 3 | 3 | 3 |  |  |
| 59 | MCP — Advanced Topics (full) | S3 | Intermediate | 3 | 3 | 3 | 3 |  | 3 |  | 3 |
| 60 | Evaluating AI Agents | S3 | Intermediate | 3 | 3 | 3 | 3 | 3 | 3 |  |  |
| 61 | AI Agents in LangGraph | S3 | Intermediate | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| 62 | LangChain Academy (LangGraph + LangSmith) | S3 | Intermediate | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| 63 | Long-Term Agentic Memory with LangGraph | S3 | Advanced |  | 3 |  |  |  |  |  | 3 |
| 64 | Document AI: From OCR to Agentic Doc Extraction | S3 | Intermediate |  | 1 |  |  |  | 1 |  |  |
| 65 | Automated Testing for LLMOps | S3 | Intermediate | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| 66 | Generative AI with Large Language Models | S3 | Intermediate |  |  | 3 |  | 3 |  |  |  |
| 67 | ⏸️ 📕 *Generative AI for Trading and Asset Management* (Chan & Medina) — optional *(CORRECTION 51)* | S3 | — |  |  |  |  | 3 |  |  |  |
| 68 | HuggingFace LLM Course | S3 | Intermediate |  |  | 3 |  | 3 |  |  |  |
| 69 | Finetuning Large Language Models | S3 | Intermediate |  |  | 3 |  |  |  |  |  |
| 70 | Fast & Efficient LLM Inference with vLLM | S3 | Advanced |  |  | 3 |  |  |  |  |  |
| 71 | Neo4j GraphAcademy — Knowledge Graphs & GraphRAG path | S3 | Intermediate |  |  | 2 |  | 2 |  |  |  |
| 72 | 🎖️ **Neo4j Certified Professional** | S3 | — |  |  | 2 |  | 2 |  |  |  |
| 73 | AI-103 Learning Path — Foundry & Azure AI Agents | S3 | Intermediate | 3 | 3 | 3 |  |  | 3 | 3 |  |
| 74 | 🎖️ **AI-103** Azure AI Apps & Agents Developer | S3 | — | 3 | 3 | 3 |  |  | 3 | 3 |  |
| 75 | Build Custom Engine Agents with the M365 Agents SDK | S3 | Intermediate |  | 3 |  |  |  |  |  |  |
| 76 | NCA-GENL prep — NVIDIA DLI ① Building RAG Agents with LLMs · ② prompt-engineering + RAG blueprint pair · ③ transformer NLP only if needed | S3 | Intermediate |  | 3 | 3 |  | 3 |  |  |  |
| 77 | 🎖️ **NVIDIA NCA-GENL** | S3 | — |  | 3 | 3 |  | 3 |  |  |  |
| 78 | 🎖️ **Databricks GenAI Engineer Associate** | S3 | — | 3 | 3 | 3 | 3 | 3 | 3 |  |  |
| 79 | ⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)* | S3 | — | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| 80 | OMSCS CS 7646 — Machine Learning for Trading | Degree track · Spring 2028+ | Advanced |  |  |  | D | D |  |  |  |

### Courses per stage, per project (confirmed)

| Project | Stage 1 | Stage 2 | Stage 3 | Degree | Total |
|---|---|---|---|---|---|
| DataVault | 18 | 23 | 12 | 0 | 53 |
| PostCheck | 20 | 18 | 16 | 0 | 54 |
| PolicyPulse | 23 | 21 | 18 | 0 | 62 |
| Crucible | 19 | 17 | 12 | 1 | 49 |
| AFC | 21 | 18 | 14 | 1 | 54 |
| FormSense | 18 | 12 | 14 | 0 | 44 |
| ODI | 14 | 11 | 8 | 0 | 33 |
| StreamSmart | 14 | 11 | 8 | 0 | 33 |

Stage 1 counts equal the rows in each Stage 1 build sheet (AFC's §17 adds its two reading-list rows; ODI has no separate build sheet). FormSense counts Document AI twice (Stage 1, and the Stage 3 revisit); AFC counts its two books (Jansen in Stage 1, Chan & Medina in Stage 3).

## 3. Roadmap items deliberately not mapped to a project

| Item | Why it has no project row |
|---|---|
| 🔭 IBM AI Engineering PC (S3 row 16) | watchlist, 0 hrs (C43) — the ML / deep-learning re-entry slot; no project's build needs it |
| ⏸️ CodeSignal — Mastering Algorithms and Data Structures in Python (S3 row 17) | conditional pre-apply refresher (C60) — interview readiness, not a project skill |
| CU Boulder DSA pathway + OMSCS core courses | degree track (C44) — general CS, not project skills; CS 7646 is the one elective mapped |
| Employer domain-credential track (RPF · QKA · CEBS) | employer program — not a project skill |

Every other course, certification and book in the roadmap's stage tables appears in at least one project table.

## 4. Row-by-row audit

### DataVault — `DATAVAULT_1099_DATA_PLATFORM_SCOPE_v1_0_FULL_PRODUCTION.md` (all stages)

38 rows → 53 rows · 15 added · 0 removed.

| Old # | Course (key) | New # | Stage group |
|---|---|---|---|
| 1 | `py4e` | 1 | S1 |
| 2 | `mode_sql` | 2 | S1 |
| 3 | `cs50p` | 10 | S1 |
| 4 | `uv` | 4 | S1 |
| 5 | `precommit` | 5 | S1 |
| 6 | `git` | 3 | S1 |
| 7 | `c4adr` | 6 | S1 |
| 8 | `ai_python` | 11 | S1 |
| 9 | `claude_api` | 13 | S1 |
| 10 | `preproc` | 39 | S2 |
| 11 | `docker_intro` | 7 | S1 |
| 12 | `streamlit30` | 12 | S1 |
| 13 | `mitx` | 16 | S1 |
| 14 | `ai901` | 17 | S1 |
| 15 | `ab620` | 18 | S1 |
| 16 | `postgres` | 21 | S2 |
| 17 | `dbt_fund` | 8 | S1 |
| 18 | `dbt_path` | 14 | S1 |
| 19 | `polars` | 22 | S2 |
| 20 | `airflow` | 23 | S2 |
| 21 | `kafka` | 24 | S2 |
| 22 | `terraform` | 25 | S2 |
| 23 | `ibm_ainative` | 40 | S2 |
| 24 | `snowflake` | 29 | S2 |
| 25 | `databricks` | 35 | S2 |
| 26 | `bigquery` | 28 | S2 |
| 27 | `dp700` | 27 | S2 |
| 28 | `dea` | 33 | S2 |
| 29 | `lakehouse` | 36 | S2 |
| 30 | `dbt_ae` | 26 | S2 |
| 31 | `langgraph` | 47 | S3 |
| 32 | `langchain_acad` | 48 | S3 |
| 33 | `llmops` | 49 | S3 |
| 34 | `mcp_full` | 45 | S3 |
| 35 | `accuracy` | 15 | S1 |
| 36 | `claude` | 53 | S3 |
| 37 | `ai103` | 51 | S3 |
| 38 | `dbx_genai` | 52 | S3 |

**Added:** `cs50` (#9), `ibm_de` (#19), `sql_ds` (#20), `google_bi` (#30), `tableau_fb` (#31), `dlai_de` (#32), `dockerk8s` (#34), `adv_rag` (#37), `rag_prod` (#38), `rust` (#41), `agentic` (#42), `claude_code` (#43), `mcp_primer` (#44), `eval_agents` (#46), `ai103_path` (#50).

**Wording changed (position or ruling):**

- mode_sql: “long before dbt” → “before it becomes dbt”
- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- dbt_path: “Straight after Fundamentals — this is” → “After Fundamentals —”
- accuracy: “Revisited at depth once there is a real eval set.” → “Eval from scratch for the S1 exception explainer's gate; revisited at depth once the S3 Analyst has a real eval set.”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — warehouse modelling and query plans before dbt is introduced.” → “Warehouse modelling and query plans under the dbt models.”
- dbt_ae: appended “🆕 *C66: ~$200 stands — no individual voucher route.*”
- dea: “Immediately after DP-700;” → “Straight after the DL.AI Data Engineering coursework;”
- langgraph: “Opens S3 — the” → “The”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### DataVault — `DATAVAULT_1099_DATA_PLATFORM_SCOPE_v2_1_STAGE1.md` (Stage 1 build sheet)

38 rows → 18 Stage 1 rows · 21 old rows are Stage 2/3 and now live only in the Full-Production table (same row there, nothing dropped).

| Old # | Course (key) | Where it is now |
|---|---|---|
| 1 | `py4e` | #1 here |
| 2 | `mode_sql` | #2 here |
| 3 | `cs50p` | #10 here |
| 4 | `uv` | #4 here |
| 5 | `precommit` | #5 here |
| 6 | `git` | #3 here |
| 7 | `c4adr` | #6 here |
| 8 | `ai_python` | #11 here |
| 9 | `claude_api` | #13 here |
| 10 | `preproc` | Full-Production #39 (S2) |
| 11 | `docker_intro` | #7 here |
| 12 | `streamlit30` | #12 here |
| 13 | `mitx` | #16 here |
| 14 | `ai901` | #17 here |
| 15 | `ab620` | #18 here |
| 16 | `postgres` | Full-Production #21 (S2) |
| 17 | `dbt_fund` | #8 here |
| 18 | `dbt_path` | #14 here |
| 19 | `polars` | Full-Production #22 (S2) |
| 20 | `airflow` | Full-Production #23 (S2) |
| 21 | `kafka` | Full-Production #24 (S2) |
| 22 | `terraform` | Full-Production #25 (S2) |
| 23 | `ibm_ainative` | Full-Production #40 (S2) |
| 24 | `snowflake` | Full-Production #29 (S2) |
| 25 | `databricks` | Full-Production #35 (S2) |
| 26 | `bigquery` | Full-Production #28 (S2) |
| 27 | `dp700` | Full-Production #27 (S2) |
| 28 | `dea` | Full-Production #33 (S2) |
| 29 | `lakehouse` | Full-Production #36 (S2) |
| 30 | `dbt_ae` | Full-Production #26 (S2) |
| 31 | `langgraph` | Full-Production #47 (S3) |
| 32 | `langchain_acad` | Full-Production #48 (S3) |
| 33 | `llmops` | Full-Production #49 (S3) |
| 34 | `mcp_full` | Full-Production #45 (S3) |
| 35 | `accuracy` | #15 here |
| 36 | `claude` | Full-Production #53 (S3) |
| 37 | `ai103` | Full-Production #51 (S3) |
| 38 | `dbx_genai` | Full-Production #52 (S3) |

**Added:** `cs50` (#9).

**Wording changed (position or ruling):**

- mode_sql: “long before dbt” → “before it becomes dbt”
- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- dbt_path: “Straight after Fundamentals — this is” → “After Fundamentals —”
- accuracy: “Revisited at depth once there is a real eval set.” → “Eval from scratch for the S1 exception explainer's gate; revisited at depth once the S3 Analyst has a real eval set.”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — warehouse modelling and query plans before dbt is introduced.” → “Warehouse modelling and query plans under the dbt models.”
- dbt_ae: appended “🆕 *C66: ~$200 stands — no individual voucher route.*”
- dea: “Immediately after DP-700;” → “Straight after the DL.AI Data Engineering coursework;”
- langgraph: “Opens S3 — the” → “The”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### PostCheck — `POSTCHECK_QA_AGENT_SCOPE_v1_0_FULL_PRODUCTION.md` (all stages)

39 rows → 54 rows · 15 added · 0 removed.

| Old # | Course (key) | New # | Stage group |
|---|---|---|---|
| 1 | `uv` | 4 | S1 |
| 2 | `precommit` | 5 | S1 |
| 3 | `git` | 3 | S1 |
| 4 | `c4adr` | 6 | S1 |
| 5 | `claude_api` | 11 | S1 |
| 6 | `ibm_genai` | 13 | S1 |
| 7 | `docai` | 16 | S1 |
| 8 | `preproc` | 15 | S1 |
| 9 | `accuracy` | 14 | S1 |
| 10 | `mcp_primer` | 12 | S1 |
| 11 | `docker_intro` | 7 | S1 |
| 12 | `cs50p` | 9 | S1 |
| 13 | `mitx` | 17 | S1 |
| 14 | `ai901` | 19 | S1 |
| 15 | `ab620` | 20 | S1 |
| 16 | `postgres` | 23 | S2 |
| 17 | `dbt_fund` | 24 | S2 |
| 18 | `dbt_path` | 25 | S2 |
| 19 | `polars` | 26 | S2 |
| 20 | `airflow` | 27 | S2 |
| 21 | `terraform` | 29 | S2 |
| 22 | `ibm_ainative` | 37 | S2 |
| 23 | `dp700` | 31 | S2 |
| 24 | `dea` | 34 | S2 |
| 25 | `lakehouse` | 36 | S2 |
| 26 | `dbt_ae` | 30 | S2 |
| 27 | `eval_agents` | 43 | S3 |
| 28 | `llmops` | 47 | S3 |
| 29 | `langgraph` | 44 | S3 |
| 30 | `langchain_acad` | 45 | S3 |
| 31 | `skills` | 41 | S3 |
| 32 | `mcp_full` | 42 | S3 |
| 33 | `ai103_path` | 48 | S3 |
| 34 | `m365` | 50 | S3 |
| 35 | `nvidia_prep` | 51 | S3 |
| 36 | `claude` | 54 | S3 |
| 37 | `ai103` | 49 | S3 |
| 38 | `ncagenl` | 52 | S3 |
| 39 | `dbx_genai` | 53 | S3 |

**Added:** `py4e` (#1), `mode_sql` (#2), `cs50` (#8), `ai_python` (#10), `stats` (#18), `ibm_de` (#21), `sql_ds` (#22), `kafka` (#28), `snowflake` (#32), `dlai_de` (#33), `dockerk8s` (#35), `rust` (#38), `agentic` (#39), `claude_code` (#40), `memory` (#46).

**Wording changed (position or ruling):**

- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — the” → “The”
- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- dbt_ae: appended “🆕 *C66: ~$200 stands — no individual voucher route.*”
- eval_agents: “**Opens S3 — carries” → “**Carries”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### PostCheck — `POSTCHECK_QA_AGENT_SCOPE_v1_1_STAGE1.md` (Stage 1 build sheet)

39 rows → 20 Stage 1 rows · 24 old rows are Stage 2/3 and now live only in the Full-Production table (same row there, nothing dropped).

| Old # | Course (key) | Where it is now |
|---|---|---|
| 1 | `uv` | #4 here |
| 2 | `precommit` | #5 here |
| 3 | `git` | #3 here |
| 4 | `c4adr` | #6 here |
| 5 | `claude_api` | #11 here |
| 6 | `ibm_genai` | #13 here |
| 7 | `docai` | #16 here |
| 8 | `preproc` | #15 here |
| 9 | `accuracy` | #14 here |
| 10 | `mcp_primer` | #12 here |
| 11 | `docker_intro` | #7 here |
| 12 | `cs50p` | #9 here |
| 13 | `mitx` | #17 here |
| 14 | `ai901` | #19 here |
| 15 | `ab620` | #20 here |
| 16 | `postgres` | Full-Production #23 (S2) |
| 17 | `dbt_fund` | Full-Production #24 (S2) |
| 18 | `dbt_path` | Full-Production #25 (S2) |
| 19 | `polars` | Full-Production #26 (S2) |
| 20 | `airflow` | Full-Production #27 (S2) |
| 21 | `terraform` | Full-Production #29 (S2) |
| 22 | `ibm_ainative` | Full-Production #37 (S2) |
| 23 | `dp700` | Full-Production #31 (S2) |
| 24 | `dea` | Full-Production #34 (S2) |
| 25 | `lakehouse` | Full-Production #36 (S2) |
| 26 | `dbt_ae` | Full-Production #30 (S2) |
| 27 | `eval_agents` | Full-Production #43 (S3) |
| 28 | `llmops` | Full-Production #47 (S3) |
| 29 | `langgraph` | Full-Production #44 (S3) |
| 30 | `langchain_acad` | Full-Production #45 (S3) |
| 31 | `skills` | Full-Production #41 (S3) |
| 32 | `mcp_full` | Full-Production #42 (S3) |
| 33 | `ai103_path` | Full-Production #48 (S3) |
| 34 | `m365` | Full-Production #50 (S3) |
| 35 | `nvidia_prep` | Full-Production #51 (S3) |
| 36 | `claude` | Full-Production #54 (S3) |
| 37 | `ai103` | Full-Production #49 (S3) |
| 38 | `ncagenl` | Full-Production #52 (S3) |
| 39 | `dbx_genai` | Full-Production #53 (S3) |

**Added:** `py4e` (#1), `mode_sql` (#2), `cs50` (#8), `ai_python` (#10), `stats` (#18).

**Wording changed (position or ruling):**

- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — the” → “The”
- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- dbt_ae: appended “🆕 *C66: ~$200 stands — no individual voucher route.*”
- eval_agents: “**Opens S3 — carries” → “**Carries”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### PolicyPulse — `POLICYPULSE_HR_RAG_SCOPE_v2_0_FULL_PRODUCTION.md` (all stages)

42 rows → 62 rows · 20 added · 0 removed.

| Old # | Course (key) | New # | Stage group |
|---|---|---|---|
| 1 | `uv` | 4 | S1 |
| 2 | `precommit` | 5 | S1 |
| 3 | `git` | 3 | S1 |
| 4 | `c4adr` | 6 | S1 |
| 5 | `claude_api` | 14 | S1 |
| 6 | `ibm_genai` | 16 | S1 |
| 7 | `adv_rag` | 18 | S1 |
| 8 | `accuracy` | 17 | S1 |
| 9 | `mcp_primer` | 15 | S1 |
| 10 | `docker_intro` | 7 | S1 |
| 11 | `streamlit30` | 12 | S1 |
| 12 | `cs50p` | 9 | S1 |
| 13 | `mitx` | 20 | S1 |
| 14 | `ai901` | 22 | S1 |
| 15 | `ab620` | 23 | S1 |
| 16 | `postgres` | 25 | S2 |
| 17 | `dbt_fund` | 26 | S2 |
| 18 | `dbt_path` | 27 | S2 |
| 19 | `polars` | 28 | S2 |
| 20 | `airflow` | 29 | S2 |
| 21 | `terraform` | 30 | S2 |
| 22 | `ibm_ainative` | 39 | S2 |
| 23 | `vectordb` | 36 | S2 |
| 24 | `preproc` | 19 | S1 |
| 25 | `kg_rag` | 40 | S2 |
| 26 | `dp700` | 31 | S2 |
| 27 | `dea` | 33 | S2 |
| 28 | `lakehouse` | 35 | S2 |
| 29 | `mcp_full` | 48 | S3 |
| 30 | `langgraph` | 50 | S3 |
| 31 | `langchain_acad` | 51 | S3 |
| 32 | `skills` | 47 | S3 |
| 33 | `llmops` | 52 | S3 |
| 34 | `hf_llm` | 54 | S3 |
| 35 | `neo4j` | 41 | S2 |
| 36 | `nvidia_prep` | 59 | S3 |
| 37 | `ai103_path` | 57 | S3 |
| 38 | `neo4j_cp` | 42 | S2 |
| 39 | `ncagenl` | 60 | S3 |
| 40 | `ai103` | 58 | S3 |
| 41 | `claude` | 62 | S3 |
| 42 | `dbx_genai` | 61 | S3 |

**Added:** `py4e` (#1), `mode_sql` (#2), `cs50` (#8), `ai_python` (#10), `ai_prompting` (#11), `ai30` (#13), `stats` (#21), `sql_ds` (#24), `dlai_de` (#32), `dockerk8s` (#34), `rag_prod` (#37), `rag_full` (#38), `ts_mcp` (#43), `vercel` (#44), `agentic` (#45), `claude_code` (#46), `eval_agents` (#49), `genai_llm` (#53), `finetune` (#55), `vllm` (#56).

**Wording changed (position or ruling):**

- preproc: “Same — the 1-hour version of what AI-Native teaches in 24.” → “Short — the 1-hour version of what the IBM AI-Native PC teaches in 24 hours; skim if hours are tight.”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — metadata” → “Metadata”
- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- vectordb: “the AI-Native course above” → “the IBM AI-Native PC later in S2”
- mcp_full: “Opens S3 — read” → “Read”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### PolicyPulse — `POLICYPULSE_HR_RAG_SCOPE_v1_6_STAGE1.md` (Stage 1 build sheet)

42 rows → 23 Stage 1 rows · 26 old rows are Stage 2/3 and now live only in the Full-Production table (same row there, nothing dropped).

| Old # | Course (key) | Where it is now |
|---|---|---|
| 1 | `uv` | #4 here |
| 2 | `precommit` | #5 here |
| 3 | `git` | #3 here |
| 4 | `c4adr` | #6 here |
| 5 | `claude_api` | #14 here |
| 6 | `ibm_genai` | #16 here |
| 7 | `adv_rag` | #18 here |
| 8 | `accuracy` | #17 here |
| 9 | `mcp_primer` | #15 here |
| 10 | `docker_intro` | #7 here |
| 11 | `streamlit30` | #12 here |
| 12 | `cs50p` | #9 here |
| 13 | `mitx` | #20 here |
| 14 | `ai901` | #22 here |
| 15 | `ab620` | #23 here |
| 16 | `postgres` | Full-Production #25 (S2) |
| 17 | `dbt_fund` | Full-Production #26 (S2) |
| 18 | `dbt_path` | Full-Production #27 (S2) |
| 19 | `polars` | Full-Production #28 (S2) |
| 20 | `airflow` | Full-Production #29 (S2) |
| 21 | `terraform` | Full-Production #30 (S2) |
| 22 | `ibm_ainative` | Full-Production #39 (S2) |
| 23 | `vectordb` | Full-Production #36 (S2) |
| 24 | `preproc` | #19 here |
| 25 | `kg_rag` | Full-Production #40 (S2) |
| 26 | `dp700` | Full-Production #31 (S2) |
| 27 | `dea` | Full-Production #33 (S2) |
| 28 | `lakehouse` | Full-Production #35 (S2) |
| 29 | `mcp_full` | Full-Production #48 (S3) |
| 30 | `langgraph` | Full-Production #50 (S3) |
| 31 | `langchain_acad` | Full-Production #51 (S3) |
| 32 | `skills` | Full-Production #47 (S3) |
| 33 | `llmops` | Full-Production #52 (S3) |
| 34 | `hf_llm` | Full-Production #54 (S3) |
| 35 | `neo4j` | Full-Production #41 (S2) |
| 36 | `nvidia_prep` | Full-Production #59 (S3) |
| 37 | `ai103_path` | Full-Production #57 (S3) |
| 38 | `neo4j_cp` | Full-Production #42 (S2) |
| 39 | `ncagenl` | Full-Production #60 (S3) |
| 40 | `ai103` | Full-Production #58 (S3) |
| 41 | `claude` | Full-Production #62 (S3) |
| 42 | `dbx_genai` | Full-Production #61 (S3) |

**Added:** `py4e` (#1), `mode_sql` (#2), `cs50` (#8), `ai_python` (#10), `ai_prompting` (#11), `ai30` (#13), `stats` (#21).

**Wording changed (position or ruling):**

- preproc: “Same — the 1-hour version of what AI-Native teaches in 24.” → “Short — the 1-hour version of what the IBM AI-Native PC teaches in 24 hours; skim if hours are tight.”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — metadata” → “Metadata”
- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- vectordb: “the AI-Native course above” → “the IBM AI-Native PC later in S2”
- mcp_full: “Opens S3 — read” → “Read”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### Crucible — `CRUCIBLE_SCOPE_v1_0_FULL_PRODUCTION.md` (all stages)

31 rows → 49 rows · 18 added · 0 removed.

| Old # | Course (key) | New # | Stage group |
|---|---|---|---|
| 1 | `py4e` | 1 | S1 |
| 2 | `cs50p` | 9 | S1 |
| 3 | `uv` | 4 | S1 |
| 4 | `precommit` | 5 | S1 |
| 5 | `git` | 3 | S1 |
| 6 | `c4adr` | 6 | S1 |
| 7 | `ai_python` | 10 | S1 |
| 8 | `claude_api` | 11 | S1 |
| 9 | `accuracy` | 13 | S1 |
| 10 | `docker_intro` | 7 | S1 |
| 11 | `mitx` | 15 | S1 |
| 12 | `ai901` | 18 | S1 |
| 13 | `ab620` | 19 | S1 |
| 14 | `postgres` | 21 | S2 |
| 15 | `polars` | 24 | S2 |
| 16 | `ibm_ainative` | 35 | S2 |
| 17 | `dbt_fund` | 22 | S2 |
| 18 | `dbt_path` | 23 | S2 |
| 19 | `airflow` | 25 | S2 |
| 20 | `terraform` | 27 | S2 |
| 21 | `databricks` | 32 | S2 |
| 22 | `dp700` | 28 | S2 |
| 23 | `dea` | 30 | S2 |
| 24 | `lakehouse` | 33 | S2 |
| 25 | `langgraph` | 43 | S3 |
| 26 | `langchain_acad` | 44 | S3 |
| 27 | `skills` | 39 | S3 |
| 28 | `llmops` | 45 | S3 |
| 29 | `mcp_full` | 41 | S3 |
| 30 | `claude` | 48 | S3 |
| 31 | `dbx_genai` | 47 | S3 |

**Added:** `mode_sql` (#2), `cs50` (#8), `ibm_genai` (#12), `adv_rag` (#14), `stats` (#16), `conda` (#17), `sql_ds` (#20), `kafka` (#26), `dlai_de` (#29), `dockerk8s` (#31), `sie_bmc` (#34), `rust` (#36), `agentic` (#37), `claude_code` (#38), `mcp_primer` (#40), `eval_agents` (#42), `ml_spec` (#46), `cs7646` (#49).

**Wording changed (position or ruling):**

- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — the” → “The”
- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- langgraph: “Opens S3 — **the” → “**The”

### Crucible — `CRUCIBLE_SCOPE_v3_1_STAGE1.md` (Stage 1 build sheet)

31 rows → 19 Stage 1 rows · 18 old rows are Stage 2/3 and now live only in the Full-Production table (same row there, nothing dropped).

| Old # | Course (key) | Where it is now |
|---|---|---|
| 1 | `py4e` | #1 here |
| 2 | `cs50p` | #9 here |
| 3 | `uv` | #4 here |
| 4 | `precommit` | #5 here |
| 5 | `git` | #3 here |
| 6 | `c4adr` | #6 here |
| 7 | `ai_python` | #10 here |
| 8 | `claude_api` | #11 here |
| 9 | `accuracy` | #13 here |
| 10 | `docker_intro` | #7 here |
| 11 | `mitx` | #15 here |
| 12 | `ai901` | #18 here |
| 13 | `ab620` | #19 here |
| 14 | `postgres` | Full-Production #21 (S2) |
| 15 | `polars` | Full-Production #24 (S2) |
| 16 | `ibm_ainative` | Full-Production #35 (S2) |
| 17 | `dbt_fund` | Full-Production #22 (S2) |
| 18 | `dbt_path` | Full-Production #23 (S2) |
| 19 | `airflow` | Full-Production #25 (S2) |
| 20 | `terraform` | Full-Production #27 (S2) |
| 21 | `databricks` | Full-Production #32 (S2) |
| 22 | `dp700` | Full-Production #28 (S2) |
| 23 | `dea` | Full-Production #30 (S2) |
| 24 | `lakehouse` | Full-Production #33 (S2) |
| 25 | `langgraph` | Full-Production #43 (S3) |
| 26 | `langchain_acad` | Full-Production #44 (S3) |
| 27 | `skills` | Full-Production #39 (S3) |
| 28 | `llmops` | Full-Production #45 (S3) |
| 29 | `mcp_full` | Full-Production #41 (S3) |
| 30 | `claude` | Full-Production #48 (S3) |
| 31 | `dbx_genai` | Full-Production #47 (S3) |

**Added:** `mode_sql` (#2), `cs50` (#8), `ibm_genai` (#12), `adv_rag` (#14), `stats` (#16), `conda` (#17).

**Wording changed (position or ruling):**

- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — the” → “The”
- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- langgraph: “Opens S3 — **the” → “**The”

### AFC — `ATTENTION_FLOW_CATALYST_SCOPE_v9_2_FULL_PRODUCTION.md` (all stages)

34 rows → 54 rows · 20 added · 0 removed.

| Old # | Course (key) | New # | Stage group |
|---|---|---|---|
| 1 | `uv` | 4 | S1 |
| 2 | `precommit` | 5 | S1 |
| 3 | `git` | 3 | S1 |
| 4 | `c4adr` | 6 | S1 |
| 5 | `claude_api` | 11 | S1 |
| 6 | `adv_rag` | 14 | S1 |
| 7 | `accuracy` | 13 | S1 |
| 8 | `ibm_genai` | 12 | S1 |
| 9 | `preproc` | 15 | S1 |
| 10 | `docker_intro` | 7 | S1 |
| 11 | `ai901` | 20 | S1 |
| 12 | `ab620` | 21 | S1 |
| 12a | `ml_spec` | 18 | S1 |
| 12b | `jansen` | 19 | S1 |
| 12c | `chan_medina` | 48 | S3 |
| 13 | `postgres` | 23 | S2 |
| 14 | `polars` | 26 | S2 |
| 15 | `ibm_ainative` | 36 | S2 |
| 16 | `dbt_fund` | 24 | S2 |
| 17 | `dbt_path` | 25 | S2 |
| 18 | `airflow` | 27 | S2 |
| 19 | `terraform` | 28 | S2 |
| 20 | `dp700` | 29 | S2 |
| 21 | `dea` | 31 | S2 |
| 22 | `kg_rag` | 37 | S2 |
| 23 | `neo4j` | 38 | S2 |
| 24 | `hf_llm` | 49 | S3 |
| 25 | `nvidia_prep` | 50 | S3 |
| 26 | `langchain_acad` | 45 | S3 |
| 27 | `llmops` | 46 | S3 |
| 28 | `neo4j_cp` | 39 | S2 |
| 29 | `ncagenl` | 51 | S3 |
| 30 | `claude` | 53 | S3 |
| 31 | `dbx_genai` | 52 | S3 |

**Added:** `py4e` (#1), `mode_sql` (#2), `cs50` (#8), `cs50p` (#9), `ai_python` (#10), `mitx` (#16), `stats` (#17), `sql_ds` (#22), `dlai_de` (#30), `sie_bmc` (#32), `vectordb` (#33), `rag_prod` (#34), `rag_full` (#35), `agentic` (#40), `claude_code` (#41), `skills` (#42), `eval_agents` (#43), `langgraph` (#44), `genai_llm` (#47), `cs7646` (#54).

**Wording changed (position or ruling):**

- accuracy: “Take first among the AI courses.” → “(removed)”
- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — the” → “The”
- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- kg_rag: “Opens S3 — the” → “The”

### FormSense — `FORMSENSE_DISTRIBUTION_SCOPE_v2_0_FULL_PRODUCTION.md` (all stages)

31 rows → 44 rows · 13 added · 0 removed.

| Old # | Course (key) | New # | Stage group |
|---|---|---|---|
| 1 | `uv` | 4 | S1 |
| 2 | `precommit` | 5 | S1 |
| 3 | `git` | 3 | S1 |
| 4 | `c4adr` | 6 | S1 |
| 5 | `ai_python` | 9 | S1 |
| 6 | `claude_api` | 12 | S1 |
| 7 | `preproc` | 15 | S1 |
| 8 | `docai` | 16 | S1 |
| 9 | `mcp_primer` | 34 | S3 |
| 10 | `docker_intro` | 7 | S1 |
| 11 | `streamlit30` | 11 | S1 |
| 12 | `ai901` | 17 | S1 |
| 13 | `ab620` | 18 | S1 |
| 14 | `postgres` | 20 | S2 |
| 15 | `dbt_fund` | 21 | S2 |
| 16 | `dbt_path` | 22 | S2 |
| 17 | `polars` | 23 | S2 |
| 18 | `airflow` | 24 | S2 |
| 19 | `terraform` | 25 | S2 |
| 20 | `ibm_ainative` | 30 | S2 |
| 21 | `dp700` | 26 | S2 |
| 22 | `dea` | 28 | S2 |
| 23 | `docai@revisit` | 39 | S3 |
| 24 | `langgraph` | 37 | S3 |
| 25 | `langchain_acad` | 38 | S3 |
| 26 | `skills` | 33 | S3 |
| 27 | `llmops` | 40 | S3 |
| 28 | `mcp_full` | 35 | S3 |
| 29 | `claude` | 44 | S3 |
| 30 | `ai103` | 42 | S3 |
| 31 | `dbx_genai` | 43 | S3 |

**Added:** `py4e` (#1), `mode_sql` (#2), `cs50p` (#8), `ai_prompting` (#10), `ibm_genai` (#13), `accuracy` (#14), `sql_ds` (#19), `dlai_de` (#27), `vectordb` (#29), `agentic` (#31), `claude_code` (#32), `eval_agents` (#36), `ai103_path` (#41).

**Wording changed (position or ruling):**

- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2.” → “Relational depth for the doc-ops store.”
- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### FormSense — `FORMSENSE_DISTRIBUTION_SCOPE_v1_8_STAGE1.md` (Stage 1 build sheet)

31 rows → 18 Stage 1 rows · 19 old rows are Stage 2/3 and now live only in the Full-Production table (same row there, nothing dropped).

| Old # | Course (key) | Where it is now |
|---|---|---|
| 1 | `uv` | #4 here |
| 2 | `precommit` | #5 here |
| 3 | `git` | #3 here |
| 4 | `c4adr` | #6 here |
| 5 | `ai_python` | #9 here |
| 6 | `claude_api` | #12 here |
| 7 | `preproc` | #15 here |
| 8 | `docai` | #16 here |
| 9 | `mcp_primer` | Full-Production #34 (S3) |
| 10 | `docker_intro` | #7 here |
| 11 | `streamlit30` | #11 here |
| 12 | `ai901` | #17 here |
| 13 | `ab620` | #18 here |
| 14 | `postgres` | Full-Production #20 (S2) |
| 15 | `dbt_fund` | Full-Production #21 (S2) |
| 16 | `dbt_path` | Full-Production #22 (S2) |
| 17 | `polars` | Full-Production #23 (S2) |
| 18 | `airflow` | Full-Production #24 (S2) |
| 19 | `terraform` | Full-Production #25 (S2) |
| 20 | `ibm_ainative` | Full-Production #30 (S2) |
| 21 | `dp700` | Full-Production #26 (S2) |
| 22 | `dea` | Full-Production #28 (S2) |
| 23 | `docai@revisit` | Full-Production #39 (S3) |
| 24 | `langgraph` | Full-Production #37 (S3) |
| 25 | `langchain_acad` | Full-Production #38 (S3) |
| 26 | `skills` | Full-Production #33 (S3) |
| 27 | `llmops` | Full-Production #40 (S3) |
| 28 | `mcp_full` | Full-Production #35 (S3) |
| 29 | `claude` | Full-Production #44 (S3) |
| 30 | `ai103` | Full-Production #42 (S3) |
| 31 | `dbx_genai` | Full-Production #43 (S3) |

**Added:** `py4e` (#1), `mode_sql` (#2), `cs50p` (#8), `ai_prompting` (#10), `ibm_genai` (#13), `accuracy` (#14).

**Wording changed (position or ruling):**

- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2.” → “Relational depth for the doc-ops store.”
- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### ODI — `OPERATIONS_DEMAND_INTELLIGENCE_SCOPE_v3_0.md` (all stages)

24 rows → 33 rows · 9 added · 0 removed.

| Old # | Course (key) | New # | Stage group |
|---|---|---|---|
| 1 | `py4e` | 1 | S1 |
| 2 | `mode_sql` | 2 | S1 |
| 3 | `uv` | 4 | S1 |
| 4 | `precommit` | 5 | S1 |
| 5 | `git` | 3 | S1 |
| 6 | `c4adr` | 6 | S1 |
| 7 | `claude_api` | 11 | S1 |
| 8 | `streamlit30` | 10 | S1 |
| 9 | `ai901` | 13 | S1 |
| 10 | `ab620` | 14 | S1 |
| 11 | `postgres` | 16 | S2 |
| 12 | `dbt_fund` | 17 | S2 |
| 13 | `dbt_path` | 18 | S2 |
| 14 | `polars` | 19 | S2 |
| 15 | `airflow` | 20 | S2 |
| 16 | `terraform` | 21 | S2 |
| 17 | `ibm_ainative` | 25 | S2 |
| 18 | `dp700` | 22 | S2 |
| 19 | `dea` | 24 | S2 |
| 20 | `langgraph` | 28 | S3 |
| 21 | `langchain_acad` | 29 | S3 |
| 22 | `llmops` | 30 | S3 |
| 23 | `claude` | 33 | S3 |
| 24 | `ai103` | 32 | S3 |

**Added:** `docker_intro` (#7), `cs50p` (#8), `ai_python` (#9), `stats` (#12), `sql_ds` (#15), `dlai_de` (#23), `agentic` (#26), `claude_code` (#27), `ai103_path` (#31).

**Wording changed (position or ruling):**

- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- postgres: “Opens S2 — the” → “The”
- dbt_path: renamed “dbt Advanced Learning Paths (Analytics Engineering)” → “dbt Certified Developer Path 🆕 *(CORRECTION 66 — was “dbt Advanced Learning Paths”; same courses)*”
- langgraph: “Opens S3 — agentic” → “Agentic”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### StreamSmart — `STREAMSMART_OPTIMIZER_SCOPE_v2_0_FULL_PRODUCTION.md` (all stages)

19 rows → 33 rows · 14 added · 0 removed.

| Old # | Course (key) | New # | Stage group |
|---|---|---|---|
| 1 | `uv` | 4 | S1 |
| 2 | `precommit` | 5 | S1 |
| 3 | `git` | 3 | S1 |
| 4 | `claude_api` | 12 | S1 |
| 5 | `streamlit30` | 10 | S1 |
| 6 | `docker_intro` | 7 | S1 |
| 7 | `ai901` | 13 | S1 |
| 8 | `ab620` | 14 | S1 |
| 9 | `dbt_fund` | 15 | S2 |
| 10 | `polars` | 16 | S2 |
| 11 | `airflow` | 17 | S2 |
| 12 | `kafka` | 18 | S2 |
| 13 | `terraform` | 19 | S2 |
| 14 | `dp700` | 20 | S2 |
| 15 | `dea` | 22 | S2 |
| 16 | `langgraph` | 29 | S3 |
| 17 | `langchain_acad` | 30 | S3 |
| 18 | `llmops` | 32 | S3 |
| 19 | `claude` | 33 | S3 |

**Added:** `py4e` (#1), `mode_sql` (#2), `c4adr` (#6), `cs50p` (#8), `ai_python` (#9), `ai30` (#11), `dlai_de` (#21), `dockerk8s` (#23), `ts_mcp` (#24), `vercel` (#25), `agentic` (#26), `claude_code` (#27), `mcp_full` (#28), `memory` (#31).

**Wording changed (position or ruling):**

- ai901: appended “🆕 *C58: exam in Q2, plan Weeks 13–14.*”
- langgraph: “Opens S3 — agentic” → “Agentic”
- claude: renamed “🎖️ **Anthropic CCA-F**” → “⏸️ 🎖️ **Anthropic Claude exam — CONDITIONAL** *(CORRECTION 50)*”
- claude: cost “**~$125** ✅ ⚠️” → “**~$125 each** ⚠️”
- claude: committed CCA-F wording → conditional (C50); old reason kept

### StreamSmart — `STREAMSMART_OPTIMIZER_SCOPE_v1_6_STAGE1.md` (Stage 1 build sheet)

19 rows → 14 Stage 1 rows · 11 old rows are Stage 2/3 and now live only in the Full-Production table (same row there, nothing dropped).

| Old # | Course (key) | Where it is now |
|---|---|---|
| 1 | `uv` | #4 here |
| 2 | `precommit` | #5 here |
| 3 | `git` | #3 here |
| 4 | `claude_api` | #12 here |
| 5 | `streamlit30` | #10 here |
| 6 | `docker_intro` | #7 here |
| 7 | `ai901` | #13 here |
| 8 | `ab620` | #14 here |
| 9 | `dbt_fund` | Full-Production #15 (S2) |
| 10 | `polars` | Full-Production #16 (S2) |
| 11 | `airflow` | Full-Production #17 (S2) |
| 12 | `kafka` | Full-Production #18 (S2) |
| 13 | `terraform` | Full-Production #19 (S2) |
| 14 | `dp700` | Full-Production #20 (S2) |
| 15 | `dea` | Full-Production #22 (S2) |
| 16 | `langgraph` | Full-Production #29 (S3) |
| 17 | `langchain_acad` | Full-Production #30 (S3) |
| 18 | `llmops` | Full-Production #32 (S3) |
| 19 | `claude` | Full-Production #33 (S3) |

**Added:** `py4e` (#1), `mode_sql` (#2), `c4adr` (#6), `cs50p` (#8), `ai_python` (#9), `ai30` (#11).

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
| 5 | `claude_api` | 11 |
| 6 | `adv_rag` | 14 |
| 7 | `accuracy` | 13 |
| 8 | `ibm_genai` | 12 |
| 9 | `preproc` | 15 |
| 10 | `docker_intro` | 7 |
| 11 | `ai901` | 21 |
| 12 | `ab620` | 22 |
| 13 | `ml_spec` | 18 |
| 14 | `jansen` | 19 |
| 15 | `sklearn` | 20 |
| — | `kaggle` | — (optional, last) |

**Added:** `py4e`, `mode_sql`, `cs50`, `cs50p`, `ai_python`, `mitx`, `stats`.

**Wording changed:**

- accuracy: “first among the AI courses” removed (the new order puts it after the Claude API course)

### Crucible Stage 1 §17

Two cells annotated (IBM Data Analyst archived; Deep Learning Specialization and López de Prado — CORRECTION 48). No row changed.

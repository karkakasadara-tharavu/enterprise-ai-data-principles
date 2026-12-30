# Enterprise AI on Modern Data Platforms: Foundational Principles & Reference Architecture

A vendor-neutral engineering guide for adopting **Generative AI, Conversational Analytics, RAG, and Agentic Workflows** safely on top of enterprise lakehouses—grounded in the **Databricks Well-Architected Framework (Unity Catalog / Mosaic AI)** and **Snowflake Horizon / Cortex AI** governance models.

---

## The Core Thesis

> **AI failures in the enterprise are rarely model failures. They are data readiness, semantic ambiguity, and governance boundary failures.**

Before connecting an LLM or agent to enterprise data, platforms must establish clear architectural rules across five layers: **Data Readiness → Semantic Grounding → Governance & Security → Runtime Guardrails → Evaluation & Cost Control**.

---

## Defense-in-Depth Reference Architecture

```mermaid
flowchart TB
    USR["Enterprise Users & Applications"] --> GW["AI Gateway & Runtime Guardrails\n(Mosaic AI Gateway / Cortex AI Gateway & Cortex Guard)\n• Prompt Injection & PII Filtering\n• Cross-Region Controls & Rate/Spend Caps"]
    GW --> ORCH["AI / Analytics Layer\n• Deterministic BI (Power BI / Direct Lake)\n• Conversational SQL (Databricks Genie / Cortex Analyst)\n• RAG & Agentic Workflows (Mosaic AI / Cortex Agents)"]
    ORCH --> SEM["Semantic & Metadata Layer\n• Curated Gold Views & Metric Definitions\n• Certified SQL & Business Glossaries\n• Catalog Comments & Synonyms"]
    SEM --> GOV["Unified Data & AI Governance Plane\n(Databricks Unity Catalog / Snowflake Horizon)\n• Row/Column Security & Dynamic Masking BEFORE Prompt Context\n• End-to-End Data + Model Lineage\n• Account-Wide Audit Logs & ISO/IEC 42001 Alignment"]
    GOV --> DATA["Open Lakehouse Storage\n(Apache Iceberg / Delta Lake — Medallion Gold Products)"]
```

---

## The 7 Non-Negotiable Principles

1. **Governance Lives Close to the Data:** Enforce Row-Level Security, Dynamic Data Masking, and classification tags natively in **Unity Catalog** or **Snowflake Horizon**—never rely on application-layer prompt instructions to hide sensitive fields.
2. **Data Readiness Precedes AI:** Never point conversational AI or RAG pipelines at raw/bronze tables. Curated Medallion Gold data products with clean names and pre-joined keys eliminate most hallucinations.
3. **Choose the Simplest Deterministic Tool First:** Do not deploy an autonomous agent where a Power BI semantic model, SQL query, or classical forecasting model is faster, cheaper, and 100% deterministic.
4. **Metadata Is Prompt Engineering:** Rich table descriptions, column comments, certified SQL expressions, and metric views outperform long, brittle system prompts.
5. **Every AI Endpoint Passes Through a Gateway:** Route all model calls through an AI Gateway (**Mosaic AI Gateway** / **Cortex AI Gateway**) for PII redaction, prompt-injection defense, geo-residency enforcement, and audit logging.
6. **Hard Budgets Against Runaway Agents:** Autonomous and tool-calling workflows must enforce daily/monthly credit caps, iteration limits, and cost attribution per business unit.
7. **Continuous Evaluation Before Promotion:** Treat prompts, RAG indexes, and Genie spaces as versioned software—require offline benchmark suites and online drift monitoring before production release.

---

## Decision Matrix: Choosing the Right Capability

| Business Need | Recommended Pattern | Why |
| :--- | :--- | :--- |
| Executive KPI reporting, board decks, regulated financials | **Governed BI Semantic Model** (Power BI / Direct Lake) | 100% deterministic, auditable, sub-second |
| Ad-hoc self-service questions over structured Gold data | **Conversational SQL** (Databricks Genie / Cortex Analyst) | Grounded in catalog metadata & certified SQL |
| Q&A over policies, contracts, SOPs, or tickets | **Governed RAG** (Vector Search + ACL-aware retrieval) | Citations to source docs; honors document ACLs |
| Demand forecasting, churn scoring, anomaly detection | **Classical ML** (XGBoost / Prophet / LightGBM + MLflow) | Accurate on tabular math; fraction of LLM cost |
| Multi-step cross-system triage or operational automation | **Bounded AI Agents** (with tool-call RBAC & human approval) | Controlled autonomy with explicit spend/action limits |

---

## Repository Structure

```text
enterprise-ai-data-principles/
├── README.md
└── docs/
    ├── 01-data-readiness-and-semantics.md      # Medallion Gold, schema hygiene, semantic grounding
    ├── 02-ai-security-and-governance.md        # Proximity of governance, AI Gateways, PII/injection defense
    ├── 03-cost-observability-and-evals.md      # Spend caps, System Tables, Monitoring, Benchmark gates
    └── 04-anti-patterns-and-review-checklist.md # 10 common anti-patterns + 20-point ARB sign-off checklist
```

---

## Official References

- **Databricks — Well-Architected Data Intelligence Platform (Data & AI Governance):** [docs.databricks.com/en/lakehouse-architecture/index.html](https://docs.databricks.com/en/lakehouse-architecture/index.html)
- **Databricks — Mosaic AI Gateway & Guardrails:** [docs.databricks.com/en/ai-gateway/index.html](https://docs.databricks.com/en/ai-gateway/index.html)
- **Databricks — System Tables & Lakehouse Monitoring:** [docs.databricks.com/en/admin/system-tables/index.html](https://docs.databricks.com/en/admin/system-tables/index.html)
- **Snowflake — Horizon Catalog & Governance:** [docs.snowflake.com/en/user-guide/snowflake-horizon](https://docs.snowflake.com/en/user-guide/snowflake-horizon)
- **Snowflake — Cortex AI Security, Guardrails & Governance:** [docs.snowflake.com/en/user-guide/snowflake-cortex/aisql](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql)
- **ISO/IEC 42001 — AI Management System Standard:** [iso.org/standard/81230.html](https://www.iso.org/standard/81230.html)

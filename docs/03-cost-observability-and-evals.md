# 03. Cost Control, Observability & Evaluation Gates

## 1. Preventing Runaway AI Spend
Unlike predictable batch ETL, interactive LLMs and looping autonomous agents can burn credits unexpectedly. Enforce four controls from day one:
- **Hard Credit & Token Caps:** Configure daily/monthly user-level and workspace-level spend limits (e.g., Snowflake Resource Monitors / Budgets and Databricks AI Gateway rate limits).
- **Model Tiering (Right-Sizing):** Route simple classification, summarization, and SQL routing to smaller, faster models; reserve frontier reasoning models strictly for complex tasks.
- **Chargeback / Showback Attribution:** Tag every AI endpoint, SQL Warehouse, and agent with `business_unit`, `domain`, and `environment` using Databricks System Tables (`system.billing.usage`) and Snowflake `ACCOUNT_USAGE`.
- **Max Iteration Limits:** Cap autonomous agent loops (e.g., max 5 tool calls per turn) to prevent infinite retry spirals.

## 2. Unified Observability
- **Data & Model Drift:** Use Lakehouse Monitoring / Data Quality Monitoring to track upstream table freshness, distribution shifts, and downstream answer quality.
- **Centralized AI Dashboards:** Monitor active users, query failure rates, latency P95, thumbs-up/thumbs-down feedback, and sensitive-dataset touchpoints in one operational view.

## 3. Release Evaluation Gates
No AI workflow promotes to Production without passing:
1. **Golden Benchmark Suite:** Representative business questions (with phrasing variations) validated against verified SQL or reference answers—kept strictly separate from training/example prompts.
2. **Adversarial / Security Test:** Basic prompt-injection, cross-tenant leakage, and PII redaction checks.
3. **Latency & Cost Check:** Verified P95 response time and per-query cost within domain SLA.

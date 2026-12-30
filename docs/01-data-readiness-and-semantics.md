# 01. Data Readiness & Semantic Grounding

## Why Raw Data Breaks Enterprise AI
Connecting an LLM directly to raw operational tables or uncurated schemas produces three predictable failures:
1. **Join Hallucinations:** Cryptic foreign keys and snowflake-normalized schemas cause models to invent incorrect joins or fan out fact tables (double-counting revenue).
2. **Metric Drift:** Without a canonical definition of "Active Customer" or "Net Revenue", two users asking the same question get conflicting numbers.
3. **Context Window Pollution:** Exposing 60 wide tables with vague column names (`col_14`, `flag_x`, `amt_val`) degrades SQL generation and retrieval precision.

## Engineering Rules for AI-Ready Data Products
- **Curate Gold Consumption Views:** Expose narrow, purpose-built Gold tables or views (typically 5–8 per domain) with pre-joined dimensions and pre-computed fiscal calendars.
- **Document Every Column in the Catalog:** Treat Unity Catalog and Snowflake Horizon comments as first-class code—enforce non-empty table and column descriptions in CI for every Gold model.
- **Encode Business Logic in SQL, Not Prose:** Put canonical KPIs in semantic models, metric views, or certified SQL expressions so AI systems reuse deterministic formulas.
- **Enforce Automated Data Quality Upstream:** Monitor freshness, schema drift, null spikes, and volume anomalies before data reaches AI consumption layers.

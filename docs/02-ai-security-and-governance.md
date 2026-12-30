# 02. AI Security & Governance (Defense in Depth)

## 1. Proximity of Governance
Both **Databricks Unity Catalog** and **Snowflake Horizon** converge on the same architectural principle: **AI governance must live directly where the data lives.**
- Apply **Row-Level Security / Row Access Policies** and **Dynamic Data Masking** at the catalog/view layer *before* any rows or text chunks enter an LLM prompt or vector index.
- Never instruct a model *"do not show SSNs or salaries to unauthorized users"* in a system prompt—prompt instructions are not a security boundary.

## 2. Runtime Safety via AI Gateways
Place every LLM and agent endpoint behind a centralized gateway (**Mosaic AI Gateway** or **Cortex AI Gateway / Cortex Guard**):
- **Input Filtering:** Detect and block prompt-injection attempts, jailbreaks, and accidental PII pasting before requests reach foundation models.
- **Output Filtering:** Redact sensitive entities and filter toxic or off-policy outputs before returning responses to end users.
- **Cross-Region & Residency Controls:** Explicitly restrict which geographic regions can serve inference requests to maintain GDPR, HIPAA, or sovereign residency compliance.

## 3. Agent Identity & Tool-Call Boundaries
- **Least-Privilege Execution Identity:** Agents and conversational analytics tools must execute under the **calling user's identity** (passthrough) or a strictly scoped Service Principal—never a shared `ACCOUNTADMIN` or workspace admin token.
- **Read-Only by Default:** Analytical agents receive `SELECT` on curated Gold views only. Any write/action tool call (creating tickets, modifying records) requires explicit parameter validation and human-in-the-loop approval for high-impact actions.

## 4. Compliance & Auditability
- Retain immutable audit logs capturing actor identity, model invoked, tables/chunks retrieved, prompt/response metadata, and latency.
- Align governance controls with **ISO/IEC 42001** (AI Management Systems) and internal Risk/Infosec review standards.

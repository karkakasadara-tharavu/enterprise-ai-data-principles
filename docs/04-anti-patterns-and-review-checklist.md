# 04. Enterprise AI Anti-Patterns & ARB Sign-Off Checklist

## 10 Common Enterprise AI Anti-Patterns
1. **Pointing GenAI at Raw/Bronze Tables:** Guaranteed join errors and hallucinated KPIs.
2. **Using System Prompts as Access Control:** Prompts can be bypassed; enforce security in Unity Catalog / Horizon.
3. **Shared Admin Service Accounts for AI Apps:** Breaks auditability and exposes all enterprise data to every user.
4. **Copying Sensitive Data into Unmanaged Vector DBs:** Creates shadow PII copies without row-level ACL enforcement.
5. **Deploying Agents for Deterministic Reporting:** Expensive, slower, and less trustworthy than a governed BI semantic model.
6. **Leaking Benchmark Questions into Few-Shot Examples:** Produces fake 98% accuracy in QA and fails in Production.
7. **Zero Spend Limits on Autonomous Loops:** One buggy agent retry loop can exhaust a monthly budget overnight.
8. **Hardcoding Dev Catalogs or PATs in Configs:** Causes cross-environment contamination and credential leaks.
9. **Ignoring Cross-Region Inference Settings:** Accidentally violates data residency mandates.
10. **No Human Feedback Loop Post-Launch:** Accuracy silently decays as schemas and business terms evolve.

---

## 20-Point Architecture Review Board (ARB) Sign-Off Checklist

### Data & Semantics
- [ ] Consumes curated Gold tables/views only (no raw/bronze access).
- [ ] All tables and columns have verified business descriptions in Unity Catalog / Horizon.
- [ ] Core KPIs are encoded in SQL expressions / metric views rather than free-text prompts.
- [ ] Upstream data quality and freshness SLAs are monitored.
- [ ] Scope is focused (<= 8 tables per conversational space or bounded retrieval index).

### Security & Governance
- [ ] Row-level security and column masking are enforced natively at the catalog/view layer.
- [ ] Direct cloud object storage access is blocked for end users.
- [ ] All model calls route through an AI Gateway with PII & prompt-injection guardrails.
- [ ] Cross-region inference settings comply with regional data residency requirements.
- [ ] Authentication uses OIDC/OAuth Service Principals or user passthrough (zero static PATs).
- [ ] Write/mutation tool calls are disabled by default or require explicit human approval.

### Operations, Cost & Lifecycle
- [ ] Configuration, prompts, and permissions are version-controlled in Git (IaC / Bundles).
- [ ] Pre-flight CI validation blocks hardcoded environment catalogs and PII literals.
- [ ] Separate Dev, QA, and Production workspaces with automated promotion gates.
- [ ] Golden benchmark suite passes minimum accuracy threshold with unseen phrasing variations.
- [ ] Daily/monthly token and compute spend caps are configured.
- [ ] Cost attribution tags (`domain`, `business_unit`, `env`) are applied.
- [ ] Max tool-call / retry caps prevent runaway agent loops.
- [ ] Audit logging captures actor, model, and accessed data assets.
- [ ] Production owner and weekly feedback-review cadence are assigned.

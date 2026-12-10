# ADR 12: Portfolio integrations

[Index](README.md) · [Contracts](../worker-specs/contracts.md) · [Task graph](../tasks/graph.md) · [Roadmap](../roadmap/README.md).

**Status and scope:** Conditional. This is a reviewed-corpus design disposition, not human approval or proof of implementation. **Accountable role:** Integration and producer/consumer owners; unassigned. **Approval history:** Independent [ADR design re-review](/Users/asmith/repos/arustydev/skyaflaum/runs/20261209-deja-design/wave2/pande/phase-12-review-02.md) passed revision `8aa3c0d34e94f00dbfc29121a5f18cd02e108e9f`; human approval and hosted qualification remain open.

**Context:** R2 Access grants and qualified compute underpin integrated execution; Pande owns pipeline outcomes/provenance, Tenjin owns model versions and promotion, Catalog owns eventual projection.

**Decision, alternatives and rationale:** Standalone hybrid/native bootstraps independently; DB Ops and Data Ops remain future integration. Compare deferred integration with independently bootstrapped adapters.

**Consequences:** Tenjin registration and Catalog delivery have separate receipts, versioned IDs, authorization, idempotency, replay, backlog and retention; avoid circular live bootstrap dependencies.

**Affected contracts, stages and tasks:** See linked contracts and roadmap; relevant tasks R-PORTFOLIO, RET-PORTFOLIO, RET-QUEUE. PoC, Prototype, MVP and Production are affected where those tasks apply; no stage inherits broader evidence from another.

**Evidence and revisit:** Qualify contract revisions, denial, replay and replacement/removal; revisit when owners, scopes and downstream contracts are agreed.

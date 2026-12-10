# ADR 10: Isolation, residency and retention

[Index](README.md) · [Contracts](../worker-specs/contracts.md) · [Task graph](../tasks/graph.md) · [Roadmap](../roadmap/README.md).

**Status and scope:** Accepted separation; durations and location open. This is a reviewed-corpus design disposition, not human approval or proof of implementation. **Accountable role:** Security and data retention owners; unassigned. **Approval history:** Independent [ADR design re-review](/Users/asmith/repos/arustydev/skyaflaum/runs/20261209-deja-design/wave2/pande/phase-12-review-02.md) passed revision `8aa3c0d34e94f00dbfc29121a5f18cd02e108e9f`; human approval and hosted qualification remain open.

**Context:** Separate staging, publisher, archive, cleanup, restore and deployment privileges; secret-free telemetry. Trace copies through edge, DO, runner, registry, storage, backups and sinks.

**Decision, alternatives and rationale:** Compare direct time-limited grants to mediated access when immediate revocation is needed; co-host only with equivalent privilege boundaries.

**Consequences:** Direct grants can survive revocation until TTL. Readback proves only observed deletion scope; end-to-end residency and disposal remain unqualified.

**Affected contracts, stages and tasks:** See linked contracts and roadmap; relevant tasks T-ART, T-LOG, R-NCONTROL, R-NGC, RET-CLONES. PoC, Prototype, MVP and Production are affected where those tasks apply; no stage inherits broader evidence from another.

**Evidence and revisit:** Test allowed/denied scopes, custody, expiry, copies and regional bounds; revisit upon policy or provider scope change.

# ADR 08: Native archive and acknowledgement

[Index](README.md) · [Contracts](../worker-specs/contracts.md) · [Task graph](../tasks/graph.md) · [Roadmap](../roadmap/README.md).

**Status and scope:** Conditional native canary. This is a reviewed-corpus design disposition, not human approval or proof of implementation. **Accountable role:** Recovery owner; unassigned. **Approval history:** Independent [ADR design re-review](/Users/asmith/repos/arustydev/skyaflaum/runs/20261209-deja-design/wave2/pande/phase-12-review-02.md) passed revision `8aa3c0d34e94f00dbfc29121a5f18cd02e108e9f`; human approval and hosted qualification remain open.

**Context:** Seal replay-complete independent record, advance conditional archive head, then apply D1 before successful response or dependent dispatch; hold affected reads/writes during interrupted apply.

**Decision, alternatives and rationale:** In-place D1 Time Travel or export alone has narrower scope; use checked export and contiguous tail for replacement. Hybrid backup/failover is separate.

**Consequences:** Zero acknowledged loss and 60 minutes are drill targets only for active D1 loss with archive and referenced bytes surviving, not measured guarantees.

**Affected contracts, stages and tasks:** See linked contracts and roadmap; relevant tasks M-NARCH, R-NSEAL, R-NLOSS, R-HRELEASE. PoC, Prototype, MVP and Production are affected where those tasks apply; no stage inherits broader evidence from another.

**Evidence and revisit:** Drill independent receipt and bytes reconciliation and interrupted apply; revisit if archive durability, loss model or recovery target cannot be proven.

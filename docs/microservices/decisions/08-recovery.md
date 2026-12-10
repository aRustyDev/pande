# ADR 08: Native archive and acknowledgement

[Index](README.md) · [Contracts](../worker-specs/contracts.md) · [Task graph](../tasks/graph.md) · [Roadmap](../roadmap/README.md).

**Status and scope:** Conditional native canary. This is a reviewed-corpus design disposition, not human approval or proof of implementation. **Accountable role:** Recovery owner; unassigned. **Approval history:** Phase 12 candidate only; independent ADR review and human approval remain pending.

**Context:** Seal replay-complete independent record, advance conditional archive head, then apply D1 before successful response or dependent dispatch; hold affected reads/writes during interrupted apply.

**Decision, alternatives and rationale:** In-place D1 Time Travel or export alone has narrower scope; use checked export and contiguous tail for replacement. Hybrid backup/failover is separate.

**Consequences:** Zero acknowledged loss and 60 minutes are drill targets only for active D1 loss with archive and referenced bytes surviving, not measured guarantees.

**Affected contracts, stages and tasks:** See linked contracts and roadmap; relevant tasks M-NARCH, R-NSEAL, R-NLOSS, R-HRELEASE. PoC, Prototype, MVP and Production are affected where those tasks apply; no stage inherits broader evidence from another.

**Evidence and revisit:** Drill independent receipt and bytes reconciliation and interrupted apply; revisit if archive durability, loss model or recovery target cannot be proven.

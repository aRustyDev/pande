# ADR 11: Self-service bootstrap and cleanup

[Index](README.md) · [Contracts](../worker-specs/contracts.md) · [Task graph](../tasks/graph.md) · [Roadmap](../roadmap/README.md).

**Status and scope:** Accepted design constraint; early-revoke shorthand superseded. This is a reviewed-corpus design disposition, not human approval or proof of implementation. **Accountable role:** Stage operator and cleanup owner; unassigned. **Approval history:** Phase 12 candidate only; independent ADR review and human approval remain pending.

**Context:** Each stage needs independent state, operator, scoped credentials and self-service provisioning, recovery and readback.

**Decision, alternatives and rationale:** Prefer supported OpenTofu/Terraform, then documented operator API/dashboard steps. Narrow, defer or qualify an alternative if provider-only intervention is required; no Support action.

**Consequences:** Fence and replay/query original keys, reconcile intent/receipt/attempt, preserve recovery access while ambiguous, observe exit, then revoke and verify eligible deletion. Historical forward early-revoke wording is superseded.

**Affected contracts, stages and tasks:** See linked contracts and roadmap; relevant tasks P-BOOT, T-BOOT, M-HBOOT, M-NBOOT, R-HBOOT, R-NBOOT and RET tasks. PoC, Prototype, MVP and Production are affected where those tasks apply; no stage inherits broader evidence from another.

**Evidence and revisit:** Exercise fresh stage positive/negative smoke, failure cleanup and independent readback; revisit when provider coverage or cleanup guarantees change.

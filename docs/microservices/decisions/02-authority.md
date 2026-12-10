# ADR 02: Workspace authority and hybrid independence

[Index](README.md) · [Contracts](../worker-specs/contracts.md) · [Task graph](../tasks/graph.md) · [Roadmap](../roadmap/README.md).

**Status and scope:** Accepted design; native activation conditional. This is a reviewed-corpus design disposition, not human approval or proof of implementation. **Accountable role:** Hybrid release and native API owners; unassigned. **Approval history:** Independent [ADR design re-review](/Users/asmith/repos/arustydev/skyaflaum/runs/20261209-deja-design/wave2/pande/phase-12-review-02.md) passed revision `8aa3c0d34e94f00dbfc29121a5f18cd02e108e9f`; human approval and hosted qualification remain open.

**Context:** Each workspace needs one selected writer epoch; hybrid stock FastAPI/MySQL and installed flavor remain independently usable.

**Decision, alternatives and rationale:** Reject per-route fallback and concurrent authorities because they split identity, authorization and receipts. Native Worker/D1 remains isolated and fail-closed.

**Consequences:** Whole-workspace routing limits partial migration; hybrid release and backup remain independent of native gates.

**Affected contracts, stages and tasks:** See linked contracts and roadmap; relevant tasks T-GATE, M-NAUTH, R-HRELEASE, R-NCUT. PoC, Prototype, MVP and Production are affected where those tasks apply; no stage inherits broader evidence from another.

**Evidence and revisit:** Qualify route closure, foreign/stale denial, hybrid backup and mixed-version rollback; revisit after migration evidence or changed ownership requirements.

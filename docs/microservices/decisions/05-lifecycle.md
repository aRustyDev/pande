# ADR 05: Stop, observation and scheduling

[Index](README.md) · [Contracts](../worker-specs/contracts.md) · [Task graph](../tasks/graph.md) · [Roadmap](../roadmap/README.md).

**Status and scope:** Accepted fences; scheduling conditional; backfill open. This is a reviewed-corpus design disposition, not human approval or proof of implementation. **Accountable role:** Lifecycle owner; unassigned. **Approval history:** Independent [ADR design re-review](/Users/asmith/repos/arustydev/skyaflaum/runs/20261209-deja-design/wave2/pande/phase-12-review-02.md) passed revision `8aa3c0d34e94f00dbfc29121a5f18cd02e108e9f`; human approval and hosted qualification remain open.

**Context:** Stock-authorized hybrid stop creates a durable retry obligation; distinct control and observation routes validate epoch/generation.

**Decision, alternatives and rationale:** Fence new work, signal and observe process exit; quarantine uncertain external effects. C-07 narrows 0.98.1 draft cutoff: pending occurrences survive disable/restart until receipt, new disabled ticks skip.

**Consequences:** Hybrid obligation storage/transport and observed exit need proof; late active-step writes follow selected oracle and a stopped run cannot resurrect.

**Affected contracts, stages and tasks:** See linked contracts and roadmap; relevant tasks T-STOP, R-NCONTROL. PoC, Prototype, MVP and Production are affected where those tasks apply; no stage inherits broader evidence from another.

**Evidence and revisit:** Test stop orderings, readiness/exit, lost control and schedule restart/disable; revisit backfill and transport once evidence exists.

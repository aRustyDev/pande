# ADR 04: Admission and retry ownership

[Index](README.md) · [Contracts](../worker-specs/contracts.md) · [Task graph](../tasks/graph.md) · [Roadmap](../roadmap/README.md).

**Status and scope:** Accepted admission boundary; controller conditional. This is a reviewed-corpus design disposition, not human approval or proof of implementation. **Accountable role:** Coordination owner; unassigned. **Approval history:** Independent [ADR design re-review](/Users/asmith/repos/arustydev/skyaflaum/runs/20261209-deja-design/wave2/pande/phase-12-review-02.md) passed revision `8aa3c0d34e94f00dbfc29121a5f18cd02e108e9f`; human approval and hosted qualification remain open.

**Context:** Hybrid reservation is followed by external flavor to authenticated HTTPS intake; native uses committed internal outbox relay. Both enter private Run DO under scoped checks.

**Decision, alternatives and rationale:** DO owns durable receipt and tombstone beyond Workflow retention. Workflow or DO alarm/outbox reconciles with one retry owner. Queue/K2 can carry IDs only after intent; callbacks, Workflow IDs and delivery are not receipts.

**Consequences:** Separate reservation, admission and execution acknowledgements; conditional runtime adapter must not gain privileges or duplicate retry ownership.

**Affected contracts, stages and tasks:** See linked contracts and roadmap; relevant tasks P-ADMIT, T-STACK, T-RUN, M-NRELAY, RET-QUEUE. PoC, Prototype, MVP and Production are affected where those tasks apply; no stage inherits broader evidence from another.

**Evidence and revisit:** Test lost create, replay after retention and mismatched digest; revisit controller choice on binding or hosted failure.

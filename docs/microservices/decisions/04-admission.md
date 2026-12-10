# ADR 04: Admission and retry ownership

[Index](README.md) · [Contracts](../worker-specs/contracts.md) · [Task graph](../tasks/graph.md) · [Roadmap](../roadmap/README.md).

**Status and scope:** Accepted admission boundary; controller conditional. This is a reviewed-corpus design disposition, not human approval or proof of implementation. **Accountable role:** Coordination owner; unassigned. **Approval history:** Phase 12 candidate only; independent ADR review and human approval remain pending.

**Context:** Hybrid reservation is followed by external flavor to authenticated HTTPS intake; native uses committed internal outbox relay. Both enter private Run DO under scoped checks.

**Decision, alternatives and rationale:** DO owns durable receipt and tombstone beyond Workflow retention. Workflow or DO alarm/outbox reconciles with one retry owner. Queue/K2 can carry IDs only after intent; callbacks, Workflow IDs and delivery are not receipts.

**Consequences:** Separate reservation, admission and execution acknowledgements; conditional runtime adapter must not gain privileges or duplicate retry ownership.

**Affected contracts, stages and tasks:** See linked contracts and roadmap; relevant tasks P-ADMIT, T-STACK, T-RUN, M-NRELAY, RET-QUEUE. PoC, Prototype, MVP and Production are affected where those tasks apply; no stage inherits broader evidence from another.

**Evidence and revisit:** Test lost create, replay after retention and mismatched digest; revisit controller choice on binding or hosted failure.

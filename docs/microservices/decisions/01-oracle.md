# ADR 01: Oracle pin and supported surface

[Index](README.md) · [Contracts](../worker-specs/contracts.md) · [Task graph](../tasks/graph.md) · [Roadmap](../roadmap/README.md).

**Status and scope:** Open pin; narrowed static two-step CPU scope. This is a reviewed-corpus design disposition, not human approval or proof of implementation. **Accountable role:** Compatibility owner; unassigned. **Approval history:** Phase 12 candidate only; independent ADR review and human approval remain pending.

**Context:** 0.98.1 and 0.99.0 have distinct wire, placeholder, fresh-key replay, slash/auth, late-step and load behavior. Historical 0.96.4 is research.

**Decision, alternatives and rationale:** Compare separately pinned transcripts and source DAGs; do not silently merge or upgrade. Broader images, dynamic/GPU and general UI parity need separate decisions.

**Consequences:** Pick either pin or support both only after equivalent fixtures and owner approval; narrowing reduces initial scope but requires explicit extension gates.

**Affected contracts, stages and tasks:** See linked contracts and roadmap; relevant tasks P-ORACLE, M-098-010–013, M-099-113, R-EXT-EXEC/API. PoC, Prototype, MVP and Production are affected where those tasks apply; no stage inherits broader evidence from another.

**Evidence and revisit:** Run pinned SDK/server/dashboard and two independent workload envelopes; revisit when coverage or supported upstream version changes.

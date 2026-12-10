# ADR 01: Oracle pin and supported surface

[Index](README.md) · [Contracts](../worker-specs/contracts.md) · [Task graph](../tasks/graph.md) · [Roadmap](../roadmap/README.md).

**Status and scope:** Open pin; narrowed static two-step CPU scope. This is a reviewed-corpus design disposition, not human approval or proof of implementation. **Accountable role:** Compatibility owner; unassigned. **Approval history:** Independent [ADR design re-review](/Users/asmith/repos/arustydev/skyaflaum/runs/20261209-deja-design/wave2/pande/phase-12-review-02.md) passed revision `8aa3c0d34e94f00dbfc29121a5f18cd02e108e9f`; human approval and hosted qualification remain open.

**Context:** 0.98.1 and 0.99.0 have distinct wire, placeholder, fresh-key replay, slash/auth, late-step and load behavior. Historical 0.96.4 is research.

**Decision, alternatives and rationale:** Compare separately pinned transcripts and source DAGs; do not silently merge or upgrade. Broader images, dynamic/GPU and general UI parity need separate decisions.

**Consequences:** Pick either pin or support both only after equivalent fixtures and owner approval; narrowing reduces initial scope but requires explicit extension gates.

**Affected contracts, stages and tasks:** See linked contracts and roadmap; relevant tasks P-ORACLE, M-098-010–013, M-099-113, R-EXT-EXEC/API. PoC, Prototype, MVP and Production are affected where those tasks apply; no stage inherits broader evidence from another.

**Evidence and revisit:** Run pinned SDK/server/dashboard and two independent workload envelopes; revisit when coverage or supported upstream version changes.

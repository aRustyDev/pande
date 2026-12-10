# ADR 09: Fenced cutover and reversal

[Index](README.md) · [Contracts](../worker-specs/contracts.md) · [Task graph](../tasks/graph.md) · [Roadmap](../roadmap/README.md).

**Status and scope:** Accepted boundary; activation conditional. This is a reviewed-corpus design disposition, not human approval or proof of implementation. **Accountable role:** Canary and recovery owners; unassigned. **Approval history:** Independent [ADR design re-review](/Users/asmith/repos/arustydev/skyaflaum/runs/20261209-deja-design/wave2/pande/phase-12-review-02.md) passed revision `8aa3c0d34e94f00dbfc29121a5f18cd02e108e9f`; human approval and hosted qualification remain open.

**Context:** Freeze writers/timers, reconcile original keys, receipts, outbox, attempts and tombstones; verify relations and bytes before one epoch switch.

**Decision, alternatives and rationale:** Before native receipts verified stock reopening may be possible; afterwards validate reverse replay or hold closed. Parallel writers and unverified rollback are rejected.

**Consequences:** Keep recovery-only access while required; hybrid route retirement follows R-HRELEASE, native follows R-NCUT and its own selected pin gate.

**Affected contracts, stages and tasks:** See linked contracts and roadmap; relevant tasks RET-RECEIPT, R-NCUT, RET-HROUTES, RET-NROUTES-098, RET-NROUTES-099. PoC, Prototype, MVP and Production are affected where those tasks apply; no stage inherits broader evidence from another.

**Evidence and revisit:** Exercise both directions, receipts, independent removal readback and pin approval; revisit at any change in ownership or reversal scope.

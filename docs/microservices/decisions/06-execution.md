# ADR 06: Execution boundary and runtime

[Index](README.md) · [Contracts](../worker-specs/contracts.md) · [Task graph](../tasks/graph.md) · [Roadmap](../roadmap/README.md).

**Status and scope:** Accepted Rust Wasm constraint; composition needs evidence. This is a reviewed-corpus design disposition, not human approval or proof of implementation. **Accountable role:** Execution and runtime owners; unassigned. **Approval history:** Phase 12 candidate only; independent ADR review and human approval remain pending.

**Context:** Stock FastAPI, external flavor and supervised CPython are distinct. ZenML owns step retry, cache and materialization; Workflow retries dispatch/reconciliation only.

**Decision, alternatives and rationale:** Compare JS, Rust/Wasm and thin JS host with equivalent scope; for the committed 0.99.0 track first qualify reuse of existing Rust tooling and fixtures against that pin. If reuse fails, the PoC review selects one implementation and records its rationale; D1 contracts and fixtures remain language-independent. Compare explicit DO Container policy and qualified external CPU.

**Consequences:** Earlier fixed/default scheduling comparisons are historical; provider marks default deprecated and DO policy public beta. A Container application’s scheduling policy is immutable: changing it requires a replacement application. Fence new attempts, drain and observe process exit before deleting the old application; deleting it deletes its instances. Retain recovery access and old resources while outcomes remain ambiguous. Python process costs remain separate.

**Affected contracts, stages and tasks:** See linked contracts and roadmap; relevant tasks P-ORACLE, T-RUN, T-STOP, M-HLOAD, M-NLOAD, RET-EXEC. PoC, Prototype, MVP and Production are affected where those tasks apply; no stage inherits broader evidence from another.

**Evidence and revisit:** Deploy actual exports/bindings; measure digest, readiness, observed exit, egress, latency/cost and package behavior; revisit on capability or policy changes.

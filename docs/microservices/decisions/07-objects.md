# ADR 07: Artifact publication and product logs

[Index](README.md) · [Contracts](../worker-specs/contracts.md) · [Task graph](../tasks/graph.md) · [Roadmap](../roadmap/README.md).

**Status and scope:** Accepted contract; final primitive needs evidence. This is a reviewed-corpus design disposition, not human approval or proof of implementation. **Accountable role:** Artifact and log owners; unassigned. **Approval history:** Independent [ADR design re-review](/Users/asmith/repos/arustydev/skyaflaum/runs/20261209-deja-design/wave2/pande/phase-12-review-02.md) passed revision `8aa3c0d34e94f00dbfc29121a5f18cd02e108e9f`; human approval and hosted qualification remain open.

**Context:** Runner stages under attempt grant; publisher checks lease, size and digest and creates canonical bytes before version registration and output links. Cache preserves original IDs.

**Decision, alternatives and rationale:** For the 0.99.0 track, [P-R2](../tasks/graph.md) tests the stock S3 flavor first; only if it fails a required operation qualify an isolated scoped adapter or mediated I/O. Keep the adapter until equivalent replacement passes, then retire it through [RET-ADAPTER](../tasks/retirement.md). Qualify final signed CompleteMultipartUpload with If-None-Match: *; initiation condition alone is insufficient. Archive-head CAS is distinct.

**Consequences:** Product log offsets/final or incomplete marker are separate from redacted telemetry. Conditional 412 aborts upload; 409 may leave it live. Lost reply requires same upload ID/parts/condition and writer-ID/byte reconciliation; early HEAD 404 or ETag alone is inconclusive.

**Affected contracts, stages and tasks:** See linked contracts and roadmap; relevant tasks P-R2, T-ART, T-LOG, M-NWRITE, R-NGC, RET-ADAPTER. PoC, Prototype, MVP and Production are affected where those tasks apply; no stage inherits broader evidence from another.

**Evidence and revisit:** Test actual SDK credentials, competing completions, deletion race, residual TTL and interrupted publication; revisit on failure of final conditional or grant isolation.

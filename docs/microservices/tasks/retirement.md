# Temporary work retirement register

[Index](README.md) · [Graph](graph.md). Each record has an unassigned accountable owner, replacement trigger, retirement action and independent receipt. The common [per-task cleanup](graph.md#per-task-execution-and-cleanup) applies; unresolved intent or effect is held with recovery access.

| Temporary work | Owner and replacement trigger | Retirement action and readback |
| --- | --- | --- |
| Disposable oracle instances and fixtures | Compatibility owner; after P-ORACLE evidence is retained. | Fence/reconcile attempts, revoke scoped access and delete instances; independent resource readback. Preserve pinned harness, synthetic inputs and redacted transcripts for release replay. |
| Synthetic launch substitution, test bindings and fault hooks | Coordination owner; T-GATE proves actual hosted runner, receipts and failure handling. | Fence and reconcile original keys and attempts, remove substitute/hooks and grants; verifier checks absence and hosted replacement receipt. |
| R2/D1 probes and temporary grants | Storage/native data owners; replacement stage tasks P-R2/P-D1 and T-ART/M-NAUTH establish scoped evidence. | Reconcile writes, remove eligible staging, multipart and databases, revoke after TTL and independent readback; keep evidence. |
| External executor or S3/log adapter | Execution/artifact owners; only after qualified replacement proves equivalent lifecycle, bytes, scope and retry. | Drain, observe exit, migrate owed work, revoke old grants and verify removal; otherwise retain. |
| MVP receipt path and archive experiments | Native recovery owner; R-NSEAL proves fenced migration, ledger and production seal/head/apply. | Freeze writers/timers, reconcile original keys, receipts, outbox, attempts and tombstones; quarantine unknown effects. Retire old path only after verification and preserve recovery access while unresolved. |
| Old image and writer routes | Release/recovery owners; R-HRELEASE or R-NCUT and applicable rollback/reversal gates pass. | Keep images while active work/rollback needs them; remove old writer routes after fence, retaining recovery-only access until reversal gate; independent readback before revocation. |
| Restore clones, optional Queue/K2 and portfolio adapter | Recovery/integration owners; replacement proves equivalent receipts/replay and no outstanding obligations. | Fence producer, drain and reconcile, apply holds, remove eligible copies/bindings and verify scoped absence; report residual TTL/provider disposal uncertainty. |

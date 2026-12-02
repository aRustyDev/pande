# Acknowledgement, failure recovery, and ownership

## Acknowledgements

| Receipt | Authority and commit point | Recovery contract |
| --- | --- | --- |
| SDK snapshot or placeholder response | Stock MySQL or isolated D1 metadata transaction | It records registration/reservation. The custom orchestrator separately requests durable dispatch. |
| Dispatch 202 | Run DO persists intent, request digest, Workflow ID and workspace/run identity | Workflow creation can lag. Retry same digest and key or let reconciliation act. Return the original receipt. |
| Pilot-only admission command accepting future launch | D1 metadata command and durable outbox obligation in one batch | Commit precedes external response. Relay retries the same dispatch ID. Record settlement after durable DO acceptance. |
| Runner finish and output publication | R2 upload precedes artifact registration. Completion batch persists applicable step/link changes and a receipt, followed by stock-compatible run-state advancement | Lost responses use command receipt plus business identity. Compare late step payloads and stop ordering against the oracle. |
| Native production canary write | Workspace authority verifies a replay-complete record that survives the targeted D1 failure and completes the D1 apply before acknowledging | Reconcile each acknowledged mutation and required dependent dispatch against independent receipts. Qualify with Pande’s proposed zero acknowledged loss and 60-minute recovery gate. |

## Failure handling

- Keep stable identity for launch, attempt generation and transport replay. A new HTTP idempotency key is not proof of distinct user intent. The stock REST client generates an idempotency key within its request loop. [Per-attempt REST headers](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/rest_zen_store.py#L5175-L5195)
- A DO admission record, Workflow instance and Container identity are separate; retries can observe ambiguity between them. Reconcile by stable ID and lease before starting work. A late event may wake a reconciliation but cannot become the metadata authority.
- A D1 batch that updates zero rows may still commit unrelated statements. Gate dependent inserts on the same winning command or make a failed precondition roll the transaction back. Demonstrate this locally and on hosted D1. [D1 transactions](https://developers.cloudflare.com/d1/sql-api/sql-statements/) · [D1 binding API](https://developers.cloudflare.com/d1/worker-api/d1-database/)
- If a job dies after an R2 upload but before registration, validate the object on retry before reusing it. Cleanup needs an age threshold, expired leases/grants, scoped delete permission and reference checks covering visible versions and output lineage. Reserve time for multipart cleanup, and verify the verify-versus-delete race.
- D1 failure pauses new authorization decisions and state writes for the isolated workspace. Work already accepted remains owed. Reconcile directly against the authority after recovery.

## Import and reversal

Export and store a signed-off watermark from the original workspace after closing mutation admission and draining active work. Import into a separate D1 binding, preserving UUIDs, references, statuses, auth ownership, and artifact URIs. Validate multiplicity and relationship digests and verify scoped object availability. Advance a single workspace ownership epoch. Old routes and credentials must be fenced out before reopening, including previously issued tokens and scheduled writers where present.

Before any new native receipts, reopen the frozen stock owner to reverse the switch. After new receipts, require an approved reverse import/replay preserving the new work, or keep the workspace closed while reconciling it. Use Time Travel for the proven in-place recovery cases and independently verify restore/replay under primary loss. In the native production failure exercise, start the timer at detection and fencing and stop at validated reads and admission on replacement. Account-wide loss, loss of referenced R2 bytes, and loss of both the primary and its recovery journal need separate qualification. [D1 Time Travel](https://developers.cloudflare.com/d1/reference/time-travel/) · [R2 consistency](https://developers.cloudflare.com/r2/reference/consistency/)

[Production cases](source-spec.md#compatibility-cases) · [Related Pande recovery issues](pande-crosswalk.md)

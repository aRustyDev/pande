# C-006 · Completion receipts, orphan cleanup, and restore

[Production](../../milestone/03-production.md) · [C-006](../../CAPABILITIES.md#c-006) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-115](../../docs/github-issues.md#w-115) Rehearse D1 import, restore, and workspace fencing.

**Prerequisites.** Dispatch obligation ledger, retained object lineage, and signed-off RPO/RTO. Blocking work [W-113](../../docs/github-issues.md#w-113).

**Evidence.** [Required stock SQL store](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/utils.py#L555-L576) · [Run get-or-create implementation](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L7371-L7492) · [Step update links and status commits](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L13117-L13255)

## Implementation

1. Write a read-only export and versioned import into an isolated D1 copy. Validate UUIDs, counters, versions, auth ownership and object integrity. Rehearse freeze, drain, watermark, import, owner-epoch flip and rollback, including post-flip writes. Reuse Pande’s independent replay-journal design where feasible and qualify it under the 0.99.0 payloads before any native production canary.

## Exit evidence

- [AC-134 · Prove fenced import and rollback limits](../../docs/source-spec.md#ac-134). Only the selected epoch accepts writes. IDs, ownership and reachable lineage match the source. Before new D1 receipts rollback reopens the stock owner safely. After new D1 receipts rollback requires verified reverse replay or a halted workspace.
- [AC-135 · Measure primary-loss recovery against independent receipts](../../docs/source-spec.md#ac-135). Every acknowledged native mutation in the supported failure model is recovered with its payload and required effect. Recovery takes at most 60 minutes from detection and fencing to validated reads and admission. Independent receipts, object digests and owed dispatches reconcile without duplicates.
- [AC-136 · Recover a sealed mutation after D1 apply fails](../../docs/source-spec.md#ac-136). The writer reconciles the sealed revision exactly once before reopening affected reads and writes. A successful receipt requires verifiable D1 application and an independently recoverable record.

**Open implementation question.** Database-loss recovery and acceptable staleness.

Earlier plans [Prototype](../../phase/01-prototype/c-006-replay-and-retention.md), [MVP](../../phase/02-mvp/c-006-replay-and-retention.md).

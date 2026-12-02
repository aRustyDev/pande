# C-007 · Operational telemetry, capacity, and rollout

[Production](../../milestone/03-production.md) · [C-007](../../CAPABILITIES.md#c-007) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-114](../../docs/github-issues.md#w-114) Qualify and roll back the Cloudflare stack release.
- [W-115](../../docs/github-issues.md#w-115) Rehearse D1 import, restore, and workspace fencing.

**Prerequisites.** Hosted environment and redacted telemetry collection. Blocking work [W-107](../../docs/github-issues.md#w-107), [W-108](../../docs/github-issues.md#w-108), [W-113](../../docs/github-issues.md#w-113).

**Evidence.** [Orchestrator submission and run identity](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/base_orchestrator.py#L173-L238) · [FastAPI startup and thread-backed services](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/zen_server_api.py#L157-L211) · [Artifact log finalization](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/log_stores/artifact/artifact_log_exporter.py#L284-L304) · [Required stock SQL store](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/utils.py#L555-L576) · [Run get-or-create implementation](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L7371-L7492) · [Step update links and status commits](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L13117-L13255)

## Implementation

1. Ship a versioned flavor artifact and Worker configuration with migrations, credential rotation, image catalog and operator runbook. Keep each admitted Workflow linked to a compatible Worker and runner image. Test staged deployments and rollback first. Record operational thresholds and a fallback to the existing orchestrator with stock metadata authority.
2. Write a read-only export and versioned import into an isolated D1 copy. Validate UUIDs, counters, versions, auth ownership and object integrity. Rehearse freeze, drain, watermark, import, owner-epoch flip and rollback, including post-flip writes. Reuse Pande’s independent replay-journal design where feasible and qualify it under the 0.99.0 payloads before any native production canary.

## Exit evidence

- [AC-132 · Rehearse hybrid release rollback with active work](../../docs/source-spec.md#ac-132). Existing admitted work settles through the compatible version or explicit reconciliation. New admission is restored on the previous release without duplicate logical runs and remains on stock metadata.
- [AC-133 · Verify release evidence from a clean install](../../docs/source-spec.md#ac-133). The supported stack works after rotation, the cache and lineage tests still pass, the provenance is recorded and alerts are visible to the operator.
- [AC-134 · Prove fenced import and rollback limits](../../docs/source-spec.md#ac-134). Only the selected epoch accepts writes. IDs, ownership and reachable lineage match the source. Before new D1 receipts rollback reopens the stock owner safely. After new D1 receipts rollback requires verified reverse replay or a halted workspace.
- [AC-135 · Measure primary-loss recovery against independent receipts](../../docs/source-spec.md#ac-135). Every acknowledged native mutation in the supported failure model is recovered with its payload and required effect. Recovery takes at most 60 minutes from detection and fencing to validated reads and admission. Independent receipts, object digests and owed dispatches reconcile without duplicates.
- [AC-136 · Recover a sealed mutation after D1 apply fails](../../docs/source-spec.md#ac-136). The writer reconciles the sealed revision exactly once before reopening affected reads and writes. A successful receipt requires verifiable D1 application and an independently recoverable record.

**Open implementation question.** Resource budgets and retention durations.

Earlier plans [Prototype](../../phase/01-prototype/c-007-observability-and-release.md), [MVP](../../phase/02-mvp/c-007-observability-and-release.md).

# C-004 · Container runtime, artifact store and credentials

[Production](../../milestone/03-production.md) · [C-004](../../CAPABILITIES.md#c-004) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-114](../../docs/github-issues.md#w-114) Qualify and roll back the Cloudflare stack release.

**Prerequisites.** Approved OCI digest and available Container/R2 provisioning. Blocking work [W-107](../../docs/github-issues.md#w-107), [W-108](../../docs/github-issues.md#w-108).

**Evidence.** [Orchestrator submission and run identity](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/base_orchestrator.py#L173-L238) · [FastAPI startup and thread-backed services](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/zen_server_api.py#L157-L211) · [Artifact log finalization](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/log_stores/artifact/artifact_log_exporter.py#L284-L304)

## Implementation

1. Ship a versioned flavor artifact and Worker configuration with migrations, credential rotation, image catalog and operator runbook. Keep each admitted Workflow linked to a compatible Worker and runner image. Test staged deployments and rollback first. Record operational thresholds and a fallback to the existing orchestrator with stock metadata authority.

## Exit evidence

- [AC-132 · Rehearse hybrid release rollback with active work](../../docs/source-spec.md#ac-132). Existing admitted work settles through the compatible version or explicit reconciliation. New admission is restored on the previous release without duplicate logical runs and remains on stock metadata.
- [AC-133 · Verify release evidence from a clean install](../../docs/source-spec.md#ac-133). The supported stack works after rotation, the cache and lineage tests still pass, the provenance is recorded and alerts are visible to the operator.

**Open implementation question.** Image rollout and expiry during multipart operations.

Earlier plans [PoC](../../phase/00-poc/c-004-python-and-r2.md), [Prototype](../../phase/01-prototype/c-004-python-and-r2.md), [MVP](../../phase/02-mvp/c-004-python-and-r2.md).

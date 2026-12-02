# F-002 · Stack registration and static submission

[Prototype](../../milestone/01-prototype.md) · [F-002](../../FEATURES.md#f-002) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-105](../../docs/github-issues.md#w-105) Package a Cloudflare stack for the stock ZenML server.

**Prerequisites.** Importable flavor, pre-provisioned stack, exposed stock endpoint. Blocking work [W-101](../../docs/github-issues.md#w-101), [W-103](../../docs/github-issues.md#w-103).

**Evidence.** [SDK snapshot, placeholder and submission](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/pipelines/pipeline_definition.py#L1094-L1220) · [Orchestrator submission and run identity](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/base_orchestrator.py#L173-L238) · [FastAPI startup and thread-backed services](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/zen_server_api.py#L157-L211) · [Required stock SQL store](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/utils.py#L555-L576)

## Implementation

1. Provide Python flavor config, registration and a deployable Worker with Static Assets and a same-origin API proxy if needed by the pinned dashboard. Preserve stock tokens, status, redirects and route semantics. Document validated images, stack registration, bootstrap and per-environment bindings. Keep MySQL credentials scoped to the stock server.

## Exit evidence

- [AC-109 · Install and submit without changing pipeline code](../../docs/source-spec.md#ac-109). ZenML resolves the active stack, registers the snapshot, preserves the placeholder run UUID and obtains a Cloudflare dispatch receipt without changing fixture pipeline code.
- [AC-110 · Preserve proxy status and authorization](../../docs/source-spec.md#ac-110). The owner reaches the expected dashboard and detail response, the foreign caller gets the oracle’s failure response, and the proxy preserves status, Location and body shape.

**Open implementation question.** Distribution location and launch identity handoff.

Earlier plans [PoC](../../phase/00-poc/f-002-pipeline-submission.md). Follow-on plans [Production](../../phase/03-production/f-002-pipeline-submission.md).

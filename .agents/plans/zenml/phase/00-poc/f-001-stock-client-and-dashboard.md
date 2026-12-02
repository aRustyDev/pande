# F-001 · Stock client and dashboard access

[PoC](../../milestone/00-poc.md) · [F-001](../../FEATURES.md#f-001) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-101](../../docs/github-issues.md#w-101) Capture the ZenML 0.99.0 parity oracle.

**Prerequisites.** Stock 0.99.0 instance plus client and compatible dashboard. The source fixture and this milestone’s documented environment suffice.

**Evidence.** [SDK snapshot, placeholder and submission](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/pipelines/pipeline_definition.py#L1094-L1220) · [Per-attempt REST headers](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/rest_zen_store.py#L5175-L5195) · [Run routes and created flag](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/runs_endpoints.py#L134-L235) · [Run detail and hydration](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/runs_endpoints.py#L282-L336)

## Implementation

1. Build clean stock-server, SDK and dashboard test environments. Pin exact Python/server packages, image digests, dashboard revision or served build hash, active stack and environment in a machine-readable fixture manifest. Add a sanitized request recorder with redirects disabled for wire tests. Capture both internal REST calls and normal SDK invocations. Compare the existing 0.98.1 Pande fixture and re-record behavior that changed.

## Exit evidence

- [AC-101 · Record a cold and warm run](../../docs/source-spec.md#ac-101). The transcript contains snapshot, run, step, artifact and cache operations, the second run shows at least one cache hit, and the fixture manifest ties every versioned output to its source and runtime pin.
- [AC-102 · Freeze redirect and error behavior](../../docs/source-spec.md#ac-102). The fixture records which requests redirect or fail, as well as literal status and payload evidence with only agreed nondeterministic fields normalized.

**Open implementation question.** Actual fixture route closure and dashboard build pin.

Follow-on plans [Prototype](../../phase/01-prototype/f-001-stock-client-and-dashboard.md), [MVP](../../phase/02-mvp/f-001-stock-client-and-dashboard.md).

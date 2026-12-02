# F-002 · Stack registration and static submission

[PoC](../../milestone/00-poc.md) · [F-002](../../FEATURES.md#f-002) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-101](../../docs/github-issues.md#w-101) Capture the ZenML 0.99.0 parity oracle.
- [W-103](../../docs/github-issues.md#w-103) Persist dispatch intent before acknowledging launch.

**Prerequisites.** Importable flavor, pre-provisioned stack, exposed stock endpoint. Blocking work [W-101](../../docs/github-issues.md#w-101).

**Evidence.** [SDK snapshot, placeholder and submission](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/pipelines/pipeline_definition.py#L1094-L1220) · [Per-attempt REST headers](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/rest_zen_store.py#L5175-L5195) · [Run routes and created flag](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/runs_endpoints.py#L134-L235) · [Run detail and hydration](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/runs_endpoints.py#L282-L336) · [Orchestrator submission and run identity](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/base_orchestrator.py#L173-L238) · [Run get-or-create implementation](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L7371-L7492)

## Implementation

1. Build clean stock-server, SDK and dashboard test environments. Pin exact Python/server packages, image digests, dashboard revision or served build hash, active stack and environment in a machine-readable fixture manifest. Add a sanitized request recorder with redirects disabled for wire tests. Capture both internal REST calls and normal SDK invocations. Compare the existing 0.98.1 Pande fixture and re-record behavior that changed.
2. Define an authenticated dispatch contract using workspace, snapshot, run UUID, logical submission key and allowlisted image reference. Store a request digest and deterministic Workflow instance identity in a run-scoped SQLite DO before returning 202. Reconcile the launch gap by DO alarm or scheduled scan. Keep credentials out of receipt state and events.

## Exit evidence

- [AC-101 · Record a cold and warm run](../../docs/source-spec.md#ac-101). The transcript contains snapshot, run, step, artifact and cache operations, the second run shows at least one cache hit, and the fixture manifest ties every versioned output to its source and runtime pin.
- [AC-102 · Freeze redirect and error behavior](../../docs/source-spec.md#ac-102). The fixture records which requests redirect or fail, as well as literal status and payload evidence with only agreed nondeterministic fields normalized.
- [AC-105 · Deduplicate Worker admission](../../docs/source-spec.md#ac-105). The matching calls return the same 202 receipt and launch identity, the conflicting digest is rejected with 409, and there is one durable intent.
- [AC-106 · Recover admission after Worker restart](../../docs/source-spec.md#ac-106). The original receipt is recoverable and exactly one Workflow instance becomes visible under the deterministic ID within 120 seconds of dependency recovery.

**Open implementation question.** Distribution location and launch identity handoff.

Follow-on plans [Prototype](../../phase/01-prototype/f-002-pipeline-submission.md), [Production](../../phase/03-production/f-002-pipeline-submission.md).

# C-003 · Durable admission, dispatch, and reconciliation

[PoC](../../milestone/00-poc.md) · [C-003](../../CAPABILITIES.md#c-003) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-103](../../docs/github-issues.md#w-103) Persist dispatch intent before acknowledging launch.

**Prerequisites.** Deterministic request/run/attempt IDs and an admission owner. Blocking work [W-101](../../docs/github-issues.md#w-101).

**Evidence.** [Orchestrator submission and run identity](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/base_orchestrator.py#L173-L238) · [Run get-or-create implementation](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L7371-L7492)

## Implementation

1. Define an authenticated dispatch contract using workspace, snapshot, run UUID, logical submission key and allowlisted image reference. Store a request digest and deterministic Workflow instance identity in a run-scoped SQLite DO before returning 202. Reconcile the launch gap by DO alarm or scheduled scan. Keep credentials out of receipt state and events.

## Exit evidence

- [AC-105 · Deduplicate Worker admission](../../docs/source-spec.md#ac-105). The matching calls return the same 202 receipt and launch identity, the conflicting digest is rejected with 409, and there is one durable intent.
- [AC-106 · Recover admission after Worker restart](../../docs/source-spec.md#ac-106). The original receipt is recoverable and exactly one Workflow instance becomes visible under the deterministic ID within 120 seconds of dependency recovery.

**Open implementation question.** Workflow ID collision and late observation handling.

Follow-on plans [Prototype](../../phase/01-prototype/c-003-durable-dispatch.md), [Production](../../phase/03-production/c-003-durable-dispatch.md).

# C-003 · Durable admission, dispatch, and reconciliation

[Prototype](../../milestone/01-prototype.md) · [C-003](../../CAPABILITIES.md#c-003) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-106](../../docs/github-issues.md#w-106) Execute the pinned Python runner under Workflows.
- [W-107](../../docs/github-issues.md#w-107) Fence stop and recover missing runner outcomes.

**Prerequisites.** Deterministic request/run/attempt IDs and an admission owner. Blocking work [W-102](../../docs/github-issues.md#w-102), [W-105](../../docs/github-issues.md#w-105), [W-106](../../docs/github-issues.md#w-106).

**Evidence.** [Pipeline container entrypoint](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/entrypoints/pipeline_entrypoint_configuration.py#L20-L38) · [Step input preparation and registration](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/step_launcher.py#L184-L256) · [Cached step publication](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/step_run_utils.py#L530-L596) · [Step output artifact batch](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/step_runner.py#L821-L851) · [Run stop handler](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/runs_endpoints.py#L520-L542) · [Pipeline status calculation and stop handling](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L13476-L13565) · [Step update links and status commits](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L13117-L13255)

## Implementation

1. Implement one Workflow per admitted run and one pinned CPU runner image through the Durable Object scheduling policy. Pass the snapshot and stable orchestrator run ID into the existing Python entrypoint. Mint short-lived run and object grants at launch and keep worker payloads to IDs and references. Use native ZenML cache handling, step reporting and artifact storage.
2. Use authoritative ZenML status for product state and DO attempt state for infrastructure. Validate callback scope and generation, persist observations, and wait or reconcile boundedly when events are missed. Route stop through ZenML and stop the matching Container. Define a stale lease policy so a retry cannot revive a stopped run.

## Exit evidence

- [AC-111 · Verify two-step execution and cache reuse](../../docs/source-spec.md#ac-111). The cold run completes both steps and publishes verified input and output links. At least one repeat step is reported cached with the expected original artifact-version ID. An execution-side marker confirms the cached step body did not run again.
- [AC-112 · Reconcile an ambiguous Container start](../../docs/source-spec.md#ac-112). The Workflow reuses the same intended attempt identity. The fixture records one admitted job execution and a single canonical ZenML run.
- [AC-113 · Recover a lost or duplicated callback](../../docs/source-spec.md#ac-113). Current dispatch state settles once within 120 seconds of dependency recovery and matches the committed ZenML result. The stale callback creates no state advance.
- [AC-114 · Stop a running job](../../docs/source-spec.md#ac-114). Future dependent steps and retries stay stopped, the matching job is signalled, the run does not return to running or success, and the dashboard reaches the stock terminal result within 120 seconds of dependency recovery.
- [AC-115 · Surface runner death before completion](../../docs/source-spec.md#ac-115). Reconciliation removes the stale attempt from active dispatch and publishes the applicable stock failure or stopped state within 120 seconds of dependency recovery. The run does not remain indefinitely running.

**Open implementation question.** Workflow ID collision and late observation handling.

Earlier plans [PoC](../../phase/00-poc/c-003-durable-dispatch.md). Follow-on plans [Production](../../phase/03-production/c-003-durable-dispatch.md).

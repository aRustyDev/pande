# C-007 · Operational telemetry, capacity, and rollout

[Prototype](../../milestone/01-prototype.md) · [C-007](../../CAPABILITIES.md#c-007) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-107](../../docs/github-issues.md#w-107) Fence stop and recover missing runner outcomes.
- [W-108](../../docs/github-issues.md#w-108) Qualify R2 access and correlate pipeline telemetry.

**Prerequisites.** Hosted environment and redacted telemetry collection. Blocking work [W-106](../../docs/github-issues.md#w-106).

**Evidence.** [Run stop handler](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/runs_endpoints.py#L520-L542) · [Pipeline status calculation and stop handling](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L13476-L13565) · [Step update links and status commits](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L13117-L13255) · [Artifact log finalization](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/log_stores/artifact/artifact_log_exporter.py#L284-L304) · [Download and visualization routes](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/artifact_version_endpoints.py#L350-L469) · [Per-signal OpenTelemetry setup](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/otel.py#L111-L138)

## Implementation

1. Use authoritative ZenML status for product state and DO attempt state for infrastructure. Validate callback scope and generation, persist observations, and wait or reconcile boundedly when events are missed. Route stop through ZenML and stop the matching Container. Define a stale lease policy so a retry cannot revive a stopped run.
2. Separate dashboard-visible product logs from operational metrics and traces. Scope S3 grants to input/output prefixes and separate readers and cleanup. Validate grant refresh before long or multipart work. Join Worker, Workflow and runner signals by workspace, run, and attempt IDs while keeping those IDs out of metric label cardinality.

## Exit evidence

- [AC-113 · Recover a lost or duplicated callback](../../docs/source-spec.md#ac-113). Current dispatch state settles once within 120 seconds of dependency recovery and matches the committed ZenML result. The stale callback creates no state advance.
- [AC-114 · Stop a running job](../../docs/source-spec.md#ac-114). Future dependent steps and retries stay stopped, the matching job is signalled, the run does not return to running or success, and the dashboard reaches the stock terminal result within 120 seconds of dependency recovery.
- [AC-115 · Surface runner death before completion](../../docs/source-spec.md#ac-115). Reconciliation removes the stale attempt from active dispatch and publishes the applicable stock failure or stopped state within 120 seconds of dependency recovery. The run does not remain indefinitely running.
- [AC-116 · Serve authorized logs and deny neighboring objects](../../docs/source-spec.md#ac-116). Authorized content matches the expected log and digest. Foreign or expired access is denied. No raw credential, authorization header or artifact bytes appear in telemetry.
- [AC-117 · Correlate a recovered launch from operational telemetry](../../docs/source-spec.md#ac-117). An operator can find admission, launch retry and terminal outcome by workspace, run and attempt identity. A retry metric increases and the product log remains independently accessible.

**Open implementation question.** Resource budgets and retention durations.

Follow-on plans [MVP](../../phase/02-mvp/c-007-observability-and-release.md), [Production](../../phase/03-production/c-007-observability-and-release.md).

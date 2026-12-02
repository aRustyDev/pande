# C-004 · Container runtime, artifact store and credentials

[Prototype](../../milestone/01-prototype.md) · [C-004](../../CAPABILITIES.md#c-004) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-106](../../docs/github-issues.md#w-106) Execute the pinned Python runner under Workflows.
- [W-108](../../docs/github-issues.md#w-108) Qualify R2 access and correlate pipeline telemetry.

**Prerequisites.** Approved OCI digest and available Container/R2 provisioning. Blocking work [W-102](../../docs/github-issues.md#w-102), [W-105](../../docs/github-issues.md#w-105), [W-106](../../docs/github-issues.md#w-106).

**Evidence.** [Pipeline container entrypoint](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/entrypoints/pipeline_entrypoint_configuration.py#L20-L38) · [Step input preparation and registration](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/step_launcher.py#L184-L256) · [Cached step publication](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/step_run_utils.py#L530-L596) · [Step output artifact batch](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/step_runner.py#L821-L851) · [Artifact log finalization](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/log_stores/artifact/artifact_log_exporter.py#L284-L304) · [Download and visualization routes](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/artifact_version_endpoints.py#L350-L469) · [Per-signal OpenTelemetry setup](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/otel.py#L111-L138)

## Implementation

1. Implement one Workflow per admitted run and one pinned CPU runner image through the Durable Object scheduling policy. Pass the snapshot and stable orchestrator run ID into the existing Python entrypoint. Mint short-lived run and object grants at launch and keep worker payloads to IDs and references. Use native ZenML cache handling, step reporting and artifact storage.
2. Separate dashboard-visible product logs from operational metrics and traces. Scope S3 grants to input/output prefixes and separate readers and cleanup. Validate grant refresh before long or multipart work. Join Worker, Workflow and runner signals by workspace, run, and attempt IDs while keeping those IDs out of metric label cardinality.

## Exit evidence

- [AC-111 · Verify two-step execution and cache reuse](../../docs/source-spec.md#ac-111). The cold run completes both steps and publishes verified input and output links. At least one repeat step is reported cached with the expected original artifact-version ID. An execution-side marker confirms the cached step body did not run again.
- [AC-112 · Reconcile an ambiguous Container start](../../docs/source-spec.md#ac-112). The Workflow reuses the same intended attempt identity. The fixture records one admitted job execution and a single canonical ZenML run.
- [AC-116 · Serve authorized logs and deny neighboring objects](../../docs/source-spec.md#ac-116). Authorized content matches the expected log and digest. Foreign or expired access is denied. No raw credential, authorization header or artifact bytes appear in telemetry.
- [AC-117 · Correlate a recovered launch from operational telemetry](../../docs/source-spec.md#ac-117). An operator can find admission, launch retry and terminal outcome by workspace, run and attempt identity. A retry metric increases and the product log remains independently accessible.

**Open implementation question.** Image rollout and expiry during multipart operations.

Earlier plans [PoC](../../phase/00-poc/c-004-python-and-r2.md). Follow-on plans [MVP](../../phase/02-mvp/c-004-python-and-r2.md), [Production](../../phase/03-production/c-004-python-and-r2.md).

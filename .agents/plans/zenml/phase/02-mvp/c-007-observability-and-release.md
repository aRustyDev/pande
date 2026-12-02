# C-007 · Operational telemetry, capacity, and rollout

[MVP](../../milestone/02-mvp.md) · [C-007](../../CAPABILITIES.md#c-007) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-113](../../docs/github-issues.md#w-113) Exercise hosted D1 contention and crash recovery.

**Prerequisites.** Hosted environment and redacted telemetry collection. Blocking work [W-107](../../docs/github-issues.md#w-107), [W-108](../../docs/github-issues.md#w-108), [W-111](../../docs/github-issues.md#w-111), [W-112](../../docs/github-issues.md#w-112).

**Evidence.** [Step update links and status commits](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L13117-L13255) · [Run get-or-create implementation](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L7371-L7492) · [Step output artifact batch](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/step_runner.py#L821-L851) · [Per-signal OpenTelemetry setup](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/otel.py#L111-L138)

## Implementation

1. Run the same tests on local and hosted D1 and keep timestamped independent output receipts. Introduce a durable dispatch obligation only where that API promises acceptance of work. For SDK split submit, distinguish placeholder visibility from separately accepted dispatch. Fence orphan cleanup against active grants and registered references. Use the staging load profile and record the keep-MySQL/escalate decision.

## Exit evidence

- [AC-128 · Recover after upload before metadata publication](../../docs/source-spec.md#ac-128). A committed retry references exactly one reachable object, or the abandoned object becomes an eligible orphan. Registered or live-attempt objects survive cleanup, and no successful metadata record points to the abandoned object.
- [AC-129 · Recover an acknowledged dispatch obligation](../../docs/source-spec.md#ac-129). The obligation is still discoverable after each restart. Dispatch receives the same identity and one Workflow is admitted. The relay records settlement only after durable intake acknowledgment.
- [AC-130 · Pass the proposed hosted contention envelope](../../docs/source-spec.md#ac-130). Outside intentional faults, critical-route p95 is at most 500 ms and timeouts or 5xx remain below 1 percent. There are zero lost writes or illegal transitions. Record p99, backlog, rows read and written, and any documented limit hit.
- [AC-131 · Fail closed during a D1 outage](../../docs/source-spec.md#ac-131). New mutations fail closed while authority is unavailable. Previously acknowledged work is still owed and reconciles after access returns. No stale replica or MySQL fallback accepts writes for the workspace.

**Open implementation question.** Resource budgets and retention durations.

Earlier plans [Prototype](../../phase/01-prototype/c-007-observability-and-release.md). Follow-on plans [Production](../../phase/03-production/c-007-observability-and-release.md).

# F-006 · D1 completion, cancellation, and lineage reads

[MVP](../../milestone/02-mvp.md) · [F-006](../../FEATURES.md#f-006) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-111](../../docs/github-issues.md#w-111) Port D1 artifact registration and fenced completion.
- [W-112](../../docs/github-issues.md#w-112) Verify run list, detail, cache, and lineage reads.
- [W-113](../../docs/github-issues.md#w-113) Exercise hosted D1 contention and crash recovery.

**Prerequisites.** Adoption proof, artifact fixture, and scoped identities. Blocking work [W-106](../../docs/github-issues.md#w-106), [W-107](../../docs/github-issues.md#w-107), [W-108](../../docs/github-issues.md#w-108), [W-110](../../docs/github-issues.md#w-110), [W-111](../../docs/github-issues.md#w-111), [W-112](../../docs/github-issues.md#w-112).

**Evidence.** [Step output artifact batch](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/step_runner.py#L821-L851) · [Artifact batch route](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/artifact_version_endpoints.py#L131-L174) · [Successful step publication](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/publish_utils.py#L42-L61) · [Step update route](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/steps_endpoints.py#L174-L198) · [Step update links and status commits](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L13117-L13255) · [Pipeline status calculation and stop handling](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L13476-L13565) · [Run routes and created flag](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/runs_endpoints.py#L134-L235) · [Run detail and hydration](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/runs_endpoints.py#L282-L336) · [Step and DAG retrieval](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/runs_endpoints.py#L386-L488) · [Cached step publication](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/step_run_utils.py#L530-L596) · [Run get-or-create implementation](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L7371-L7492) · [Per-signal OpenTelemetry setup](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/otel.py#L111-L138)

## Implementation

1. Materialize attempt-scoped R2 bytes, register artifact versions through the stock batch route contract, and put output relations, step transition and completion receipt in a guarded batch. Preserve the externally visible separation between registration and completion. Implement run status advancement with explicit stop precedence. Treat stop as authoritative, and independently preserve the oracle’s allowed late step update behavior.
2. Implement only the fixture’s discovered read endpoints and indexed filters. Preserve page cursors or page parameters, UUID identity, filter and order tie-breaks, hydration, and authorized project scope. Use a primary read or D1 Sessions bookmark for causal post-write reads. Keep replica lag out of run admission, cache decisions and terminal status reads.
3. Run the same tests on local and hosted D1 and keep timestamped independent output receipts. Introduce a durable dispatch obligation only where that API promises acceptance of work. For SDK split submit, distinguish placeholder visibility from separately accepted dispatch. Fence orphan cleanup against active grants and registered references. Use the staging load profile and record the keep-MySQL/escalate decision.

## Exit evidence

- [AC-122 · Preserve artifact registration before step completion](../../docs/source-spec.md#ac-122). The registered artifact is visible at the stock point, successful output links appear at completion, and hydrated status and lineage agree with the stock transcript. No result points to missing R2 bytes.
- [AC-123 · Reconcile a lost completion response](../../docs/source-spec.md#ac-123). The original receipt resolves the same-key replay. The fresh-key replay has the oracle’s observable disposition and no extra output edges, version rows or state transitions. A mismatched attempt cannot claim the receipt.
- [AC-124 · Resolve concurrent stop and completion](../../docs/source-spec.md#ac-124). When stop wins, the terminal run stays stopped. The active late step response and any permitted lineage match the oracle for that ordering. An expired generation cannot advance state.
- [AC-125 · Roll back a partial completion batch](../../docs/source-spec.md#ac-125). The failed batch leaves no step status change, output links or receipt. Replay creates one successful outcome with the expected prior artifact registration intact.
- [AC-126 · List zero-step runs without leaking a foreign record](../../docs/source-spec.md#ac-126). Results match the oracle’s order, continuation and counts. The zero-step run remains visible in list and detail with an empty step collection, and foreign IDs are absent.
- [AC-127 · Read completion and cached lineage causally](../../docs/source-spec.md#ac-127). The reader sees the completed step, its outputs and the expected cached artifact IDs. The API reports no false cache miss after the acknowledged write.
- [AC-128 · Recover after upload before metadata publication](../../docs/source-spec.md#ac-128). A committed retry references exactly one reachable object, or the abandoned object becomes an eligible orphan. Registered or live-attempt objects survive cleanup, and no successful metadata record points to the abandoned object.
- [AC-129 · Recover an acknowledged dispatch obligation](../../docs/source-spec.md#ac-129). The obligation is still discoverable after each restart. Dispatch receives the same identity and one Workflow is admitted. The relay records settlement only after durable intake acknowledgment.
- [AC-130 · Pass the proposed hosted contention envelope](../../docs/source-spec.md#ac-130). Outside intentional faults, critical-route p95 is at most 500 ms and timeouts or 5xx remain below 1 percent. There are zero lost writes or illegal transitions. Record p99, backlog, rows read and written, and any documented limit hit.
- [AC-131 · Fail closed during a D1 outage](../../docs/source-spec.md#ac-131). New mutations fail closed while authority is unavailable. Previously acknowledged work is still owed and reconciles after access returns. No stale replica or MySQL fallback accepts writes for the workspace.

**Open implementation question.** Exact step-level outcomes after stop and partial publication behavior.

Earlier plans [PoC](../../phase/00-poc/f-006-d1-completion-and-lineage.md).

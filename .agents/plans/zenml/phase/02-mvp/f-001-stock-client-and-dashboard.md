# F-001 · Stock client and dashboard access

[MVP](../../milestone/02-mvp.md) · [F-001](../../FEATURES.md#f-001) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-109](../../docs/github-issues.md#w-109) Establish an isolated D1 metadata endpoint and identity contract.
- [W-112](../../docs/github-issues.md#w-112) Verify run list, detail, cache, and lineage reads.

**Prerequisites.** Stock 0.99.0 instance plus client and compatible dashboard. Blocking work [W-101](../../docs/github-issues.md#w-101), [W-104](../../docs/github-issues.md#w-104), [W-105](../../docs/github-issues.md#w-105), [W-110](../../docs/github-issues.md#w-110), [W-111](../../docs/github-issues.md#w-111).

**Evidence.** [Required stock SQL store](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/utils.py#L555-L576) · [REST request authentication](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/auth_endpoints.py#L221-L303) · [Server info route](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/server_endpoints.py#L66-L105) · [Per-attempt REST headers](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/rest_zen_store.py#L5175-L5195) · [Snapshot registration](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/pipeline_snapshot_endpoints.py#L128-L162) · [Run routes and created flag](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/runs_endpoints.py#L134-L235) · [Run detail and hydration](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/runs_endpoints.py#L282-L336) · [Step and DAG retrieval](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/runs_endpoints.py#L386-L488) · [Cached step publication](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/step_run_utils.py#L530-L596)

## Implementation

1. Define a narrow application-layer store organized around workspace commands. Reuse Pande’s Worker tooling if it can support the bound D1 checks and 0.99.0 request harness. Implement the fixture’s bootstrap, login, project/stack/read and snapshot routes from the recorded transcript. Keep the whole test workspace on one authority. Publish a route matrix including aliases, supported failures and opted-out operations.
2. Implement only the fixture’s discovered read endpoints and indexed filters. Preserve page cursors or page parameters, UUID identity, filter and order tie-breaks, hydration, and authorized project scope. Use a primary read or D1 Sessions bookmark for causal post-write reads. Keep replica lag out of run admission, cache decisions and terminal status reads.

## Exit evidence

- [AC-118 · Boot the unchanged SDK against the isolated workspace](../../docs/source-spec.md#ac-118). The pinned SDK decodes all responses, preserves the fixture’s references and supported error shapes, and a traced request touches only the selected workspace’s metadata authority.
- [AC-119 · Enforce tenant and expired-token boundaries](../../docs/source-spec.md#ac-119). Denied identities get the oracle’s status and response shape and cause no mutation. The allowed owner succeeds. No fallback forwards the denied request to stock MySQL.
- [AC-126 · List zero-step runs without leaking a foreign record](../../docs/source-spec.md#ac-126). Results match the oracle’s order, continuation and counts. The zero-step run remains visible in list and detail with an empty step collection, and foreign IDs are absent.
- [AC-127 · Read completion and cached lineage causally](../../docs/source-spec.md#ac-127). The reader sees the completed step, its outputs and the expected cached artifact IDs. The API reports no false cache miss after the acknowledged write.

**Open implementation question.** Actual fixture route closure and dashboard build pin.

Earlier plans [PoC](../../phase/00-poc/f-001-stock-client-and-dashboard.md), [Prototype](../../phase/01-prototype/f-001-stock-client-and-dashboard.md).

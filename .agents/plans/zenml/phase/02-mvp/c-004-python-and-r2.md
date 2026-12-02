# C-004 · Container runtime, artifact store and credentials

[MVP](../../milestone/02-mvp.md) · [C-004](../../CAPABILITIES.md#c-004) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-111](../../docs/github-issues.md#w-111) Port D1 artifact registration and fenced completion.

**Prerequisites.** Approved OCI digest and available Container/R2 provisioning. Blocking work [W-106](../../docs/github-issues.md#w-106), [W-110](../../docs/github-issues.md#w-110).

**Evidence.** [Step output artifact batch](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/step_runner.py#L821-L851) · [Artifact batch route](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/artifact_version_endpoints.py#L131-L174) · [Successful step publication](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/orchestrators/publish_utils.py#L42-L61) · [Step update route](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/steps_endpoints.py#L174-L198) · [Step update links and status commits](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L13117-L13255) · [Pipeline status calculation and stop handling](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L13476-L13565)

## Implementation

1. Materialize attempt-scoped R2 bytes, register artifact versions through the stock batch route contract, and put output relations, step transition and completion receipt in a guarded batch. Preserve the externally visible separation between registration and completion. Implement run status advancement with explicit stop precedence. Treat stop as authoritative, and independently preserve the oracle’s allowed late step update behavior.

## Exit evidence

- [AC-122 · Preserve artifact registration before step completion](../../docs/source-spec.md#ac-122). The registered artifact is visible at the stock point, successful output links appear at completion, and hydrated status and lineage agree with the stock transcript. No result points to missing R2 bytes.
- [AC-123 · Reconcile a lost completion response](../../docs/source-spec.md#ac-123). The original receipt resolves the same-key replay. The fresh-key replay has the oracle’s observable disposition and no extra output edges, version rows or state transitions. A mismatched attempt cannot claim the receipt.
- [AC-124 · Resolve concurrent stop and completion](../../docs/source-spec.md#ac-124). When stop wins, the terminal run stays stopped. The active late step response and any permitted lineage match the oracle for that ordering. An expired generation cannot advance state.
- [AC-125 · Roll back a partial completion batch](../../docs/source-spec.md#ac-125). The failed batch leaves no step status change, output links or receipt. Replay creates one successful outcome with the expected prior artifact registration intact.

**Open implementation question.** Image rollout and expiry during multipart operations.

Earlier plans [PoC](../../phase/00-poc/c-004-python-and-r2.md), [Prototype](../../phase/01-prototype/c-004-python-and-r2.md). Follow-on plans [Production](../../phase/03-production/c-004-python-and-r2.md).

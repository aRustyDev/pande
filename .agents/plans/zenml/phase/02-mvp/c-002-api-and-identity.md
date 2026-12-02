# C-002 · Ingress, installation, and scoped API identity

[MVP](../../milestone/02-mvp.md) · [C-002](../../CAPABILITIES.md#c-002) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-109](../../docs/github-issues.md#w-109) Establish an isolated D1 metadata endpoint and identity contract.

**Prerequisites.** Pinned SDK and supported workspace registration path. Blocking work [W-101](../../docs/github-issues.md#w-101), [W-104](../../docs/github-issues.md#w-104), [W-105](../../docs/github-issues.md#w-105).

**Evidence.** [Required stock SQL store](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/utils.py#L555-L576) · [REST request authentication](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/auth_endpoints.py#L221-L303) · [Server info route](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/server_endpoints.py#L66-L105) · [Per-attempt REST headers](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/rest_zen_store.py#L5175-L5195) · [Snapshot registration](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/pipeline_snapshot_endpoints.py#L128-L162)

## Implementation

1. Define a narrow application-layer store organized around workspace commands. Reuse Pande’s Worker tooling if it can support the bound D1 checks and 0.99.0 request harness. Implement the fixture’s bootstrap, login, project/stack/read and snapshot routes from the recorded transcript. Keep the whole test workspace on one authority. Publish a route matrix including aliases, supported failures and opted-out operations.

## Exit evidence

- [AC-118 · Boot the unchanged SDK against the isolated workspace](../../docs/source-spec.md#ac-118). The pinned SDK decodes all responses, preserves the fixture’s references and supported error shapes, and a traced request touches only the selected workspace’s metadata authority.
- [AC-119 · Enforce tenant and expired-token boundaries](../../docs/source-spec.md#ac-119). Denied identities get the oracle’s status and response shape and cause no mutation. The allowed owner succeeds. No fallback forwards the denied request to stock MySQL.

**Open implementation question.** Exact bootstrap routes and token claims.

Earlier plans [Prototype](../../phase/01-prototype/c-002-api-and-identity.md). Follow-on plans [Production](../../phase/03-production/c-002-api-and-identity.md).

# F-005 · D1 SDK bootstrapping and run identity

[MVP](../../milestone/02-mvp.md) · [F-005](../../FEATURES.md#f-005) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-109](../../docs/github-issues.md#w-109) Establish an isolated D1 metadata endpoint and identity contract.
- [W-110](../../docs/github-issues.md#w-110) Port placeholder adoption and run identity to D1.

**Prerequisites.** Single writable disposable workspace and stock comparison transcript. Blocking work [W-101](../../docs/github-issues.md#w-101), [W-104](../../docs/github-issues.md#w-104), [W-105](../../docs/github-issues.md#w-105), [W-109](../../docs/github-issues.md#w-109).

**Evidence.** [Required stock SQL store](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/utils.py#L555-L576) · [REST request authentication](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/auth_endpoints.py#L221-L303) · [Server info route](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/server_endpoints.py#L66-L105) · [Per-attempt REST headers](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/rest_zen_store.py#L5175-L5195) · [Snapshot registration](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/pipeline_snapshot_endpoints.py#L128-L162) · [Run get-or-create implementation](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L7371-L7492) · [Matching and null-ID placeholder adoption](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L7245-L7326) · [Separate run-index allocation](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L6993-L7016) · [Run routes and created flag](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_server/routers/runs_endpoints.py#L134-L235)

## Implementation

1. Define a narrow application-layer store organized around workspace commands. Reuse Pande’s Worker tooling if it can support the bound D1 checks and 0.99.0 request harness. Implement the fixture’s bootstrap, login, project/stack/read and snapshot routes from the recorded transcript. Keep the whole test workspace on one authority. Publish a route matrix including aliases, supported failures and opted-out operations.
2. Implement `GetOrCreateRun` with constraints and D1-safe conditional writes. Use the stock snapshot/external run identity and placeholder precedence. Preserve existing UUID on adoption, distinguish a reuse from a duplicate-name conflict, and capture run index and counter semantics rather than assuming gapless allocation. Treat the transport receipt and stable business identity separately.

## Exit evidence

- [AC-118 · Boot the unchanged SDK against the isolated workspace](../../docs/source-spec.md#ac-118). The pinned SDK decodes all responses, preserves the fixture’s references and supported error shapes, and a traced request touches only the selected workspace’s metadata authority.
- [AC-119 · Enforce tenant and expired-token boundaries](../../docs/source-spec.md#ac-119). Denied identities get the oracle’s status and response shape and cause no mutation. The allowed owner succeeds. No fallback forwards the denied request to stock MySQL.
- [AC-120 · Race placeholder adoption with a fresh idempotency key](../../docs/source-spec.md#ac-120). Both contenders resolve the original placeholder UUID. The adoption reports created and later reuse reports false. There is one run identity and the fixture’s captured run-index behavior is preserved.
- [AC-121 · Check placeholder precedence and run-name conflict](../../docs/source-spec.md#ac-121). The matching placeholder wins and the null placeholder remains available. The name conflict matches the stock HTTP response and creates no canonical run for the distinct identity.

**Open implementation question.** Route closure, run-index gaps and duplicate responses.

Earlier plans [PoC](../../phase/00-poc/f-005-d1-run-identity.md).

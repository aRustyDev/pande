# F-006 · D1 completion, cancellation, and lineage reads

[PoC](../../milestone/00-poc.md) · [F-006](../../FEATURES.md#f-006) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-104](../../docs/github-issues.md#w-104) Prove the D1 mutation primitives.

**Prerequisites.** Adoption proof, artifact fixture, and scoped identities. The source fixture and this milestone’s documented environment suffice.

**Evidence.** [Run get-or-create implementation](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L7371-L7492) · [Step update links and status commits](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L13117-L13255) · [Separate run-index allocation](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/zen_stores/sql_zen_store.py#L6993-L7016)

## Implementation

1. Build a minimal binding-level spike with synthetic run, step, output and receipt rows. Compare an immutable command marker, guarded updates and constrained inserts. Use SQL-backed preconditions or verified rollback-on-conflict semantics. Keep a separate observation for local workerd and hosted D1. Record schema, raw statement results and a storage decision.

## Exit evidence

- [AC-107 · Prove conditional writes and rollback](../../docs/source-spec.md#ac-107). The active attempt yields one link and a receipt. The fenced attempt creates neither. The forced failure leaves the original status and zero links or receipts. Results agree on local and hosted D1.
- [AC-108 · Prove retry behavior across commits](../../docs/source-spec.md#ac-108). The replay returns the original row ID and result without another mutation. The ledger can distinguish a retry from a key collision with a different payload.

**Open implementation question.** Exact step-level outcomes after stop and partial publication behavior.

Follow-on plans [MVP](../../phase/02-mvp/f-006-d1-completion-and-lineage.md).

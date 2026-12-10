# Dependencies, handoffs and temporary work

[Index](README.md) · [Backward stage obligations](stages.md) · [Source crosswalk](../../initial-seams/README.md#provenance-and-compatibility). IDs below are from separate source namespaces; links point to their respective source material, not assertions of completed tickets.

## Compatibility dependency paths

The 0.98.1 draft's W-012 completion depends on W-011 early list/detail/empty-step reads. W-019–020 remain optional and map respectively to [issue #15](https://github.com/aRustyDev/pande/issues/15) and [issue #16](https://github.com/aRustyDev/pande/issues/16); W-015–018 map respectively to [#17](https://github.com/aRustyDev/pande/issues/17), [#18](https://github.com/aRustyDev/pande/issues/18), [#19](https://github.com/aRustyDev/pande/issues/19), [#20](https://github.com/aRustyDev/pande/issues/20). Draft snapshot and full issue manifest are held in coordinator run `runs/20261209-deja-design/wave2/pande/draft-plan/`. In 0.99.0, [W-112](../../../../.agents/plans/zenml/docs/github-issues.md#w-112) cache/lineage verification depends on [W-111](../../../../.agents/plans/zenml/docs/github-issues.md#w-111) completion. Early list/detail/empty-step reads precede completion; post-completion cache/lineage verification follows it, avoiding a cycle. Compare pin-specific fixtures, acceptance IDs and wire cases without merging namespaces or assuming issue completion.

R2 compatibility and synthetic admission can proceed independently, but the final PoC compatibility assertion depends on the appropriate pinned transcript. Prototype's hosted hybrid depends on installable flavor, scoped HTTPS intake, DO receipt, runner image and storage grants; real cache/log/stop evidence depends on that end-to-end serving slice. MVP native depends on earlier scoped read support, D1 guarded command/receipt and outbox evidence, not merely hybrid success. Production native depends on independently verifiable archive/bytes, D1 application, fenced restore, tested reversal and explicit owners; hybrid backup and release remain independent.

Accepted C-07 controls schedule cutoff: a committed pending occurrence survives disable and restart and retries its same identity until the DO receipt; new ticks after disable are skipped. The backfill policy is open. A draft schedule statement cannot silently override this contract.

## Temporary mechanisms and retirement

| Temporary mechanism | Provisional owner / replacement condition | Retirement and readback |
| --- | --- | --- |
| Local oracle and synthetic admission fixtures | Compatibility owner unassigned; retained until both pin comparisons are captured and selected release approved. | Archive scoped evidence, delete fixture credentials and data, verify test environment teardown. |
| Hosted R2 and D1 spikes | Storage qualification owner unassigned; replaced by qualified stage-specific serving bindings and tests. | Fence probe writes, reconcile, revoke grants, remove fixture objects/databases/multipart and read back; preserve results. |
| Prototype runner fallback | Execution owner unassigned; retain qualified external executor if Container fails its envelope; replace only when equivalent lifecycle, isolation and rollback evidence exists. | Drain and observe exit, migrate outstanding attempts safely, revoke old credentials and verify resources removed. |
| MVP experimental native archive and restore copies | Recovery owner unassigned; replace with independently qualified production archive/recovery and operator procedure. | Reconcile receipts, preserve required evidence and holds, delete eligible test copies and verify scope; never claim provider physical erasure. |
| Optional Queue/K2 wake-up | Coordination owner unassigned; activate only after durable intent and qualified delivery. Replace or retire when owner and reconciliation prove no obligations depend on it. | Fence producers, drain/reconcile consumers, revoke and read back queue resources. |

## Portfolio handoff

Integrated pipeline depends on qualified compute and R2 Access grants plus Tenjin experiment/run/metrics/model registration; discovery depends on Catalog ingestion and replay. Pande owns pipeline outcome and provenance; Tenjin owns model versions/promotion; Catalog owns eventual projection. Each versioned contract needs producer/consumer owner, workspace/run/attempt/event ID, auth, independent receipt, retry, retention and outage reconciliation. A downstream failure does not reverse an independent receipt. All owners and exact contracts remain open. Local hybrid and native bootstrap remain independent of these adapters.

# Pande Worker and companion specifications

Phase 4 proposal based on reviewed seams at `543af680b5ea95ca169b2dc3e5b9e3402ae78c3a`; independent Phase 4 design review (Skyaflaum coordinator repository: `runs/20261209-deja-design/wave2/pande/phase-04-review-02.md`) passed `8d11c5eacdececadb4fe3077cfc66f480008bbb6`, and re-review (Skyaflaum coordinator repository: `runs/20261209-deja-design/wave2/pande/phase-04-review-03.md`) passed the OP-04 consistency correction at `c7112c498ee9860fc8b34010227616d15cf37dff`. Implementation, hosted evidence and human approvals remain open. [Seams and source provenance](../initial-seams/README.md) · [Operation ownership](../initial-seams/operations.md) · [Platform gates](../initial-seams/platform.md) · [Contracts](contracts.md) · [Flows and state](flows.md) · [Data and permission inventories](../data-permissions/README.md) · [Runtime analysis](../runtime/README.md) · [Reconciled stage plan](../stages/canonical/README.md).

| Role | Status and specification | Operations |
| --- | --- | --- |
| Edge/API Worker | [Edge and intake](edge-intake.md) · separate Rust/Wasm candidate | OP-01–02 |
| Hybrid HTTPS admission Worker | [Edge and intake](edge-intake.md) · separate Rust/Wasm candidate | OP-03 |
| Native metadata Worker and outbox relay | [Authority and recovery](authority-recovery.md) · conditional Rust/Wasm candidate; relay may be embedded | OP-01–02, 07 |
| Run DO and Workflow controller | [Dispatch and execution](dispatch-execution.md) · private coordination role; Workflow entrypoint may be embedded | OP-03–04 |
| Python flavor and runner | [Dispatch and execution](dispatch-execution.md) · external installed flavor and supervised CPython companion | OP-03–06 |
| Grant, publisher, product logs and cleanup | [Objects and logs](objects-logs.md) · separable privilege roles, embedding conditional | OP-05–06 |
| Recovery operator and archive | [Authority and recovery](authority-recovery.md) · operator-controlled companion, production native gate | OP-07 |
| Portfolio adapters | [Contracts](contracts.md#portfolio-contracts) · deferred, not local slice prerequisites | OP-05–07 |

All names, fields, bindings and behavior here are proposed contracts, not claims of deployment. Rust is required for proposed Wasm; Python remains in the stock server, installed flavor and isolated runner. For each role, logs/traces carry scoped IDs and redacted errors, never credentials or arbitrary payloads. Operational telemetry is separate from durable product logs. Default errors fail closed; retries require the relevant stable identity and ownership check. No Queue or callback alone is a durable acceptance receipt.

## Stage bootstrap and teardown

Each stage uses a fresh, independent operator-controlled account or scoped existing account, IaC state, resource namespace, credentials and image digests. Operator confirms tier, limits and permissions; provisions self-service via OpenTofu/Terraform where supported or documented API/dashboard steps; configures bindings and short-lived secrets; runs scoped auth, reservation, dispatch and read smoke checks. Before work inventory and isolate resources; during work track active attempts, grants, outbox, staging and multipart uploads; on failure fence admission, reconcile acknowledged work and roll back only within the applicable recovery boundary. Afterwards stop and observe jobs, revoke grants, delete eligible fixture data, queues, archives and provisioned resources, and read back each supported deletion. Per-stage disposal guarantees, manual self-service steps and role ownership require qualification. No Support ticket is drafted, submitted, escalated or polled; narrow or block a capability needing provider intervention. Local deletion does not prove provider disposal.

PoC compares both oracle pins and hosted D1/R2 probes independently. Prototype qualifies the independently useful hybrid and runner, including denial, stop, cache and logs. MVP adds an isolated native candidate; Production native canary remains opt-in behind recovery, reverse replay, lifecycle, retention and owner gates. [Source pins and issue namespaces](../initial-seams/README.md#provenance-and-compatibility) remain distinct; pin selection and all named decision owners are open.

<!-- OBS-v1 -->
## Worker observability acceptance

Each active role inherits the stage-specific signal contract and operation proof. Embedded work uses the serving host. Preserve explicitly disabled roles and document their activation gate. See [Pande OBS-v1](../observability.md#task-observe).

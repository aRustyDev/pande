# Pande architecture decision records

Phase 12 records based on `81259e408fb26e8c33c40dab34358928d3cb80d7` and the coordinator’s 2026-12-10 analysis. Independent ADR design re-review (Skyaflaum coordinator repository: `runs/20261209-deja-design/wave2/pande/phase-12-review-02.md`) passed revision `8aa3c0d34e94f00dbfc29121a5f18cd02e108e9f`. Accepted design means the reviewed corpus specifies an invariant; conditional means activation needs the stated gate; open and needs evidence remain unresolved. No human approval, hosted result or owner appointment is asserted. [Contracts](../worker-specs/contracts.md) · [Roadmap](../roadmap/README.md) · [Source DAGs](../stages/canonical/dependencies.md).

Source decisions are inline in the [committed 0.99.0 engineering plan](../../../.agents/plans/zenml/PLAN.md), [recovery](../../../.agents/plans/zenml/docs/recovery.md), and read-only 0.98.1 conversion snapshot (Skyaflaum coordinator repository: `runs/20261209-deja-design/wave2/pande/draft-plan/docs/conversion-map.md`); preserve their pin and scope. The earlier study referenced by the committed assessment was not found, so its pointer is provenance only. Shared portfolio context is Skyaflaum architecture (Skyaflaum coordinator repository: `docs/microservices/architecture/greenfield/index.md`). Decision review revision and date do not imply later operator approval.

- [Oracle pin and supported surface](01-oracle.md) — Open pin; narrowed static two-step CPU scope.
- [Workspace authority and hybrid independence](02-authority.md) — Accepted design; native activation conditional.
- [Native command boundary and reads](03-d1.md) — Conditional.
- [Admission and retry ownership](04-admission.md) — Accepted admission boundary; controller conditional.
- [Stop, observation and scheduling](05-lifecycle.md) — Accepted fences; scheduling conditional; backfill open.
- [Execution boundary and runtime](06-execution.md) — Accepted Rust Wasm constraint; composition needs evidence.
- [Artifact publication and product logs](07-objects.md) — Accepted contract; final primitive needs evidence.
- [Native archive and acknowledgement](08-recovery.md) — Conditional native canary.
- [Fenced cutover and reversal](09-cutover.md) — Accepted boundary; activation conditional.
- [Isolation, residency and retention](10-data.md) — Accepted separation; durations and location open.
- [Self-service bootstrap and cleanup](11-bootstrap.md) — Accepted design constraint; early-revoke shorthand superseded.
- [Portfolio integrations](12-portfolio.md) — Conditional.

Provider references: [Container scheduling](https://developers.cloudflare.com/containers/configuration/scheduling-policy/) · [R2 conditional operations](https://developers.cloudflare.com/r2/api/s3/conditional-operations/). Provider behavior, limits and account capabilities require hosted qualification; no Support ticket is part of this workflow.

<!-- OBS-v1 -->
## Worker observability acceptance

OBS-v1 is the portfolio development requirement. Retain stronger service-specific restrictions. Any prohibited signal needs a reviewed alternative with an owner, test receipt and review trigger. Existing proposed sink and release decisions keep their status. See [Pande OBS-v1](../observability.md#dec-obs-v1).

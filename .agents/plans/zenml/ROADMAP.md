# ZenML Cloudflare conversion roadmap

**Release path.** Add a Cloudflare orchestrator flavor and an R2 artifact/log configuration to stock ZenML OSS. Run the existing CPython entrypoint in an approved Cloudflare Container, coordinated by a Worker, Workflows and a run-scoped Durable Object. Keep MySQL as the stock server’s metadata authority. Use a separate Worker and D1 database to test a bounded native metadata path.

| Milestone | Deliverable | Graduation decision |
| --- | --- | --- |
| [PoC](milestone/00-poc.md) | Pinned comparison fixture, R2 compatibility probe, durable admission, and D1 transaction experiment | Publish the evidence and identify which seams need a fallback. The D1 experiment can start independently. |
| [Prototype](milestone/01-prototype.md) | Installable Cloudflare stack with static CPU execution, cache reuse, stop handling and dashboard visibility | Approve the bounded hosted stack path after lifecycle and data tests. |
| [MVP](milestone/02-mvp.md) | Isolated D1 metadata API with concrete SDK parity and failure tests | Approve expansion of the D1 slice only if identity, completion, authorization and hosted contention evidence passes. |
| [Production](milestone/03-production.md) | Qualified hybrid release plus a separately gated D1 import and recovery rehearsal | Promote the hybrid stack on its own evidence. Require fenced ownership and proven recovery before any opt-in native canary. |

**Supported initial slice.** CLI-submitted static CPU pipelines, pre-provisioned stack and artifacts, a bounded image catalog, stock dashboard with the hybrid path, and pinned D1 read and write parity for the representative workflow. Dynamic scheduling, server-side snapshot execution, arbitrary images, GPU/distributed execution, native browser dashboard parity, and ZenML Pro are deferred. [Feature allocations](FEATURES.md) · [Capability allocations](CAPABILITIES.md)

[Engineering plan](PLAN.md) · [Acceptance matrix](docs/source-spec.md) · [Related Pande work](docs/pande-crosswalk.md)

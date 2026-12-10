# Backward stage analysis: Pande

Standalone Phase 7 draft from `b6cde2a5db9d5eff97972690162e739273d99b16`. It works backward from the proposed Production obligations. It is not an approved roadmap or evidence of implementation; independent review is pending. Exclude this draft and its review from Phase 8 forward planning until reconciliation. [Stage obligations](stages.md) · [Dependencies and temporary work](dependencies.md) · [Worker contracts](../../worker-specs/README.md) · [Data and permissions](../../data-permissions/README.md) · [Runtime qualification](../../runtime/README.md).

The accepted source distinctions remain: 0.99.0 at `61569b1e08e71372c37effd94f7e1f17da4140c4` uses AC-101–136 and W-101–115; the read-only Pande 0.98.1 draft at `211c7bc00c637f5fc8daccf447d0296a51f219f9` uses W-001–020. Historical 0.96.4 is research only. [Source provenance and issue crosswalk](../../initial-seams/README.md#provenance-and-compatibility). Pin selection and decision owners remain open. Neither source transcript nor local probe proves hosted behavior.

Progress each capability through working, observed, refined, assured, secured, tuned and extended increments. Minimum scoped identity, workspace isolation, durable receipt and cleanup apply from the first slice; later performance or extension evidence cannot replace them. Every proposed stage and role has an accountable owner to be assigned before execution; operator, platform, application, security, data and downstream integration owners are currently unassigned, not assumed to be the same person.

## Stage composition

S = serving candidate, E = embedded or scoped probe, D = deferred. These are target compositions, not deployed status; embedded roles retain separate privileges and contracts.

| Role | PoC | Prototype | MVP | Production |
| --- | --- | --- | --- | --- |
| Edge/API | E local synthetic | S hybrid | S hybrid and isolated native | S hybrid; native canary conditional |
| External flavor and authenticated HTTPS intake | E admission probe | S hybrid | S hybrid | S hybrid |
| Native authority/D1 and outbox relay | E independent guard spike; authority D | D | S isolated candidate; relay E or separate | S only conditional native canary |
| Run DO admission/control/observation and Workflow | E synthetic admission | S hybrid, private routes | S hybrid and candidate native | S; tombstones outlive Workflow retention |
| Scheduler/occurrence ledger | D | D unless separately qualified | E candidate | S only after occurrence and backfill policy gates |
| CPython runner / qualified external executor | E pinned fixture | S supervised hybrid | S hybrid and native candidate | S qualified hybrid and optional native |
| Grant / publisher / product logs / cleanup | E independent hosted R2 probes | S separate privileges | S hybrid and scoped native candidate | S subject to retention, security and disposal gates |
| Hybrid FastAPI/MySQL and backup | E source oracles | S hybrid and backup exercise | S independent pilot | S with verified backup/failover |
| Native archive and recovery operator | D, design/probe only | D | E isolated archive/restore | S conditional native after loss and reverse gates |
| Queue/K2 and portfolio adapters | D | D | D or isolated optional probe | D until independently qualified and owned |

Each stage has independent operator-controlled state and resource scope, scoped roles, pinned images and bindings. [Stage execution and teardown](stages.md#common-self-service-stage-protocol) applies to every row, including deferred work before activation.

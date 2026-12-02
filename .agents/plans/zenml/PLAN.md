# ZenML engineering plan

[Roadmap](ROADMAP.md) · [Source specification](docs/source-spec.md) · [Recovery](docs/recovery.md)

## Target paths and authority

1. **Hybrid SDK path.** The SDK logs in through the edge Worker and calls stock ZenML REST to prepare a snapshot and reserve a run. The registered Cloudflare orchestrator submits the stable run identity to the Worker. The Worker persists DO intent before returning its dispatch receipt, then starts or finds the Workflow by deterministic ID. An approved Container runs the existing Python entrypoint. The runner reads and writes R2 directly through scoped S3 access and publishes metadata through ZenML REST. The dashboard reads the stock metadata API and authorized object endpoints.
2. **D1 pilot path.** Route an isolated workspace to the native metadata Worker as a unit. The authority selects the D1 binding before serving an operation. The worker implements the observed SDK contract for bootstrap, snapshots, run adoption, step publication and scoped reads. The same runner and dispatch path are exercised against it. A pilot-only admission command promising launch acceptance writes its outbox alongside its accepted metadata transaction; direct SDK placeholder creation and custom orchestrator admission retain separate acknowledgements.
3. **Failure paths.** Infrastructure observations flow from the runner to dispatch, authenticated and scoped to a live attempt. A lost event triggers bounded reconciliation. The metadata authority adjudicates product state. Recovery uses stable workspace, run, attempt and operation identities; arbitrary side effects in user code are outside the exactly-once claim. [Source submission and identity](docs/assessment.md#source-evidence) · [Acknowledgements](docs/recovery.md#acknowledgements)

## Implementation decisions

| Decision | Implementation |
| --- | --- |
| Keep the ZenML plugin surface | Ship an importable Python flavor that integrates via the public orchestrator and entrypoint contracts. Validate pinned config and bind release notes to an exact supported ZenML version. |
| Preserve Python execution | Run one supervised Python job per first-slice run. ZenML continues to own step cache, step retries and materialization. Workflows retries dispatch and reconciliation, with an explicit budget and attempt generation to avoid a second execution retry owner. |
| Select stable image provisioning | Use the currently recommended DO Container scheduling policy and a known digest catalog. Record beta exposure and keep a supported external executor available where hosted readiness fails. |
| Preserve R2 round trips | Qualify the stock S3 client before introducing an isolated adapter. Upload bytes before registering the artifact version. Use per-attempt staging keys for the pilot and check registry and active grants before cleanup. |
| Keep relational commands together | Implement operation-level D1 commands behind the API boundary. Keep run identity, step links, authorizations and receipts in one workspace database. Use conditional statements and verified batch rollback. A guard affecting zero rows requires guarded downstream effects or explicit failure. |
| Prefer reuse across Pande | Reuse Pande’s Rust Worker tooling and existing fixture or replay components if the 0.99.0 gates pass. If reuse is blocked, choose one implementation at the PoC review and record why. The D1 storage contract and test fixtures stay language-independent. |
| Scope reads explicitly | Use primary reads for lifecycle and cache decisions. Allow causal session reads for presentation after verifying consistency and workspace filtering. Freeze query shapes and profile indexes against expected traffic. |

## Dependencies and test strategy

- **PoC.** Re-record 0.99.0 source behavior before freezing the protocol. R2 bucket qualification, dispatch scaffolding and the D1 mutation spike can be prepared in parallel. The D1 mutation spike has no hybrid release dependency. [PoC](milestone/00-poc.md)
- **Prototype.** Package the flavor and validate the hosted image and artifact configuration. Exercise owner and foreign access, cache, product logs, missed runner outcomes, runner death and stop in staging. [Prototype](milestone/01-prototype.md)
- **MVP.** Start SDK bootstrap and adoption once the oracle and transaction spike are available. Add artifact registration and completion, then indexed reads. Run local conformance and hosted parity and fault tests with the two-step fixture. The synthetic load target is a proposed gate until workload owners supply an agreed envelope. [MVP](milestone/02-mvp.md)
- **Production.** Qualify the hybrid rollout independently. Run D1 import, restore and reversal on copies, compare external receipts, and require review and explicit scope selection before opening any native canary. [Production](milestone/03-production.md)

Freeze raw HTTP evidence and compare normalized dynamic fields only. Capture redirect, auth and payload variants separately. Record a manifest for each test report with release/digest, environment, fixture seed, failpoint, normalized request/response, row/object inspection and the case ID. Attach hosted timing histograms and queue age to the matching evidence. [Parity and failure cases](docs/source-spec.md)

## Rollout and decision gates

Release first behind a per-stack opt-in while the existing stock execution path provides rollback. Follow Workflow and image compatibility through the longest admitted run. Open D1 for isolated testing as a whole workspace. Stop expanding native scope if the command cannot be made atomic enough for the stock contract, the single database cannot meet measured throughput, the runner needs broad undocumented endpoint dependencies, or recovery cannot reconcile acknowledgements. The hybrid release remains viable after a D1 no-go.

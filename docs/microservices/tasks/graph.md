# Pande delivery task graph

[Index](README.md) · [Coverage](coverage.md) · [Retirement](retirement.md) · [Source DAGs](../stages/canonical/dependencies.md). All acceptance is prospective. One accountable role per task is shown; every role is unassigned until execution. Edges are direct; evidence must identify candidate, pin, environment and scope.

| ID | Direct prerequisites | Accountable role | Observable acceptance |
| --- | --- | --- | --- |
| P-BOOT | — | Stage operator | Fresh synthetic scopes, state, identities, inventory; allow/deny and cleanup readback. |
| P-ORACLE | P-BOOT | Compatibility owner | Separate pinned 0.98.1 and 0.99.0 two-step SDK/server/MySQL transcripts, IDs, bytes and terminal results. |
| P-ADMIT | P-ORACLE | Coordination owner | Synthetic scoped intake/DO yields one durable receipt after lost reply/restart; foreign scope and changed digest have no effects. |
| P-R2 | P-ORACLE | Storage owner | Hosted pinned S3, byte digest, grant and multipart/finalization evidence; proven scoped alternative or hold on failure. |
| P-D1 | P-BOOT | Native data owner | Independent hosted guard loss and constraint fault suppress dependent effects, full rollback and causal readback; no parity claim. |
| T-BOOT | — | Hybrid operator | Fresh hybrid state, credentials, image, bindings and rollback inventory. |
| T-STACK | T-BOOT, P-ORACLE, P-ADMIT | Hybrid API owner | Clean stock authority/flavor; HTTPS intake validates caller/workspace/reserved run before private DO binding. |
| T-RUN | T-STACK, P-R2 | Execution owner | Hosted static run with distinct DO receipt, Workflow, pinned CPU backend, readiness and observed exit. |
| T-STOP | T-RUN | Lifecycle owner | Durable hybrid control store/transport replay to DO receipt, separately scoped observation, missing callback and stop races; stale generations denied. |
| T-ART | T-RUN | Artifact owner | Attempt staging, independent create-only seal, registration before attachment, matching bytes and real reused cache lineage. |
| T-LOG | T-RUN, T-STOP | Logs owner | Authorized complete logs and killed-run incomplete prefix, redacted telemetry and foreign denial. |
| T-GATE | T-STOP, T-ART, T-LOG | Hybrid release owner | Two real pinned runs, cache and scoped CLI/dashboard reads with all hosted lifecycle/data evidence. |
| M-HBOOT | — | Hybrid operator | Independent hosted hybrid pilot state, identities and self-service bootstrap. |
| M-HLOAD | M-HBOOT, T-GATE | Hybrid performance owner | Approved hybrid workload: tail latency, cost, alarms, denials and process receipts. |
| M-NBOOT | — | Native operator | Disposable native workspace, distinct scopes, schema owner and rollback inventory. |
| M-NAUTH | M-NBOOT, P-D1, P-ORACLE, T-STACK | Native API owner | Isolated SDK discovery, auth, routes and whole-workspace selection, no stale fallback. |
| M-NAUTH-098 | M-NAUTH, T-GATE | Compatibility owner | 0.98.1 W-009 qualification includes W-008 hybrid evidence; no additional edge for 0.99.0. |
| M-NRUN | M-NAUTH | Native data owner | Guarded snapshot/run adoption, UUID, created flag, separate index, natural and same-key replay, digest conflict. |
| M-NREAD | M-NRUN | Native API owner | Scoped list/detail and empty steps, denied tenant and causal read. |
| M-NRELAY | M-NRUN, T-RUN | Coordination owner | Promised launch atomically records outbox and result; relay retries same identity until DO receipt with no lost obligation or duplicate start. |
| M-NWRITE | M-NRUN, M-NREAD, T-ART | Native data owner | Scoped artifact/step completion, verified bytes, guarded publication and pin-specific late-step ordering. |
| M-NLINEAGE | M-NWRITE | Lineage owner | After completion read outputs and cache lineage, preserving original artifact identity. |
| M-NLOAD | M-NRELAY, M-NLINEAGE, T-STOP, T-LOG | Native performance owner | Hosted parity, contention and faults against separately recorded 0.98.1 and 0.99.0 workload envelopes. |
| M-098-010 | M-NRUN, M-NAUTH-098 | Compatibility owner | 0.98.1 W-010 run identity only after W-009 pin-specific evidence. |
| M-098-011 | M-098-010, M-NREAD | Compatibility owner | 0.98.1 W-011 early scoped reads after W-010. |
| M-098-012 | M-098-010, M-098-011, T-ART, M-NWRITE | Compatibility owner | 0.98.1 W-012 completion after W-010/011/006. |
| M-098-013 | M-NLOAD, M-098-012, T-GATE, M-HLOAD | Compatibility owner | Record 0.98.1 W-013 hosted hybrid and native prerequisite evidence by pin and environment. |
| M-099-113 | M-NLOAD | Native performance owner | Record distinct 0.99.0 W-113 hosted native fault and contention evidence. |
| M-NARCH | M-NWRITE, M-NRELAY | Recovery owner | Disposable archive seal/head/apply and interrupted apply recovery; experimental receipts only. |
| R-HBOOT | — | Hybrid release operator | Fresh release environment, approvals, scoped self-service install and rollback inventory. |
| R-HRELEASE | R-HBOOT, T-GATE, M-HLOAD | Hybrid release owner | Independent clean install, rotation, alarms, MySQL backup/failover and mixed-version active-work rollback. |
| R-NBOOT | — | Native recovery operator | Fresh isolated canary/recovery, archive, receipt access and approved fence/reversal plan. |
| R-NSEAL | R-NBOOT, M-NARCH, M-NLOAD | Native recovery owner | Fenced migration of keys/receipts/outbox/attempts/tombstones; seal/head/apply before success or dispatch; hold ambiguity. |
| R-NLOSS | R-NSEAL | Recovery verifier | Active D1 loss drill with surviving archive/bytes and independent receipts: proposed zero acknowledged loss and 60-minute boundary. |
| R-NCONTROL | R-NSEAL, T-STOP | Lifecycle owner | Stop/revocation, epoch/credential fences and residual TTL; optional schedule enablement tests pending retry through disable/restart and skips new disabled ticks. |
| R-NGC | R-NSEAL, R-NCONTROL | Data retention owner | Retention, quotas, race-safe orphan/multipart cleanup and allowed/denied delete readback. |
| R-NCUT | R-NLOSS, R-NCONTROL, R-NGC | Canary owner | Disposable fenced import and verified reverse replay, identities, bytes, relations, receipts and work accounting; separate opt-in approval. |
| R-098-014 | M-098-012, M-098-013, R-NSEAL | Native recovery owner | 0.98.1 W-014 seal after W-012/013. |
| R-098-015 | R-098-014, R-NLOSS | Recovery verifier | 0.98.1 W-015 loss drill after W-014. |
| R-098-016 | T-STOP, R-098-014, R-NCONTROL | Lifecycle owner | 0.98.1 W-016 fencing after W-005/014. |
| R-098-017 | R-098-014, R-098-016, R-NGC | Data retention owner | 0.98.1 W-017 retention after W-014/016. |
| R-098-PIN | R-098-015, R-098-016, R-098-017, R-NCUT | Canary owner | 0.98.1 W-018 cutover only after W-015/016/017 and pin-specific evidence. |
| R-099-115 | M-099-113, R-NCUT | Canary owner | 0.99.0 W-115 cutover only after W-113 evidence. |
| R-098-019 | M-098-013, R-EXT-EXEC | Execution owner | Optional 0.98.1 W-019 executor study after W-013. |
| R-098-020 | M-098-013, R-EXT-API | API owner | Optional 0.98.1 W-020 API study after W-013. |
| RET-ORACLE | P-ORACLE | Compatibility owner | Reconcile and delete disposable oracle instances; verify deletion while retaining pinned harness and evidence. |
| RET-HARNESS | T-GATE | Coordination owner | Retire synthetic launch bindings and fault hooks after hosted replacement, reconcile and verify absence. |
| RET-PROBES | P-R2, P-D1, T-ART, M-NAUTH | Storage owner | After scoped replacements, reconcile and independently verify probe resources and grants removed. |
| RET-RECEIPT | R-NSEAL | Native recovery owner | Retire experimental receipt path only after fenced migration and ledger verification; retain unresolved recovery access. |
| RET-HROUTES | R-HRELEASE | Hybrid release owner | Retire hybrid old routes/images after active-work and rollback obligations end; independently verify removal. |
| RET-NROUTES-098 | R-NCUT, R-098-PIN | Native recovery owner | After 0.98.1 pin approval and reversal gate, reconcile active work, retain recovery-only access until safe, then independently verify old native writer-route removal. |
| RET-NROUTES-099 | R-NCUT, R-099-115 | Native recovery owner | After 0.99.0 pin approval and reversal gate, reconcile active work, retain recovery-only access until safe, then independently verify old native writer-route removal. |
| RET-EXEC | T-RUN | Execution owner | After equivalent qualified executor replacement and drained observed exit, revoke old grants and independently verify old executor absence. |
| RET-ADAPTER | P-R2 | Artifact owner | After equivalent qualified S3/log adapter replacement, reconcile owed work and independently verify retired adapter and grants absent. |
| RET-CLONES | M-NARCH | Recovery owner | After recovery evidence and holds permit, reconcile receipts and independently verify disposable restore clone deletion. |
| RET-QUEUE | P-ADMIT | Coordination owner | If optional Queue/K2 is activated, after qualified replacement and no owed events, fence, drain and independently verify resource/binding removal. |
| RET-PORTFOLIO | R-PORTFOLIO | Integration owner | If adapter is activated, after equivalent independently receipted replacement, drain/redrive backlog and verify grants and old adapter removed. |
| R-PORTFOLIO | M-HLOAD | Integration owner | With independently qualified R2 Access, compute and Tenjin contracts: scoped run-to-model registration, independent receipts and retries; Catalog ingest/replay gates discovery. |
| R-EXT-EXEC | M-NLOAD | Execution owner | Optional expanded executor feasibility and scoped decision, no bounded-release gate. |
| R-EXT-API | M-NLOAD | API owner | Optional broader API/UI/integration feasibility and scoped decision, no bounded-release gate. |

## Per-task execution and cleanup

For each row the accountable role records a task-specific inventory before starting: stage state/backend, target resources and scopes, owner, pinned revisions/images, fixture IDs, credentials, budget and explicit allowed/denied checks. During that task it records its listed acceptance evidence plus relevant live attempts, original keys, intent/receipt, grants, objects, scratch, logs and fault injections; no broader stage claim follows a narrower result. Afterward it fences new submissions and timers, queries/replays ambiguous scoped identities, reconciles intent, receipt and attempt and observes exit. Hold unresolved work and recovery credentials; only after terminal reconciliation revoke/expire scoped grants, apply holds, remove that task’s proven disposable fixtures and independently read back each supported deletion. Record residual TTL and unobservable provider disposal. Preserve the pinned harness, inputs and redacted evidence. This is a required pre/during/post checklist for every task, with the actual resource names and receipts supplied at execution. [Retirement conditions](retirement.md) govern shared temporary resources.

For a 0.98.1 native cutover, `R-098-PIN` is the mandatory pin-specific approval gate; its prerequisites enforce W-010 through W-018 in source order. Generic tasks are reusable implementation evidence, not claims that pin-specific work has passed. The 0.99.0 W-115 claim requires `R-099-115`, whose prerequisites include `M-099-113`. These conditional evidence gates do not gate independent hybrid release.

<!-- OBS-v1 -->
## Worker observability acceptance

For each applicable task, add the matching role check after working behavior and before refinement. Include independent evidence of success, fault, recovery, signal safety and cleanup. A failed observation holds the affected path. See [Pande OBS-v1](../observability.md#task-observe).

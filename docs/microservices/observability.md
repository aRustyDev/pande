# Pande · Worker observability

[Roadmap](roadmap/milestones.md) · [Work and dependencies](tasks/graph.md) · [Signals and flows](data-permissions/flows.md) · [Operating boundaries](data-permissions/permissions.md) · [Decisions](decisions/README.md) · [Worker scope](worker-specs/README.md)

<a id="dec-obs-v1"></a>
## Decision and scope

Use the existing coverage matrix for hybrid and native eligibility. Separate operational signals from user-facing logs and experiment data. Correlate workspace-scoped run and attempt references across Worker, Workflow and runner. Keep T-GATE and M-HBOOT → M-HLOAD before R-PORTFOLIO. Independently qualify R2, compute and Tenjin.

OBS-v1 governs development acceptance. Existing authorization, audit, telemetry custody, rollback and release decisions still apply. Each matrix cell is a task for the owner of the linked work. Assign any open owner before dispatch. It inherits the operation test below, its source task dependencies, the stage checks and the cleanup rules. No cell records a completed test.

<a id="task-observe"></a>
## Worker and stage tasks

Read across a row for the dependent work. After the named operation works, run its check before refinement and attach the result to the stage exit. The linked work identifies the scope to exercise, including when the source task also owns the exit. The observation precedes sign-off and never waits on that sign-off.

**L** local Worker eligible for a local proof. **H** hosted Worker proof required. **E** embedded in the serving host, with a distinct operation and host evidence. **F** synthetic or oracle fixture only. **X** external companion with boundary evidence. **D** deferred, verify absence of the capability and grants. **C** conditional, verify disabled state or apply the full active checks. Use the source task to decide activation. Earlier hosted use always requires hosted proof, including fixtures deployed as Workers. An external or fixture designation never excuses an active serving Worker.

| Role | PoC | Prototype | MVP | Production |
| --- | --- | --- | --- | --- |
| [Edge and API](observability.md#sig-edge) | <a id="obs-edge-poc"></a>E · [P-ADMIT](tasks/graph.md) | <a id="obs-edge-prototype"></a>H · [T-STACK](tasks/graph.md) | <a id="obs-edge-mvp"></a>H · [M-HLOAD](tasks/graph.md) | <a id="obs-edge-production"></a>H · [R-HRELEASE](tasks/graph.md) |
| [HTTPS hybrid intake](observability.md#sig-intake) | <a id="obs-intake-poc"></a>E · [P-ADMIT](tasks/graph.md) | <a id="obs-intake-prototype"></a>H · [T-STACK](tasks/graph.md) | <a id="obs-intake-mvp"></a>H · [T-GATE](tasks/graph.md) | <a id="obs-intake-production"></a>H · [R-HRELEASE](tasks/graph.md) |
| [Stock FastAPI and MySQL](observability.md#sig-stock) | <a id="obs-stock-poc"></a>X · [P-ORACLE](tasks/graph.md) | <a id="obs-stock-prototype"></a>X · [T-STACK](tasks/graph.md) | <a id="obs-stock-mvp"></a>X · [M-HLOAD](tasks/graph.md) | <a id="obs-stock-production"></a>X · [R-HRELEASE](tasks/graph.md) |
| [External Python flavor](observability.md#sig-flavor) | <a id="obs-flavor-poc"></a>X · [P-ADMIT](tasks/graph.md) | <a id="obs-flavor-prototype"></a>X · [T-STACK](tasks/graph.md) | <a id="obs-flavor-mvp"></a>X · [M-HLOAD](tasks/graph.md) | <a id="obs-flavor-production"></a>X · [R-HRELEASE](tasks/graph.md) |
| [Native authority](observability.md#sig-native) | <a id="obs-native-poc"></a>D · [P-D1](tasks/graph.md) | <a id="obs-native-prototype"></a>D · [M-NAUTH](tasks/graph.md) | <a id="obs-native-mvp"></a>H · [M-NAUTH](tasks/graph.md) | <a id="obs-native-production"></a>C · [R-NCUT](tasks/graph.md) |
| [Native outbox relay](observability.md#sig-relay) | <a id="obs-relay-poc"></a>D · [M-NRELAY](tasks/graph.md) | <a id="obs-relay-prototype"></a>D · [M-NRELAY](tasks/graph.md) | <a id="obs-relay-mvp"></a>E · [M-NRELAY](tasks/graph.md) | <a id="obs-relay-production"></a>C · [R-NSEAL](tasks/graph.md) |
| [Run DO in admission host](observability.md#sig-run) | <a id="obs-run-poc"></a>E · [P-ADMIT](tasks/graph.md) | <a id="obs-run-prototype"></a>H · [T-RUN](tasks/graph.md) | <a id="obs-run-mvp"></a>H · [T-GATE](tasks/graph.md) | <a id="obs-run-production"></a>H · [R-HRELEASE](tasks/graph.md) |
| [Control adapter and DO](observability.md#sig-control) | <a id="obs-control-poc"></a>D · [P-ADMIT](tasks/graph.md) | <a id="obs-control-prototype"></a>E · [T-STOP](tasks/graph.md) | <a id="obs-control-mvp"></a>E · [M-HLOAD](tasks/graph.md) | <a id="obs-control-production"></a>E · [R-HRELEASE](tasks/graph.md) |
| [Observation adapter and DO](observability.md#sig-observer) | <a id="obs-observer-poc"></a>E · [P-ADMIT](tasks/graph.md) | <a id="obs-observer-prototype"></a>E · [T-STOP](tasks/graph.md) | <a id="obs-observer-mvp"></a>E · [M-HLOAD](tasks/graph.md) | <a id="obs-observer-production"></a>E · [R-HRELEASE](tasks/graph.md) |
| [Workflow controller](observability.md#sig-workflow) | <a id="obs-workflow-poc"></a>D · [T-RUN](tasks/graph.md) | <a id="obs-workflow-prototype"></a>H · [T-RUN](tasks/graph.md) | <a id="obs-workflow-mvp"></a>H · [M-HLOAD](tasks/graph.md) | <a id="obs-workflow-production"></a>H · [R-HRELEASE](tasks/graph.md) |
| [CPU runner and executor](observability.md#sig-runner) | <a id="obs-runner-poc"></a>X · [P-ORACLE](tasks/graph.md) | <a id="obs-runner-prototype"></a>X · [T-RUN](tasks/graph.md) | <a id="obs-runner-mvp"></a>X · [M-HLOAD](tasks/graph.md) | <a id="obs-runner-production"></a>X · [R-HRELEASE](tasks/graph.md) |
| [Scheduler and occurrence ledger](observability.md#sig-scheduler) | <a id="obs-scheduler-poc"></a>D · [R-NCONTROL](tasks/graph.md) | <a id="obs-scheduler-prototype"></a>D · [R-NCONTROL](tasks/graph.md) | <a id="obs-scheduler-mvp"></a>D · [R-NCONTROL](tasks/graph.md) | <a id="obs-scheduler-production"></a>C · [R-NCONTROL](tasks/graph.md) |
| [Object grant in scoped adapter](observability.md#sig-grant) | <a id="obs-grant-poc"></a>E · [P-R2](tasks/graph.md) | <a id="obs-grant-prototype"></a>E · [T-ART](tasks/graph.md) | <a id="obs-grant-mvp"></a>E · [M-HLOAD](tasks/graph.md) | <a id="obs-grant-production"></a>E · [R-HRELEASE](tasks/graph.md) |
| [Artifact publisher](observability.md#sig-publisher) | <a id="obs-publisher-poc"></a>D · [P-R2](tasks/graph.md) | <a id="obs-publisher-prototype"></a>H · [T-ART](tasks/graph.md) | <a id="obs-publisher-mvp"></a>H · [M-HLOAD](tasks/graph.md) | <a id="obs-publisher-production"></a>H · [R-HRELEASE](tasks/graph.md) |
| [Product log writer and reader](observability.md#sig-logs) | <a id="obs-logs-poc"></a>E · [P-ORACLE](tasks/graph.md) | <a id="obs-logs-prototype"></a>E · [T-LOG](tasks/graph.md) | <a id="obs-logs-mvp"></a>E · [M-HLOAD](tasks/graph.md) | <a id="obs-logs-production"></a>E · [R-HRELEASE](tasks/graph.md) |
| [Cleanup in scoped host](observability.md#sig-cleanup) | <a id="obs-cleanup-poc"></a>E · [P-R2](tasks/graph.md) | <a id="obs-cleanup-prototype"></a>E · [T-ART](tasks/graph.md) | <a id="obs-cleanup-mvp"></a>E · [M-HLOAD](tasks/graph.md) | <a id="obs-cleanup-production"></a>E · [R-HRELEASE](tasks/graph.md) |
| [Hybrid backup operator](observability.md#sig-backup) | <a id="obs-backup-poc"></a>D · [T-BOOT](tasks/graph.md) | <a id="obs-backup-prototype"></a>F · [T-BOOT](tasks/graph.md) | <a id="obs-backup-mvp"></a>X · [M-HBOOT](tasks/graph.md) | <a id="obs-backup-production"></a>X · [R-HRELEASE](tasks/graph.md) |
| [Native archive and recovery operator](observability.md#sig-archive) | <a id="obs-archive-poc"></a>D · [M-NARCH](tasks/graph.md) | <a id="obs-archive-prototype"></a>D · [M-NARCH](tasks/graph.md) | <a id="obs-archive-mvp"></a>F · [M-NARCH](tasks/graph.md) | <a id="obs-archive-production"></a>C · [R-NLOSS](tasks/graph.md) |
| [Optional Queue or K2 wakeup](observability.md#sig-wakeup) | <a id="obs-wakeup-poc"></a>D · [M-NRELAY](tasks/graph.md) | <a id="obs-wakeup-prototype"></a>D · [M-NRELAY](tasks/graph.md) | <a id="obs-wakeup-mvp"></a>D · [M-NRELAY](tasks/graph.md) | <a id="obs-wakeup-production"></a>C · [M-NRELAY](tasks/graph.md) |
| [Portfolio adapters](observability.md#sig-portfolio) | <a id="obs-portfolio-poc"></a>D · [R-PORTFOLIO](tasks/graph.md) | <a id="obs-portfolio-prototype"></a>D · [R-PORTFOLIO](tasks/graph.md) | <a id="obs-portfolio-mvp"></a>D · [R-PORTFOLIO](tasks/graph.md) | <a id="obs-portfolio-production"></a>C · [R-PORTFOLIO](tasks/graph.md) |

## Operation checks

For each active role, trace the normal path below to its owner-confirmed outcome. Inject the listed fault, remove it and repeat. Compare counters and timings for all three runs and explain every missing hop. For a disabled capability, use its source task to verify the activation prerequisite remains unmet, the route or trigger is closed and an attempted operation has no effect. For a fixture, record only the simulated scope.

| Role | Trace boundary | Fault and recovery check | Additional measurements |
| --- | --- | --- | --- |
| <a id="sig-edge"></a>Edge and API | admission → reserved run | Replay a timed-out submission and recover one run | duplicate requests, reservation time |
| <a id="sig-intake"></a>HTTPS hybrid intake | authenticated intake → launch | Deny a foreign caller and accept the reserved workspace | invalid launches, admission delay |
| <a id="sig-stock"></a>Stock FastAPI and MySQL | server invocation → commit | Restart between commit and response then compare both pinned profiles | replays, DB latency |
| <a id="sig-flavor"></a>External Python flavor | client submit → reserved run | Retry a lost response and check the original run | client timeouts, repeats |
| <a id="sig-native"></a>Native authority | native intent → D1 transaction | Roll back a failed admission and verify no pending wake | aborts, uncommitted intents |
| <a id="sig-relay"></a>Native outbox relay | intent → wakeup | Drop a notification and replay the same intent | oldest intent, recovery time |
| <a id="sig-run"></a>Run DO in admission host | admission → fenced attempt | Repeat a claim and check one execution authority | duplicate claims, wait time |
| <a id="sig-control"></a>Control adapter and DO | stop request → cancellation | Delay stop and verify no restart by an obsolete attempt | stop latency, stale callbacks |
| <a id="sig-observer"></a>Observation adapter and DO | runner callback → observed state | Deliver out of order and verify terminal state remains stable | late callbacks, heartbeat age |
| <a id="sig-workflow"></a>Workflow controller | dispatch → step → completion | Restart a step after launch and reconcile one execution | step retries, launch lag |
| <a id="sig-runner"></a>CPU runner and executor | lease → process → exit | Kill a runner, fence the old lease and observe cleanup | start time, heartbeat delay |
| <a id="sig-scheduler"></a>Scheduler and occurrence ledger | schedule → occurrence claim | Replay one occurrence and verify one intent | overdue scans, duplicates |
| <a id="sig-grant"></a>Object grant in scoped adapter | grant → scoped object access | Expire a multipart grant, deny foreign scope and renew safely | refresh errors, stalls |
| <a id="sig-publisher"></a>Artifact publisher | artifact check → publication | Break the digest check, then publish the corrected reference | invalid digests, publish lag |
| <a id="sig-logs"></a>Product log writer and reader | ordered chunks → final marker | Terminate a writer and expose only the committed prefix | missing markers, sequence gaps |
| <a id="sig-cleanup"></a>Cleanup in scoped host | expiry scan → fenced deletion | Add a late hold, confirm preservation then release it | orphan age, cleanup retries |
| <a id="sig-backup"></a>Hybrid backup operator | backup → isolated restore | Interrupt restore and verify the fresh target against the original generation | restore time, backup age |
| <a id="sig-archive"></a>Native archive and recovery operator | archive → restore fence | Deny a stale restore and observe authorized reopening | checkpoint lag, rejected resumes |
| <a id="sig-wakeup"></a>Optional Queue or K2 wakeup | durable intent → consumer | Duplicate a notification and verify one claim | wake delay, redelivery count |
| <a id="sig-portfolio"></a>Portfolio adapters | qualified run → external reference | Withdraw one external grant and verify isolation and catch-up | contract mismatches, sync lag |

<a id="gate-observed"></a>
## OBS-v1 · Evidence before refinement

Apply **Working → Observed → Refined → Assured → Secured → Fine-tuned → Extended** to each feature increment, starting with the first functional Worker. Preserve minimum authorization and safe effects from the start. The operation owner can hand off partial work. Hold only the affected slice before refinement until an independent reviewer accepts its evidence. Continue unrelated work, containment, cleanup and repairs. A plan, configuration, CI pass or sampled trace alone earns no runtime credit.

### Acceptance by stage

| Stage | Required work and evidence, cumulative |
| --- | --- |
| PoC | Run a synthetic success, controlled failure and recovery through the real entrypoint or designated fixture. Inspect structured logs, the invocation trace and the role-specific counters or timings. Check redaction on both automatic and application capture. Record the local baseline, query procedure, runtime limits and gaps. |
| Prototype | Reproduce the operation across active boundaries, including retry, denial and duplicate handling where applicable. Verify the expected joins, durable effects and recovery. Require an isolated Cloudflare witness for every serving Worker, including hosts of embedded roles, before exit. Record queries, version, configuration, resource baseline, sampling, cost and missing spans. |
| MVP | Run the approved workload. Verify scoped dashboards, thresholds and alert delivery to the responsible operator, then recovery and clearing. Exercise telemetry loss and readiness pause with heartbeat still visible, restore the dependency and verify admission resumes. Approve retention, access, sampling and spend limits. |
| Production | Agree SLO population, numerator, denominator, window, missing-data treatment and error budget with the owner. Rehearse an incident, sink outage, canary stop and compatible rollback. Verify continuous collection, release comparisons, detection of missing signals, cost controls, retention and disposal. |

**First hosted use takes precedence.** Before the first deployed exercise, configure [Workers Logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/) and [Traces](https://developers.cloudflare.com/workers/observability/traces/) explicitly in the effective environment. During that exercise read both back and query [Workers Metrics](https://developers.cloudflare.com/workers/observability/metrics-and-analytics/) for the same script, version where available, environment and UTC interval. If a stage originally used local fixtures only, add a small authorized synthetic deployment after local correctness and before Prototype exit. Reuse the earliest safe bootstrap prerequisites without pulling forward pilot admission, live integrations or load tests. Missing authority or isolation leaves the hosted gate open.

### What to inspect

- **Logs.** Use allowlisted operation, role, environment, release, bounded outcome and reason, duration and a protected opaque correlation reference. Filter first by release and time, then by operation and outcome. Inspect a success and denial or fault and compare to the owning receipt. Scan automatic invocation records, exception fields, spans and exports with synthetic sentinels. Exclude credentials, raw identities, bearer material, URLs, query strings, bodies, private data and unfiltered errors. Disable unsafe capture before exercising the path.
- **Traces.** Start at ingress or the trigger. Inspect the binding, Durable Object, storage or provider call and terminal outcome. Record enqueue, receive, claim, durable commit, retry and acknowledgment separately where used. Link Queue and Workflow attempts by safe operation reference and attempt number across split traces. Verify both ends of shared paths against their own builds. Preserve ordering and duplicate suppression with independent receipts.
- **Metrics.** Report invocation and logical completion counts separately, errors by class, latency distribution in ms, CPU and memory scope, retries, dependency failures, heartbeat freshness, readiness reason and backlog age in seconds when relevant. Group by bounded role, operation and result, never raw IDs. Compare an idle baseline, injected fault and recovery. Missing data is unknown. Exact counts and product audit require durable records independent of sampled telemetry.
- **Local and Wasm.** Use [Local Explorer](https://developers.cloudflare.com/workers/local-development/local-explorer/) where supported, or capture equivalent local spans, structured events and test counters. Mark local CPU and memory proxies explicitly. For Rust/Wasm isolate module load, initialization, invocation, trap, host call and dependency time. Compare cold and warm requests. Record linear memory separately from whole-isolate evidence and state unavailable measurements. Keep existing runtime qualification gates.

### Access, exceptions and cleanup

1. **Before** the test, identify the candidate, scope, task, owner and independent reviewer. Inventory all bindings, telemetry readers, destinations, retention, sampling, cost ceiling, restoration steps and temporary resources. Prefer pinned OpenTofu/Terraform with scoped self-service CLI or dashboard steps. Use an environment-scoped reader distinct from the deployment identity. Demonstrate permitted lookup and denial outside scope. No dependency on Cloudflare Support or tickets.
2. **During** the test, use full trace sampling only for bounded, approved synthetic traffic where safe. Preserve stricter project restrictions and separately approved production rates. Stop on disclosure, scope drift, exceeded limits or uncertain effects. Quarantine and reconcile outstanding work before retrying. Keep the service safe when the sink is unavailable.
3. **After** the test, restore sampling and permissions, drain or fence remaining work, retire temporary resources, verify deletion or record approved retention with a custodian and deadline. Preserve only redacted evidence and reproducible query instructions. Recheck the baseline and revoked access.
4. **Restricted signals** require a security rationale, owner, independently approved substitute, positive and negative tests, linked result and review trigger. Use caller spans, safe counters or an independent probe when capture is prohibited. Never turn on a forbidden signal to satisfy this gate. Unavailable signals without approved substitutes remain open.
5. **Handoff** the tested commit, config identity, actual environment, window, role, operation, three signal verdicts, success, failure, recovery, correlation and redaction results, stage checks, gaps, cleanup and evidence links. Recheck changed code, bindings, runtime, instrumentation and affected callers or consumers. Carry forward unaffected evidence only with a linked review of impact and matching scope. No previous pass automatically qualifies another consumer or environment.

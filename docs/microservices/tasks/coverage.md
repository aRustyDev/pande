# Worker and companion coverage

[Index](README.md) · [Task graph](graph.md) · [Retirement](retirement.md). S = proposed serving role, E = embedded role or scoped probe as stated, D = deferred. Every cell is an acceptance attestation to perform, not a claim of deployment. An embedded check verifies named host, private binding, scope and linked task evidence. A deferred check verifies no activation route, binding or grant exists and records its opening gate. Roles remain separate privilege boundaries even when co-hosted.

| Role | PoC | Prototype | MVP | Production |
| --- | --- | --- | --- | --- |
| Edge/API | E local fixture P-ORACLE/P-ADMIT | S T-STACK/T-GATE | S hybrid M-HLOAD; isolated native M-NAUTH | S hybrid R-HRELEASE; native conditional R-NCUT |
| HTTPS hybrid intake | E synthetic P-ADMIT | S T-STACK validates external caller and reserved run | S T-GATE/M-HLOAD | S R-HRELEASE |
| Stock FastAPI/MySQL | S local oracle P-ORACLE | S T-STACK | S independent hybrid M-HLOAD | S R-HRELEASE |
| External Python flavor | E local P-ADMIT | S T-STACK | S T-GATE/M-HLOAD | S R-HRELEASE |
| Native authority Worker | D P-D1 is probe only; open M-NAUTH | D; open M-NAUTH | S isolated M-NAUTH/M-NRUN/M-NWRITE | S conditional R-NSEAL/R-NCUT |
| Native outbox relay | D; open M-NRELAY | D; open M-NRELAY | E native host or separate scoped relay M-NRELAY | E or S conditional R-NSEAL/R-NCUT |
| Run DO admission | E synthetic P-ADMIT | S T-RUN/T-GATE | S hybrid T-GATE/M-HLOAD; native M-NRELAY | S R-HRELEASE; conditional R-NCUT |
| Control adapter and DO control | D handshake only; open T-STOP | E hybrid authority adapter and private DO route T-STOP | E hybrid T-STOP; native M-NLOAD | E hybrid R-HRELEASE; native R-NCONTROL |
| Observation adapter and DO observation | E synthetic P-ADMIT | E Workflow/controller host with scoped route T-STOP | E hybrid T-STOP/M-HLOAD; scoped native M-NLOAD | E hybrid R-HRELEASE; native R-NCONTROL |
| Workflow controller | D hosted; open T-RUN | S T-RUN/T-STOP | S hybrid M-HLOAD and native M-NRELAY | S hybrid R-HRELEASE; native R-NCUT |
| CPU runner/executor | E local pinned fixture P-ORACLE | S supervised T-RUN | S hybrid M-HLOAD; native M-NLOAD | S hybrid R-HRELEASE; conditional native R-NCUT |
| Scheduler and occurrence ledger | D; open R-NCONTROL | D; open R-NCONTROL | D by default; isolated experiment may precede R-NCONTROL | D until R-NCONTROL occurrence cases pass; then E/S with named host and ledger |
| Object grant | E independent R2 probe P-R2 | E scoped grant role T-ART | E hybrid T-ART; native M-NWRITE | E hybrid R-HRELEASE; native R-NGC |
| Publisher | D service, P-R2 probe only; open T-ART | S T-ART distinct publisher privilege | S hybrid T-ART; native M-NWRITE | S hybrid R-HRELEASE; native R-NGC |
| Product log writer/reader | E oracle/probe P-ORACLE/P-R2 | E scoped runner/log host T-LOG | E hybrid T-LOG; native M-NLOAD | E hybrid R-HRELEASE; native R-NGC |
| Cleanup | E isolated probe P-R2/P-D1 | E distinct cleanup privilege T-ART/T-LOG | E hybrid M-HLOAD and native M-NARCH | E hybrid R-HRELEASE; native R-NGC |
| Hybrid backup operator | D design only; open T-BOOT | E setup T-BOOT | E hybrid M-HBOOT/M-HLOAD | S verified R-HRELEASE |
| Native archive and recovery operator | D design/probe; open M-NARCH | D; open M-NARCH | E disposable M-NARCH | S conditional R-NSEAL/R-NLOSS/R-NCUT |
| Queue/K2 wake-up | D; open qualified durable intent and delivery gate | D; same gate | D by default; isolated experiment only | D until scope/receipt/replay qualification; never admission authority |
| Portfolio adapters | D; open R-PORTFOLIO | D; open R-PORTFOLIO | D or isolated external contract experiment | D until independent gates and R-PORTFOLIO pass; Catalog replay separately required |

For all E rows the task receipt must identify host, stage, binding, authorization and relevant scope; no unverified embedding is asserted. For all D rows the owning stage operator verifies absent routes/bindings/grants before opening the named gate.

<!-- OBS-v1 -->
## Worker observability acceptance

Use the existing coverage matrix for hybrid and native eligibility. Separate operational signals from user-facing logs and experiment data. Correlate workspace-scoped run and attempt references across Worker, Workflow and runner. Keep T-GATE and M-HBOOT → M-HLOAD before R-PORTFOLIO. Independently qualify R2, compute and Tenjin. See [Pande OBS-v1](../observability.md#task-observe).

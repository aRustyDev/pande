# Architecture and flows

[Index](README.md) · [Operations](operations.md) · [Platform dispositions](platform.md). Diagrams show proposed ownership, not deployed resources. External runner remains a qualified alternative to Containers.

## Workspace deployment boundary

```mermaid
flowchart LR
  U[SDK and dashboard] -->|scoped HTTPS| E[Edge Rust Worker]
  E -->|hybrid workspace| H[Stock FastAPI]
  H --> M[(MySQL authority)]
  U -->|installed flavor after reservation| F[Python orchestrator flavor]
  F -->|authenticated HTTPS| I[Admission intake Worker]
  I -->|validated private binding| C[Run DO]
  E -->|native workspace| N[Native Rust Worker]
  N --> D[(D1 authority and outbox)]
  D -->|internal obligation| L[Native outbox relay]
  L -->|private scoped binding| C
  C --> W[Workflow reconciliation]
  W --> P[Supervised CPython runner]
  P -->|attempt grant| T[(R2 attempt staging)]
  T -->|verify digest and size| B[Privileged publisher]
  B -->|create-only seal| R[(R2 canonical bytes)]
  B -->|version registration| H
  B -->|version registration| N
```

The external flavor reaches an authenticated HTTPS intake, which validates caller, workspace and reserved run before invoking the private DO binding. The native relay is an internal caller of the private binding, not a public HTTPS flavor or a shared transactional outbox. Only the selected workspace authority accepts writes. Publisher uses only its selected metadata endpoint. Native outage fails closed; stale MySQL is not a fallback. Runner staging credentials never grant canonical publication, archive or deployment privileges. Control-plane messages contain identities and small events rather than artifacts.

## Reservation to artifact

```mermaid
sequenceDiagram
  participant S as SDK
  participant A as Selected authority
  participant F as Hybrid Python flavor
  participant I as HTTPS intake Worker
  participant L as Native outbox relay
  participant C as Run DO
  participant W as Workflow
  participant P as Python runner
  participant T as R2 staging
  participant B as Publisher
  participant R as R2 canonical
  S->>A: snapshot and reserve scoped run
  A-->>S: run and created flag
  alt Hybrid
    S->>F: invoke installed flavor after reservation
    F->>I: authenticated HTTPS admission request
    I->>A: validate workspace and reserved run
    I->>C: private binding with scoped identity and digest
    C-->>I: durable receipt and attempt identity
    I-->>F: admission receipt
  else Native launch promise
    A->>L: relay atomic outbox obligation
    L->>C: private binding with scoped identity and digest
    C-->>L: durable receipt and attempt identity
  end
  C->>W: deterministic workflow ID
  W->>P: start or reconcile pinned attempt
  P->>T: upload attempt-scoped staging bytes
  P->>B: request publication for active attempt
  B->>T: verify size and digest
  B->>R: create-only immutable canonical seal
  B->>A: register artifact versions
  P->>A: complete step with output IDs
  W->>A: reconcile terminal state
  S->>A: read run and lineage
```

Each boundary needs interruption and replay tests. Registration precedes successful step output links and run advancement, and the publisher seal precedes registration. Actual wire behavior must be qualified against the selected oracle, including preserved cache IDs and permitted active late-step writes. Stale attempts are fenced. Receipt, Workflow creation, process start and terminal state are distinct promises; callbacks are observations, not proof of process exit.

## Native recovery and cutover

```mermaid
flowchart LR
  S[Source authority] -->|freeze writers timers tokens and drain| X[Export and verify]
  X --> J[Independent replay-complete seal]
  J -->|conditional head then apply| D[D1 apply]
  R[(Surviving artifact bytes)] --> V[Verify receipts and relationships]
  D --> V
  V -->|fenced epoch switch| N[Native workspace]
  N -->|new receipts| B{Reverse replay validated?}
  B -->|yes| H[Restore hybrid authority]
  B -->|no| Q[Hold workspace]
```

Recovery claims apply only to the qualified failure model where the independent archive and required bytes survive. Hybrid backup and rollback are separately qualified. A sealed journal entry whose D1 apply fails must reconcile before affected reads and writes reopen; a native production receipt requires both applied state and recoverable record.

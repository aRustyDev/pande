# System flows and state

[Index](README.md) · [Contracts](contracts.md) · [Seam deployment diagram](../initial-seams/architecture.md). These diagrams describe proposed contracts; all platform qualification and independent review remain open.

## Authentication, reservation and admission

```mermaid
flowchart TD
  S[SDK request] --> E[Edge authenticates and selects workspace]
  E --> H{Authority mode}
  H -->|hybrid| M[Stock FastAPI and MySQL reserve]
  H -->|native| D[Native D1 guarded reserve and optional outbox]
  M --> F[Installed Python flavor]
  F -->|authenticated HTTPS| I[Intake validates caller workspace and reserved run]
  I -->|private binding| C[Run DO durable receipt]
  D -->|internal outbox relay| C
  C --> W[Workflow reconciles deterministic attempt]
  W --> P[Supervised Python runner]
```

## Lost reply and ambiguous start

```mermaid
sequenceDiagram
  participant X as Intake or native relay
  participant D as Run DO
  participant W as Workflow
  participant P as Runner
  X->>D: scoped command key and digest
  D->>D: commit receipt and generation
  D--xX: response lost
  X->>D: replay same key and digest
  D-->>X: original receipt
  D->>W: create deterministic ID
  W->>P: start attempt
  P--xW: start response lost
  W->>P: inspect same attempt identity
  P-->>W: readiness or observed exit
  W->>D: reconcile observation
```

An unknown start outcome is not permission to repeat non-idempotent external effects. Quarantine until reconciled. Mismatched digests conflict and stale generations cannot advance state.

## Stop, revocation and scheduling

```mermaid
flowchart TD
  A[Authorized stop or revoke] --> H[Selected authority validates caller and run]
  H --> B[Control adapter retries durable obligation]
  B --> F[DO control route fences admission and publication]
  F --> S[Signal runner gracefully then force if needed]
  S --> O{Authorized observation and verified process exit?}
  O -->|no| R[Reconcile or quarantine]
  O -->|yes| T[Record eligible terminal outcome]
  D[Schedule tick or relay restart] --> V{Occurrence state}
  V -->|new and enabled| L[Commit pending occurrence and obligation]
  V -->|pending| N[Retry same occurrence identity]
  V -->|admitted| E[Return recorded receipt]
  V -->|new and disabled| K[Skip tick]
  L --> N
  N --> C{DO durable receipt?}
  C -->|yes| E
  C -->|no| N
```

Hybrid FastAPI authorizes stop before its control adapter invokes the private control route; durable obligation storage and transport need qualification. Workflow and runner observations use a separate scoped route and matching epoch/generation and trigger exit reconciliation. Pending schedule obligations survive disabled ticks and restart until receipt. Issued direct credentials can remain usable until TTL; server-side publication must still check the fence. A stopped run stays stopped while permitted active late-step writes follow the selected oracle; backfill policy is open.

## Artifact, cache and logs

```mermaid
flowchart LR
  P[Active runner] -->|attempt scoped grant| S[(Staging bytes and log chunks)]
  S --> V[Publisher verifies digest size and active lease]
  V --> C[(Create-only canonical object)]
  C --> A[Register artifact versions]
  A --> L[Link successful step outputs]
  L --> R[Advance run and expose lineage]
  R --> K[Cache preserves original artifact IDs]
  S --> G[Ordered committed log prefix and final marker]
  S --> Q[Cleanup after expiry lease and reachability checks]
```

## Ownership lifecycle and recovery

```mermaid
stateDiagram-v2
  [*] --> Hybrid: stock authority
  Hybrid --> Frozen: fence writers timers tokens and drain
  Frozen --> Verified: export import and compare IDs receipts bytes
  Verified --> Native: switch writer epoch
  Native --> Held: loss or cutover pause
  Held --> Native: replay sealed head and verify D1 apply
  Native --> ReverseGate: new native receipts
  ReverseGate --> Hybrid: validated reverse replay
  ReverseGate --> Held: replay unavailable
```

Native production acknowledgement requires independent replay-complete seal and conditional head plus D1 apply. Recovery target is conditional on surviving archive and referenced bytes; hybrid backup is independent. Restore before new native receipts still requires fencing and verified ownership. [Recovery specification](authority-recovery.md).

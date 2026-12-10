# Architecture and flows

[Index](README.md) · [Operations](operations.md). Diagrams show proposed ownership, not deployed resources. External runner remains a qualified alternative to Containers.

## Workspace deployment boundary

```mermaid
flowchart LR
  U[SDK and dashboard] -->|HTTPS scoped identity| E[Edge Rust Worker]
  E -->|hybrid workspace| H[Stock FastAPI]
  H --> M[(MySQL authority)]
  E -->|native workspace| N[Native Rust Worker]
  N --> D[(D1 authority)]
  H -->|private dispatch| C[Run DO]
  N -->|durable outbox relay| C
  C --> W[Workflow reconciliation]
  W --> P[Supervised CPython runner]
  P --> R[(R2 staging and sealed bytes)]
  P -->|scoped metadata| H
  P -->|scoped metadata| N
```

Only the workspace-selected authority accepts writes; paths to both metadata services depict alternative deployments. The runner uses only its selected scoped endpoint. A native outage fails closed; stale MySQL is not a fallback. DO and Workflow exchange identities and small events, not artifact payloads.

## Reservation to artifact

```mermaid
sequenceDiagram
  participant S as SDK
  participant A as Selected authority
  participant O as Outbox or hybrid caller
  participant C as Run DO
  participant W as Workflow
  participant P as Python runner
  participant R as R2
  S->>A: snapshot and reserve scoped run
  A-->>S: run and created flag
  A->>O: durable launch obligation when promised
  O->>C: run ID and command digest
  C-->>O: durable receipt and attempt identity
  C->>W: deterministic workflow ID
  W->>P: start or reconcile pinned attempt
  P->>R: upload attempt staging bytes
  P->>A: register artifact versions
  A->>R: verify digest and publisher seal
  P->>A: complete step with output IDs
  W->>A: reconcile terminal state
  S->>A: read run, lineage and bytes
```

The diagram is a target contract; exact order and acknowledgements must be qualified against the selected oracle. Lost replies replay the same identity; mismatched digests conflict. Verification and sealing precede successful output publication; active late-step semantics remain oracle-specific. Stale attempts are fenced. Reconciliation does not equate callback receipt with job completion.

## Native recovery and cutover

```mermaid
flowchart LR
  S[Source authority] -->|freeze writers and drain| X[Export and verify]
  X --> J[Independent replay-complete archive]
  J -->|conditional head and replay| D[D1 apply]
  R[(Surviving artifact bytes)] --> V[Verify receipts and relationships]
  D --> V
  V -->|fenced epoch switch| N[Native workspace]
  N -->|new receipts| B{Reverse replay validated?}
  B -->|yes| H[Restore hybrid authority]
  B -->|no| Q[Hold workspace]
```

Recovery claims apply only to the qualified failure model where the independent archive and required bytes survive. Hybrid backup and rollback are separately qualified. A sealed journal entry whose D1 apply fails must reconcile before affected reads and writes reopen; a receipt requires both applied state and recoverable record.

Provider behavior and limits require dated qualification: [Workflows rules](https://developers.cloudflare.com/workflows/build/rules-of-workflows/), [Queues delivery](https://developers.cloudflare.com/queues/reference/delivery-guarantees/), [Containers limits](https://developers.cloudflare.com/containers/platform/limits/), [R2 temporary credentials](https://developers.cloudflare.com/r2/api/s3/temporary-credentials/).

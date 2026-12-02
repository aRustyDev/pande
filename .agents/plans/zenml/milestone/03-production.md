# Production

[Roadmap](../ROADMAP.md) · [Tracked work](../docs/github-issues.md)

## Objective

Qualify the hybrid release and establish a separate go/no-go for any D1 canary.

## Exit gate

Hybrid promotion requires a clean install, successful rollback and operational alarms. A D1 canary is eligible only after capacity, a fenced import and restore, recovery objectives and operator approval. Without those, production remains hybrid.

Hybrid release qualification can proceed independently of D1 restore. D1’s fenced migration is a rehearsal using a disposable copy. Native production access requires a separate decision.

## Issue sequence

1. [W-114](../docs/github-issues.md#w-114) Qualify and roll back the Cloudflare stack release. Blocked by [W-107](../docs/github-issues.md#w-107), [W-108](../docs/github-issues.md#w-108).
1. [W-115](../docs/github-issues.md#w-115) Rehearse D1 import, restore, and workspace fencing. Blocked by [W-113](../docs/github-issues.md#w-113).

## Phase plans

- [C-002 · Ingress, installation, and scoped API identity](../phase/03-production/c-002-api-and-identity.md)
- [C-003 · Durable admission, dispatch, and reconciliation](../phase/03-production/c-003-durable-dispatch.md)
- [C-004 · Container runtime, artifact store and credentials](../phase/03-production/c-004-python-and-r2.md)
- [C-005 · D1 operation-level storage and reads](../phase/03-production/c-005-d1-command-boundary.md)
- [C-006 · Completion receipts, orphan cleanup, and restore](../phase/03-production/c-006-replay-and-retention.md)
- [C-007 · Operational telemetry, capacity, and rollout](../phase/03-production/c-007-observability-and-release.md)
- [F-002 · Stack registration and static submission](../phase/03-production/f-002-pipeline-submission.md)
- [F-003 · CPU execution, status, and stop](../phase/03-production/f-003-execution-and-stop.md)
- [F-007 · Release qualification and workspace recovery](../phase/03-production/f-007-release-and-recovery.md)

# MVP

[Roadmap](../ROADMAP.md) · [Tracked work](../docs/github-issues.md)

## Objective

Qualify a standalone D1 authority for a disposable workspace with the same pinned SDK and runner.

## Exit gate

All MVP parity cases pass against the stock oracle. Failure injection preserves one logical outcome and detects invalid transitions or missing references. Hosted D1 meets the agreed contention envelope, or the stock database remains the release authority.

Isolated D1 bootstrap uses the PoC transaction proof and stable CLI contract. The final fault and capacity gate requires both the qualified hybrid runtime and the completed D1 parity path.

## Issue sequence

1. [W-109](../docs/github-issues.md#w-109) Establish an isolated D1 metadata endpoint and identity contract. Blocked by [W-101](../docs/github-issues.md#w-101), [W-104](../docs/github-issues.md#w-104), [W-105](../docs/github-issues.md#w-105).
1. [W-110](../docs/github-issues.md#w-110) Port placeholder adoption and run identity to D1. Blocked by [W-109](../docs/github-issues.md#w-109).
1. [W-111](../docs/github-issues.md#w-111) Port D1 artifact registration and fenced completion. Blocked by [W-106](../docs/github-issues.md#w-106), [W-110](../docs/github-issues.md#w-110).
1. [W-112](../docs/github-issues.md#w-112) Verify run list, detail, cache, and lineage reads. Blocked by [W-110](../docs/github-issues.md#w-110), [W-111](../docs/github-issues.md#w-111).
1. [W-113](../docs/github-issues.md#w-113) Exercise hosted D1 contention and crash recovery. Blocked by [W-107](../docs/github-issues.md#w-107), [W-108](../docs/github-issues.md#w-108), [W-111](../docs/github-issues.md#w-111), [W-112](../docs/github-issues.md#w-112).

## Phase plans

- [C-001 · Pinned source and parity harness](../phase/02-mvp/c-001-conformance-oracle.md)
- [C-002 · Ingress, installation, and scoped API identity](../phase/02-mvp/c-002-api-and-identity.md)
- [C-004 · Container runtime, artifact store and credentials](../phase/02-mvp/c-004-python-and-r2.md)
- [C-005 · D1 operation-level storage and reads](../phase/02-mvp/c-005-d1-command-boundary.md)
- [C-006 · Completion receipts, orphan cleanup, and restore](../phase/02-mvp/c-006-replay-and-retention.md)
- [C-007 · Operational telemetry, capacity, and rollout](../phase/02-mvp/c-007-observability-and-release.md)
- [F-001 · Stock client and dashboard access](../phase/02-mvp/f-001-stock-client-and-dashboard.md)
- [F-005 · D1 SDK bootstrapping and run identity](../phase/02-mvp/f-005-d1-run-identity.md)
- [F-006 · D1 completion, cancellation, and lineage reads](../phase/02-mvp/f-006-d1-completion-and-lineage.md)
- [F-007 · Release qualification and workspace recovery](../phase/02-mvp/f-007-release-and-recovery.md)

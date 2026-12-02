# Prototype

[Roadmap](../ROADMAP.md) · [Tracked work](../docs/github-issues.md)

## Objective

Deliver an installable ZenML Cloudflare stack that uses the stock metadata server.

## Exit gate

The pinned CLI completes two runs on the Cloudflare stack. A cache hit, authorized logs and lineage are visible in the pinned dashboard. A lost callback and a stop race converge within 120 seconds in the staging fixture.

Runner packaging depends on the supported flavor, R2 proof and launch identity. Stop and product-log qualification can start independently once hosted execution works.

## Issue sequence

1. [W-105](../docs/github-issues.md#w-105) Package a Cloudflare stack for the stock ZenML server. Blocked by [W-101](../docs/github-issues.md#w-101), [W-103](../docs/github-issues.md#w-103).
1. [W-106](../docs/github-issues.md#w-106) Execute the pinned Python runner under Workflows. Blocked by [W-102](../docs/github-issues.md#w-102), [W-105](../docs/github-issues.md#w-105).
1. [W-107](../docs/github-issues.md#w-107) Fence stop and recover missing runner outcomes. Blocked by [W-106](../docs/github-issues.md#w-106).
1. [W-108](../docs/github-issues.md#w-108) Qualify R2 access and correlate pipeline telemetry. Blocked by [W-106](../docs/github-issues.md#w-106).

## Phase plans

- [C-002 · Ingress, installation, and scoped API identity](../phase/01-prototype/c-002-api-and-identity.md)
- [C-003 · Durable admission, dispatch, and reconciliation](../phase/01-prototype/c-003-durable-dispatch.md)
- [C-004 · Container runtime, artifact store and credentials](../phase/01-prototype/c-004-python-and-r2.md)
- [C-006 · Completion receipts, orphan cleanup, and restore](../phase/01-prototype/c-006-replay-and-retention.md)
- [C-007 · Operational telemetry, capacity, and rollout](../phase/01-prototype/c-007-observability-and-release.md)
- [F-001 · Stock client and dashboard access](../phase/01-prototype/f-001-stock-client-and-dashboard.md)
- [F-002 · Stack registration and static submission](../phase/01-prototype/f-002-pipeline-submission.md)
- [F-003 · CPU execution, status, and stop](../phase/01-prototype/f-003-execution-and-stop.md)
- [F-004 · R2 materialization, cache, and product logs](../phase/01-prototype/f-004-r2-artifacts-and-logs.md)

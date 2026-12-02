# PoC

[Roadmap](../ROADMAP.md) · [Tracked work](../docs/github-issues.md)

## Objective

Establish the 0.99.0 oracle, prove R2 and durable admission, and test D1’s transaction model independently.

## Exit gate

A stock run yields a replayable versioned transcript. Real R2 and a hosted D1 fixture pass the blocking probes or each failed seam has a recorded fallback. Duplicate admissions have one durable intent after a restart. No D1 workspace compatibility is claimed.

The D1 spike can start in parallel with the stock fixture. R2 and Worker setup can begin independently, and the final object and ID assertions use the pinned fixture.

## Issue sequence

1. [W-101](../docs/github-issues.md#w-101) Capture the ZenML 0.99.0 parity oracle. Can start immediately.
1. [W-102](../docs/github-issues.md#w-102) Qualify the ZenML S3 flavor against R2. Blocked by [W-101](../docs/github-issues.md#w-101).
1. [W-103](../docs/github-issues.md#w-103) Persist dispatch intent before acknowledging launch. Blocked by [W-101](../docs/github-issues.md#w-101).
1. [W-104](../docs/github-issues.md#w-104) Prove the D1 mutation primitives. Can start immediately.

## Phase plans

- [C-001 · Pinned source and parity harness](../phase/00-poc/c-001-conformance-oracle.md)
- [C-003 · Durable admission, dispatch, and reconciliation](../phase/00-poc/c-003-durable-dispatch.md)
- [C-004 · Container runtime, artifact store and credentials](../phase/00-poc/c-004-python-and-r2.md)
- [C-005 · D1 operation-level storage and reads](../phase/00-poc/c-005-d1-command-boundary.md)
- [F-001 · Stock client and dashboard access](../phase/00-poc/f-001-stock-client-and-dashboard.md)
- [F-002 · Stack registration and static submission](../phase/00-poc/f-002-pipeline-submission.md)
- [F-004 · R2 materialization, cache, and product logs](../phase/00-poc/f-004-r2-artifacts-and-logs.md)
- [F-005 · D1 SDK bootstrapping and run identity](../phase/00-poc/f-005-d1-run-identity.md)
- [F-006 · D1 completion, cancellation, and lineage reads](../phase/00-poc/f-006-d1-completion-and-lineage.md)

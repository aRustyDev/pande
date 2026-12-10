# Handoffs, retirement and portfolio

[Index](README.md) · [Stages](stages.md) · [Contracts](../../worker-specs/contracts.md). Owners below are roles to be assigned, not completed assignments.

| Handoff / temporary work | Producer → consumer, replacement condition and retirement evidence |
| --- | --- |
| Oracle and synthetic fixture | Compatibility operator → hosted release operator. Preserve versioned pinned harness, synthetic inputs and redacted transcripts for clean install, mixed-version and rollback replay; retire disposable instances only after reconciliation, credential revocation and scoped readback. |
| Stub launch/admission bindings and fault hooks | PoC harness owner → hosted hybrid owner. Retire only after real scoped receipt, runner and fault observations pass; fence, reconcile, revoke and verify fixture removal. |
| Runner or compatibility adapter | Execution owner → service owner. Keep qualified external executor or scoped S3/log adapter until a replacement demonstrates equivalent lifecycle, byte and scope behavior; drain and observe exit, then retire and verify old resources. |
| Native experimental receipt path | Native experiment owner → canary/recovery operator. Freeze and reconcile all obligations, migrate and verify ledger at epoch boundary before adopting sealed record/head/apply path. Preserve recovery access while ambiguous. |
| Old writer routes and image digests | Release/recovery operator → active attempts and rollback operator. Retain old images while attempts or rollback require them; retire old writer routes after cutover while maintaining recovery-only access through the applicable reversal gate; revoke and read back after proof. |
| Test clones, grants and optional messaging | Stage/cleanup operator → independent verifier. Remove only after reconciliation and retention/hold checks; expire direct grants, drain optional Queue/K2 and verify deletion. Record residual TTL and unobservable provider disposal. |

Integrated pipeline depends on scoped R2 Access grants, qualified compute and Tenjin experiment/run/metrics/model registration; Catalog discovery separately requires authenticated ingestion and replay. Pande owns pipeline outcome and provenance, Tenjin owns model versions and promotion, Catalog owns eventual lineage projection. Require versioned contracts and stable workspace/run/attempt/event IDs, authentication, independent receipts, idempotency, backlog monitoring/redrive, retention, scoped teardown and named producer/consumer owners. These remain open gates. Downstream outage or retry cannot undo an independent Pande or Tenjin receipt. Hybrid and native bootstrap and operation remain independent of adapters.

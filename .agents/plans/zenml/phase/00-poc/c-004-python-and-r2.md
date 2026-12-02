# C-004 · Container runtime, artifact store and credentials

[PoC](../../milestone/00-poc.md) · [C-004](../../CAPABILITIES.md#c-004) · [Acceptance cases](../../docs/source-spec.md#compatibility-cases)

## Deliverable

- [W-102](../../docs/github-issues.md#w-102) Qualify the ZenML S3 flavor against R2.

**Prerequisites.** Approved OCI digest and available Container/R2 provisioning. Blocking work [W-101](../../docs/github-issues.md#w-101).

**Evidence.** [S3 endpoint and credential fields](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/integrations/s3/flavors/s3_artifact_store_flavor.py#L54-L91) · [S3 bucket version check](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/integrations/s3/artifact_stores/s3_artifact_store.py#L192-L221) · [S3 version-check exception handling](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/integrations/s3/artifact_stores/s3_artifact_store.py#L610-L624) · [Artifact log finalization](https://github.com/zenml-io/zenml/blob/61569b1e08e71372c37effd94f7e1f17da4140c4/src/zenml/log_stores/artifact/artifact_log_exporter.py#L284-L304)

## Implementation

1. Configure the existing S3 flavor with the account-scoped R2 S3 endpoint, region `auto`, and a test bucket. Use environment-scoped credentials and compare reachable operations with the 0.99.0 materializer and log exporter. If an exercised call needs different semantics, isolate it in a small flavor or log adapter and record the reason.

## Exit evidence

- [AC-103 · Verify artifact and multipart round trips](../../docs/source-spec.md#ac-103). The returned bytes match recorded digests, all listed metadata points to reachable keys, and the cleanup leaves unrelated keys intact.
- [AC-104 · Exercise R2 log finalization](../../docs/source-spec.md#ac-104). All three records are readable in order. If the stock flavor fails, the recorded error and a passing rerun with an isolated compatibility adapter are required for the seam to proceed.

**Open implementation question.** Image rollout and expiry during multipart operations.

Follow-on plans [Prototype](../../phase/01-prototype/c-004-python-and-r2.md), [MVP](../../phase/02-mvp/c-004-python-and-r2.md), [Production](../../phase/03-production/c-004-python-and-r2.md).

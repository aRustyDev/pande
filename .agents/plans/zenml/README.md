# ZenML on Cloudflare implementation plan

[Roadmap](ROADMAP.md) · [Engineering plan](PLAN.md) · [Features](FEATURES.md) · [Capabilities](CAPABILITIES.md) · [Parity and failure cases](docs/source-spec.md) · [Issue drafts](docs/github-issues.md)

The plan is pinned to ZenML OSS 0.99.0, commit `61569b1e08e71372c37effd94f7e1f17da4140c4`. The first release is an installable Cloudflare stack backed by the stock metadata server and MySQL. The D1 pilot targets one disposable workspace and uses the same pinned, unmodified SDK and Python runner.

[Source assessment](docs/assessment.md) · [Cloudflare mapping](docs/conversion-map.md) · [Telemetry](docs/telemetry.md) · [Recovery](docs/recovery.md) · [Related Pande work](docs/pande-crosswalk.md)

Project layout follows the Cloudflare-native-conversion skill. The 0.99.0 work is versioned separately from Pande's existing 0.98.1 roadmap. All work and acceptance results in this book are planned.

# ZenML plan instructions

- Start at the [roadmap](ROADMAP.md), the owning milestone and the relevant phase plan.
- Update the upstream commit in the [assessment](docs/assessment.md) and recheck affected source ranges and SDK traces before changing compatibility claims.
- Preserve stable feature, capability, case and work IDs. Update the [source specification](docs/source-spec.md), the [issue index](docs/github-issues.md) and the corresponding manifest issue body together when a case changes.
- Keep the [Pande crosswalk](docs/pande-crosswalk.md) current when shared work takes ownership of a deliverable. Use existing tickets for shared work when their scope fits.
- Keep fixtures synthetic or sanitized. Distinguish local conformance, hosted staging and recovery exercises when recording results.
- Run the installed conversion skill’s mdBook checker and manifest preview after changing the book. Revisit the [recovery contract](docs/recovery.md) before modifying admission or acknowledgement.

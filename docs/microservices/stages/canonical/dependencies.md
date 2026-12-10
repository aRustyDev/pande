# Separate source dependency graphs

[Index](README.md) · [Stage gates](stages.md). Each arrow means the item on the left depends on the items on the right. These are separate source DAGs, not cross-pin dependencies or claims of completion. [0.98.1 source graph](/Users/asmith/repos/arustydev/skyaflaum/runs/20261209-deja-design/wave2/pande/draft-plan/docs/github-issues.md) · [0.99.0 source graph](../../../../.agents/plans/zenml/docs/github-issues.md) · [issue crosswalk](../../../../.agents/plans/zenml/docs/pande-crosswalk.md).

| 0.98.1 draft item | Direct prerequisites |
| --- | --- |
| W-001 | none |
| W-002, W-003 | W-001 each |
| W-004 | W-002, W-003 |
| W-005, W-006 | W-004 each |
| W-007 | W-004, W-005 |
| W-008 | W-005, W-006, W-007 |
| W-009 | W-001, W-008 |
| W-010 | W-009 |
| W-011 | W-010; early list/detail/empty steps |
| W-012 | W-010, W-011, W-006 |
| W-013 | W-008, W-012 |
| W-014 | W-012, W-013 |
| W-015 | W-014 |
| W-016 | W-005, W-014 |
| W-017 | W-014, W-016 |
| W-018 | W-015, W-016, W-017 |
| W-019, W-020 | W-013 each; optional expansion |

W-001–014 map to issues #1–14, W-015–018 to #17–20 and W-019–020 to #15–16; see the source graph for direct links.

| 0.99.0 local draft item | Direct prerequisites |
| --- | --- |
| W-101 | none |
| W-102, W-103 | W-101 each |
| W-104 | none; independent D1 spike |
| W-105 | W-101, W-103 |
| W-106 | W-102, W-105 |
| W-107, W-108 | W-106 each |
| W-109 | W-101, W-104, W-105 |
| W-110 | W-109 |
| W-111 | W-106, W-110 |
| W-112 | W-110, W-111; post-completion cache/lineage verification |
| W-113 | W-107, W-108, W-111, W-112 |
| W-114 | W-107, W-108; hybrid release |
| W-115 | W-113; native recovery and cutover |

Early reads precede 0.98.1 completion; 0.99.0 post-completion cache/lineage verification follows W-111. W-104 gates native W-109, never hybrid W-105/106/114. Hybrid release W-114 and backup have no dependency on native W-113, D1 load or recovery. Both graphs are acyclic; source-specific acceptance and workload envelopes remain distinct.

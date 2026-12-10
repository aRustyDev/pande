# Source issue crosswalk

[Index](README.md) · [Full exact source DAGs](../stages/canonical/dependencies.md) · [Delivery graph](graph.md). Mappings indicate proposed evidence ownership, not source issue completion. Source version namespaces and acceptance cases remain distinct.

| 0.98.1 work | Delivery evidence |
| --- | --- |
| W-001 | P-ORACLE |
| W-002, W-003 | P-R2, P-ADMIT respectively |
| W-004–008 | T-RUN, T-STOP, T-ART, T-LOG, T-GATE respectively |
| W-009 | M-NAUTH-098 (includes T-GATE) |
| W-010–013 | M-098-010, M-098-011, M-098-012, M-098-013 respectively |
| W-014–018 | R-098-014, R-098-015, R-098-016, R-098-017, R-098-PIN respectively |
| W-019, W-020 | R-098-019, R-098-020; optional |

| 0.99.0 work | Delivery evidence |
| --- | --- |
| W-101–104 | P-ORACLE, P-R2, P-ADMIT, P-D1 respectively |
| W-105–108 | T-STACK, T-RUN, T-STOP, T-LOG respectively; T-ART supplies cache/publication |
| W-109–113 | M-NAUTH, M-NRUN, M-NWRITE, M-NLINEAGE, M-099-113 respectively |
| W-114, W-115 | R-HRELEASE, R-099-115 respectively; native also needs R-NLOSS and R-NSEAL |

These mappings do not replace source DAG edges; a mapped task must satisfy the relevant pin's complete prerequisites and acceptance cases. Hybrid W-114 has no native path. Early 0.98.1 W-011 reads and 0.99.0 W-112 post-completion lineage are distinct tasks to preserve acyclicity. Workload and recovery results are scoped to their own pin, environment and failure model.

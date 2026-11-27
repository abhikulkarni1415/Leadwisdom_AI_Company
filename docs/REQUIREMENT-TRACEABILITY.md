# Requirement index — initial proposed mapping
All implementation statuses: not started / unverified. Owner approval required. Expand to atomic requirements and evidence links during Phase 0; this index is not proof of implementation.

| ID | Scope | Phase | Responsible role | Acceptance evidence |
|---|---|---|---|---|
| R01 | 28 immutable IDs, editable names, expandable registry | 1 | AGT-014 | Registry tests; new-role approval in 3c |
| R02 | English/Marathi dashboard | 1 | AGT-004,028 | Bilingual E2E |
| R03 | Task lifecycle, worktrees, approvals, audit, checkpoint | 1 | AGT-014,013 | E2E verified task |
| R04 | Routing, context, budgets, usage dashboard | 1 | AGT-014,017 | Acceptance 11–16 |
| R05 | Self-build efficiency and evidence | 0 onward | AGT-001,021 | Acceptance 17 |
| R06 | Security, privacy, independent review, baseline tests | 1 | AGT-011,006,021 | Merge blocked on failure |
| R07 | Recovery, authorized failover, RBAC | 2 | AGT-027,014 | Interruption/replay and limit tests |
| R08 | Advanced quality, CI and docs | 3 | AGT-021,008,018 | Scanner fixtures, verified guides |
| R09 | Read-only project import and AI configuration discovery | 3b | AGT-015,011 | Original unchanged; reuse/adapt/ignore |
| R10 | Estimation and quotations | 3b | AGT-009,010 | Deterministic formula tests |
| R11 | Portfolios, scheduled learning, prompt benchmarks, tech watch | 3c | AGT-016,014 | Benchmark rejection, approval and rollback |
| R12 | Change management and versioned releases | 1 onward | AGT-019,013 | Traceable releases and rollback |
| R13 | Complex domain engines and media/3D | 4 | AGT-023,024,025 | Golden datasets and demand approval |
| R14 | Branding and ownership | 0 onward | AGT-010 | Consistent labels; legal check before launch |

Dependencies: R03 requires R01 and baseline R06; R04 integrates R03; R07 extends R03/R04; R09 requires R06/R07; R10 uses R04; R11 requires R04/R06/R07. Every phase requires verified evidence and owner approval.

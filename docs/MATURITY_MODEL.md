# Software technology maturity model v1.0

Internal evidence scale inspired by Technology Readiness Levels; not an official TRL assessment, investment valuation, security certification or estimate of percentage completion.

| Level | Name | Minimum positive evidence |
|---:|---|---|
| 1 | Idea | Defined problem, intended users and outcome. |
| 2 | Design | Versioned scope, architecture and acceptance criteria. |
| 3 | Proof of concept | Executed, reproducible demonstration of a bounded core behavior with results and limitations. |
| 4 | Verified components | Identified implementation and executed passing component tests at exact refs, with scoped review and evidence of the preceding gates. |
| 5 | Integrated system | Exact integrated candidate, reproducible build and independent end-to-end verification of declared core workflows; applicable integration gates passed. |
| 6 | Operational staging | Repeatable clean install, running staging, synthetic workflows, observability and verified backup/restore; applicable security/privacy gates passed for that environment. |
| 7 | Founder dogfooding | Authorized use by the founder for at least 30 days under documented scope, measured reliability and actual useful outcomes; no unresolved blocking incidents. |
| 8 | Qualified product | Independent release-scope quality, security/privacy and operational acceptance; authorized external pilot with evidence of utility and support readiness. |
| 9 | Commercial product | Authorized production use, demonstrated paying customers and evidence of sustainable operation; monitor regressions continuously. |

A level represents the highest **cumulative verified gate** in a stated scope, not the most impressive isolated achievement. No skip based on a test count. A product can have level-4 components but a lower verified product-level maturity. Where direct proof is unavailable, use null (UNASSESSED) or retain the highest explicitly supported lower level and record reported historical progress separately. Levels can regress after a defect, changed baseline, stale proof or invalidated gate. Keep immutable observations; never silently erase prior evidence.

Each evaluation records asset ID, scope, exact ref, observed date, current level, status, evidence records, missing evidence, next gate, reviewer and applicable authorization. Record build, integration, deployment, actual usage and commercial validation separately. Do not average ordinal levels or equate them with market value. Evidence is valid for its pinned scope, not automatically for successors. Changes to model thresholds require a versioned decision and explicit re-evaluation.

## Implementation-stage dimension
See [multi-provider model](MULTIPROVIDER_REGISTER.md) for a separate implementation stage (including partial, complete unqualified, qualified, operational and obsolete/archived). It does not change level thresholds. A reported or unassessed stage does not promote maturity.

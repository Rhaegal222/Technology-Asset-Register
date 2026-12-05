# Operational acceptance gates

The minimum demonstrable workflow is specific to each asset. The following cross-project gates supplement the maturity model and do not replace the source project's stricter requirements.

| Gate | Required evidence |
|---|---|
| G01 Identity and scope | Ownership, intended use, exact candidate and declared exclusions. |
| G02 Reproducible build | Clean environment and locked dependencies; build and tests with recorded results. |
| G03 Integrated workflow | Independent end-to-end verification of a finite core workflow, including errors and authorization. |
| G04 Safe staging | Reproducible deploy, health checks, bounded access, synthetic data and applicable security approvals. |
| G05 Recovery | Backup and restore tested; upgrade and rollback or equivalent recovery tested. |
| G06 Real use | Explicit permission, privacy/security readiness, measured founder use for at least 30 days, defects and outcomes. |
| G07 External pilot | Independent acceptance, support, consent, applicable compliance and explicit pilot/release authority. |
| G08 Commercial operation | Paying customer evidence, support and reliability indicators, recurring costs and economic sustainability. |

Statuses: UNKNOWN, PENDING, PASS, FAIL, BLOCKED, NOT_APPLICABLE (with rationale). An unresolved applicable mandatory gate blocks promotion or activation. A green component CI does not clear G03–G08. Never use real data or money to prove a gate before the source-project authorization and security/privacy requirements are satisfied. Use only public-safe evidence summaries in this repository.

For an agent-enabled engineering platform, an example integrated workflow is: authorized task -> isolated change -> reproducible test -> independent review -> approved integration -> synthetic staging -> recoverable artifact. Credential handling belongs to authorized services with least privilege; no policy bypass, uncontrolled tool execution or secrets in agent prompts.

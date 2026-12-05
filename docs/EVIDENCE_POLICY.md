# Evidence and public disclosure policy v1.0

## Evidence categories

- OBSERVED: directly inspected public source, immutable reference and date; proves only what was inspected.
- EXECUTED: reproducible command or test actually run on an identified revision/environment, with result and sanitized evidence.
- INDEPENDENTLY_ACCEPTED: scoped reviewer disposition independent of the author, with exact evidence.
- REPORTED: upstream claim or historical report, not independently re-executed or verified here.
- UNKNOWN: proof missing, inaccessible, stale or not applicable to the current scope.
- INVALIDATED: prior evidence no longer sufficient or found incorrect; preserve the historical observation.

An evidence record identifies artifact URL or approved public attestation, revision or digest, observation date, category, claim, limits and reviewer. A document reporting tests is OBSERVED documentation of REPORTED execution, not execution by the register.

## Publication boundary

Only publish information already public and appropriate to republish, or explicitly authorized public-safe summaries. Do not aggregate data in a way that exposes private relationships or makes security findings more actionable. Exclude private strategy, internal brands, financial/identity data, customer information, credentials, hostnames, internal network topology, private paths, unredacted logs and unresolved vulnerability details. Never expose a private source link. Use a sanitized attestation or mark evidence not publicly available. A public repo is not a trusted secret store. Review both text and machine-readable data before publication.

A link to a project does not endorse all its content or certify its history. Do not copy raw data or source code into the registry. Preserve existing licenses and source ownership; the registry itself grants no licenses over listed assets.

## Acceptance

Only a scoped positive finding counts toward a gate. Distinguish reported completion, direct observation, executed tests, independent acceptance, current integration and authorized availability. Missing evidence is not evidence that a capability does not exist. Report blocking obligations at a high level without sensitive technical detail. If a record is disputed, mark it and resolve at the owning project; no automatic status promotion.

# Asset Integration Protocol (AIP) v1.1

2026-12-05 — owner-requested registry integration rules. This protocol governs admission into the public register, not integration of source code into other products, transfer of ownership, license grants, production deployment or release approval. Source-project authority and stricter gates remain binding.

## 1. Eligible assets and classification

An asset is an identifiable technological capability with a bounded purpose, accountable owner/maintainer, provenance and lifecycle. Register public-safe entries only. Types: PRODUCT (end-user or enterprise software); PLATFORM (engineering or runtime infrastructure); COMPONENT (independently reusable library, engine, SDK, design system or tool); RESEARCH (reproducible research artifact); DATASET (lawfully publishable, licensed, independently reusable data); STANDARD (versioned reusable protocol or specification). An idea may be recorded only as an authorized design candidate with positive evidence of scope; an asset does not have to work yet to be admitted. Admission is not operational acceptance.

Do not admit ordinary branches, forks, experiments without a distinct scope, temporary CI artifacts, copies, dependencies installed from third parties, private customer data or unverified intellectual property as independent owned assets. Public third-party dependencies may be cited as dependencies, not counted as our assets. A fork or extension can qualify only for its identifiable original contribution with verified license compatibility. A component qualifies separately only if it has explicit independently reusable scope, contracts, versioning or a documented path to independent qualification. If not, record it as a constituent of the existing asset. Public identity and reusable scope do not establish legal IP title.

## 2. Mandatory rules

| ID | Rule | Required evidence or check |
|---|---|---|
| AIP-01 | Accountable scope | Asset owner authorization for public admission, description, intended outcome, type, boundaries and exclusions. |
| AIP-02 | Provenance | Canonical source/artifact and exact revision/digest in authorized internal inventory; public evidence or approved sanitized attestation only. Restricted abstract entries may explicitly lack public proof and remain unassessed. No moving branch alone as acceptance evidence. |
| AIP-03 | Rights and licensing | Record ownership/rights verification status, applicable license or unknown, and third-party restrictions. Unverified rights forbid licensing/redistribution claims or reuse approval; do not claim title from Git access. |
| AIP-04 | Disclosure | Check visibility, metadata, links, content, historical exposure risk and aggregation effects before any public issue, PR, branch, log or commit. Exclude confidential relationships and sensitive findings; private review stays outside the public repo. |
| AIP-05 | Unique identity | Search across providers, current and archived records by source instance/repository ID where available, aliases, scope, ancestry and dependency evidence; use one permanent provider-neutral TA ID per bounded capability. |
| AIP-06 | Evidence quality | Classify direct observation, actual execution, independent acceptance, reported claims and unknowns. Pin results, scope, limitations, reviewer and date. |
| AIP-07 | Maturity | Apply cumulative model without rounding up. Unknown is null. Record highest verified scoped level; separate historical component progress, product readiness and release authorization. |
| AIP-08 | Dependencies | Record constituent/depends-on/derived-from/supersedes relations only when verified and public-safe; do not infer maturity, ownership, authorization or shared commercial identity from a relation. |
| AIP-09 | Atomic registry consistency | Update JSON, human-readable inventory, individual record and changelog in one reviewed change. Stable IDs never recycled. |
| AIP-10 | Independent decision | Author cannot independently approve own submission or promotion. Owner or explicitly delegated non-author reviewer decides on exact candidate; any direct owner-approved bootstrap must state review limits and never claim independent acceptance. |
| AIP-11 | Maintenance | On changed candidate, stale evidence, regression, disputed claim, transfer or archive, reassess affected gates; preserve safe historical evidence and distinguish observed date from current eligibility. |
| AIP-12 | No operational authority | Admission does not authorize code movement, cross-repository merges, real-data processing, access credentials, deployment, commercial use or a waiver of project security/privacy gates. |

## 3. Admission workflow

1. **Intake:** owner or authorized maintainer submits a public-safe candidate using the issue template. If public disclosure is uncertain, stop before creating any public issue or branch; obtain private clearance first.
2. **Deduplication:** inspect registry, source identities, aliases and prior closed issues. Classify as new asset, existing asset revision, constituent/dependency, or exclusion. Do not duplicate projects because they have multiple repos/branches or frontends. Separate assets require evidence of distinct reusable boundaries.
3. **Qualification:** pin source and inspect rights status, scope and available evidence. Record gaps, gates, limitations and a finite next gate. Do not run external systems or import private material to fill gaps without separate authority.
4. **Proposal:** use a dedicated branch and PR to main for routine admission or revision. Reserve an ID against current main (provisional until integrated); if a concurrent proposal takes the ID, reassign before merge. The proposal includes a completed intake record and all affected registry files. No sensitive materials even in draft PRs.
5. **Review:** independent reviewer checks duplicate/rights/disclosure boundaries, exact references, evidence/maturity and consistency. Owner approval or explicitly delegated authority required for admission; new level claims above design must meet all relevant evidence criteria. Missing public-disclosure authorization or unresolved disclosure risk blocks admission.
6. **Integration:** merge only approved exact revision after applicable checks, using non-destructive history. Recheck main, source pin, duplicate identity and reviewer freshness. If revision changed, requalify changed scope; no force push. Direct owner-requested initial bootstrap/documentation changes may be recorded as such, with limitations.
7. **Readback:** verify main, all entry paths, JSON validity, summary consistency, decision and review evidence. Record commit and close or update intake issue only when its acceptance criteria are satisfied. No inferred ACK or automatic release.

## 4. Separate state dimensions

Admission states: PROPOSED, IN_REVIEW, ADMITTED, DEFERRED, REJECTED, RETIRED. PROPOSED/IN_REVIEW/DEFERRED/REJECTED are intake dispositions, not accepted portfolio totals. RETIRED IDs are reserved forever. Registry holds admitted and retired records. Maturity: null or integer 1–9 under model v1.0. Operational status describes the actual asset (e.g. UNASSESSED, CONSOLIDATION_PENDING, STAGING_VERIFIED, OPERATIONAL, REGRESSION, BLOCKED, RETIRED); it is not admission or certification. Rights status: UNKNOWN, DECLARED, VERIFIED, RESTRICTED, DISPUTED; licensing and reuse eligibility are separate from admission. Review status: PENDING, OWNER_APPROVED, INDEPENDENTLY_REVIEWED (scope must be specified). Never interpret OWNER_APPROVED as independent technical QA.

## 5. Updates and identity changes

- Same asset, new version/branch/repository move: preserve ID, update canonical locator and retain safe prior pins; verify identity continuity. A new source HEAD does not promote or transfer gate evidence automatically.
- Shared component extraction: admit separately only with independently defined contract/scope and source rights; record relationship when publicly safe, avoid double counting the component as an additional finished product. Integration into a consuming asset requires compatibility, version pin, interface/dependency and integration tests plus its own approvals.
- Split/merge: new IDs for genuinely distinct successor assets; mark predecessor retired or narrowed with public-safe supersession links. Never rewrite historical ownership or count superseded scope twice.
- Regression/stale evidence: mark affected claim invalidated or unknown and lower current verified level if required. Preserve last accepted revision separately from latest observed revision. Do not let favorable historical metrics mask current blockers.
- Retirement: record date, safe reason, successor if public and confirmed, and retained evidence. Exclude from active counts. Do not delete the source repo, revoke licenses or assume deletion authority.
- Disclosure incident: stop publication, privately escalate to owner, minimize further exposure, coordinate remediation. Do not repeat sensitive content in public comments. History remediation is a separate authorized operation; editing a file does not erase prior exposure.

## 6. Required public record

Use stable ID, display name, type, canonical source and immutable ref, scope, observation date, admission/review state and authority, rights status and license if known, evidence records, maturity, applicable operational gates, status, next gate, limitations and safe relationships. Individual record must explain unknowns and decisions. JSON is the machine-readable current index; Markdown is the human-readable view, with identical core facts. Historical observations may be separate public-safe files or immutable links. No private source URL, credentials, personal details, unreleased brand relationships or sensitive security findings.

## 7. Acceptance checklist

All AIP-01–AIP-12 applicable checks satisfied or explicitly scoped with documented limits; identity unique; rights unknowns not disguised; public disclosure cleared; exact source and evidence pins valid; level/gates supported; reviewer/authority recorded; JSON and Markdown consistent; changelog updated; no source-project mutations. If any mandatory item fails, keep proposal deferred or blocked rather than promoting it. A known missing operational gate does not block design-level inventory admission, but blocks claims that require that gate.

## 8. Existing baseline

TA-001 is the owner-requested initial registry bootstrap. Its verified level remains 2 (documentation scope only); independent product review and rights/license verification are not established. Do not retroactively label it independently accepted or operational. Reconcile under this protocol on the next evidence update. This protocol introduces no new maturity thresholds.

## 9. Multi-provider extension (v1.1)
[Multi-provider asset registry](MULTIPROVIDER_REGISTER.md) is mandatory. Internal census spans authorized providers and includes unresolved candidates; public registry is a sanitized projection. Owner-authorized abstract entries are permitted when source details are restricted; null maturity and explicit missing public evidence prevent false qualification. No private identity, source URL, pin, relationship or metadata in public issues, PRs or commits. Separate implementation stage, operational status, maturity, admission and rights; cross-provider source reconciliation does not authorize migration or merges. Exclude real-personal-data repositories from agent processing. Reuse existing capabilities before proposing new infrastructure components.

# Multi-provider asset registry v1.0

Owner mandate 2026-12-05; applies to GitHub, Forgejo and other Git providers. A public index is a projection of the authorized inventory, not the complete internal source inventory.

## Identity and sources
- TA-nnn is the permanent provider-neutral asset identifier; never encode provider, organization or repo name. One bounded asset can have multiple source repositories, branches or artifacts. A source identifier is separate: provider + instance identity + immutable repository ID where available; provisional locators are not permanent identity.
- Internal inventory records provider, instance, repository ID/locator, visibility, default branch, exact revision, branch/role/authority, observation date, access status, rights, lineage, and data classification. Never publish private instance IDs, names, URLs, refs, raw manifests, confidential relationships or sensitive metadata.
- Public sources may carry public URL, ref and role. A restricted asset may have an owner-authorized abstract public entry with no source locators, no private ref and no disclosed relationship. Record a sanitized attestation or explicitly note missing public evidence. Internal proof remains in controlled storage, not a public hash that identifies a private repository. Do not equate admission with verification.
- Provider discovery count is not asset count. Inventory includes history/archives and unresolved candidates; exclude repositories containing real personal data from agent processing. Unknown classification means metadata-only intake or exclusion until cleared.

## Relationship and deduplication
Record source-level mirror, fork, submodule, dependency, shared history, same-tree, derived-from, and possible functional overlap separately. States: CANDIDATE, VERIFIED, REJECTED, UNKNOWN. Name similarity is CANDIDATE only. Verify provider metadata, exact Git commit/tree identity, ancestry, pinned submodule gitlinks, package manifests/lockfiles, interface contracts and independently bounded capability. A matching commit proves shared object history at that pin, not current mirror direction or identical all-branch scope. A submodule link proves a dependency declaration, not running integration. Never merge, migrate, delete or change visibility merely to reconcile the register. Resolve duplicates by retaining the canonical TA ID and linking source roles internally; no count inflation. Public relationships require explicit disclosure clearance and aggregation-risk review.

## Census and evidence workflow
1. Enumerate authorized repositories with pagination; distinguish observed counts, reported counts and exclusions. Track provider and page coverage.
2. Classify data sensitivity before source reads. Inspect approved project metadata, branch refs, documentation, build manifests, tests, workflows, releases and source contracts at exact pins.
3. Reconcile cross-provider aliases and dependencies; document competing hypotheses. Inspect architecture only to the extent supported by evidence.
4. Record implementation stage separately from verified maturity, release, rights and admission. No stage promotion from names or file presence alone.
5. Produce internal inventories, relationship and reuse matrices, evidence/gap register and prioritized consolidation plan. Publish only approved sanitized summaries through AIP.
6. Reassess upon new source evidence or regressions, without changing source projects or bypassing source-owner gates.

## Implementation stage (orthogonal to maturity)
IDEA, DESIGN, PROTOTYPE, PARTIAL_IMPLEMENTATION, COMPLETE_UNQUALIFIED, QUALIFIED_IMPLEMENTATION, OPERATIONAL_SERVICE, OBSOLETE_ARCHIVED, UNKNOWN. Stages require bounded positive evidence: design specs; actual prototype result; inspected implementation; completeness against declared scope; independent qualification; running service and observed workflows; or explicit retirement/archive evidence respectively. UNKNOWN when evidence is lacking. These stages are not a replacement for cumulative maturity model v1.0. Archived does not erase historical evidence. No asset can be called operational from a provider UI or a green component test alone.

## Connectivity initiatives
Track infrastructure improvement separately from asset maturity. A read-only authenticated browser observation is not programmatic access, write, test, merge, or administration qualification. Infrastructure owners qualify connectivity; registry maintainers census, classify and reconcile. Reuse-first: inspect existing adapters, review tools, orchestration, identity and audit components before proposing new code. Respect owner-approved cost, network, identity and data constraints; never bypass tool limitations. No public exposure of internal services or actual private details through registry tasks.

## Public schema 1.2
Preserve existing repository/source_ref for compatibility when public; nullable for restricted projections. Add visibility_scope (PUBLIC_SOURCE or RESTRICTED_PROJECTION), sources (array of public-only source records), implementation_stage and evidence note. A restricted projection must have repository=null, source_ref=null, sources=[], no private evidence URL or relationship. Every record retains TA ID, admission/review/rights, gates, next gate and limitations. Schema does not certify publication or provenance; independent review remains necessary.

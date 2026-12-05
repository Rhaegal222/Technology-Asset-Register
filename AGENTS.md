# Agent instructions — public Technology Asset Register

- This repository is a public index, not an implementation workspace, private corporate knowledge base or deployment controller.
- Start each cycle with the current main HEAD, inventory, evidence policy, maturity model, operational gates and any applicable open issues. Check source-project authority before reporting or proposing a change.
- Use only authorized, public-safe sources. Never import private records, personal financial data, credentials, private URLs/addresses, customer identities, unpublished branding relationships, exploit details, raw operational logs, or undisclosed incidents. Do not fetch a private source just to create a public entry. Unknown is preferable to disclosure.
- Cite exact immutable public evidence (commit, tag, artifact digest, scoped attestation). Record observation date, scope, limitations, reviewer status and current-vs-historical distinction. Never infer test execution, independent review or deployment from documentation, CI volume or an author's claim.
- Never grant an asset a higher stage without the gate evidence in docs/MATURITY_MODEL.md. Maintain historical reported evidence separately from verified current maturity. Regressions may invalidate current gates; retain the old observation without treating it as current acceptance.
- Maintain registry/assets.json and registry/ASSETS.md together. One stable asset ID per project; components are not counted as separate products without an explicit independent boundary. Draft or unknown assets must not be marketed as validated.
- No implementation, merging, release, credential acquisition, security-gate override or access to private systems authorized by a registry task. Respect source-project rules.
- Deduplicate new issues, identify finite acceptance criteria, distinguish actual blockers from missing evidence and record exact refs. Do not assert delivery, acknowledgement or certification without evidence.
- Review added lines for public disclosure before commit. Independent acceptance and source-owner release authorization are separate. Do not change the license or visibility of other repositories.

## Mandatory asset integration protocol
Read [AIP v1.0](docs/ASSET_INTEGRATION_PROTOCOL.md) before proposing any admission, update or retirement. Use the intake and PR templates, perform deduplication and disclosure/rights review before public publication, preserve permanent IDs, distinguish admission from maturity, and update JSON, inventory, individual record and changelog atomically. Do not self-approve independent acceptance. Routine registry integration requires reviewed PR and owner/delegated approval; owner-requested documentation/bootstrap exception is scoped and recorded. No source-product changes are implied.

## Multi-provider census
Apply AIP v1.1 and docs/MULTIPROVIDER_REGISTER.md. Preserve provider-neutral TA IDs; separate internal source inventory from public projection. Do not publish private host/repo identity, ref, evidence, dependency or inferred relationship. Only authorized abstract entries, no maturity promotion from metadata. Exclude personal-data repositories from processing; use actual available tools only and never infer connectivity qualification or admin authority.

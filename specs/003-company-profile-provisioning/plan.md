# Implementation plan for Company Profile Catalog and Provisioning

**Feature** 003 · [v0.3.0 release decision](../../releases/v0.3.0.md) · [Specification](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/specs/003-company-profile-provisioning/spec.md) · [Task list](tasks.md) · [Design decision](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/openspec/changes/add-company-profile-provisioning/design.md)

## First deliverable

An engineer with an existing personal login can inspect, select and reapply only the company profiles assigned to that identity. Ship a metadata-only slice before any vault integration.

## Research and design choice

The openBenches composer reads per-user grants from a clone. That works only where everyone may read the entire source. Keep the private reader behind the company service. Reuse the alias and manifest rules from open-profiler-core, which selects openbenches before workbenches. Separate catalog visibility from the authority that admits work.

## Prerequisites and boundaries

Start from the 002 company, provider and account reference and the existing issuer, subject and client mapping. Obtain a read-only service identity per catalog. One existing publisher composes all grants, including unrelated workloads. Register new accounts with Unknown status. A new import never initializes availability.

## Implementation structure

Work in the [code leg](https://github.com/opensoft/openProfiler-code). Add `crates/open-profiler-catalog/` as a Rust workspace package named `opensoft-open-profiler-catalog`. The [task ledger](tasks.md) records the delivered paths and test targets. Use the existing status contract and audit boundaries. Keep production identities, vault references and raw evidence outside the public repositories.

Expose a transport module in this package and compose it into the hosted service in open-profiler-account-status. Inject the existing authenticated scope and decision provider through an interface so the service depends on the new package in one direction. Keep service and user audiences distinct. Enable the new routes only with explicit company configuration.

## Data model and invariants

Key a source by company and immutable revision. Bind profile IDs to one account, expected provider identity, opaque credential reference and managed root. Keep a separate verified issuer/subject to GitHub numeric ID association. The preview binds the actor, company, selection digest, source and grants generation, local fingerprints and expiry. A local receipt records applied IDs and outcomes without credential material.

## Interface contract

GET /v1/companies/{company}/profiles returns authorized pages with source revision and scoped cursor. Recheck authority on every page. Treat hidden and absent IDs identically. POST to the profiles/preview endpoint with selected IDs returns a scoped, expiring review reference. The local planner compares the proposed metadata with its own destinations. POST to profiles/apply with that reference and a request ID returns reauthorized metadata only. Recheck locally before atomic writes. Reject stale reviews and changed replays. Reconcile or stop on lost acknowledgement.

## Windows client

The optional desktop client follows the same hosted review protocol as the
headless client. The enrolled configuration chooses a distinct catalog PKCE
client and managed roots. Only authorized display fields and outcomes cross
to the UI. The native client retains the selection and server references.
Import creates no provider login. Status and launch authority remain separate.

## Delivery sequence

1. **Filter before discovery** Resolve a trusted repository per company and filter on verified issuer, subject, client and numeric GitHub identity before paging. Validate stable account references, aliases and provider mappings and reject secret-bearing catalog records. Pass SC-001 before promoting this slice.
2. **Review and apply** Bind the selected set and grant generation to a review and recheck its actor and revision before returning metadata. Compare canonical and legacy paths, protect symlinks and replace reviewed manifests atomically per profile with readiness pending. Pass SC-002 before promoting this slice.
3. **Reconcile access** Reconcile the complete authorized grant projection without dropping unrelated factory assignments or editing shared status. Retain managed markers after revocation and clear the old protected view on company change or unavailable authority. Pass SC-003 before promoting this slice.

## Catalog migration

The openBenches setup team maps company selection in `scripts/setup-profiles.py` and preview in `scripts/compose-ai-profiles.py` to the authorized response. Keep explicit personal import available. Compare manifests on native and WSL paths before any source migration.

## Recovery and rollout

Deploy catalog reads first. Compare old and new authorized sets for two companies without writing. Capture a reviewed mapping of aliases, paths, binding IDs and grants before cutover. Abort on drift. Retain a protected prior manifest and managed-root marker during rollback. Never copy stale grants back into the publisher.

## Verification walkthrough

Use two verified subjects, two tenants with colliding aliases, one personal login and a revoked profile. Inspect every response and error for a hidden sentinel. Exercise empty and unavailable sources separately. Verify a cancelled review writes nothing and reruns converge. For live onboarding capture only authorized counts, revision and non-secret result codes.

Run `cargo test -p opensoft-open-profiler-catalog --tests` from the code leg with isolated fixtures after implementing the targets. For approved live qualification use the final evidence check in [tasks.md](tasks.md). The verifier reads protected receipts and must reject missing, stale, simulated or mismatched evidence. Record an immutable revision, scope, timestamp, outcome and safe evidence reference. No live operation is authorized by this plan.

[openBenches #228](https://github.com/opensoft/openBenches/issues/228) tracks the consumer handoff. Keep the [release decision](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/releases/README.md) separate from code completion.

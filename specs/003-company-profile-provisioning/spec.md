# Company Profile Catalog and Provisioning

**Feature** `003-company-profile-provisioning` · **Published as a Windows prerelease** · [Release record](../../releases/v0.3.0.md) · Proposed 2026-12-18 · [v0.3.0 roadmap](../../releases/README.md)

[Proposal](../../openspec/changes/add-company-profile-provisioning/proposal.md) · [Design](../../openspec/changes/add-company-profile-provisioning/design.md) · [openBenches #228](https://github.com/opensoft/openBenches/issues/228) · [Quality review](checklists/requirements.md)

A new engineer can review and import the company profiles they are allowed to see, even on a machine with a working personal login. No desktop application or direct access to the full company inventory is required.

## User Scenarios & Testing

### Story 1 — See the right catalog (P1)

An engineer with two linked GitHub accounts selects company A and a verified identity. They see two authorized profiles including a paused one. Another profile and company B's similarly named account remain undiscoverable. Switching to B clears A's view before loading B. An unlinked user gets an actionable denial.

**Independent test.** Give A and B a profile named `primary`. Compare each result with the grants for the selected principal. Inspect the workstation for downloaded catalogs and denied names or emails, including after paging and errors.

### Story 2 — Apply only the reviewed changes (P1)

The engineer previews additions, updates, conflicts and removals by company and provider. They cancel, repeat, select two profiles and apply. A profile with no credential shows “Sign-in required” or “Credential pending”. A conflicting destination stays unchanged.

**Independent test.** Start with a personal login and an existing managed alias. Withdraw a grant between review and apply. Require a new preview. Rerun the accepted selection twice and compare identities, files and readiness.

### Story 3 — Reconcile a change of access (P2)

An administrator revokes one profile grant and renames another. The next lookup hides the revoked profile and the next managed attempt is denied even if its old file exists. A rename preserves the underlying account and its pause decision.

**Independent test.** Repeat with the source unreachable. Distinguish an unavailable authority from an empty set. Preserve independent local use and refuse unverified managed use.

## Functional requirements

- **FR-001** Each company SHALL choose a dedicated private catalog, authorized broker and identity issuer. Administrators control publication. Only a trusted reader may access the full source where visibility is restricted. No fixed tenant repository is required.
- **FR-002** The service SHALL authenticate the company principal and verify any linked immutable GitHub identity and required team membership server-side. A typed login, link, email or repository membership alone grants nothing. Enforce visibility before filtering, counting, paging, export and direct lookup.
- **FR-003** An account SHALL retain the [002 identity](../002-shared-account-status/spec.md) of company, provider and account reference. Each profile has a stable scoped ID, account reference, display metadata, aliases, expected provider identity, managed destination and opaque credential binding. Many profiles may reference one account. Never infer identity from a matching alias or email.
- **FR-004** Catalogs and generated manifests SHALL contain only approved metadata, policy and opaque references. Keep status authoritative in 002. Reconcile the company's complete, expiring grants through its publisher without losing other workload grants. Never import a status change from a catalog.
- **FR-005** Show a scoped difference before any write. Bind confirmation to principal, company, source revision, selection and destinations. Revalidate authorization and local state on apply. On changed input, collisions, unsafe paths or ambiguous mappings, stop the affected changes and request review. Cancellation before apply writes nothing.
- **FR-006** Apply changes atomically per profile, preserve unrelated data, report partial results and allow safe resumption. Repeated application must converge. Preserve existing names, emails, aliases, private stores and separate homes. Removing access must never turn a managed path into a personal one.
- **FR-007** Keep visibility, permission to use, status, local selection and credential readiness distinct. Never label a new manifest ready without verifying the binding. Request credential delivery separately through [004](../004-hosted-credential-broker/spec.md).

## Success criteria

- **SC-001** In the two-company test, every authorized record appears once and zero restricted records or metadata reach the client, including through guessed references.
- **SC-002** A cancelled preview or invalidated review produces zero changes. Two unchanged reruns add zero duplicates. Resolving one collision succeeds without rewriting unaffected profiles.
- **SC-003** After revocation, all affected aliases deny new managed use. An independent grant on the same account survives and reactivation restores no revoked grant.

## Dependencies and scope

This milestone delivers authorized metadata and provisioning previews. A catalog revision describes the source at review time. An access grant binds a principal to allowed actions. An import receipt records non-secret outcomes for reconciliation. Vault access, rotation and automatic account selection have separate gates. Moving a company's existing source requires its own reviewed inventory, mapping, rollback and approval.

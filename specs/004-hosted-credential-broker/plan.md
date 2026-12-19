# Implementation plan for Hosted Credential Broker and Vault Adapters

**Feature** 004 · **In qualification** [v0.4.0](../../releases/v0.4.0.md) · [Specification](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/specs/004-hosted-credential-broker/spec.md) · [Task list](tasks.md) · [Design decision](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/openspec/changes/add-hosted-credential-broker/design.md)

## First deliverable

Deliver one approved credential capability to the correct managed operation without giving the workstation vault permissions. A service-managed API binding is the first live slice.

## Research and design choice

The existing local broker returns a stored key with a bookkeeping expiry. Keep that contract separate. Reuse the openBenches broker's version, audit and conflict cases, replacing its single-host SQLite locks with durable coordination. Never import or export desktop login files. Restrict initial use to a gateway, an approved delegated token or per-device sign-in.

## Prerequisites and boundaries

Require the 003 binding and the 002 authoritative decision for the original authenticated subject and client. A service principal cannot substitute its own grant. Validate the service audience and use a reviewed on-behalf-of exchange or co-located authorization component. Refuse delivery when caller scope cannot be represented.

## Implementation structure

Work in the [code leg](https://github.com/opensoft/openProfiler-code). Add `crates/open-profiler-vault/` as a Rust workspace package named `opensoft-open-profiler-vault`. Its paths and test targets are under review in [code PR #18](https://github.com/opensoft/openProfiler-code/pull/18). Use the existing status contract and audit boundaries. Keep production identities, vault references and raw evidence outside the public repositories.

Expose a transport module in this package and compose it into the hosted service in open-profiler-account-status. Inject the existing authenticated scope and decision provider through an interface so the service depends on the new package in one direction. Keep service and user audiences distinct. Enable the new routes only with explicit company configuration.

## Data model and invariants

Store binding, account, approved mode and allowlisted secret locator on the server. Uniquely constrain company, binding and operation ID. Persist expected generation, request fingerprint, fence, opaque vault version and disposition. Separate an append-only redacted audit and immutable committed pointer. Support PostgreSQL, MariaDB and MySQL with conditional updates, explicit transactions and tested rollback migrations.

## Interface contract

POST /v1/companies/{company}/bindings/{binding}/use accepts operation ID, kind and expected account. Resolve policy and admission server-side immediately before release. Return an operation-bound gateway handle or protected handoff result, never a secret in the ordinary response. Publish accepts a source reference and expected generation through an independent grant. An identical repeat resolves disposition only. A changed replay conflicts. Handles are single-use, short-lived and audience-bound. Recheck before redemption.

The current service uses a co-located 002 check and executes the operation
through a fixed HTTPS gateway. No handle leaves the service. The embedded
gateway library separately tests expiry and single redemption. The hosted
writer accepts only metadata references for publish and reconciliation.
Use, view, publish and maintain require independent grants. A missing,
expired or changed policy closes the path.

## Delivery sequence

1. **Authorize one binding** Resolve server-owned references and trusted caller context, reject arbitrary locations and recheck scoped 002 decisions immediately before delivery. Add a version-addressed Azure Key Vault adapter with managed or workload identity and a protected gateway handoff. Pass SC-001 before promoting this slice.
2. **Publish and reconcile** Implement the operation journal, version uniqueness and transaction boundaries for PostgreSQL and MySQL-family engines. Reconcile uncertain versions, reject altered replays and fence late publication including after restart. Pass SC-002 before promoting this slice.
3. **Protect and audit** Audit dispositions with safe actor and operation references, protecting hidden IDs and restricting audit reads. Enforce desktop file exclusion and atomic, permission-preserving writes only for approved provider stores. Pass SC-003 before promoting this slice.

## Vault migration

Use `credential-broker/core.py` and the denied and interrupted cases in `devcontainer.test/test-company-credential-sync.py` as behavioral inputs. Keep the local CLI custody store independent. Confirm the existing status endpoints never accept credential bodies.

## Recovery and rollout

Journal intent before the external write. After timeout, correlate the vault operation with the expected predecessor and immutable version. Publish only through a fenced compare-and-set. A stale worker cannot expose a late version. Quarantine ambiguous cases. Read by committed version, never latest. Start with one active writer. Roll back by disabling delivery and reconciling pending entries before restoring metadata. Never reopen direct vault access.

## Verification walkthrough

Exercise a four-role matrix against an isolated vault and verify clients and CPC have no vault roles. Simulate timeout between external acceptance and commit on every database. Scan outputs using synthetic markers. Check restricted Unix modes and Windows ACL preservation for approved local writes. Verify that copied keys retain a separate rotation obligation.

Run `cargo test -p opensoft-open-profiler-vault --tests` from the code leg with isolated fixtures after implementing the targets. Use isolated PostgreSQL, MariaDB and MySQL instances for the mandatory matrix. For approved live qualification use the final evidence check in [tasks.md](tasks.md). The verifier reads protected receipts and must reject missing, stale, simulated or mismatched evidence. Record an immutable revision, scope, timestamp, outcome and safe evidence reference. No live operation is authorized by this plan.

[openBenches #226](https://github.com/opensoft/openBenches/issues/226) tracks the consumer handoff. Keep the [release decision](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/releases/README.md) separate from code completion.

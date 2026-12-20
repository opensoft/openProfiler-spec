# Hosted Credential Broker and Vault Adapters

**Feature** `004-hosted-credential-broker` · **In qualification** · proposed 2026-12-18 · [v0.4.0 roadmap](../../releases/README.md)

[Proposal](../../openspec/changes/add-hosted-credential-broker/proposal.md) · [Design](../../openspec/changes/add-hosted-credential-broker/design.md) · [openBenches #226](https://github.com/opensoft/openBenches/issues/226) · [Quality review](checklists/requirements.md)

A company can provision a supported credential to a specific engineer or workload without giving that consumer vault access. A managed request must identify exactly what is being used, by whom and for which operation.

## User Scenarios & Testing

### Story 1 — Use one approved credential (P1)

An engineer selects an active profile from [003](../003-company-profile-provisioning/spec.md). The broker verifies the provider account and supplies the least powerful supported access to the isolated runtime. The engineer can use it without browsing company secrets.

**Independent test.** Use separate reader, user, publisher and maintainer principals. Try another company's binding, an unapproved mode, an incorrect provider identity and a paused account. Verify no credential is released for any denied request.

### Story 2 — Publish and recover a version (P1)

A publisher replaces a credential after a confirmed provider login. A second publisher submits an older version. The first loses its acknowledgement and retries. Both can learn the disposition without exposing either secret.

**Independent test.** Interrupt after the vault accepts a write and before the broker records it. Restart, reconcile the operation and repeat it. Confirm a single accepted version and a visible conflict for the stale writer.

### Story 3 — Diagnose a failed delivery (P2)

A maintainer sees which binding failed, the stage and a safe correlation reference. During an outage the previous local file remains intact. The user receives an actionable, redacted result.

**Independent test.** Deny vault access, return a malformed value and interrupt local replacement. Compare protected files, permissions, audit and all user-facing outputs with their pre-test state.

## Functional requirements

- **FR-001** Each binding SHALL associate one company, validated account, approved authentication mode and permitted delivery policy with a protected store reference. Resolve references server-side. Reject arbitrary vault addresses, paths or secret names supplied by consumers. Aliases of one binding share a version history.
- **FR-002** Independently enforce view, use, publish and maintain grants per binding and principal. Account status management confers no credential rights. For use, verify current scope and fresh [002 admission](../002-shared-account-status/contracts/account-status-v1.md) for the exact pending operation, including before release after a wait. Reject stale, unknown, paused, revoked, unavailable and mismatched decisions. No cached or direct-vault bypass.
- **FR-003** Authenticate the caller and broker separately over a protected channel. Start with company-scoped Azure Key Vault access via a managed or workload identity. Restrict the service to the required vault operations. Neither clients nor CPC require vault roles. Keep versioned secrets in the vault. Persist only metadata, opaque versions, decisions and redacted audit in service databases.
- **FR-004** Permit only explicitly approved provider modes. Prefer delegated access or gateway execution. Where native materialization is permitted, deliver only to the approved protected store after identity, shape and expiry checks. Reject unsafe destinations, preserve restrictive permissions and unrelated records, and replace atomically. No secret in UI, ordinary CLI output, arguments, telemetry, diagnostics, manifests or Git.
- **FR-005** Version each publication against its expected predecessor and unique operation identity. Reject changed replays and stale writes. Reconcile uncertain commits against the vault before exposing a version or retrying. Serialize competing writers across all enabled instances. Keep unresolved versions unavailable and provide a recoverable conflict.
- **FR-006** Record principal, company, binding, action, outcome, time, version where applicable and correlation reference for allowed and denied operations. Restrict audit access. Distinguish access refusal, reauthentication, unavailable authority, invalid identity, conflict and provider failure without disclosing hidden bindings.
- **FR-007** A provider key remains reusable until the provider enforces rotation or expiry. Never describe a local lease as provider revocation. Preserve the [local broker contract](../../docs/broker-cli.md) separately. Explicit personal recovery remains available for independent profiles only.

## Success criteria

- **SC-001** A granted user completes the approved operation with zero direct vault grants. Every negative case in the four-role matrix releases zero credential bytes. The next attempt after withdrawal is refused.
- **SC-002** Two competing writers and a lost acknowledgement yield one accepted successor, a consistent version after restart and no duplicate publications.
- **SC-003** Synthetic secret markers occur only in the approved storage and protected transfer path. Across each failure case the prior local credential and unrelated entries remain byte-identical. Every attempt has a redacted disposition.

## Dependencies and scope

A credential version is a distinct durable generation. A delivery permission defines whether the runtime may receive an approved credential or must use a gateway. [006](../006-credential-lifecycle/spec.md) owns renewal and offboarding. Qualification requires a real approved vault and provider mode. Additional vaults and multi-host operation need separate evidence.

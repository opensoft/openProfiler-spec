# Credential Synchronization, Renewal and Revocation

**Feature** `006-credential-lifecycle` · **Proposed** 2026-12-18 · [v0.6.0 roadmap](../../releases/README.md)

[Proposal](../../openspec/changes/add-credential-lifecycle/proposal.md) · [Design](../../openspec/changes/add-credential-lifecycle/design.md) · [openBenches #226](https://github.com/opensoft/openBenches/issues/226) · [Quality review](checklists/requirements.md)

Engineers can use approved managed profiles across multiple devices without competing refresh attempts or an unexpected overwrite during a session. Administrators can see when a provider needs an attended login and exactly what access revocation achieved.

## User Scenarios & Testing

### Story 1 — Renew once across machines (P1)

Two machines and the CPC maintenance worker see the same credential nearing expiry. Only the designated authority renews it. Both idle machines observe the same accepted generation. An active session finishes with its current protected file intact.

**Independent test.** Simultaneously request refresh from all three participants, delay the provider response, lose one acknowledgement and restart the worker. Count provider refreshes and compare the generation on both machines before and after the session closes.

### Story 2 — Resolve an ambiguous result (P1)

The provider may have consumed a rotating token before the connection failed. A second worker cannot safely repeat it. The operator can distinguish a recoverable pending publication from a need for new consent.

**Independent test.** Inject failure before dispatch, after provider acceptance and after vault commit. Use the provider's supported reconciliation path where possible. Otherwise require a new authorized login. Verify that an older local copy never replaces a confirmed newer generation.

### Story 3 — Pause, sign out or revoke (P1)

A manager pauses an account. Existing admitted work finishes and no new use begins. After reactivation a user explicitly signs out on one workstation. An administrator separately removes another user's grant. Synchronization must neither undo sign-out nor restore the revoked user's access.

**Independent test.** Repeat with one workstation offline and with an already delivered static key. Verify the next online access check and the distinct offboarding record for any provider-side action still pending.

## Functional requirements

- **FR-001** Record a qualification decision per provider and authentication mode. Allow independent device sign-ins, approved portable credentials, exclusive broker refresh or gateway-only access as supported. Default unverified sharing to disabled. A native client that can independently rotate a shared token is ineligible for broker-exclusive refresh.
- **FR-002** Calculate maintenance from validated expiry, provider rules and configured safety margin. Distinguish health probes from renewal. Missing expiry, unsupported renewal, consent or MFA requirements yield an explicit operator action. CPC uses a dedicated maintain grant and no direct vault login.
- **FR-003** Serialize login publication, renewal and replacement per binding and current version across clients and workers. Reject late writers after loss of ownership. Record an operation identity before dispatch. Do not repeat a possibly consumed refresh or replay user work on an ambiguous failure. Reconcile with the provider and [004](../004-hosted-credential-broker/spec.md) or require verified reauthentication.
- **FR-004** Recheck permissions before publication, delivery and use. A pause prevents new managed work and delivery. Background renewal during pause requires explicit company policy and independent maintenance authority. It cannot reactivate the account. Revoked or expired authority prevents further privileged action.
- **FR-005** Compare the expected account, local fingerprint and remote generation on startup, resume, managed launch, successful login and periodic checks. Protect active homes with a local lease. Defer changes while in use, revalidate after waiting and apply atomically. Preserve divergent files pending explicit resolution. Never silently adopt a changed account.
- **FR-006** Record sign-out locally until explicit re-enrollment. Offboarding removes applicable grants, invalidates outstanding broker permissions and schedules authorized cleanup of managed copies. Track disconnected clients and provider revocation or key rotation independently. Never report a copied key invalidated solely because broker access ended.
- **FR-007** Expose last successful sync, version, pending action, expiry when known, retry eligibility and redacted audit. Bound retries for known safe failures. Unavailable authority blocks new managed use even when a credential remains present. Preserve unrelated companies and personal sessions.

## Success criteria

- **SC-001** Under three simultaneous triggers there is one provider exchange and one accepted successor per due generation. No active file changes under lease. Two idle devices converge by the next successful check.
- **SC-002** Across the three interruption points there are zero repeated ambiguous refreshes, stale overwrites or replayed user commands. Each case reaches a reconciled generation or an explicit recovery state.
- **SC-003** Pausing blocks all new managed uses. A revoked grant stays denied after reactivation. Repeated polling never restores a signed-out session. Pending offline cleanup and unrotated provider keys stay visible until verified.
- **SC-004** For every advertised mode, approved live evidence covers expiry or rotation, identity verification, maintenance permissions, recovery and revocation. Record unsupported Claude and Codex modes separately with a safe sign-in path.

## Dependencies and scope

A generation identifies accepted credential material. A lease protects an in-use store. A renewal attempt records ownership, expected generation and disposition. [002](../002-shared-account-status/spec.md) controls availability. A provider outage, quota observation or expired credential cannot edit that decision. This feature gives no authority to share an otherwise ineligible subscription.

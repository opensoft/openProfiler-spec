# Headless CLI, SDK and openBenches Integration

**Feature** `007-headless-openbenches-integration` · **Proposed** 2026-12-18 · [v0.7.0 roadmap](../../releases/README.md)

[Proposal](../../openspec/changes/add-headless-openbenches-integration/proposal.md) · [Design](../../openspec/changes/add-headless-openbenches-integration/design.md) · [openBenches #229](https://github.com/opensoft/openBenches/issues/229) · [Quality review](checklists/requirements.md)

An engineer can install openBenches 1.8, select their company and use authorized Claude, Codex and AI API connections from a workstation or bench without installing openProfiler Desktop. The same policy applies to every supported managed entry point.

## User Scenarios & Testing

### Story 1 — Set up a clean workstation (P1)

The engineer verifies their company connection, signs in and links a verified GitHub identity where required. They preview their authorized profiles and API connections, select a subset and see the outcome per item. No direct company vault login is needed.

**Independent test.** Repeat on a machine with a personal login. Cancel once. Interrupt after the first selection succeeds and resume. Deny one credential. Verify the installed profile remains distinct from the pending one and both runs preserve the personal identity.

### Story 2 — Launch concurrent profiles (P1)

An engineer runs `pclaude` and `pcodex` using isolated managed profiles while a personal session remains active. A colleague pauses an account from openProfiler. New managed starts on its aliases fail on the host and in a recreated bench. Other accounts remain available.

**Independent test.** Pause while a second launch waits for the profile lock. Remove the sync helper, disable polling, disconnect the authority and try a stale local credential. Each case blocks managed launch. Reactivate, restore the authority and verify a real provider operation without changing the default home.

### Story 3 — Upgrade and roll back (P1)

An administrator upgrades the pinned client and tests an incompatible artifact. Setup explains the failure and preserves the last verified installation. A rollback maintains company restrictions and continues to recognize legacy profiles.

**Independent test.** Include two companies, conflicting old and new manifests, one revoked binding and an unrelated personal connection. Recreate a bench, roll back the supported version and compare data, active sessions and permissions.

## Functional requirements

- **FR-001** openProfiler SHALL publish a versioned, noninteractive CLI and SDK contract for capabilities, authentication state, scoped discovery, preview, apply, credential readiness, connection test, launch admission, synchronization and logout. Define structured results and machine-readable failure reasons. Expose no reusable secrets via arguments, normal output or logs. An attended browser step may be required for sign-in.
- **FR-002** openBenches SHALL pin an immutable release and source revision with independently verifiable artifact digests, supported platforms and contract range. Verify before installation and activation on the host and in images. Refuse unknown capabilities, mismatched artifacts, unsupported platforms and incompatible versions. Never fetch a floating release.
- **FR-003** openBenches owns setup, company connection selection, device registration, SSH trust, wrapper invocation and image packaging. openProfiler owns [catalogs](../003-company-profile-provisioning/spec.md), [credential delivery](../004-hosted-credential-broker/spec.md), [connections](../005-api-connection-management/spec.md), [lifecycle](../006-credential-lifecycle/spec.md) and provider store rules. Preserve the device service when separating the old broker.
- **FR-004** Distinguish company authentication, optional source linking, provider readiness, connection health and account status. Review and cancel before writing. Offer company import even with existing credentials. Support multiple companies and independent personal profiles. Preserve explicit direct recovery for unmanaged profiles without allowing it to bypass company policy.
- **FR-005** Check the managed binding independently of the background sync setting. After any wait or interactive step, require fresh [002 admission](../002-shared-account-status/contracts/account-status-v1.md) immediately before actual use. Validate the selected account and destination. Missing helpers, broken mappings, denied or unavailable authority and unknown status block managed starts. Never downgrade a managed path to local.
- **FR-006** Preserve concurrent isolated provider homes and aliases. Do not switch the desktop default, terminate a session or overwrite an in-use credential. Apply the same rule to host and image launchers, including enabled OpenCode routes. A wrapper controls launches only. Claim per-turn enforcement only for a cooperating client or gateway checking every dispatched turn and reselection.
- **FR-007** Prefer the canonical manifest with legacy fallback only when absent. Flag divergent copies for review. Preserve identities, paths, permissions and unrelated data through migration, retries and rollback. Keep one active writer per managed binding. An incompatible rollback must disable managed launches safely.
- **FR-008** Publish reproducible compatibility and qualification evidence for each supported consumer, platform, provider mode and enforcement boundary. Remove duplicate legacy behavior only after rollback and feature parity pass. Keep 1.6.2 direct recovery and 1.7 device trust independent.

## Success criteria

- **SC-001** Clean and existing-login installations complete without a desktop dependency or direct vault rights. All selected items have accurate results. Reruns create zero duplicates. Cancellation changes no profiles.
- **SC-002** On every claimed host and recreated image, paused, revoked and unavailable cases start zero new managed processes or requests. After reactivation each approved, ready Claude, Codex and OmniRoute path completes a real operation. Concurrent personal and unrelated managed sessions retain their identities.
- **SC-003** An altered artifact and unsupported contract activate zero times. Upgrade and rollback preserve all pre-existing independent files and grant boundaries. Existing device registration and directional SSH checks still pass.
- **SC-004** [#226](https://github.com/opensoft/openBenches/issues/226), [#228](https://github.com/opensoft/openBenches/issues/228) and [#229](https://github.com/opensoft/openBenches/issues/229) have evidence for the same compatible release set. Fixtures alone cannot close live gates.

## Dependencies and scope

The release manifest identifies approved artifacts. The compatibility record names the tested openProfiler and openBenches revisions, platform, provider modes, enforcement limits and rollback result. v0.7.0 is a proposed integration candidate. openBenches 1.8 selects the actual qualified immutable release. Peer-to-peer workstation import and automated quota routing are separate work.

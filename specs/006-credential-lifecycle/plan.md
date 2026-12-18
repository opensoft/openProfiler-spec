# Implementation plan for Credential Synchronization, Renewal and Revocation

**Feature** 006 · **Proposed milestone** v0.6.0 · [Specification](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/specs/006-credential-lifecycle/spec.md) · [Task list](tasks.md) · [Design decision](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/openspec/changes/add-credential-lifecycle/design.md)

## First deliverable

Coordinate workstation synchronization and CPC maintenance without duplicate provider rotations, overwritten sessions or accidental restoration after logout.

## Research and design choice

The openBenches sync agent has local leases and remote version checks. A file lock cannot coordinate independent hosts or prevent a native client from consuming a rotating token. Qualify modes independently. For an uncooperative client choose an independent device login or gateway, and disable shared refresh.

## Prerequisites and boundaries

Require 004 durable publication and the 003 managed markers. Use 005 for gateway delivery only. Maintenance authority is distinct from use. Pause blocks new delivery. Default to no renewal while paused unless an explicit policy allows maintenance. No maintenance operation may grant use or reactivate an account.

## Implementation structure

Work in the [code leg](https://github.com/opensoft/openProfiler-code). Add `crates/open-profiler-lifecycle/` as a Rust workspace package named `opensoft-open-profiler-lifecycle`. Its paths and test targets below are proposed. Use the existing status contract and audit boundaries. Keep production identities, vault references and raw evidence outside the public repositories.

Expose a transport module in this package and compose it into the hosted service in open-profiler-account-status. Inject the existing authenticated scope and decision provider through an interface so the service depends on the new package in one direction. Keep service and user audiences distinct. Enable the new routes only with explicit company configuration.

## Data model and invariants

Key a renewal by binding and generation. Persist due time, mode, owner fence, last verified generation, action ID and disposition. Use pending, dispatched, reconciliation-required, committed and login-required states. Record device-local fingerprints and an explicit logout marker separately from the server's revocation ledger. Keep broker withdrawal, provider invalidation and each device cleanup independent.

## Interface contract

POST /v1/companies/{company}/bindings/{binding}/maintain accepts an action ID and expected generation from a maintenance principal. It returns disposition and next safe action. A sync read supplies opaque generation and permitted next step. Do not send refresh tokens to CPC. Distinguish safe pre-dispatch retries from an uncertain post-dispatch result. A lease timeout cannot authorize repeating an uncertain exchange.

## Delivery sequence

1. **Renew once** Classify approved provider modes and compute renewal windows with separate health checks, bounded jitter and explicit consent states. Serialize renewals per generation, authenticate CPC as maintain-only and defer active stores until their lease clears. Pass SC-001 before promoting this slice.
2. **Recover after interruption** Journal ownership and dispatch intent, reconcile provider and vault results and reject stale completion. Detect changed local identity or fingerprint, pause on conflict and permit only safe retries or verified reauthentication. Pass SC-002 before promoting this slice.
3. **Offboard and report** Keep pause, broker revocation, explicit logout and provider invalidation separate, including cleanup acknowledgements. Expose redacted diagnostics for pending cleanup, token rotation, expired grants and operator action without silent recovery. Pass SC-003, SC-004 before promoting this slice.

## Maintenance cutover

Drain the old maintenance writer in `credential-broker/cpc.py` before enabling its replacement. Qualify the new adapter with `scripts/credential_sync_client.py` against two devices. Preserve the existing login and publication protocol until rollback is rehearsed.

## Recovery and rollout

Persist dispatch intent before a provider call. Reconcile provider status and the immutable vault version before publishing under the current fence. Reject late writers. If acceptance cannot be determined require a fresh authorized login. After an active local lease ends, compare identity, permissions and local fingerprint again. Roll back by draining maintenance workers, retaining pending records and keeping tombstones. Never restore a consumed token from backup.

## Verification walkthrough

Run two simulated workstations and a CPC worker with a controllable clock. Crash before dispatch, after exchange and after vault write. Test MFA, missing expiry, device logout, offline revocation and an active lease. Repeat each advertised mode in approved provider QA. Record unsupported Claude and Codex modes explicitly.

Run `cargo test -p opensoft-open-profiler-lifecycle --tests` from the code leg with isolated fixtures after implementing the targets. For approved live qualification use the final evidence check in [tasks.md](tasks.md). The verifier reads protected receipts and must reject missing, stale, simulated or mismatched evidence. Record an immutable revision, scope, timestamp, outcome and safe evidence reference. No live operation is authorized by this plan.

[openBenches #226](https://github.com/opensoft/openBenches/issues/226) tracks the consumer handoff. Keep the [release decision](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/releases/README.md) separate from code completion.

# Implementation plan for Headless CLI, SDK and openBenches Integration

**Feature** 007 · **Proposed milestone** v0.7.0 · [Specification](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/specs/007-headless-openbenches-integration/spec.md) · [Task list](tasks.md) · [Design decision](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/openspec/changes/add-headless-openbenches-integration/design.md)

## First deliverable

Qualify one immutable openProfiler candidate in openBenches 1.8. The workstation installer and recreated bench use the same headless contract. Do not require openProfiler Desktop or switch a user's default provider home.

## Research and design choice

The current wrappers call an optional synchronization hook. A disabled sync agent or absent helper can bypass an optional check. Classify managed roots before invoking optional code. The current hook can wait for a lease after checking authorization. Move the final admission check after the wait. Use one shared source for the host and image adapter and test their parity.

## Prerequisites and boundaries

Use 002 for current status, 003 for the authorized preview, 004 for access, 005 for connection policy and 006 for recovery. Contract fixtures can start earlier. The assembly publishes a digest-bound candidate before consumer qualification. #228 owns onboarding, #226 owns provider and CPC evidence, #229 decides whether to promote that same candidate.

## Implementation structure

Work in the [code leg](https://github.com/opensoft/openProfiler-code). Add `crates/open-profiler-client/` as a Rust workspace package named `opensoft-open-profiler-client`. Its paths and test targets below are proposed. Use the existing status contract and audit boundaries. Keep production identities, vault references and raw evidence outside the public repositories.

Ship the SDK and headless binary from the same versioned package. Use an independently trusted assembly manifest to check the artifact before installation. Include the supported contract range in capability discovery.

## Data model and invariants

A release manifest binds release, source commit, target platform, contract range and verified artifact digest. A local managed registry maps stable accounts and approved roots independently of sync. A launch receipt binds operation, subject, account, requested action and outcome. Never persist an allow for reuse. A compatibility record maps the client, consumer, image and supported enforcement boundary.

## Interface contract

Expose the same v1 operations through an SDK and a CLI with machine-readable capabilities, auth state, profiles, preview, apply, readiness, test, launch, sync and logout. Require explicit company and profile references and a unique operation ID. Return a versioned envelope with disposition, safe correlation reference, per-item results and retry class. Missing capability, denied, login required, stale review, conflict, unavailable, partial and cancelled outcomes remain distinguishable. Never print provider secrets.

## Delivery sequence

1. **Install and provision** Implement shared typed SDK operations and the headless entry point with version negotiation and protected credential handoff. Verify platform and pinned artifact compatibility, support explicit company selection and preserve personal stores. Pass SC-001 before promoting this slice.
2. **Enforce managed starts** Resolve managed roots before optional code, acquire the isolated lease and recheck exact admission after waiting. Expose launch and turn capabilities separately and preserve isolated Claude, Codex and OpenCode state. Pass SC-002 before promoting this slice.
3. **Promote or roll back** Stage and recover the last compatible client, capture migration conflicts and protect managed markers on rollback. Validate the release evidence matrix and reject mixed candidate digests, unsupported platforms or fabricated live outcomes. Pass SC-003, SC-004 before promoting this slice.

## Downstream work in openBenches

Use the following order in the consumer repository. Keep consumer changes in that repository and coordinate the matching upstream contract tests here.

1. **#228** Connect `scripts/setup-profiles.py` and `scripts/setup-ai-profiles.sh` to the pinned preview and apply calls. Include personal login, denial, cancellation and partial recovery fixtures.
2. **#226** Adapt `scripts/credential_sync_client.py` to the broker and maintenance contract. Retain `credential-broker/devices.py` and its 1.7 registration routes when separating credential endpoints. Exercise approved provider modes and directional SSH before removing any old route.
3. **#229** Update `scripts/lib/company-profile-sync.sh`, `scripts/claude-profile`, `scripts/codex-profile`, `scripts/opencode-profile`, their `base-image/files/` copies and `base-image/Dockerfile`. Refuse managed launches when the helper is missing. Test a recreated image with the same digest lock as the workstation.
4. **Release owner** Build and verify platform artifacts from the pinned source through the openProfiler assembly. Install the candidate in an isolated rehearsal first. Compare the full evidence record before promoting the exact tested bytes. A rebuild invalidates the corresponding evidence.

## Recovery and rollout

Verify trusted release metadata, platform, digest and capability range before installation. Stage updates beside the last verified artifact. Enable exactly one writer. Restore the previous compatible client on failure, keeping managed markers and grants authoritative. Refuse an incompatible downgrade. Rehearse divergent manifests and preserve default homes, personal sessions, SSH registration and device trust.

## Verification walkthrough

Run clean and existing-login setup, partial resume, two concurrent aliases, a pause while waiting, missing helper, disconnected authority and recreated bench. Require a successful Claude, Codex and OmniRoute operation after authorized reactivation. Distinguish wrapper launch checks from new turns in cooperating runtimes. Retest on each supported platform, including rollback.

Run `cargo test -p opensoft-open-profiler-client --tests` from the code leg with isolated fixtures after implementing the targets. For approved live qualification use the final evidence check in [tasks.md](tasks.md). The verifier reads protected receipts and must reject missing, stale, simulated or mismatched evidence. Record an immutable revision, scope, timestamp, outcome and safe evidence reference. No live operation is authorized by this plan.

[openBenches #229](https://github.com/opensoft/openBenches/issues/229) tracks the consumer handoff. Keep the [release decision](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/releases/README.md) separate from code completion.

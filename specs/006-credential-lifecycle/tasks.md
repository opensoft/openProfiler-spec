# Implementation tasks for Credential Synchronization, Renewal and Revocation

[Plan](plan.md) · [Requirements](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/specs/006-credential-lifecycle/spec.md) · **Pending implementation**

Task IDs are local to 006. Resolve paths and run commands from openProfiler-code. The proposed package and test targets are created by these tasks. Work in order. Within each story, capture the failing behavior in a fixture first, then make it pass. For each failing case, run the listed command without `--no-run` as well. Confirm a failed assertion for the missing behavior, then require a passing rerun after implementation. A compile failure alone is insufficient. The final evidence checks cover the full feature.

## Foundation

- [ ] T001 [O] Register the workspace package, include locked tests and Clippy in CI and add the minimum library dependencies for credential lifecycle and CPC coordination — files: `.github/workflows/ci.yml`, `Cargo.toml`, `Cargo.lock`, `crates/open-profiler-lifecycle/Cargo.toml`, `crates/open-profiler-lifecycle/src/lib.rs` — verify: `cargo check -p opensoft-open-profiler-lifecycle`

- [ ] T002 [S] Build synthetic fixtures and a negative control for credential lifecycle and CPC coordination that detects accidental secret output — files: `crates/open-profiler-lifecycle/tests/support/`, `crates/open-profiler-lifecycle/tests/fixtures.rs` — verify: `cargo test -p opensoft-open-profiler-lifecycle --test fixtures`

## Story 1 — Renew once

FR-001, FR-002, FR-003, FR-005 → SC-001 · Starts after T002.

- [ ] T003 [US1] [S] Race two clients and CPC with one expiring binding and an in-use local store. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-lifecycle/tests/contenders.rs` — verify: `cargo test -p opensoft-open-profiler-lifecycle --test contenders --no-run`

- [ ] T004 [US1] [O] Classify approved provider modes and compute renewal windows with separate health checks, bounded jitter and explicit consent states — files: `crates/open-profiler-lifecycle/src/mode.rs`, `crates/open-profiler-lifecycle/src/schedule.rs`, `crates/open-profiler-lifecycle/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-lifecycle --test contenders`

- [ ] T005 [US1] [O] Serialize renewals per generation, authenticate CPC as maintain-only and defer active stores until their lease clears — files: `crates/open-profiler-lifecycle/src/worker.rs`, `crates/open-profiler-lifecycle/src/lease.rs`, `crates/open-profiler-lifecycle/src/lib.rs`, `crates/open-profiler-lifecycle/tests/convergence.rs` — verify: `cargo test -p opensoft-open-profiler-lifecycle --test convergence`

- [ ] T006 [US1] [S] Verify one exchange and one committed generation, no active-home writes and convergence on the next successful idle check. Include a positive control and denial assertions — files: `crates/open-profiler-lifecycle/tests/convergence.rs`, `crates/open-profiler-lifecycle/tests/support/` — verify: `cargo test -p opensoft-open-profiler-lifecycle --test convergence`

## Story 2 — Recover after interruption

FR-003, FR-005, FR-007 → SC-002 · Starts after T006.

- [ ] T007 [US2] [S] Fail before dispatch, after provider acceptance and after the vault commits. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-lifecycle/tests/interrupt.rs` — verify: `cargo test -p opensoft-open-profiler-lifecycle --test interrupt --no-run`

- [ ] T008 [US2] [O] Journal ownership and dispatch intent, reconcile provider and vault results and reject stale completion — files: `crates/open-profiler-lifecycle/src/recover.rs`, `crates/open-profiler-lifecycle/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-lifecycle --test interrupt`

- [ ] T009 [US2] [O] Detect changed local identity or fingerprint, pause on conflict and permit only safe retries or verified reauthentication — files: `crates/open-profiler-lifecycle/src/sync.rs`, `crates/open-profiler-lifecycle/src/lib.rs`, `crates/open-profiler-lifecycle/tests/resume.rs` — verify: `cargo test -p opensoft-open-profiler-lifecycle --test resume`

- [ ] T010 [US2] [S] Assert zero repeated uncertain exchanges, replayed user requests or stale overwrites under restart and failover. Include a positive control and denial assertions — files: `crates/open-profiler-lifecycle/tests/resume.rs`, `crates/open-profiler-lifecycle/tests/support/` — verify: `cargo test -p opensoft-open-profiler-lifecycle --test resume`

## Story 3 — Offboard and report

FR-001, FR-004, FR-006, FR-007 → SC-003, SC-004 · Starts after T010.

- [ ] T011 [US3] [S] Revoke an offline identity while another device is signed out, then reactivate the account. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-lifecycle/tests/offboarding.rs` — verify: `cargo test -p opensoft-open-profiler-lifecycle --test offboarding --no-run`

- [ ] T012 [US3] [O] Keep pause, broker revocation, explicit logout and provider invalidation separate, including cleanup acknowledgements — files: `crates/open-profiler-lifecycle/src/withdraw.rs`, `crates/open-profiler-lifecycle/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-lifecycle --test offboarding`

- [ ] T013 [US3] [O] Expose redacted diagnostics for pending cleanup, token rotation, expired grants and operator action without silent recovery — files: `crates/open-profiler-lifecycle/src/diagnostics.rs`, `crates/open-profiler-lifecycle/src/lib.rs`, `crates/open-profiler-lifecycle/tests/revocation.rs` — verify: `cargo test -p opensoft-open-profiler-lifecycle --test revocation`

- [ ] T014 [US3] [S] Verify no polling restores logout, no revoked alias resumes and unsupported refresh modes stay disabled. Include a positive control and denial assertions — files: `crates/open-profiler-lifecycle/tests/revocation.rs`, `crates/open-profiler-lifecycle/tests/support/` — verify: `cargo test -p opensoft-open-profiler-lifecycle --test revocation`

## Integration

- [ ] T015 [O] Expose the maintenance and sync endpoints and connect the authorized worker scheduler. Verify denied maintenance cannot trigger provider activity — files: `crates/open-profiler-lifecycle/src/http.rs`, `crates/open-profiler-lifecycle/src/lib.rs`, `crates/open-profiler-account-status/Cargo.toml`, `crates/open-profiler-account-status/src/http.rs`, `crates/open-profiler-account-status/src/main.rs`, `crates/open-profiler-account-status/tests/maintenance_http.rs`, `Cargo.lock` — verify: `cargo test -p opensoft-open-profiler-account-status --test maintenance_http`

## Release qualification

Requires T015 and all three stories. Use an approved external evidence directory for the last task. A passing fixture test cannot substitute for that receipt.

- [ ] T016 [O] Build a receipt verifier with negative tests for missing evidence, mixed revisions and synthetic results. Run the full suite — files: `crates/open-profiler-lifecycle/src/bin/verify-lifecycle-evidence.rs`, `crates/open-profiler-lifecycle/tests/evidence.rs` — verify: `cargo test -p opensoft-open-profiler-lifecycle --tests`

- [ ] T017 [O] Verify actual expiry, provider identity, rotation, withdrawal and CPC denial boundaries per declared provider mode and report outstanding cleanup. Record only redacted compatibility and decision references — files: `crates/open-profiler-lifecycle/qualification.md` — verify: `cargo run -p opensoft-open-profiler-lifecycle --bin verify-lifecycle-evidence -- --require-live --evidence "$OPENPROFILER_EVIDENCE" --record crates/open-profiler-lifecycle/qualification.md`

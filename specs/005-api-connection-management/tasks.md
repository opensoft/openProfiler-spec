# Implementation tasks for API Connection Management

[Plan](plan.md) · [Requirements](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/specs/005-api-connection-management/spec.md) · **Pending implementation**

Task IDs are local to 005. Resolve paths and run commands from openProfiler-code. The proposed package and test targets are created by these tasks. Work in order. Within each story, capture the failing behavior in a fixture first, then make it pass. For each failing case, run the listed command without `--no-run` as well. Confirm a failed assertion for the missing behavior, then require a passing rerun after implementation. A compile failure alone is insufficient. The final evidence checks cover the full feature.

## Foundation

- [ ] T001 [O] Register the workspace package, include locked tests and Clippy in CI and add the minimum library dependencies for AI connection policy and diagnostics — files: `.github/workflows/ci.yml`, `Cargo.toml`, `Cargo.lock`, `crates/open-profiler-connections/Cargo.toml`, `crates/open-profiler-connections/src/lib.rs` — verify: `cargo check -p opensoft-open-profiler-connections`

- [ ] T002 [S] Build synthetic fixtures and a negative control for AI connection policy and diagnostics that detects accidental secret output — files: `crates/open-profiler-connections/tests/support/`, `crates/open-profiler-connections/tests/fixtures.rs` — verify: `cargo test -p opensoft-open-profiler-connections --test fixtures`

## Story 1 — Register and isolate

FR-001, FR-002, FR-003 → SC-001 · Starts after T002.

- [ ] T003 [US1] [S] Use colliding QA and production labels, a stale edit and a guessed connection ID. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-connections/tests/visibility.rs` — verify: `cargo test -p opensoft-open-profiler-connections --test visibility --no-run`

- [ ] T004 [US1] [O] Require scoped identity, review revision and separate administrative, reader, tester and use grants — files: `crates/open-profiler-connections/src/registry.rs`, `crates/open-profiler-connections/src/grants.rs`, `crates/open-profiler-connections/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-connections --test visibility`

- [ ] T005 [US1] [O] Validate destinations, transport identity, address scope and redirects before attaching any credential — files: `crates/open-profiler-connections/src/destination.rs`, `crates/open-profiler-connections/src/lib.rs`, `crates/open-profiler-connections/tests/transport.rs` — verify: `cargo test -p opensoft-open-profiler-connections --test transport`

- [ ] T006 [US1] [S] Prove cross-environment, DNS change and redirect tests transmit zero credentials and preserve unrelated provider entries. Include a positive control and denial assertions — files: `crates/open-profiler-connections/tests/transport.rs`, `crates/open-profiler-connections/tests/support/` — verify: `cargo test -p opensoft-open-profiler-connections --test transport`

## Story 2 — Admit a request

FR-004, FR-005 → SC-002 · Starts after T006.

- [ ] T007 [US2] [S] Enumerate account, key owner, enabled flag, model and environment denials independently. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-connections/tests/decision.rs` — verify: `cargo test -p opensoft-open-profiler-connections --test decision --no-run`

- [ ] T008 [US2] [O] Intersect connection rights and fresh admission decisions with the bound vault handoff for each dispatched operation — files: `crates/open-profiler-connections/src/admit.rs`, `crates/open-profiler-connections/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-connections --test decision`

- [ ] T009 [US2] [O] Implement restricted OmniRoute and direct API adapters without silent endpoint, account or model substitution — files: `crates/open-profiler-connections/src/gateway.rs`, `crates/open-profiler-connections/src/direct.rs`, `crates/open-profiler-connections/src/lib.rs`, `crates/open-profiler-connections/tests/routing.rs` — verify: `cargo test -p opensoft-open-profiler-connections --test routing`

- [ ] T010 [US2] [S] Pause during a wait and revoke after reactivation, checking zero denied provider starts and one eligible completion. Include a positive control and denial assertions — files: `crates/open-profiler-connections/tests/routing.rs`, `crates/open-profiler-connections/tests/support/` — verify: `cargo test -p opensoft-open-profiler-connections --test routing`

## Story 3 — Test and report

FR-006, FR-007 → SC-003 · Starts after T010.

- [ ] T011 [US3] [S] Separate catalog, synthetic reply, unavailable transport, expired test receipt and completed model response. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-connections/tests/probe.rs` — verify: `cargo test -p opensoft-open-profiler-connections --test probe --no-run`

- [ ] T012 [US3] [O] Gate billable tests on explicit authorization, budget, allowed model and a single dispatch — files: `crates/open-profiler-connections/src/probe.rs`, `crates/open-profiler-connections/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-connections --test probe`

- [ ] T013 [US3] [O] Render safe outcome, stage, revision and age while invalidating stale results on policy change — files: `crates/open-profiler-connections/src/receipt.rs`, `crates/open-profiler-connections/src/lib.rs`, `crates/open-profiler-connections/tests/health.rs` — verify: `cargo test -p opensoft-open-profiler-connections --test health`

- [ ] T014 [US3] [S] Verify configured, reachable, authenticated and completed outcomes are distinct and never change account status. Include a positive control and denial assertions — files: `crates/open-profiler-connections/tests/health.rs`, `crates/open-profiler-connections/tests/support/` — verify: `cargo test -p opensoft-open-profiler-connections --test health`

## Integration

- [ ] T015 [O] Expose versioned registration, discovery and test endpoints with delegated policy checks and a disabled-by-default live probe — files: `crates/open-profiler-connections/src/http.rs`, `crates/open-profiler-connections/src/lib.rs`, `crates/open-profiler-account-status/Cargo.toml`, `crates/open-profiler-account-status/src/http.rs`, `crates/open-profiler-account-status/src/main.rs`, `crates/open-profiler-account-status/tests/connection_http.rs`, `Cargo.lock` — verify: `cargo test -p opensoft-open-profiler-account-status --test connection_http`

## Release qualification

Requires T015 and all three stories. Use an approved external evidence directory for the last task. A passing fixture test cannot substitute for that receipt.

- [ ] T016 [O] Build a receipt verifier with negative tests for missing evidence, mixed revisions and synthetic results. Run the full suite — files: `crates/open-profiler-connections/src/bin/verify-connections-evidence.rs`, `crates/open-profiler-connections/tests/evidence.rs` — verify: `cargo test -p opensoft-open-profiler-connections --tests`

- [ ] T017 [O] Require real completion receipts for one approved gateway and one direct connection, with negative controls and no retained prompt data. Record only redacted compatibility and decision references — files: `crates/open-profiler-connections/qualification.md` — verify: `cargo run -p opensoft-open-profiler-connections --bin verify-connections-evidence -- --require-live --evidence "$OPENPROFILER_EVIDENCE" --record crates/open-profiler-connections/qualification.md`

# Implementation tasks for Headless CLI, SDK and openBenches Integration

[Plan](plan.md) · [Requirements](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/specs/007-headless-openbenches-integration/spec.md) · **Pending implementation**

Task IDs are local to 007. Resolve paths and run commands from openProfiler-code. The proposed package and test targets are created by these tasks. Work in order. Within each story, capture the failing behavior in a fixture first, then make it pass. For each failing case, run the listed command without `--no-run` as well. Confirm a failed assertion for the missing behavior, then require a passing rerun after implementation. A compile failure alone is insufficient. The final evidence checks cover the full feature.

## Foundation

- [ ] T001 [O] Register the workspace package, include locked tests and Clippy in CI and add the minimum library dependencies for headless client, SDK and consumer parity — files: `.github/workflows/ci.yml`, `Cargo.toml`, `Cargo.lock`, `crates/open-profiler-client/Cargo.toml`, `crates/open-profiler-client/src/lib.rs` — verify: `cargo check -p opensoft-open-profiler-client`

- [ ] T002 [S] Build synthetic fixtures and a negative control for headless client, SDK and consumer parity that detects accidental secret output — files: `crates/open-profiler-client/tests/support/`, `crates/open-profiler-client/tests/fixtures.rs` — verify: `cargo test -p opensoft-open-profiler-client --test fixtures`

## Story 1 — Install and provision

FR-001, FR-002, FR-003, FR-004 → SC-001 · Starts after T002.

- [ ] T003 [US1] [S] Exercise CLI and SDK result parity for missing capabilities, cancelled preview, existing login and partial apply. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-client/tests/contract.rs` — verify: `cargo test -p opensoft-open-profiler-client --test contract --no-run`

- [ ] T004 [US1] [O] Implement shared typed SDK operations and the headless entry point with version negotiation and protected credential handoff — files: `crates/open-profiler-client/src/lib.rs`, `crates/open-profiler-client/src/main.rs`, `crates/open-profiler-client/src/result.rs`, `crates/open-profiler-client/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-client --test contract`

- [ ] T005 [US1] [O] Verify platform and pinned artifact compatibility, support explicit company selection and preserve personal stores — files: `crates/open-profiler-client/src/install.rs`, `crates/open-profiler-client/src/setup.rs`, `crates/open-profiler-client/src/lib.rs`, `crates/open-profiler-client/tests/provision.rs` — verify: `cargo test -p opensoft-open-profiler-client --test provision`

- [ ] T006 [US1] [S] Verify clean and existing-login setup, no desktop dependency, accurate readiness and idempotent retries. Include a positive control and denial assertions — files: `crates/open-profiler-client/tests/provision.rs`, `crates/open-profiler-client/tests/support/` — verify: `cargo test -p opensoft-open-profiler-client --test provision`

## Story 2 — Enforce managed starts

FR-005, FR-006 → SC-002 · Starts after T006.

- [ ] T007 [US2] [S] Simulate missing helpers, disabled polling and a pause between lock request and acquisition. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-client/tests/waiting.rs` — verify: `cargo test -p opensoft-open-profiler-client --test waiting --no-run`

- [ ] T008 [US2] [O] Resolve managed roots before optional code, acquire the isolated lease and recheck exact admission after waiting — files: `crates/open-profiler-client/src/managed.rs`, `crates/open-profiler-client/src/launch.rs`, `crates/open-profiler-client/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-client --test waiting`

- [ ] T009 [US2] [O] Expose launch and turn capabilities separately and preserve isolated Claude, Codex and OpenCode state — files: `crates/open-profiler-client/src/provider.rs`, `crates/open-profiler-client/src/capabilities.rs`, `crates/open-profiler-client/src/lib.rs`, `crates/open-profiler-client/tests/isolation.rs` — verify: `cargo test -p opensoft-open-profiler-client --test isolation`

- [ ] T010 [US2] [S] Compare host and image adapters with simultaneous personal and company sessions and reject stale decisions. Include a positive control and denial assertions — files: `crates/open-profiler-client/tests/isolation.rs`, `crates/open-profiler-client/tests/support/` — verify: `cargo test -p opensoft-open-profiler-client --test isolation`

## Story 3 — Promote or roll back

FR-002, FR-003, FR-007, FR-008 → SC-003, SC-004 · Starts after T010.

- [ ] T011 [US3] [S] Try altered bytes, incompatible downgrade, divergent manifests and changed grants. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-client/tests/upgrade.rs` — verify: `cargo test -p opensoft-open-profiler-client --test upgrade --no-run`

- [ ] T012 [US3] [O] Stage and recover the last compatible client, capture migration conflicts and protect managed markers on rollback — files: `crates/open-profiler-client/src/migration.rs`, `crates/open-profiler-client/src/rollback.rs`, `crates/open-profiler-client/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-client --test upgrade`

- [ ] T013 [US3] [O] Validate the release evidence matrix and reject mixed candidate digests, unsupported platforms or fabricated live outcomes — files: `crates/open-profiler-client/src/qualification.rs`, `crates/open-profiler-client/src/lib.rs`, `crates/open-profiler-client/tests/compatibility.rs` — verify: `cargo test -p opensoft-open-profiler-client --test compatibility`

- [ ] T014 [US3] [S] Check parity after recreation and rollback, including device trust, preserved sessions and unchanged non-target accounts. Include a positive control and denial assertions — files: `crates/open-profiler-client/tests/compatibility.rs`, `crates/open-profiler-client/tests/support/` — verify: `cargo test -p opensoft-open-profiler-client --test compatibility`

## Integration

- [ ] T015 [O] Package the executable and SDK with a machine-readable contract and digests. Test the installed binary against the versioned fixtures through an isolated launcher — files: `crates/open-profiler-client/src/main.rs`, `crates/open-profiler-client/tests/client_artifact.rs`, `crates/open-profiler-client/distribution/` — verify: `cargo test -p opensoft-open-profiler-client --test client_artifact`

## Release qualification

Requires T015 and all three stories. Use an approved external evidence directory for the last task. A passing fixture test cannot substitute for that receipt.

- [ ] T016 [O] Build a receipt verifier with negative tests for missing evidence, mixed revisions and synthetic results. Run the full suite — files: `crates/open-profiler-client/src/bin/verify-client-evidence.rs`, `crates/open-profiler-client/tests/evidence.rs` — verify: `cargo test -p opensoft-open-profiler-client --tests`

- [ ] T017 [O] Match the approved #226 and #228 evidence to the pinned candidate tested by #229 on every claimed host and image with rollback results. Record only redacted compatibility and decision references — files: `crates/open-profiler-client/qualification.md` — verify: `cargo run -p opensoft-open-profiler-client --bin verify-client-evidence -- --require-live --evidence "$OPENPROFILER_EVIDENCE" --record crates/open-profiler-client/qualification.md`

# Implementation tasks for Hosted Credential Broker and Vault Adapters

[Plan](plan.md) · [Requirements](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/specs/004-hosted-credential-broker/spec.md) · **In qualification** · [Evidence and remaining gates](../../releases/v0.4.0.md)

Task IDs are local to 004. Resolve paths and run commands from openProfiler-code. The vault crate and its test targets are in [code PR #18](https://github.com/opensoft/openProfiler-code/pull/18). Work in order. Within each story, capture the failing behavior in a fixture first, then make it pass. For each failing case, run the listed command without `--no-run` as well. Confirm a failed assertion for the missing behavior, then require a passing rerun after implementation. A compile failure alone is insufficient. The final evidence checks cover the full feature.

## Implementation checkpoint

The first six tasks cover the policy library, versioned Azure reader and single-use gateway handoff.
The initial permission suite compiled and failed both positive assertions against
a deny-only implementation. The implemented suite passes for separate reader,
user, publisher, maintainer and status-manager identities. It also checks a
withdrawal during preparation and a subsequent attempt after reactivation.

The library requires an authenticated service adapter and checks the original
principal, account, operation and current binding before handoff. The adapter exchanges the projected workload identity for access to a
company-specific vault. It accepts only an explicit version from the trusted binding.
The gateway consumes its operation-bound handle once, checks admission before the
vault read and rechecks after it. Unused handles expire after 30 seconds. A process
restart discards all handles.

Three handoff assertions initially failed with delivery disabled. The completed
suite verifies concurrent redemption, changed permissions, expiration, denial and
response validation using synthetic data. The [isolated Azure exercise](../../releases/v0.4.0.md#isolated-azure-key-vault)
passed on all three engines. The [embedded gateway exercise](../../releases/v0.4.0.md#hermes-through-omniroute)
also verified real completions and broker audit decisions with isolated test
principals. The [deployed HTTPS test](../../releases/v0.4.0.md#deployed-https-broker-with-qa-keycloak)
then verified QA Keycloak service accounts, pause and permission enforcement,
restart and configuration rollback on all three engines. A later protected run
interrupted vault publication after Azure accepted the write and reconciled it
after process restart on all three databases. T017 still needs independent
provider identity and entitlement evidence, plus three same-build receipts
with independent review.

T007 first failed on an unexpected successful repeat after an interrupted write.
T011 detected a deliberately unredacted company field. The final suites pass.
The service journals the operation and pins the committed version. Reopening
each of three real databases preserved the outstanding request and allowed
one successor. Alias retries, stale writers, changed replays and unauthorized
audit reads were refused. A denied source read left the original head usable.

T013 and T014 cover the approved gateway scope. The hosted path refuses all
native stores. No file replacement or native key transfer is enabled. Any
future exception still needs explicit review and platform-specific atomic
replacement and permission tests. T015 uses a private server-owned policy,
single audience and the original authenticated subject with the 002 writer.

For T010 and T015 set the engine and disposable loopback URL as in CI.
Run the database test first on an empty fixture with the explicit rollback
flag. Run the Azure protocol fixture separately with
`cargo test --locked -p opensoft-open-profiler-vault --lib azure::contract:: -- --ignored`.
T016 is the evidence check. Only the protected T017 run can close this gate.

## Foundation

- [x] T001 [O] Register the workspace package, include locked tests and Clippy in CI and add the minimum library dependencies for broker custody, persistence and vault delivery — files: `.github/workflows/ci.yml`, `Cargo.toml`, `Cargo.lock`, `crates/open-profiler-vault/Cargo.toml`, `crates/open-profiler-vault/src/lib.rs` — verify: `cargo check -p opensoft-open-profiler-vault`

- [x] T002 [S] Build synthetic fixtures and a negative control for broker custody, persistence and vault delivery that detects accidental secret output — files: `crates/open-profiler-vault/tests/support/`, `crates/open-profiler-vault/tests/fixtures.rs` — verify: `cargo test -p opensoft-open-profiler-vault --test fixtures`

## Story 1 — Authorize one binding

FR-001, FR-002, FR-003, FR-004 → SC-001 · Starts after T002.

- [x] T003 [US1] [S] Distinguish read, use, publish, maintain and status management with one paused and one allowed account. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-vault/tests/permission.rs` — verify: `cargo test -p opensoft-open-profiler-vault --test permission --no-run`

- [x] T004 [US1] [O] Resolve server-owned references and trusted caller context, reject arbitrary locations and recheck scoped 002 decisions immediately before delivery — files: `crates/open-profiler-vault/src/policy.rs`, `crates/open-profiler-vault/src/status.rs`, `crates/open-profiler-vault/src/binding.rs`, `crates/open-profiler-vault/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-vault --test permission`

- [x] T005 [US1] [O] Add a version-addressed Azure Key Vault adapter with managed or workload identity and a protected gateway handoff — files: `crates/open-profiler-vault/src/azure.rs`, `crates/open-profiler-vault/src/delivery.rs`, `crates/open-profiler-vault/src/lib.rs`, `crates/open-profiler-vault/tests/handoff.rs` — verify: `cargo test -p opensoft-open-profiler-vault --test handoff`

- [x] T006 [US1] [S] Attempt a stale handle, wrong audience, denied vault and wrong account without exposing secrets or bypassing status. Include a positive control and denial assertions — files: `crates/open-profiler-vault/tests/handoff.rs`, `crates/open-profiler-vault/tests/support/` — verify: `cargo test -p opensoft-open-profiler-vault --test handoff`

## Story 2 — Publish and reconcile

FR-003, FR-005 → SC-002 · Starts after T006.

- [x] T007 [US2] [S] Race two writers and lose a vault acknowledgement before local commit. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-vault/tests/race.rs` — verify: `cargo test -p opensoft-open-profiler-vault --test race --no-run`

- [x] T008 [US2] [O] Implement the operation journal, version uniqueness and transaction boundaries for PostgreSQL and MySQL-family engines — files: `crates/open-profiler-vault/src/journal.rs`, `crates/open-profiler-vault/migrations/`, `crates/open-profiler-vault/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-vault --test race`

- [x] T009 [US2] [O] Reconcile uncertain versions, reject altered replays and fence late publication including after restart — files: `crates/open-profiler-vault/src/publish.rs`, `crates/open-profiler-vault/src/lib.rs`, `crates/open-profiler-vault/tests/database_matrix.rs` — verify: `cargo test -p opensoft-open-profiler-vault --test database_matrix -- --ignored`

- [x] T010 [US2] [S] Run the crash and stale writer matrix on PostgreSQL, MariaDB and MySQL and refuse missing engines in the proof run. Include a positive control and denial assertions — files: `crates/open-profiler-vault/tests/database_matrix.rs`, `crates/open-profiler-vault/tests/support/` — verify: `cargo test -p opensoft-open-profiler-vault --test database_matrix -- --ignored`

## Story 3 — Protect and audit

FR-004, FR-006, FR-007 → SC-003 · Starts after T010.

- [x] T011 [US3] [S] Seed synthetic secrets in adapter errors, interrupted writes and denied requests. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-vault/tests/redaction.rs` — verify: `cargo test -p opensoft-open-profiler-vault --test redaction --no-run`

- [x] T012 [US3] [O] Audit dispositions with safe actor and operation references, protecting hidden IDs and restricting audit reads — files: `crates/open-profiler-vault/src/audit.rs`, `crates/open-profiler-vault/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-vault --test redaction`

- [x] T013 [US3] [O] Enforce desktop file exclusion and atomic, permission-preserving writes only for approved provider stores — files: `crates/open-profiler-vault/src/store.rs`, `crates/open-profiler-vault/src/lib.rs`, `crates/open-profiler-vault/tests/custody.rs` — verify: `cargo test -p opensoft-open-profiler-vault --test custody`

- [x] T014 [US3] [S] Scan user output, logs and local artifacts for canaries and verify unchanged legacy broker behavior and previous store contents. Include a positive control and denial assertions — files: `crates/open-profiler-vault/tests/custody.rs`, `crates/open-profiler-vault/tests/support/` — verify: `cargo test -p opensoft-open-profiler-vault --test custody`

## Integration

- [x] T015 [O] Wire use, publish and reconciliation routes to the single authorized writer. Reject secret-bearing delivery responses and test a real status denial — files: `crates/open-profiler-vault/src/http.rs`, `crates/open-profiler-vault/src/lib.rs`, `crates/open-profiler-account-status/Cargo.toml`, `crates/open-profiler-account-status/src/http.rs`, `crates/open-profiler-account-status/src/main.rs`, `crates/open-profiler-account-status/tests/broker_http.rs`, `Cargo.lock` — verify: `cargo test -p opensoft-open-profiler-account-status --test broker_http -- --ignored`

## Release qualification

Requires T015 and all three stories. Use an approved external evidence directory for the last task. A passing fixture test cannot substitute for that receipt.

- [x] T016 [O] Build a receipt verifier with negative tests for missing evidence, mixed revisions and synthetic results. Run the full suite — files: `crates/open-profiler-vault/src/bin/verify-vault-evidence.rs`, `crates/open-profiler-vault/tests/evidence.rs` — verify: `cargo test -p opensoft-open-profiler-vault --tests`

- [ ] T017 [O] Collect live vault and provider access evidence, denial audit and restart results for all three databases with no engineer or CPC vault role. Record only redacted compatibility and decision references — files: `crates/open-profiler-vault/qualification.md` — verify: `cargo run -p opensoft-open-profiler-vault --bin verify-vault-evidence -- --require-live --evidence "$OPENPROFILER_EVIDENCE" --record crates/open-profiler-vault/qualification.md`

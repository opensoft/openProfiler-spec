# Implementation tasks for Company Profile Catalog and Provisioning

[Plan](plan.md) · [Requirements](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/specs/003-company-profile-provisioning/spec.md) · **T001–T017 complete · Windows prerelease published**

The [v0.3.0 release record](../../releases/v0.3.0.md) maps T001–T016
to the implementation, regression tests and evidence. Run paths from the
openProfiler code leg. A check records implementation and controlled test
coverage. Only the independent live decision can close T017. No result in
feature 002 or a synthetic test substitutes for it.

For a change, capture the failing assertion before the fix, rerun the test
and retain both results. Compilation alone does not demonstrate behavior.

## Foundation

- [x] T001 [O] Register the workspace package, include locked tests and Clippy in CI and add the minimum library dependencies for catalog authorization and manifest reconciliation — files: `.github/workflows/ci.yml`, `Cargo.toml`, `Cargo.lock`, `crates/open-profiler-catalog/Cargo.toml`, `crates/open-profiler-catalog/src/lib.rs` — verify: `cargo check -p opensoft-open-profiler-catalog`

- [x] T002 [S] Build synthetic fixtures and a negative control for catalog authorization and manifest reconciliation that detects accidental secret output — files: `crates/open-profiler-catalog/tests/support/`, `crates/open-profiler-catalog/tests/fixtures.rs` — verify: `cargo test -p opensoft-open-profiler-catalog --test fixtures`

## Story 1 — Filter before discovery

FR-001, FR-002, FR-003 → SC-001 · Starts after T002.

- [x] T003 [US1] [S] Exercise two linked identities, guessed IDs and cross-company paging with a hidden sentinel. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-catalog/tests/catalog_scope.rs` — verify: `cargo test -p opensoft-open-profiler-catalog --test catalog_scope --no-run`

- [x] T004 [US1] [O] Resolve a trusted repository per company and filter on verified issuer, subject, client and numeric GitHub identity before paging — files: `crates/open-profiler-catalog/src/source.rs`, `crates/open-profiler-catalog/src/policy.rs`, `crates/open-profiler-catalog/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-catalog --test catalog_scope`

- [x] T005 [US1] [O] Validate stable account references, aliases and provider mappings and reject secret-bearing catalog records — files: `crates/open-profiler-catalog/src/identity.rs`, `crates/open-profiler-catalog/src/lib.rs`, `crates/open-profiler-catalog/tests/discovery.rs` — verify: `cargo test -p opensoft-open-profiler-catalog --test discovery`

- [x] T006 [US1] [S] Reject malformed references and confirm hidden and missing responses match across all filters. Include a positive control and denial assertions — files: `crates/open-profiler-catalog/tests/discovery.rs`, `crates/open-profiler-catalog/tests/support/` — verify: `cargo test -p opensoft-open-profiler-catalog --test discovery`

## Story 2 — Review and apply

FR-004, FR-005, FR-006, FR-007 → SC-002 · Starts after T006.

- [x] T007 [US2] [S] Attempt an expired review, changed grant, cancelled import, path collision and existing personal login. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-catalog/tests/preview.rs` — verify: `cargo test -p opensoft-open-profiler-catalog --test preview --no-run`

- [x] T008 [US2] [O] Bind the selected set and grant generation to a review and recheck its actor and revision before returning metadata — files: `crates/open-profiler-catalog/src/review.rs`, `crates/open-profiler-catalog/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-catalog --test preview`

- [x] T009 [US2] [O] Compare canonical and legacy paths, protect symlinks and replace reviewed manifests atomically per profile with readiness pending — files: `crates/open-profiler-catalog/src/manifest.rs`, `crates/open-profiler-catalog/src/lib.rs`, `crates/open-profiler-catalog/tests/apply.rs` — verify: `cargo test -p opensoft-open-profiler-catalog --test apply`

- [x] T010 [US2] [S] Interrupt a two-profile import, resolve one collision and prove two reruns preserve aliases and unrelated files. Include a positive control and denial assertions — files: `crates/open-profiler-catalog/tests/apply.rs`, `crates/open-profiler-catalog/tests/support/` — verify: `cargo test -p opensoft-open-profiler-catalog --test apply`

## Story 3 — Reconcile access

FR-002, FR-004, FR-006, FR-007 → SC-003 · Starts after T010.

- [x] T011 [US3] [S] Remove access after import, then rename another alias and replay an outdated publisher generation. Add the failing contract case and retain its baseline result — files: `crates/open-profiler-catalog/tests/withdrawal.rs` — verify: `cargo test -p opensoft-open-profiler-catalog --test withdrawal --no-run`

- [x] T012 [US3] [O] Reconcile the complete authorized grant projection without dropping unrelated factory assignments or editing shared status — files: `crates/open-profiler-catalog/src/projection.rs`, `crates/open-profiler-catalog/src/lib.rs` — verify: `cargo test -p opensoft-open-profiler-catalog --test withdrawal`

- [x] T013 [US3] [O] Retain managed markers after revocation and clear the old protected view on company change or unavailable authority — files: `crates/open-profiler-catalog/src/reconcile.rs`, `crates/open-profiler-catalog/src/lib.rs`, `crates/open-profiler-catalog/tests/resync.rs` — verify: `cargo test -p opensoft-open-profiler-catalog --test resync`

- [x] T014 [US3] [S] Verify denied aliases stay managed after reactivation and an independent personal profile still opens offline. Include a positive control and denial assertions — files: `crates/open-profiler-catalog/tests/resync.rs`, `crates/open-profiler-catalog/tests/support/` — verify: `cargo test -p opensoft-open-profiler-catalog --test resync`

## Integration

- [x] T015 [O] Expose scoped list, preview and apply routes with authenticated actor context. Test stale previews through the service boundary — files: `crates/open-profiler-catalog/src/http.rs`, `crates/open-profiler-catalog/src/lib.rs`, `crates/open-profiler-account-status/Cargo.toml`, `crates/open-profiler-account-status/src/http.rs`, `crates/open-profiler-account-status/src/main.rs`, `crates/open-profiler-account-status/tests/catalog_http.rs`, `Cargo.lock` — verify: `cargo test -p opensoft-open-profiler-account-status --test catalog_http`

## Release qualification

Requires T015 and all three stories. Use an approved external evidence directory for the last task. A passing fixture test cannot substitute for that receipt.

- [x] T016 [O] Build a receipt verifier with negative tests for missing evidence, mixed revisions and synthetic results. Run the full suite — files: `crates/open-profiler-catalog/src/bin/verify-catalog-evidence.rs`, `crates/open-profiler-catalog/tests/evidence.rs` — verify: `cargo test -p opensoft-open-profiler-catalog --tests`

- [x] T017 [O] Compare approved live authorized sets and manifest outcomes for two independent companies and record a reversible migration rehearsal. Record only redacted compatibility and decision references — files: `crates/open-profiler-catalog/qualification.md` — verify: `cargo run -p opensoft-open-profiler-catalog --bin verify-catalog-evidence -- --require-live --evidence "$OPENPROFILER_EVIDENCE" --record crates/open-profiler-catalog/qualification.md`

**T017 decision · 19 December 2026 UTC.** The independent reviewer accepted both
live receipts for [code 5793013](https://github.com/opensoft/openProfiler-code/tree/579301327a219e8f071950ce8a8e4f4e3f108fad) and the
[qualified consumer](https://github.com/opensoft/openBenches/tree/34b7ca3e1f61ecc14722c0919ff55e334d465046).
The unmodified verifier checked the ordered receipt hashes against the
reviewer's approval. See the [redacted decision](https://github.com/opensoft/openProfiler-code/blob/f1ee070d3c882b2f51798d0a5a3030d0a2cbf703/crates/open-profiler-catalog/qualification.md) and
[release record](../../releases/v0.3.0.md#release-decision).

# Implementation tasks for shared company account status

**Reconciled 2026-12-18** against the [v0.2.0 MVP](../../releases/v0.2.0.md),
[spec](spec.md), [plan](plan.md), [data model](data-model.md),
[HTTP contract](contracts/account-status-v1.md) and [QA quickstart](quickstart.md).

A check means the task's stated deliverable has evidence at the baseline below.
An open task names what remains, even when part of it ran successfully. Historical
pilot tests do not close a release-candidate scenario. Original task IDs and story
assignments are retained. Use the actual source locations below in place of the
initial proposed file layout.

## Evidence baseline

- **Code** · [Assembly 27a0d5f](https://github.com/opensoft/openProfiler/tree/27a0d5fc88f55a90c50d7e5c79eb2aae26ae121d) pins [code 0c51769](https://github.com/opensoft/openProfiler-code/tree/0c517697ad4729ac093e9e36e51431001ab82a74). Source paths below are relative to that code revision. See [shared status](https://github.com/opensoft/openProfiler/pull/34), [desktop fixes](https://github.com/opensoft/openProfiler/pull/35) and [repository split](https://github.com/opensoft/openProfiler/pull/36).
- **Service** · [Rust crate](https://github.com/opensoft/openProfiler-code/tree/0c517697ad4729ac093e9e36e51431001ab82a74/crates/open-profiler-account-status) including [real database tests](https://github.com/opensoft/openProfiler-code/blob/0c517697ad4729ac093e9e36e51431001ab82a74/crates/open-profiler-account-status/tests/http_status.rs) and [HTTPS smoke](https://github.com/opensoft/openProfiler-code/blob/0c517697ad4729ac093e9e36e51431001ab82a74/integrations/smoke_shared_status.py). These use synthetic identities. The smoke uses the [runtime client](https://github.com/opensoft/openProfiler-code/blob/0c517697ad4729ac093e9e36e51431001ab82a74/integrations/openprofiler_status.py).
- **Desktop** · [Native client and command handlers](https://github.com/opensoft/openProfiler-code/tree/0c517697ad4729ac093e9e36e51431001ab82a74/src-tauri/src), [activation and rollback](https://github.com/opensoft/openProfiler-code/blob/0c517697ad4729ac093e9e36e51431001ab82a74/crates/open-profiler-core/src/lib.rs) and [operator UI tests](https://github.com/opensoft/openProfiler-code/blob/0c517697ad4729ac093e9e36e51431001ab82a74/src/account-status.test.tsx).
- **CI** · [All seven jobs passed](https://github.com/opensoft/openProfiler-code/actions/runs/50163998513) at the code pin. [Windows QA signing and verification passed](https://github.com/opensoft/openProfiler/actions/runs/50165882639) at the assembly pin. The [release workflow](https://github.com/opensoft/openProfiler/blob/27a0d5fc88f55a90c50d7e5c79eb2aae26ae121d/.github/workflows/windows-release.yml) still describes unsigned installers.
- **Pilot** · Sanitized observations from protected QA records dated 2026-11-22. The hosted pilot used PostgreSQL and Keycloak. The independent database exercise used PostgreSQL 17.12, MariaDB 11.4.13 and MySQL 8.4.13. These patch versions identify that exercise only. Keep runtime pins, subjects, endpoint details and raw receipts in protected records.

## Phase 1. Setup

- [ ] T001 Record publisher ownership and deployment decisions. [Research](research.md) identifies the account key, service, issuer model and grant generation policy. Confirm the current registry owner, publisher, audience, scope, expiry and revocation acknowledgement in the protected release record.
- [ ] T002 Verify the runtime inventory. The pilot traced Hermes turn and reselection hooks, factory inbox and launch gates and worker entry. Record candidate image and source pins, owners, installation targets and all messaging, API, resume, auxiliary, claim and direct-launch paths. Prove exclusions for disabled routes, including T019.
- [x] T003 Provide the Rust workspace, locked SQLx drivers and disposable databases. The engine matrix in `.github/workflows/ci.yml` supplies the fixtures to `tests/http_status.rs` and the HTTPS smoke.

## Phase 2. Shared foundation

- [ ] T004 Freeze shared authorization and response vectors. The HTTP suite covers Unknown, Paused, case-sensitive keys, hidden lookups and restricted access. Pin a reusable revision for all runtimes and complete wrong company, environment, role, malformed input and safe error cases.
- [ ] T005 Qualify schema recovery. The service applies `migrations/postgres/0001_status.sql` or `migrations/mysql/0001_status.sql` on clean databases. Verify exact keys, revision/null consistency and InnoDB after interrupted DDL and recovery. Test upgrade from each supported predecessor or record why none applies.
- [ ] T006 Complete identity boundary tests. `src/auth.rs` and the HTTP suite exercise token verification, stale keys, audience, expiry and separate publisher, manager and workload rights. Add explicit wrong issuer, principal substitution and grant-narrowing cases at the approved issuer configuration.
- [ ] T007 Complete projection lifecycle tests. `src/http.rs`, `src/store.rs` and `src/renewal.rs` implement authenticated whole-company publication, withdrawal and guarded renewal. Tests cover old generations, changed grants, uninitialized accounts and expiry. Verify identical and conflicting duplicate generations and interrupted publication preserve the last acknowledged scope.
- [ ] T008 Finish testing real transactions through `tests/http_status.rs` on all three engines. Concurrent first decisions on separate connections yield one winner. Tests cover no-op, cycling, replay before and after reactivation, case-distinct keys, fresh reads and rollback after injecting an audit failure. The concurrent test uses `tokio::join!`. Force overlap at a synchronization barrier on every engine to verify the lock race deterministically.
- [ ] T009 Verify commit outcomes for scoped reads, compare-and-set edits, accepted request IDs and transitions in `src/store.rs`. The service reads the writer and commits the edit, audit and replay record together. SQLx errors currently surface as unavailable. The client retries uncertain outcomes with the same request ID. Distinguish a known rollback from an ambiguous commit and inject a dropped commit acknowledgement on every engine. Correlate the resulting audit and replay in T025.
- [x] T010 Serve list, detail, edit, admission, publication and readiness in `src/http.rs` and `src/main.rs`. The [service configuration](https://github.com/opensoft/openProfiler-code/blob/0c517697ad4729ac093e9e36e51431001ab82a74/crates/open-profiler-account-status/README.md) documents engine selection and verified writer TLS. HTTP and HTTPS integration tests pass. Run the remaining cross-client vectors under T004.

## Phase 3. Manage an account from openProfiler

- [ ] T011 [US1] Complete desktop regressions. Native tests cover managed path aliases, enrollment loss, local Undo provenance and callback handling. UI tests cover eligibility and unavailable state. Add renamed and unlinked profiles, first decision, local-only outage use and process and credential invariants for denied switch and Undo.
- [x] T012 [US1] Implement native browser sign-in with PKCE, scoped session, typed status requests and trusted bindings in `src-tauri/src/account_status.rs` and `lib.rs`. Missing configuration after enrollment blocks managed use. Callback path, state, split reads and rejection have tests.
- [x] T013 [US1] Deliver company inventory, first decision, pause, reactivate, refresh, last check and unavailable state in `src/CompanyAccounts.tsx` and `src/types.ts`, mounted by `src/App.tsx`. The UI distinguishes credential presence from status. Runtime readiness requires a separate check. The desktop fix also covers button contrast and sign-in retry.
- [ ] T014 [US1] Verify the activation boundary. Generic activation, Windows switch and Undo serialize and authorize the target before replacement or shutdown. Core code rechecks identity. Finish T011 and prove legacy backup handling, changed-target rejection and discard behavior on the candidate.
- [ ] T015 [US1] Run SC-001, SC-006 and SC-007 on two independent signed-in desktops. The hosted Windows Sandbox harness denied paused Undo without changing process or files. On reactivation a tray process initially prevented shutdown. The receipt remained usable and retry after guest exit restored and relaunched Codex. Repeat through the signed UI with ten accounts, aliases, a status-only account and an unusable credential.

## Phase 4. Respect status in Hermes and the factories

- [ ] T016 [US2] Run the common vectors at the actual launch hooks. HTTPS smoke proves equal revisions, Active → Paused → Active and denial of an unassigned factory. Add per-route coverage for queues, existing sessions, substitutions, missing or withdrawn grants and authority loss. Count denied starts and running transitions.
- [ ] T017 [US2] Qualify every enabled Hermes route. The pilot gateway blocked a paused turn with zero new OmniRoute completions. After reactivation the configured route completed a real request. Repeat messaging, API, resume, auxiliary and account-reselection tests against T002 pins.
- [ ] T018 [US2] Qualify factory execution. Omnigent inbox collection and direct launch share a job gate. Pilot workers also check at execution. Trace `hermes_service/{server,dispatcher,launcher}.py` through actual queue claims and verify denied claims recover without running-state mutation.
- [ ] T019 [US2] Resolve the xFactory-Hermes job/run API separately. Trace claim and run creation to the selected provider launcher and test denial and recovery, or document a verified pilot exclusion. The company-agent gateway test cannot establish this.
- [ ] T020 [US2] Confirm the worker pin and readiness chain. The pilot used separate workload bindings and worker-local login. Verify the exact OmniWorker preflight, managed classification, principal and profile configuration against the Omnigent installation pin, including a failed provider login.
- [x] T021 [US2] Publish separate scoped QA assignments. The pilot used distinct Hermes, Medx and Ledger workload principals with factory and role restrictions. Provider credentials stayed with the runtimes. Each factory denied a paused job before invocation and completed an authorized Claude turn after reactivation. Recheck current pins under T002.
- [ ] T022 [US2] Run SC-002, SC-003 and the workload half of SC-005 together. Correlate reads, selected accounts, running state and provider counts on all three. Include admitted work finishing, a held job and open session, all paused, outage and reactivation after withdrawing one factory grant.

## Phase 5. Recover from races and dropped responses

- [x] T023 [US3] Exercise uncertain replies, conflict, stale and delayed responses and scope changes in `src/account-status.test.tsx`. The HTTP suite independently verifies transaction effects, retry and audit counts.
- [x] T024 [US3] Retry the original action and payload, display the current revision on conflict, suppress old responses and clear protected state on session or scope loss in `src/CompanyAccounts.tsx` and the native client.
- [ ] T025 [US3] Run SC-004 and desktop SC-005 with two real operator sessions. Correlate audit count and revision after each action, replay and delayed response. Deliver revision 2 after revision 3 within one company as well as across a company change. Verify empty success, all paused, company switch, expired authorization and zero managed starts during outage.

## Phase 6. Qualify the release

- [x] T026 Run the code CI matrix. Frontend test and build, Rust core, Tauri shell, Windows core and shell, and three engine jobs passed. Each engine runs the real HTTP suite and HTTPS smoke. Run the expanded T004 vectors in CI when available. Before T015, add signing and trust verification for the release installers in the assembly under T028. Repeat the matrix at the release pins after changes.
- [ ] T027 Finish the deployment and recovery runbook. The service README and quickstart cover setup. Demonstrate interrupted migrations, hosted writer loss, failover, recovery of acknowledged state and audit, operational metrics and safe denial while unavailable. Record exact versions and configuration references.
- [ ] T028 First produce and verify signed Windows installers for T015. Then review SC-001 through SC-007 and MVP-01 through MVP-12. Close T015, T022, T025 and T027, rerun T026 and assemble the signed Windows, service, grant and runtime evidence. Record each supported route and decision before publication or wider enrollment.

## Dependencies

T001 and T002 establish the authority and runtime baselines. Complete T004–T009
against the service before final acceptance. Desktop and runtime qualification
can proceed in parallel. T015 depends on T011–T014, T022 on T016–T021 and T025
on T023–T024. T028 collects those results with T026 and T027.

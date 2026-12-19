# Implementation tasks for shared company account status

**Reconciled 2026-12-19 UTC** against the [v0.2.0 MVP](../../releases/v0.2.0.md),
[spec](spec.md), [plan](plan.md), [data model](data-model.md),
[HTTP contract](contracts/account-status-v1.md) and [QA quickstart](quickstart.md).

The [release decision](../../releases/v0.2.0.md#release-decision) records the
accepted scope for all twelve MVP rows. Checked tasks refer to that scope.
Live observations cover the two Windows desktops, the enrolled Hermes
gateway and the Medx and Ledger worker paths. Isolated fixtures provide the
additional failure cases described below. Raw evidence remains protected.
This ledger concerns feature 002 only. [Feature 003](../003-company-profile-provisioning/tasks.md)
has its own catalog acceptance.

## Published baseline

The [signed Windows MVP prerelease](https://github.com/opensoft/openProfiler/releases/tag/v0.2.0)
uses [assembly 0f8d4d5](https://github.com/opensoft/openProfiler/tree/0f8d4d52d7bab01290ea7a5c97a6a006b24f28d5).
The [build record](../../releases/v0.2.0.md#published-build) identifies the
exact source, criteria, signing and public artifacts. Source paths below are
relative to the released code.

- **Service** · [Rust crate](https://github.com/opensoft/openProfiler-code/tree/351082a1ff733bd184f0d65d9132017bfb6ad62d/crates/open-profiler-account-status) including [real database tests](https://github.com/opensoft/openProfiler-code/blob/351082a1ff733bd184f0d65d9132017bfb6ad62d/crates/open-profiler-account-status/tests/http_status.rs) and [HTTPS smoke](https://github.com/opensoft/openProfiler-code/blob/351082a1ff733bd184f0d65d9132017bfb6ad62d/integrations/smoke_shared_status.py). These use synthetic identities. The smoke uses the [runtime client](https://github.com/opensoft/openProfiler-code/blob/351082a1ff733bd184f0d65d9132017bfb6ad62d/integrations/openprofiler_status.py).
- **Desktop** · [Native client and command handlers](https://github.com/opensoft/openProfiler-code/tree/351082a1ff733bd184f0d65d9132017bfb6ad62d/src-tauri/src), [activation and rollback](https://github.com/opensoft/openProfiler-code/blob/351082a1ff733bd184f0d65d9132017bfb6ad62d/crates/open-profiler-core/src/lib.rs) and [operator UI tests](https://github.com/opensoft/openProfiler-code/blob/351082a1ff733bd184f0d65d9132017bfb6ad62d/src/account-status.test.tsx).
- **Earlier evidence** · [Pilot and initial QA](../../releases/v0.2.0-qa-2026-12-18.md), [paired retest](../../releases/v0.2.0-qa-4677ce9.md) and [startup rehearsal](../../releases/v0.2.0-qa-57bd031.md). The final decision supersedes their holds.

## Phase 1. Setup

- [x] T001 Recorded the publisher and authority configuration in the protected release record. Tested scoped inventory, expiry and revocation with separate desktop, publisher and workload principals.
- [x] T002 Matched the deployed gateway and worker sources to the protected inventory. The enrolled paths are the Hermes API and resumed conversation, and the two factory launch templates. The snapshot includes local source differences and does not certify a full downstream rebuild.
- [x] T003 Provide the Rust workspace, locked SQLx drivers and disposable databases. The engine matrix in `.github/workflows/ci.yml` supplies the fixtures to `tests/http_status.rs` and the HTTPS smoke.

## Phase 2. Shared foundation

- [x] T004 Ran pinned service and client checks for case-sensitive keys, Unknown, Paused, concealed IDs, malformed input and scope mismatches. T016 separates live and controlled runtime evidence.
- [x] T005 Exercised clean and interrupted version 1 migrations with SQLx metadata on all engines. This is the initial managed schema. After failed partial DDL, restored the pre-migration backup to a separate writer and verified history, checksum and preserved data.
- [x] T006 Hosted checks verified narrower grants, withdrawal and membership removal on the same signed-in reader. Isolated issuers tested invalid issuer, audience, principal, client, environment, role and expiration on all three engines.
- [x] T007 Exercised projection updates, withdrawal, guarded renewal and expiry. Controlled publication failure preserved the original grant and created no account. The hosted test restored the baseline policy.
- [x] T008 Held the projection row until both writers blocked on each engine. Concurrent first decisions produced one winner, one conflict and exact audit counts.
- [x] T009 Verified rollback and lost commit acknowledgement on each engine. Both initial failures return 503. Retry the identical request ID and payload. A committed operation reports replayed and a rolled-back one reports applied. A second retry replays without duplicating the transition.
- [x] T010 Serve list, detail, edit, admission, publication and readiness in `src/http.rs` and `src/main.rs`. The [service configuration](https://github.com/opensoft/openProfiler-code/blob/351082a1ff733bd184f0d65d9132017bfb6ad62d/crates/open-profiler-account-status/README.md) documents engine selection and verified writer TLS. HTTP and HTTPS integration tests pass. See T004 for the cross-client checks.

## Phase 3. Manage an account from openProfiler

- [x] T011 [US1] Verified first decision, alias handling, renamed and unbound profiles and independent offline activation. Managed use failed closed without the authority.
- [x] T012 [US1] Implement native browser sign-in with PKCE, scoped session, typed status requests and trusted bindings in `src-tauri/src/account_status.rs` and `lib.rs`. Missing configuration after enrollment blocks managed use. Callback path, state, split reads and rejection have tests.
- [x] T013 [US1] Deliver company inventory, first decision, pause, reactivate, refresh, last check and unavailable state in `src/CompanyAccounts.tsx` and `src/types.ts`, mounted by `src/App.tsx`. The UI distinguishes credential presence from status. Runtime readiness requires a separate check. The desktop fix also covers button contrast and sign-in retry.
- [x] T014 [US1] Paused switch and Undo left the process, credentials and recovery files unchanged. Refused exit preserved the transaction. Rejected an unassigned replacement and an unstamped legacy receipt. Verified discard, restore and relaunch on guest fixtures.
- [x] T015 [US1] Two signed desktops with separate operators agreed across pause and reactivation. Nine other Claude rows and the Codex row remained unchanged. Aliases followed the original status and a same-name control remained usable. See MVP-01–05 and MVP-08.

## Phase 4. Respect status in Hermes and the factories

- [x] T016 [US2] Tested agreement at the live gateway and queued factory launch gates. Controlled denial cases at the inbox, direct launcher and gateway covered scope, substitution and authority loss. No rejected item acquired a run or provider start.
- [x] T017 [US2] The same Hermes conversation refused a paused turn with no new OmniRoute completion and completed after reactivation. A separate invocation of the deployed selection hooks permitted a different active account and denied returning to the paused account. No messaging route was enrolled.
- [x] T018 [US2] Both queued jobs stopped before launch while paused. Controlled Omnigent inbox and direct dispatch checks left denied work dispatched without new events or runs. The same item recovered on allowance.
- [x] T019 [US2] Verified the separate standalone job API lacked status configuration, enrolled principal and account binding. It is excluded from this MVP. Gateway results cannot be applied to that API.
- [x] T020 [US2] Checked the installed worker scripts, managed identity, preflight and readiness separately from status. Controlled readiness failures blocked launch. Valid logins completed real provider requests.
- [x] T021 [US2] Publish separate scoped QA assignments. The pilot used distinct Hermes, Medx and Ledger workload principals with factory and role restrictions. Provider credentials stayed with the runtimes. Each factory denied a paused job before invocation and completed an authorized Claude turn after reactivation. Recheck current pins under T002.
- [x] T022 [US2] Both factory roles underwent scoped withdrawal. Reactivation preserved withdrawn access restrictions. An admitted response finished and no paused-account starts occurred. Each temporary worker used an independently verified alternate via an attended workstation. All three original routes completed after reactivation. See MVP-06–07.

## Phase 5. Recover from races and dropped responses

- [x] T023 [US3] Exercise uncertain replies, conflict, stale and delayed responses and scope changes in `src/account-status.test.tsx`. The HTTP suite independently verifies transaction effects, retry and audit counts.
- [x] T024 [US3] Retry the original action and payload, display the current revision on conflict, suppress old responses and clear protected state on session or scope loss in `src/CompanyAccounts.tsx` and the native client.
- [x] T025 [US3] Verified the three-engine lock race and replay counts, callback cancellation, expiry, empty and all-paused views, offline behavior and delayed replies. A signed client changed between two authenticated companies without leaking stale rows. One company used a temporary synthetic reader.

## Phase 6. Qualify the release

- [x] T026 [All seven code CI jobs](https://github.com/opensoft/openProfiler-code/actions/runs/50344889074) passed at the release pin, including the frontend, Rust, Windows and three engine jobs. Additional controlled acceptance tests ran separately.
- [x] T027 Verified interrupted migrations and restart on all three engines. Isolated hosted PostgreSQL writer loss, TLS routing and promotion preserved acknowledged state, audit and replay. Rehearsed the recovery procedure. See MVP-11.
- [x] T028 Both signed Windows installers passed clean startup, rollback and forward recovery. The owner’s publication condition was met. [Release promotion](https://github.com/opensoft/openProfiler/actions/runs/50415367484) published the approved files without a rebuild. Verified all three downloads against the [release record](../../releases/v0.2.0.md#published-build).

## Regression coverage to retain

The release decision covers the enrolled paths and the tested failure cases.
Keep the broader engineering follow-ups from the [original task ledger](https://github.com/opensoft/openProfiler-spec/blob/b085bcf267907be279cfbc74aa73bcacce539360/specs/002-shared-account-status/tasks.md)
visible when extending coverage.

- T004, T007 and T026 · Keep shared authorization vectors in CI, including identical and conflicting duplicate publication generations. A rejected transaction alone does not demonstrate both duplicate cases.
- T008–T009 · Retain the three-engine lock and commit-failure fixtures. The two initial 503 responses cannot distinguish the commit outcome without replay.
- T016–T020 · Requalify each newly enrolled route. Controlled outage checks do not establish live outage behavior on every downstream installation.

## Dependencies

T001 and T002 establish the authority and runtime baselines. T004–T009 cover the service checks. Desktop and runtime qualification
can proceed in parallel. T015 depends on T011–T014, T022 on T016–T021 and T025
on T023–T024. T028 collects those results with T026 and T027.

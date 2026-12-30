# Implementation tasks for Account Facts, Assignment and Checkout

[Plan](plan.md) · [Requirements](spec.md) · **Pending implementation**

Task IDs are local to 011. Resolve paths from openProfiler-code unless a path starts with `specs/`. New paths and test names are proposed. In each slice, write the failing test first, confirm that it fails for the missing behavior, then make it pass. A compile failure is not enough.

Commands use these short forms:

- **RULES** `cargo test -p opensoft-open-profiler-assignment --test`
- **SERVICE** `cargo test --locked -p opensoft-open-profiler-account-status --test <name> -- --ignored`, on PostgreSQL, MariaDB and MySQL

## Foundation

- [x] T001 Record the [three decisions](plan.md#decisions) in the plan
- [ ] T002 Write the v1 contract: fields, reason codes, visibility and error replies — files: `specs/011-account-facts-assignment/contracts/assignment-v1.md` — verify: every FR maps to a field, route or reason
- [ ] T003 Add the rules package, its CI steps and invented fixtures with a check that detects a leaked phone number or token — files: `Cargo.toml`, `Cargo.lock`, `.github/workflows/ci.yml`, `crates/open-profiler-assignment/{Cargo.toml,src/lib.rs,tests/fixtures.rs}` — verify: RULES `fixtures`
- [ ] T004 Add the publisher directory with people, teams, agent links, nodes and composition hashes. Refuse older versions, expired data, unknown members and two owners for one link. Prove that an existing publisher still works — files: `crates/open-profiler-account-status/{migrations/,src/store/directory.rs,src/http/directory_api.rs,tests/directory_http.rs}` — verify: SERVICE `directory_http`
- [ ] T005 Add node proof with one-time challenges. Refuse replay, another node's key and a claimed agent ID with no link. Confirm that Windows, its WSL systems, two users and a recreated bench on one computer are one node — files: `crates/open-profiler-account-status/{src/store/node.rs,src/http/node_api.rs,tests/node_http.rs}` — verify: SERVICE `node_http`

## Slice 1 — See the real state

Story 1 · FR-001–004, FR-013, FR-015–017 · SC-001, SC-006, SC-007 · After T005

- [ ] T006 Write failing tests for every Story 1 fixture, every label in the tables, unlisted labels, and each time limit just before and just after — files: `crates/open-profiler-assignment/tests/{readiness,labels,limits}.rs` — verify: RULES `readiness`, `labels` and `limits` fail as expected
- [ ] T007 Implement label mapping, sources, conflicts, limits and readiness with every reason returned — files: `crates/open-profiler-assignment/src/{labels,fact,limits,readiness}.rs` — verify: RULES `readiness`, `labels` and `limits`
- [ ] T008 Store facts and company limits with their history. Accept one member-list review for many accounts. Refuse an older observation and confirm that status, grants and names never change — files: `crates/open-profiler-account-status/{migrations/,src/store/facts.rs,src/http/facts_api.rs,tests/facts_http.rs}` — verify: SERVICE `facts_http`
- [ ] T009 Accept login reports only from the node they describe. Refuse credentials, fingerprints, raw replies and future times — files: `crates/open-profiler-account-status/{src/store/login.rs,src/http/node_api.rs,tests/login_http.rs}` — verify: SERVICE `login_http`
- [ ] T010 Add a login check for an existing profile home that never refreshes, writes or prints a token. Cover empty, rejected, wrong-account, wrong-workspace and unreadable logins with fake provider programs — files: `crates/open-profiler-catalog/{src/login_check.rs,tests/login_check.rs}` — verify: `cargo test -p opensoft-open-profiler-catalog --test login_check`

## Slice 2 — Assign and check out

Story 2 · FR-005, FR-006, FR-010–012, FR-017 · SC-002, SC-003, SC-007, SC-010, SC-011 · After T010

- [ ] T011 Add assignments to a person or agent. Show differences between assignments and grants. Require a current human as the responsible person. Refuse agent assignments until slice 3 can check their wallets — files: `crates/open-profiler-account-status/{migrations/,src/store/assignment.rs,src/http/assignment_api.rs,tests/assignment_http.rs}` — verify: SERVICE `assignment_http`
- [ ] T012 Write a failing race test: 100 rounds, two nodes, two profiles, one account, two service copies. Include a lost reply and a repeated operation ID — files: `crates/open-profiler-account-status/tests/checkout_race.rs` — verify: SERVICE `checkout_race` fails as expected
- [ ] T013 Implement taking, sharing on one node, renewing, releasing and expiring a checkout, using the database clock. Default to 15 minutes, with a company setting from 5 to 60 — files: `crates/open-profiler-assignment/src/checkout.rs`, `crates/open-profiler-account-status/{migrations/,src/store/checkout.rs,src/http/checkout_api.rs}` — verify: SERVICE `checkout_race`
- [ ] T014 Cover an unconfirmed release, two users on one node, a stale check during work, a pause during work and an ended assignment — files: `crates/open-profiler-account-status/tests/checkout_http.rs` — verify: SERVICE `checkout_http`
- [ ] T015 Connect 006: a completed matching renewal counts as a login check, any other login change ends it, and approved concurrent use adds slots only within that approval. Requires 006 — files: `crates/open-profiler-account-status/{src/store/checkout.rs,tests/renewal_link_http.rs}` — verify: SERVICE `renewal_link_http`

## Slice 3 — Agents and wallets

Story 2 · FR-006, FR-007, FR-012, FR-014, FR-018–021 · SC-005, SC-008, SC-009, SC-012 · After T014

- [ ] T016 Add `report`: write the fixed list once, record missing items on each checkout and refuse agents not on the list. Confirm that no grant or running work changes — files: `crates/open-profiler-account-status/{migrations/,src/store/wallet_step.rs,src/http/wallet_api.rs,tests/wallet_report_http.rs}` — verify: SERVICE `wallet_report_http`
- [ ] T017 Define the verifier connection with a default that says no accepted release is in use. In that state refuse unlisted agents and `enforce`. Allow a fake verifier in tests only — files: `crates/open-profiler-account-status/{src/wallet.rs,tests/wallet_check_http.rs}` — verify: SERVICE `wallet_check_http`
- [ ] T018 Bind challenges to agent, node and checkout request. Refuse replay, supplied keys, a wrong holder, and suspended or revoked wallets and keys. Enforce the one-hour limit during an outage — files: `crates/open-profiler-account-status/{src/wallet.rs,src/store/checkout.rs,tests/wallet_check_http.rs}` — verify: SERVICE `wallet_check_http`
- [ ] T019 Block new checkouts after a reported agent change until the responsible person confirms that exact version. Store hashes only — files: `crates/open-profiler-account-status/{src/store/agent_change.rs,src/http/wallet_api.rs,tests/agent_change_http.rs}` — verify: SERVICE `agent_change_http`
- [ ] T020 Add the target date, overdue state and the administrator's switch to `enforce`, with the saved list of agents it would block — files: `crates/open-profiler-account-status/{src/auth.rs,src/store/wallet_step.rs,tests/wallet_enforce_http.rs}` — verify: SERVICE `wallet_enforce_http`
- [ ] T021 Connect the accepted openWallet release, pinned by digest, and run T017–T020 against it. Blocked until that release exists. Leave this open and the connection off if v0.8.0 ships first — files: `crates/open-profiler-account-status/{src/wallet.rs,README.md}` — verify: SERVICE `wallet_check_http` with the pinned verifier

## Admission

- [ ] T022 Propose the 002 contract change for [decision 1](plan.md#decisions). Once it is approved, add the company setting that refuses admission without a current checkout, off by default. Confirm that replies are unchanged while it is off. — files: `crates/open-profiler-account-status/{src/http.rs,tests/http_status.rs}` — verify: SERVICE `http_status`

## Slice 4 — Pools

Story 3 · FR-005, FR-008, FR-010, FR-012 · SC-002, SC-003, SC-013 · After T014

- [ ] T023 Add pools for teams or the whole company, offers, the manager's choice with the terms reminder, withdrawal and the company block. Refuse `admin`, `owner` and `unknown` roles, including by name pattern — files: `crates/open-profiler-account-status/{migrations/,src/store/pool.rs,src/http/assignment_api.rs,tests/pool_http.rs}` — verify: SERVICE `pool_http`
- [ ] T024 Cover a member who leaves during a checkout, a node that vanishes, an unaccepted offer, and a withdrawal and block during work — files: `crates/open-profiler-account-status/tests/pool_http.rs` — verify: SERVICE `pool_http`

## Slice 5 — Contact details

Story 4 · FR-009, FR-013 · SC-004 · After T004

- [ ] T025 Store contact details in their own table. Audit phone reads and show others only that a number exists. Search replies, catalogs, logs, events and reports for the test number — files: `crates/open-profiler-account-status/{migrations/,src/store/contact.rs,src/http/contact_api.rs,tests/contact_http.rs}` — verify: SERVICE `contact_http`

## Clients

- [ ] T026 Add account state, assignment, pool, checkout, wallet step and contact views. Give each reason in plain words and drop results when the company or session changes — files: `src-tauri/src/account_status/assignment.rs`, `src/AccountState.tsx`, `src/account-state.test.tsx`, `src/types.ts` — verify: `pnpm test`, `cargo test -p opensoft-open-profiler`
- [ ] T027 Add login reports and checkout to the 007 client. Take the checkout first, ask for admission last, renew every 5 minutes while running and report the stop. Add the host signing helper, and confirm that a bench can ask for a signature but cannot read the key. Requires 007 — files: `crates/open-profiler-client/{src/checkout.rs,src/node_key.rs,tests/checkout.rs}` — verify: `cargo test -p opensoft-open-profiler-client --test checkout`

## Release qualification

- [ ] T028 Rehearse upgrade and rollback with every setting off and on. Confirm that the previous service version, an old publisher and an old client still work — files: `crates/open-profiler-account-status/tests/assignment_upgrade.rs` — verify: SERVICE `assignment_upgrade`
- [ ] T029 Build an evidence check that refuses missing, mixed, stale or simulated results — files: `crates/open-profiler-assignment/{src/bin/verify-assignment-evidence.rs,tests/evidence.rs}` — verify: RULES `evidence`
- [ ] T030 With separate approval, run live login checks for each supported provider login type and confirm that the login did not change. Record redacted results and any unsupported type — files: `crates/open-profiler-assignment/qualification.md` — verify: `cargo run -p opensoft-open-profiler-assignment --bin verify-assignment-evidence -- --require-live --evidence "$OPENPROFILER_EVIDENCE" --record crates/open-profiler-assignment/qualification.md`

## Coverage

| Requirement | Tasks | Requirement | Tasks |
| --- | --- | --- | --- |
| FR-001 | T007, T008 | FR-012 | T014, T018, T024 |
| FR-002 | T007, T008 | FR-013 | T009, T010, T025 |
| FR-003 | T007, T010 | FR-014 | T016, T017, T020 |
| FR-004 | T006, T007 | FR-015 | T006–T008 |
| FR-005 | T011 | FR-016 | T006–T008, T014 |
| FR-006 | T005, T011, T018 | FR-017 | T008, T009, T015 |
| FR-007 | T018, T021 | FR-018 | T017, T018, T021 |
| FR-008 | T023, T024 | FR-019 | T018 |
| FR-009 | T025 | FR-020 | T020 |
| FR-010 | T012, T013, T015, T022, T027 | FR-021 | T019 |
| FR-011 | T013, T014, T027 | | |

| Criterion | Tasks | Criterion | Tasks |
| --- | --- | --- | --- |
| SC-001 | T006, T007, T010 | SC-008 | T017, T018, T021 |
| SC-002 | T012, T013, T015 | SC-009 | T020 |
| SC-003 | T014, T016, T018 | SC-010 | T005, T013 |
| SC-004 | T025 | SC-011 | T015 |
| SC-005 | T016, T020 | SC-012 | T019 |
| SC-006 | T006–T008 | SC-013 | T023, T024 |
| SC-007 | T006, T007, T014 | | |

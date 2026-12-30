# Implementation plan for Account Facts, Assignment and Checkout

**Feature** 011 · **Planned release** [v0.8.0](../../releases/README.md) · [Specification](spec.md) · [Task list](tasks.md) · [Design](../../openspec/changes/add-account-facts-assignment/design.md)

This plan authorizes no code release, migration, deployment, provider login or change to a real account. File paths and test names marked in the tasks are proposed. The code was read at [d620482](https://github.com/opensoft/openProfiler-code/tree/d620482aea66977d5d7ba44b0de25ee37ede3240).

## First deliverable

Show the real state of each account, with reasons, without changing who may use it. Assignment, checkout, pools and wallet checks follow in later slices. Each slice stays switched off for a company until that company turns it on.

## What the current code means for this feature

| Today | Effect on 011 |
| --- | --- |
| The service has accounts, status and grants. It has no people's names, teams, agent IDs or nodes. | A new publisher-owned directory is needed before assignment or checkout. |
| The grant publication format refuses unknown fields. | Publish the directory through its own route, so existing publishers keep working. |
| A workload may carry a host name, and a desktop user carries none. | Neither proves which computer is calling. Nodes need their own proof. |
| Usage readings already include a plan and seat, from a fixed list that lacks `ultra`, `pro-100` and `pro-200`. | Keep usage as it is. Map labels separately and never turn a bare "Pro" into a specific plan. |
| The subscription check signs in to a temporary home. For Codex it also asks the provider to refresh the token. | It cannot check a login already on a node. The new check must not refresh a token, because 006 owns renewal. |
| Admission answers from status and access only and stores nothing. | It cannot tell whether a caller holds a checkout. See decision 1. |
| Tests run on PostgreSQL, MariaDB and MySQL. | Every storage and race test here runs on all three. |

openWallet's draft verifier is written in Python, and this service is in Rust. Run an accepted verifier release as a private process beside the service. Do not rewrite it in Rust.

## Decisions

Agreed on 2026-12-29.

1. **Admission can refuse work that has no checkout.** This is a setting for each company. It is off at first and is turned on after every client is updated. Without it, a client that skips checkout still works, and the one-node rule holds only for clients that cooperate. It needs a small change to the [002 contract](../002-shared-account-status/contracts/account-status-v1.md), proposed and reviewed separately before T022.
2. **A checkout lasts 15 minutes without renewal.** Clients renew every 5 minutes. A company may set the length from 5 to 60 minutes. A laptop that sleeps longer loses its checkout and must pass a login check before the next one.
3. **Each node proves itself with its own registered key.** The publisher registers one public key for each computer, and the node signs a one-time challenge. Windows and its WSL systems on one computer share that key. A helper on the host holds the key and signs for its benches, which never receive it. A recreated bench therefore stays the same node.

The third decision was to reuse openBenches 1.7 device registration if it fits. The [unreleased 1.7 code](https://github.com/opensoft/openBenches/blob/d7ebb69724c2d75ddf0f6b6150741743a9d8eba4/credential-broker/devices.py) does not fit as the proof. It registers a device separately for each user, so two users on one computer would look like two nodes. It also checks a stored secret token instead of a signature. Keep the two registrations separate. Setup may offer both in one step.

## Prerequisites

| Slice | Needs |
| --- | --- |
| Facts, assignment and contact details | Existing 002, 003, 008 and 009 code. Can start before v0.6.0 ships. |
| Checkout | 006 renewal results and its decisions on concurrent use. Until 006 approves a login type, only one node may hold an account. |
| Client and openBenches use | The 007 client in v0.7.0. |
| Wallet proof and `enforce` | openWallet's first accepted verifier release and a registry the company trusts. |

The wallet slice must not hold up v0.8.0. If openWallet has no accepted release, ship it switched off: listed agents continue under FR-014, other agent checkouts are refused and `enforce` is unavailable. Test this state as a supported one.

## Structure

Work in the [code leg](https://github.com/opensoft/openProfiler-code).

- **`crates/open-profiler-assignment/`** is a new package named `opensoft-open-profiler-assignment`. It holds the types, label tables, time limits, readiness rules and checkout rules. It has no database, network or clock of its own, so the service, desktop and client give the same answers.
- **`crates/open-profiler-account-status/`** gains the storage, routes and publisher input. Authority stays in this service.
- **`crates/open-profiler-client/`**, created by 007, gains the node login check, reports and checkout calls.
- **`src-tauri/` and `src/`** gain the account detail, assignment, pool and checkout views.

Use the next free migration number in both `postgres` and `mysql`. Earlier releases may add migrations first.

## Data model

| Record | Key | Rules |
| --- | --- | --- |
| Directory | Company | People, teams, agent links, nodes and agent composition hashes. Replaced as one version. Refuse older versions and expired data. |
| Fact | Account, field, source | Value, provider label, observer, observed time. Keep the newest per source, so conflicts stay visible. |
| Login report | Account, node, profile | Login fields, each check's time and an opaque change marker. Never store the credential, its fingerprint or the raw reply. |
| Assignment | Account, assignment ID | Target, responsible person, start, optional end, actor and revision. |
| Pool membership | Pool, account | Who offered it, who added it, when, and withdrawal. |
| Checkout | Account, slot | Node, start, expiry, state and revision. The database allows one row per slot, and only slot 0 exists unless 006 approved more. |
| Checkout session | Checkout, session ID | User, profile, wallet and key IDs, last good wallet check, missing items. |
| Listed agents | Company, agent or workload | Written once when `report` begins. Gaps can close but entries are never added. |
| Contact | Account | Separate table for email and phone, with its own reader and an audit of phone reads. |
| Event | Company, sequence | Every decision and change, with no contact values. |

A checkout belongs to a node, and each session in it belongs to a user. Two people on one computer can therefore share an account while every use still traces to a named person. The checkout ends when its last session ends.

Store the operator's status only in the existing 002 tables. Compute readiness on each read and never store it.

## Rules for decisions

**New checkout.** In one transaction, lock the company row and then the account, in the order the service already uses. Check in turn: directory is current, caller and node are proven, grant, status, assignment or pool, readiness, agent rules, free slot. Return every reason that applies, unless the caller may not see the account. Such a caller gets the existing "not found" answer.

**Wallet proof comes first.** Issue and check the challenge before that transaction starts, so no lock waits on another process. Consume the challenge inside it, so it works once.

**Renewal.** Extend only a current session. Stale facts, a pause, a pool withdrawal, an ended assignment or an unconfirmed agent change do not stop it. A suspended or revoked wallet does. During a wallet outage, set the expiry to the earlier of the normal expiry and one hour after the last good wallet check.

**Release.** A node reports that its processes stopped before the account becomes free. At expiry with no report, use `release unconfirmed` and require a login check newer than the expiry.

**Clocks.** Use the database clock for expiry, limits and the wallet hour, because service copies can disagree. Refuse node times more than 60 seconds ahead.

**Retries.** Every change carries an operation ID and expected revision. Repeating the same request returns the first result. Reusing an ID for a different request is refused, as in 009.

## Interface

All routes are under `/v1/companies/{company}` unless shown otherwise.

| Route | Caller | Purpose |
| --- | --- | --- |
| `PUT /v1/control/companies/{company}/directory` | Publisher | Replace the directory |
| `GET /accounts/{provider}/{account}/state` | Anyone with access | Facts, assignment, readiness and reasons they may see |
| `POST /accounts/{provider}/{account}/facts` | Account manager | Record reviewed facts, one account or a whole member list |
| `POST /nodes/{node}/challenges` | Node | Get a one-time challenge |
| `PUT /nodes/{node}/logins` | That node | Report its own login state |
| `POST /assignments`, `POST /pools` | Account manager, or a user making an offer | Change assignments and pools |
| `POST /checkouts`, then `/{id}/renew`, `/{id}/release` | Person or agent on a proven node | Take, renew and end a checkout |
| `POST /agents/{agent}/confirmations` | Responsible person | Confirm a changed agent |
| `GET` and `PUT /wallet-step` | Enforcement administrator | See gaps, begin `report`, switch to `enforce` |
| `GET` and `PUT /accounts/{provider}/{account}/contact` | Account manager | Read or change contact details |

Write the exact fields and reason codes in `contracts/assignment-v1.md` in this folder first (T002). Existing routes and replies do not change.

Enforcement administrators are listed in the service's identity configuration, beside access reviewers. The service checks that each is a current human member.

## Delivery sequence

1. **See the real state.** Directory, facts, node login checks and readiness. Read-only for access. Pass SC-001, SC-006 and the fact half of SC-007.
2. **Assign and check out.** Assignments, one node at a time, renewal and release, for people. Refuse agents until slice 3. Pass SC-002, SC-010 and the rest of SC-007. SC-011 needs 006.
3. **Agents and wallets.** Report list, challenge, verifier process, outage hour, changed agents and `enforce`. Pass SC-003, SC-005, SC-008, SC-009 and SC-012.
4. **Pools.** Offers, manager's choice, withdrawal and company block. Pass SC-013.
5. **Contact details.** Separate storage and audited reads. Pass SC-004.
6. **Clients.** Desktop views and the 007 client. openBenches adoption is a later openBenches release, after 1.8.

Slices 4 and 5 do not depend on slice 3.

## Rollout

1. Add the tables and routes with every company setting off. Current behavior must not change.
2. Publish the directory for one test company with invented data, then turn on facts.
3. Turn on checkout for updated clients. Older clients keep working, and the account view says that use without a checkout may not be shown.
4. Begin `report` and review the fixed list.
5. Require a checkout at admission once no older client remains.
6. An enforcement administrator switches to `enforce` when openWallet is ready.

**Rollback.** Turn the company setting off. Checkouts then stop being required, and the records stay. Migrations only add tables, so the previous service version still starts. Returning from `enforce` to `report` is not offered, because the fixed list has ended. Rehearse this before any company switches.

## Verification

Run `cargo test -p opensoft-open-profiler-assignment` for the rules. Run each service test with `--ignored` against all three databases, as CI does. Use a controllable clock in the rules and short limits in the database tests.

Test at least: two service copies racing for one account, a lost reply, a node that vanishes, a wallet revoked during an outage, a clock that is ahead, an old publisher, and an old client. Search every reply, log, event and node file for the test phone number and test token.

Live checks need separate approval. They use one approved QA account for each supported provider login type. They confirm that the check does not renew or change the login. Fixture results cannot stand in for that evidence.

## Risks

- Any program on a computer that can reach the signing helper can act as that node. The node key shows which computer is calling. It gives no access without the user's or agent's own sign-in and grant.
- A provider may offer no way to test a login without refreshing it. Mark that login type `not_tested` and leave it not ready. Do not refresh it to get an answer.
- Seat and role facts are entered by hand, so 30-day reviews are real work. Support a whole member list in one step.
- v0.8.0 also contains new vault, provider and usage work. If it grows too large, move that work to a later release before splitting this feature.
- The draft wallet registry keeps one current key per agent, so an agent on several nodes must share one until openWallet changes that.

# Account Facts, Assignment and Checkout

**Feature** `011-account-facts-assignment` · **Proposed** 2026-12-26 · No release assigned

[Proposal](../../openspec/changes/add-account-facts-assignment/proposal.md) · [Design](../../openspec/changes/add-account-facts-assignment/design.md) · [Quality review](checklists/requirements.md)

An operator can see what is really true about each Codex or Claude company account: whether it is a member of the provider workspace, which seat it has, whether a working login exists and who answers for it. People and agents can be assigned accounts or draw from a shared pool, and every use traces back to a named person.

This feature adds facts, assignment and checkout. It does not replace [002 account status](../002-shared-account-status/spec.md), [006 credential renewal](../006-credential-lifecycle/spec.md), [008 account registration](../008-provider-account-setup/spec.md) or [009 access grants](../009-company-access/spec.md).

## User Scenarios & Testing

### Story 1 — See the real state (P1)

An operator opens an account that has a local login file. The file is empty, so the account shows "Login missing" on that node. A second account is a member with no seat. A third has a working login that belongs to a different account. None is shown as ready, and each names the reason and when it was last checked.

**Independent test.** Create fixtures for an empty login file, a rejected login, a login for the wrong account, a login for the wrong workspace, no seat, a stale check and a fact never checked. Confirm that each gives a different reason and that none is reported as ready.

### Story 2 — Assign an agent (P1)

An operator assigns an account to an agent. The agent has an openWallet record and a responsible person, and may run on two nodes. It checks the account out on the first node. The second node is refused until the first releases it, or uses another assigned account. An agent without a wallet cannot be newly assigned.

**Independent test.** Try to assign an agent with no wallet, a revoked wallet, no responsible person and a wallet that belongs to a different agent. Then start two checkouts of one account from two nodes at the same moment, using two different profiles for that account. Exactly one succeeds.

### Story 3 — Use a shared pool (P2)

A team owns a pool of three accounts. A team member and an agent each check one out. The operator sees who holds each account, on which node and since when. Someone outside the team is refused. An account with an administrator role never appears in the pool.

**Independent test.** Repeat with a pool open to the whole company, a member who leaves the team during a checkout, a node that disappears while holding an account, and a provider mode that is not approved for sharing.

### Story 4 — Protect contact details (P2)

An account manager records the phone number used for provider verification. Other users of the account can see that a number is on record but not the number.

**Independent test.** Read the account as a manager, an assigned user, an agent and an unrelated user. Search catalogs, exports, logs, history and node files for the number.

## Account record

| Field | Values | Notes |
| --- | --- | --- |
| Account | [002](../002-shared-account-status/spec.md) company, provider and account reference | Stable. Several profiles may refer to it. |
| Email | Address used to sign in | Restricted. Never used as the identifier. |
| Phone | Number used for provider verification | Optional and more tightly restricted. See FR-009. |
| Membership | `member`, `not_member`, `unknown` | Whether the account belongs to the company's provider workspace. |
| Seat | `none`, `standard`, `premium`, `other`, `unknown` | Keep the provider's own label beside it. |
| Provider role | `member`, `admin`, `owner`, `unknown` | Role inside the provider workspace. |
| Assignment | See below | Who the account is meant for. |
| Status | [002](../002-shared-account-status/spec.md) `active`, `paused`, `unknown` | The operator's on or off decision. Not a fact. |

Each node reports its own login state:

| Field | Values |
| --- | --- |
| Login | `present`, `missing`, `unknown`. An empty or incomplete file is `missing`. |
| Login type | `subscription_sign_in`, `access_token`, `api_key`, `unknown` |
| Validity | `valid`, `rejected`, `not_tested` |
| Account match | `match`, `mismatch`, `unknown` |
| Workspace match | `match`, `mismatch`, `unknown` |
| Vault copy | `none`, `current`, `outdated`, `unknown` |

## Assignment

| Assigned to | Required |
| --- | --- |
| Person | The person |
| Agent | Agent ID, openWallet ID, responsible person, and allowed nodes (`any` or a list) |
| Pool | Scope (one or more named teams, or the whole company) and responsible person |
| Not assigned | Nothing |

An assignment also has a start time and an optional end time. An agent or person may hold many accounts. The responsible person is always a current human member of the company.

## Functional requirements

- **FR-001** Record membership, seat, provider role, login state, assignment and status separately. Changing one SHALL NOT change another. An unknown value SHALL stay visible as unknown.
- **FR-002** Every membership, seat, role and login fact SHALL carry its source, the time it was observed and who or what observed it. Sources are `provider_admin`, `live_check`, `saved_metadata` and `operator_statement`. When sources disagree, show the conflict and require a new check. An older observation SHALL NOT replace a newer one.
- **FR-003** A file on disk proves only that the file exists. A login is `valid` only after the provider accepts it, and `match` only after the provider's identity matches the registered account and workspace. A login with no readable identity is `unknown`, not a match. Never group accounts as the same because identity is missing.
- **FR-004** Compute readiness and never let anyone type it in. An account is ready on a node only when its status is `active`, membership is `member`, the seat is known and is not `none`, the login is `valid` with account and workspace matching, and no required check is stale. Otherwise return every reason. Readiness SHALL NOT change the 002 status, and [002 admission](../002-shared-account-status/contracts/account-status-v1.md) still decides whether new work may start.
- **FR-005** Assignment records intent and gives no access by itself. Use still requires a current [009](../009-company-access/spec.md) grant and 002 admission. Show an assignment without a matching grant, and a grant without a matching assignment, as differences to resolve.
- **FR-006** An agent assignment SHALL name the agent ID, an openWallet ID and a responsible person. The agent ID SHALL equal the wallet record's `holder_id`, and the holder class SHALL be `agent`. The wallet ID is evidence of authority and SHALL NOT be used as the agent's identity. A missing, revoked or mismatched wallet blocks new assignment and checkout.
- **FR-007** An agent checkout SHALL prove possession of a current key declared by its wallet. Record the wallet ID and key ID used. An agent on several nodes should use a separate key on each, so that one node can be retired alone. Never store private keys.
- **FR-008** Pools SHALL have a scope and a responsible person. Check team membership at each checkout. Sharing is off by default and needs a recorded decision for that provider and login type under [006](../006-credential-lifecycle/spec.md). An account with an `admin`, `owner` or `unknown` provider role SHALL NOT join a pool or match a name pattern. It needs an explicit assignment.
- **FR-009** Store email and phone only in the company's private account store. Only account managers may read a phone number, and each read is audited. Others see only whether one is on record. Neither value may appear in public repositories, catalogs, logs, history or generated reports. Phone numbers SHALL NOT be copied to nodes. An expected email may be delivered to a node only for an authorized profile.
- **FR-010** Before managed use, take a checkout for the account that names the user (a person or an agent), the node, the profile, the start time and the expiry. Allow only one node to hold an account at a time, even through different profiles. Several sessions on that node may share the checkout. Allow more than one node only where 006 has approved independent sign-in on each device.
- **FR-011** Renew a checkout while it is in use. Release it on completion or expiry. The holder, the responsible person or an account manager may end it. If a node cannot confirm that it stopped, show `release unconfirmed` and require a new login check before the next checkout. Expiry SHALL NOT claim that the login was revoked.
- **FR-012** Revoking a wallet, ending an assignment, or losing team membership or the responsible person blocks new checkouts at once. Flag current ones for the responsible person or, if there is none, an account manager. Report separately whether the provider login itself was signed out.
- **FR-013** Keep node login reports and checkouts in the service, not in Git. A node may report only on itself and SHALL send no credential, token fingerprint or raw provider response. Every company sets its own staleness limits.
- **FR-014** Introduce the wallet requirement in two steps: `report` and `enforce`. In `report`, list existing agents and workloads that lack a wallet or responsible person, and let their current grants continue. Each company switches to `enforce` explicitly. New agent assignments require a wallet in both steps.

## Success criteria

- **SC-001** Every fixture in Story 1 returns the correct reason. Zero accounts with a missing, rejected, unverified or mismatched login are reported as ready.
- **SC-002** In 100 simultaneous attempts from two nodes on one account, exactly one node holds it each time, including through different profiles.
- **SC-003** Every checkout resolves to a named person: the user, or the person responsible for the agent. Agent checkouts also identify the wallet key.
- **SC-004** Zero phone numbers appear outside the private account store and authorized reads.
- **SC-005** Turning on `report` changes no existing grant or running work. Turning on `enforce` blocks every agent on the reported list that still has a gap, and no others.

## Example

Every value below is invented.

| Account | Member | Seat | Login on `node-a` | Assigned to | Ready on `node-a` |
| --- | --- | --- | --- | --- | --- |
| `codex/example-01` | member | premium | valid, match | Agent `agent:example-reviewer`, wallet `wal-example-0001`, responsible: Person A | Yes |
| `codex/example-02` | member | standard | valid, **mismatch** | Person B | No: login is for another account |
| `claude/example-03` | member | **none** | present, not tested | Pool: Example Team, responsible: Person A | No: no seat; login not tested |
| `claude/example-04` | member | standard | **missing** | Not assigned | No: login missing |

## Dependencies and scope

- 002 owns status and admission. 006 owns renewal, vault generations and the sharing decision for each login type. 008 owns registration. 009 owns access grants.
- openWallet owns wallet records, keys and revocation. Its [core rules](https://github.com/opensoft/openWallet-spec/blob/main/openspec/specs/openxwallet/spec.md) say that a wallet identifier never becomes a subject identifier.
- openBenches displays readiness and calls checkout. It keeps no separate copy of these rules.
- Out of scope: buying or changing seats, reading a provider's admin site automatically, choosing accounts automatically, storing credentials, and migrating any company's existing records.
- This feature does not decide whether a provider's terms allow an account to be shared.

## Open questions

1. How do each provider's seat labels map to `standard` and `premium`? Keep unmapped labels as `other`.
2. How old may each kind of check be before it is stale?
3. Which wallet verifier will the service use, and what happens when it is unavailable? Until this is decided, refuse agent checkouts.
4. When does each existing workload move from `report` to `enforce`?

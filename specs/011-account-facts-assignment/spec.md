# Account Facts, Assignment and Checkout

**Feature** `011-account-facts-assignment` · **Proposed** 2026-12-26 · Planned for [v0.8.0](../../releases/README.md)

[Proposal](../../openspec/changes/add-account-facts-assignment/proposal.md) · [Design](../../openspec/changes/add-account-facts-assignment/design.md) · [Plan](plan.md) · [Tasks](tasks.md) · [Quality review](checklists/requirements.md)

An operator can see what is really true about each Codex or Claude company account: whether it belongs to a provider workspace or is an individual account, which seat or plan it has, whether a working login exists and who answers for it. People and agents can be assigned accounts or draw from a shared pool, and every use traces back to a named person.

This feature adds facts, assignment and checkout. It does not replace [002 account status](../002-shared-account-status/spec.md), [006 credential renewal](../006-credential-lifecycle/spec.md), [008 account registration](../008-provider-account-setup/spec.md) or [009 access grants](../009-company-access/spec.md).

## User Scenarios & Testing

### Story 1 — See the real state (P1)

An operator opens an account that has a local login file. The file is empty, so the account shows "Login missing" on that node. A second account is a member with no seat. A third has a working login that belongs to a different account. None is shown as ready, and each names the reason and when it was last checked.

**Independent test.** Create fixtures for an empty login file, a rejected login, a login for the wrong account, a login for the wrong workspace, no seat, a stale check and a fact never checked. Confirm that each gives a different reason and that none is reported as ready.

An operator also opens an individual account. It shows its plan in place of a workspace seat. When the plan changes from Max to Ultra, the account and profile names stay the same.

**Independent test.** Create fixtures for an individual account with a known plan, an unknown plan and a plan that does not include the profile's product. Only the first can be ready. Change its plan and confirm that its account reference, profile name and assignment do not change.

### Story 2 — Assign an agent (P1)

An operator assigns an account to an agent. The agent has an openWallet record and a responsible person, and may run on two nodes. It checks the account out on the first node. The second node is refused until the first releases it, or uses another assigned account. An agent without a wallet cannot be newly assigned.

**Independent test.** Try to assign an agent with no wallet, a revoked wallet, no responsible person and a wallet that belongs to a different agent. In `report`, confirm that a listed agent without a wallet can take a checkout, and that an unlisted agent or one with a revoked wallet cannot. In `enforce`, confirm that all three are refused. Then start two checkouts of one account from two nodes at the same moment, using two different profiles for that account. Exactly one succeeds.

The wallet check goes down while the agent is working. The agent can keep renewing for up to one hour after its last successful wallet check. A new agent checkout is refused with "Wallet check unavailable".

**Independent test.** Stop the wallet check during a checkout. Confirm that new agent checkouts are refused, that the current one never lasts beyond the hour, and that a person's checkout is unaffected. Restore the check with the wallet revoked and confirm that the next renewal is refused with a different reason.

### Story 3 — Use a shared pool (P2)

A team owns a pool of three accounts. A team member and an agent each check one out. The operator sees who holds each account, on which node and since when. Someone outside the team is refused. An account with an administrator role never appears in the pool.

**Independent test.** Repeat with a pool open to the whole company, a member who leaves the team during a checkout, a node that disappears while holding an account, and a provider the company has blocked from sharing. Have a user who does not manage an account offer it, and confirm that it joins only after its manager agrees. Then have the manager withdraw it during a checkout.

### Story 4 — Protect contact details (P2)

An account manager records the phone number used for provider verification. Other users of the account can see that a number is on record but not the number.

**Independent test.** Read the account as a manager, an assigned user, an agent and an unrelated user. Search catalogs, exports, logs, history and node files for the number.

## Terms

- **Node.** One computer. Its bench containers count as part of it, including after a bench is recreated. A gateway that runs requests itself is its own node, and its clients are not nodes for that account.
- **Agent ID.** The stable name of an agent. The company's trusted publisher links it to the [009](../009-company-access/spec.md) workload identities that may act as that agent. A caller cannot supply or change the link.
- **Account manager.** A current human member with the 009 management right on that account. Account managers assign the accounts they manage, and a pool needs one for every account in it.
- **Enforcement administrator.** A current human member the company explicitly names to switch on `enforce`. Managing an account does not give this right.
- **Individual account.** A subscription plan for one user that the company registered and manages. A person's own login outside company management stays local and is not covered here.
- **Suspended wallet or key.** Refused in the same way as a revoked one until openWallet lifts the suspension.

## Account record

| Field | Values | Notes |
| --- | --- | --- |
| Account | [002](../002-shared-account-status/spec.md) company, provider and account reference | Stable. Several profiles may refer to it. |
| Account type | `workspace`, `individual`, `unknown` | Whether access comes from a company workspace or a company-managed individual subscription. |
| Email | Address used to sign in | Restricted. Never used as the identifier. |
| Phone | Number used for provider verification | Optional and more tightly restricted. See FR-009. |
| Membership | `member`, `not_member`, `not_applicable`, `unknown` | Whether the account belongs to the company's provider workspace. |
| Seat | `none`, `standard`, `premium`, `other`, `not_applicable`, `unknown` | See [Seats and plans](#seats-and-plans). |
| Plan | A plan name, `not_applicable`, `unknown` | Individual accounts only. See [Seats and plans](#seats-and-plans). |
| Provider role | `member`, `admin`, `owner`, `not_applicable`, `unknown` | Role inside the provider workspace. |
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

## Seats and plans

A `workspace` account has a membership, seat and role, and its plan is `not_applicable`. An `individual` account has a plan, and its membership, seat and role are `not_applicable`. Always keep the provider's own label beside the value. A label missing from these tables is `unknown` until it is added.

| Workspace seat label | Seat |
| --- | --- |
| Claude Team: Standard | `standard` |
| Claude Team: Premium | `premium` |
| Claude Team: No seat assigned | `none` |
| ChatGPT Business: Standard | `standard` |
| ChatGPT Business: Premium | `premium` |
| ChatGPT Business: legacy Codex seat | `other` |

| Individual plan label | Plan |
| --- | --- |
| Claude: Free, Pro, Max, Ultra | `free`, `pro`, `max`, `ultra` |
| ChatGPT: Pro 100, Pro 200 | `pro-100`, `pro-200` |

A provider may report less detail than the plan name. A login that says only "Pro" does not show which ChatGPT Pro plan it has, so that plan needs another source or stays `unknown`.

Name an individual profile for its account type and number, such as `ind-001`, shown as "Ind-001" under "Individual". Never put the plan in the name.

## How long a check lasts

| What is checked | Default limit | When it runs out |
| --- | --- | --- |
| Account type, membership, seat, plan and provider role | 30 days | Blocks new checkouts |
| Login validity, account match and workspace match | 24 hours | Blocks new checkouts |
| Vault copy | 7 days | Warning only |
| Status, access grant and pool team membership | None. Check at every checkout. | Not applicable |
| Agent wallet | None. Check at every checkout and renewal. | See FR-019 for outages |

A limit runs from the time the fact was observed. Warn 7 days before a 30-day check runs out. These are defaults, and a company may set its own.

## Assignment

| Assigned to | Required |
| --- | --- |
| Person | The person |
| Agent | Agent ID, openWallet ID, responsible person, and allowed nodes (`any` or a list) |
| Pool | Scope (one or more named teams, or the whole company) and responsible person |
| Not assigned | Nothing |

An assignment also has a start time and an optional end time. An agent or person may hold many accounts. The responsible person is always a current human member of the company.

## Functional requirements

- **FR-001** Record account type, membership, seat, plan, provider role, login state, assignment and status separately. Changing one SHALL NOT change another. An unknown value SHALL stay visible as unknown.
- **FR-002** Every account type, membership, seat, plan, role and login fact SHALL carry its source, the time it was observed and who or what observed it. Sources are `provider_admin`, `live_check`, `saved_metadata` and `operator_statement`. When sources disagree, show the conflict and require a new check. An older observation SHALL NOT replace a newer one.
- **FR-003** A file on disk proves only that the file exists. A login is `valid` only after the provider accepts it, and `match` only after the provider's identity matches the registered account and workspace. A login with no readable identity is `unknown`, not a match. Never group accounts as the same because identity is missing.
- **FR-004** Compute readiness and never let anyone type it in. An account is ready on a node only when its status is `active`, its account type is known, the login is `valid` with account and workspace matching, and no required check is stale. A workspace account also needs membership `member` and a seat that is known and is not `none`. An individual account also needs a known plan that includes the product its profile uses. For an individual account, the workspace to match is its own personal one. Otherwise return every reason. Readiness SHALL NOT change the 002 status, and [002 admission](../002-shared-account-status/contracts/account-status-v1.md) still decides whether new work may start.
- **FR-005** Assignment records intent and gives no access by itself. Use still requires a current [009](../009-company-access/spec.md) grant and 002 admission. Show an assignment without a matching grant, and a grant without a matching assignment, as differences to resolve.
- **FR-006** An agent assignment SHALL name the agent ID, an openWallet ID and a responsible person. The agent ID SHALL equal the wallet record's `holder_id`, and the holder class SHALL be `agent`. A workload that requests a checkout as an agent SHALL have a current trusted link to that agent ID. Otherwise refuse it. A workload listed under FR-014 that has no agent ID yet uses its own 009 identity, and the missing agent ID is recorded. The wallet ID SHALL NOT be used as the agent's identity. A missing, suspended, revoked or mismatched wallet blocks new assignment and checkout, except for a missing wallet under the FR-014 exception.
- **FR-007** An agent checkout SHALL prove possession of a current key declared by its wallet, except under the FR-014 exception. Record the wallet ID and key ID used. An agent on several nodes should use a separate key on each, so that one node can be retired alone. Never store private keys. FR-018 defines the check.
- **FR-008** Pools SHALL have a scope and a responsible person. Check team membership at each checkout. An account joins a pool only when its account manager adds it, and no second approval is needed. Another user of the account may offer it, but the manager must agree first. Before adding it, remind the manager to check the provider's terms. Record who offered it, who added it and when. The manager may withdraw it at any time: new checkouts from the pool stop, and current work may finish and renew. A company may block sharing for a provider. That stops new pool checkouts in the same way. [006](../006-credential-lifecycle/spec.md) still decides how a login may be used across devices. An account with an `admin`, `owner` or `unknown` provider role SHALL NOT join a pool or match a name pattern. It needs an explicit assignment.
- **FR-009** Store phone numbers only in the company's private account store. Only account managers may read one, and each read is audited. Others see only whether one is on record. A sign-in email may also be kept in the company's private [003](../003-company-profile-provisioning/spec.md) catalog as the expected identity, and in an [008](../008-provider-account-setup/spec.md) setup request, under their access rules. Neither value may appear in public repositories, logs, history or generated reports, and a phone number SHALL NOT appear in any catalog or setup request. Phone numbers SHALL NOT be copied to nodes. An expected email may be delivered to a node only for an authorized profile.
- **FR-010** Before managed use, take a checkout for the account that names the user (a person or an agent), the node, the profile, the start time and the expiry. Allow only one node to hold an account at a time, even through different profiles. Several sessions on that node may share the checkout. Allow more than one node only where [006](../006-credential-lifecycle/spec.md) has approved concurrent use for that provider and login type, and only within that approval. Each node then has its own checkout. Renewal by 006's maintenance worker is not account use and needs no checkout. A checkout does not replace 002 admission for each operation.
- **FR-011** Renew a checkout while it is in use. Release it on completion or expiry. The holder, the responsible person or an account manager may end it. If a node cannot confirm that it stopped, show `release unconfirmed` and require a new login check before the next checkout. Expiry SHALL NOT claim that the login was revoked.
- **FR-012** Suspending or revoking a wallet, ending an assignment, or losing team membership or the responsible person blocks new checkouts at once. Flag current ones for the responsible person or, if there is none, an account manager. A suspended or revoked wallet also stops renewal. Report separately whether the provider login itself was signed out.
- **FR-013** Keep node login reports and checkouts in the service, not in Git. A node may report only on itself and SHALL send no credential, token fingerprint or raw provider response.
- **FR-014** Introduce the wallet requirement in two steps: `report` and `enforce`. In `report`, list existing agents and workloads that lack a wallet or responsible person, and let their current grants continue. An agent or workload on that list may keep taking checkouts without a wallet, wallet key or responsible person. Each such checkout records the agent or workload ID and the missing items, and still meets every other rule. The list is fixed when `report` begins, so later agents never join it. The exception covers missing items only: a suspended, revoked or mismatched wallet still blocks checkout. It ends for an agent once its gaps are closed, and for everyone when the company switches to `enforce`, which each company does explicitly. New agent assignments require a wallet and responsible person in both steps.
- **FR-015** Map seat and plan labels only through the tables above. A plan or seat change SHALL NOT change an account reference, profile name, assignment or grant. Changing account type SHALL require new checks of every fact that depends on it.
- **FR-016** Apply the limits in [How long a check lasts](#how-long-a-check-lasts). A company may change them, and each change records the actor, time, and old and new values. A check that runs out SHALL block new checkouts only. Current work may finish and renew its checkout.
- **FR-017** Successful provider use that confirms the account and workspace counts as a login check. A rejected login ends that node's login check at once. So does a changed login file, unless the change is a completed 006 renewal that the provider accepted and whose account and workspace still match. That renewal counts as a new login check. A reported change to a seat, plan, role, membership or account type ends the earlier check of that fact. One review of a provider's member list may update every account shown on it, with the same source, time and reviewer.
- **FR-018** Check wallets with an accepted release of openWallet's verifier, run by the service, and a wallet registry the company trusts. Never trust a key or wallet record supplied by the agent, and do not write a separate version of openWallet's rules. For each check, the service issues a one-time challenge tied to that agent, node and checkout request. The check passes only if the signature is valid, the wallet and key are current and neither suspended nor revoked, and the holder is that agent. Passing proves possession of the key and gives no access. Until an accepted release is in use, count wallet proof as a missing item under FR-014, refuse all other agent checkouts, and do not allow `enforce`.
- **FR-019** When a wallet check cannot be completed, refuse new agent checkouts and never reuse an earlier result for one. A current checkout may still renew, but its expiry SHALL NOT be later than one hour after its last successful wallet check. Failed attempts and renewals during the outage do not restart the hour. Report `wallet check unavailable` separately from `wallet refused`. A refused wallet stops renewal at once, with no extra hour. This allowance is a deliberate, limited exception to openWallet's rule that revocation is checked at use. It covers only work that already passed a check. Checkouts by people, and FR-014 checkouts for agents with no wallet, are not affected.
- **FR-020** The target date for `enforce` is 30 days after openWallet publishes the first accepted verifier release. Show the date, the days left and every listed agent that still has a gap. The date SHALL NOT switch anything by itself. An enforcement administrator makes the switch after seeing which agents it would block, and the service records who switched, when, and that list. If the date passes, stay in `report` and show the switch as overdue.
- **FR-021** When an agent's declared model, prompt, tools or other openWallet composition part is reported as changed, refuse its new checkouts with `agent change not confirmed`. Current work may finish and renew its checkout if every other rule still passes. The responsible person confirms the exact new version; if there is none, an account manager does. An agent cannot confirm itself, and another change needs another confirmation. Accept reports only from the company's trusted publisher or openWallet. Record who confirmed, when, and the old and new composition hashes, but never the prompt or other contents. Confirming restores no openWallet grant and changes no 009 grant. This applies in both `report` and `enforce`.

## Success criteria

- **SC-001** Every fixture in Story 1 returns the correct reason. Zero accounts with a missing, rejected, unverified or mismatched login are reported as ready.
- **SC-002** In 100 simultaneous attempts from two nodes on one account, exactly one node holds it each time, including through different profiles, unless 006 has approved concurrent use.
- **SC-003** Every checkout resolves to a named person: the user, or the person responsible for the agent. Agent checkouts also identify the wallet key. The only exceptions are checkouts allowed by FR-014, and each of those records what is missing.
- **SC-004** Zero phone numbers appear outside the private account store and authorized reads.
- **SC-005** Turning on `report` changes no existing grant or running work, and every listed agent can still take its next checkout. Turning on `enforce` blocks every agent on the reported list that still has a gap, and no others.
- **SC-006** Every label in the seat and plan tables maps to its listed value, and every other label maps to `unknown`. Zero plan changes alter an account reference or profile name.
- **SC-007** With default limits, a 30-day fact and a 24-hour login check each pass just before the limit and block a new checkout just after it. Zero current checkouts end because a check ran out.
- **SC-008** With the wallet check down, zero new agent checkouts that need it succeed, and zero current ones last more than one hour past their last successful wallet check. A replayed challenge, a key supplied by the agent, and a suspended or revoked wallet or key are each refused.
- **SC-009** Passing the target date changes no checkout result. Every switch to `enforce` has a named person and a record of the agents it would block.
- **SC-010** A host and its bench share one checkout, and a second computer is refused. A workload that claims an agent ID it is not linked to is refused.
- **SC-011** A completed renewal that still matches the account leaves the login check current. Any other change to the login file ends it.
- **SC-012** After a reported agent change, zero new checkouts succeed until the new version is confirmed, and zero current checkouts end because of the change.
- **SC-013** Zero accounts join a pool without their manager's recorded action. After a withdrawal or a company block, zero new pool checkouts of that account succeed, and zero current ones end because of it.

## Example

Every value below is invented.

| Account | Member | Seat or plan | Login on `node-a` | Assigned to | Ready on `node-a` |
| --- | --- | --- | --- | --- | --- |
| `codex/example-01` | member | premium | valid, match | Agent `agent:example-reviewer`, wallet `wal-example-0001`, responsible: Person A | Yes |
| `codex/example-02` | member | standard | valid, **mismatch** | Person B | No: login is for another account |
| `claude/example-03` | member | **none** | present, not tested | Pool: Example Team, responsible: Person A | No: no seat; login not tested |
| `claude/example-04` | member | standard | **missing** | Not assigned | No: login missing |
| `claude/example-ind-01` | not applicable | plan: ultra | valid, match | Person A | Yes |

## Dependencies and scope

- 002 owns status and admission. 006 owns renewal, vault generations and the sharing decision for each login type. 008 owns registration. 009 owns access grants.
- openWallet owns wallet records, keys, revocation and the verifier. Agent checkouts that need a wallet depend on its first accepted verifier release. Separate keys for each node also need a registry that keeps several current keys for one agent. The draft registry keeps one, so until that changes, an agent can use only one key at a time. Its [core rules](https://github.com/opensoft/openWallet-spec/blob/main/openspec/specs/openxwallet/spec.md) say that a wallet identifier never becomes a subject identifier.
- [005](../005-api-connection-management/spec.md) owns API connections. API accounts have no seat, plan or checkout under this feature.
- openBenches displays readiness and calls checkout. It keeps no separate copy of these rules.
- Out of scope: buying or changing seats, reading a provider's admin site automatically, choosing accounts automatically, storing credentials, renaming existing profiles, and migrating any company's existing records.
- A wallet check does not detect a changed model, prompt or tool. The service can act only on changes reported to it, and shows when an agent's composition was last reported.
- This feature does not decide whether a provider's terms allow an account to be shared. The account manager who adds it must check.

## Open questions

None.

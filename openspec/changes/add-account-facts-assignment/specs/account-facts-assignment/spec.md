## ADDED Requirements

### Requirement: Separate account facts
The service SHALL record account type, membership, seat, plan, provider role and per-node login state separately, each with its source and observation time, and SHALL keep unknown values visible.

#### Scenario: A member without a seat
- **WHEN** an account belongs to the provider workspace but has no seat
- **THEN** the service reports both facts and does not report the account as ready

#### Scenario: An empty login file
- **WHEN** a node has a login file that contains no usable credential
- **THEN** the node reports the login as missing

### Requirement: Seats and individual plans
A workspace account SHALL have a seat and an individual account SHALL have a plan. The service SHALL map provider labels only through the feature's tables, SHALL keep the provider's label, and SHALL treat an unlisted label as unknown.

#### Scenario: An individual plan changes
- **WHEN** an individual account moves from one plan to another
- **THEN** the plan fact changes and the account reference, profile name, assignment and grants stay the same

#### Scenario: An unlisted seat label
- **WHEN** a provider reports a seat label that is not in the table
- **THEN** the seat is unknown, the label is shown and the account is not ready

#### Scenario: A login gives only part of the plan name
- **WHEN** a login does not show which of several plans the account has
- **THEN** the service does not infer the plan from that login

### Requirement: Computed readiness
The service SHALL compute readiness from current facts and the account status, SHALL return every blocking reason, and SHALL NOT accept a manually entered readiness value.

#### Scenario: Login for another account
- **WHEN** a provider accepts a login whose identity differs from the registered account
- **THEN** the account is not ready and the reason is an account mismatch

#### Scenario: Individual account
- **WHEN** an individual account has a known plan that includes the profile's product and every other check passes
- **THEN** the account is ready without a workspace membership or seat

#### Scenario: Identity cannot be read
- **WHEN** a login carries no readable account identity
- **THEN** its account match is unknown and it is not grouped with any other account

### Requirement: Limits on the age of checks
By default, account type, membership, seat, plan and provider role checks SHALL last 30 days, and login checks SHALL last 24 hours. A company MAY change these limits, and every change SHALL be recorded. An expired check SHALL block new checkouts and SHALL NOT end current ones.

#### Scenario: A seat check runs out during work
- **WHEN** a seat check passes its limit while a node holds the account
- **THEN** that work may finish and renew its checkout, and the next new checkout is refused until the seat is checked again

#### Scenario: Recent use confirms a login
- **WHEN** a provider accepted the login within the limit and confirmed its account and workspace
- **THEN** no separate login test is needed

#### Scenario: A renewal changes the login file
- **WHEN** a completed 006 renewal was accepted by the provider and still matches the account and workspace
- **THEN** it counts as a new login check

#### Scenario: A login file changes
- **WHEN** a node's login file changes for any other reason after its last check
- **THEN** that check no longer counts and the login must be checked again

### Requirement: Accountable agent assignment
An agent assignment SHALL name the agent ID, an openWallet ID whose holder is that agent, and a responsible person. The wallet ID SHALL NOT serve as the agent ID.

#### Scenario: Agent without a wallet
- **WHEN** an operator tries to assign an account to an agent without a current wallet
- **THEN** the service refuses the assignment

#### Scenario: Workload is not linked to the agent
- **WHEN** a workload requests a checkout as an agent it has no trusted link to
- **THEN** the service refuses the checkout

#### Scenario: Existing workload during changeover
- **WHEN** the company is in the report step and an existing workload has no wallet
- **THEN** the service lists the gap, leaves its current grants unchanged and still allows its checkouts, recording what is missing

#### Scenario: Agent added after the report step begins
- **WHEN** an agent that is not on the original list requests a checkout without a wallet
- **THEN** the service refuses the checkout

#### Scenario: Revoked wallet during changeover
- **WHEN** a listed agent has a wallet that is suspended, revoked or belongs to another agent
- **THEN** the service refuses the checkout

#### Scenario: Company enforces wallets
- **WHEN** the company switches to the enforce step and a listed agent still has a gap
- **THEN** the service refuses its next checkout

### Requirement: Wallet verification
The service SHALL check an agent's wallet at every checkout and renewal, using an accepted release of openWallet's verifier, a one-time challenge and a registry the company trusts. The listed-agent exception still applies to missing items. A passing check SHALL NOT give access by itself.

#### Scenario: Agent supplies its own key
- **WHEN** an agent signs the challenge with a key that is not in the trusted registry
- **THEN** the service refuses the checkout

#### Scenario: Challenge is used twice
- **WHEN** a signed challenge is presented a second time
- **THEN** the service refuses it

#### Scenario: No accepted verifier release
- **WHEN** no accepted verifier release is in use
- **THEN** only listed agents may take agent checkouts, and the company cannot switch to the enforce step

### Requirement: Target date for enforcing wallets
The service SHALL show a target date 30 days after the first accepted openWallet verifier release. Only a person the company has named as an enforcement administrator SHALL switch a company to the enforce step, after seeing which agents would be blocked.

#### Scenario: Target date passes
- **WHEN** the target date passes and nobody has made the switch
- **THEN** the company stays in the report step and the switch is shown as overdue

#### Scenario: A person makes the switch
- **WHEN** an enforcement administrator switches to the enforce step
- **THEN** the service records that person, the time and the agents that still had gaps

### Requirement: Wallet check outage
When a wallet check cannot be completed, the service SHALL refuse new agent checkouts that need it. A current checkout MAY renew, but SHALL NOT last more than one hour past its last successful wallet check.

#### Scenario: New checkout during an outage
- **WHEN** an agent that passed a check minutes ago requests a new checkout during an outage
- **THEN** the service refuses it and reports that the wallet check is unavailable

#### Scenario: Current work during an outage
- **WHEN** a working agent renews 40 minutes after its last successful wallet check
- **THEN** the renewal succeeds and expires no later than 20 minutes from then

#### Scenario: Wallet refused at renewal
- **WHEN** the wallet check completes and reports a suspended or revoked wallet
- **THEN** the service refuses the renewal, even within the hour

### Requirement: Changed agents
When an agent's composition is reported as changed, the service SHALL refuse its new checkouts until the responsible person, or an account manager if there is none, confirms the new version. An agent SHALL NOT confirm itself.

#### Scenario: Agent changes during work
- **WHEN** a trusted source reports a changed prompt while the agent holds an account
- **THEN** the current work may finish and renew, and the agent's next new checkout is refused until the change is confirmed

#### Scenario: Agent changes again
- **WHEN** another change is reported after a confirmation
- **THEN** the earlier confirmation does not cover it

### Requirement: Scoped pools
A pool SHALL name its teams or the whole company and a responsible person. An account SHALL join a pool only when its account manager adds it, after a reminder to check the provider's terms. No second approval is needed. A company MAY block sharing for a provider. Accounts with an administrator, owner or unknown provider role SHALL be excluded.

#### Scenario: A user offers an account
- **WHEN** someone who uses but does not manage an account offers it to a pool
- **THEN** it joins only after its account manager agrees

#### Scenario: A manager withdraws an account
- **WHEN** the manager withdraws an account that is checked out from the pool
- **THEN** current work may finish and renew, and new checkouts from the pool are refused

#### Scenario: Administrator account matches a pattern
- **WHEN** a pool pattern matches an account with an administrator role
- **THEN** the account is excluded and the operator is told why

### Requirement: One node per account
The service SHALL allow only one node to hold an account at a time, across all its profiles, unless feature 006 has approved concurrent use for that provider and login type. A computer and its bench containers SHALL count as one node.

#### Scenario: A host and its bench
- **WHEN** a bench on the same computer uses an account its host has checked out
- **THEN** they share the checkout

#### Scenario: Two nodes use different profiles
- **WHEN** two nodes request the same account through different profiles
- **THEN** only one checkout succeeds

#### Scenario: A node disappears
- **WHEN** a checkout expires and its node has not confirmed that it stopped
- **THEN** the service shows an unconfirmed release and requires a login check before the next checkout

### Requirement: Protected contact details
Phone numbers SHALL stay in the company's private account store. Sign-in emails SHALL stay in that store, the private company catalog and setup requests. Only account managers SHALL read phone numbers, and every read SHALL be audited.

#### Scenario: An assigned user reads the account
- **WHEN** a user who does not manage the account reads its record
- **THEN** the response shows whether a phone number is on record and omits the number

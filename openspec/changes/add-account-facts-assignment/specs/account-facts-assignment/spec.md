## ADDED Requirements

### Requirement: Separate account facts
The service SHALL record membership, seat, provider role and per-node login state separately, each with its source and observation time, and SHALL keep unknown values visible.

#### Scenario: A member without a seat
- **WHEN** an account belongs to the provider workspace but has no seat
- **THEN** the service reports both facts and does not report the account as ready

#### Scenario: An empty login file
- **WHEN** a node has a login file that contains no usable credential
- **THEN** the node reports the login as missing

### Requirement: Computed readiness
The service SHALL compute readiness from current facts and the account status, SHALL return every blocking reason, and SHALL NOT accept a manually entered readiness value.

#### Scenario: Login for another account
- **WHEN** a provider accepts a login whose identity differs from the registered account
- **THEN** the account is not ready and the reason is an account mismatch

#### Scenario: Identity cannot be read
- **WHEN** a login carries no readable account identity
- **THEN** its account match is unknown and it is not grouped with any other account

### Requirement: Accountable agent assignment
An agent assignment SHALL name the agent ID, an openWallet ID whose holder is that agent, and a responsible person. The wallet ID SHALL NOT serve as the agent ID.

#### Scenario: Agent without a wallet
- **WHEN** an operator tries to assign an account to an agent without a current wallet
- **THEN** the service refuses the assignment

#### Scenario: Existing workload during changeover
- **WHEN** the company is in the report step and an existing workload has no wallet
- **THEN** the service lists the gap and leaves its current grants unchanged

### Requirement: Scoped pools
A pool SHALL name its teams or the whole company and a responsible person. Sharing SHALL stay off until it is approved for that provider and login type. Accounts with an administrator, owner or unknown provider role SHALL be excluded.

#### Scenario: Administrator account matches a pattern
- **WHEN** a pool pattern matches an account with an administrator role
- **THEN** the account is excluded and the operator is told why

### Requirement: One node per account
The service SHALL allow only one node to hold an account at a time, across all its profiles, unless independent sign-in on each device is approved.

#### Scenario: Two nodes use different profiles
- **WHEN** two nodes request the same account through different profiles
- **THEN** only one checkout succeeds

#### Scenario: A node disappears
- **WHEN** a checkout expires and its node has not confirmed that it stopped
- **THEN** the service shows an unconfirmed release and requires a login check before the next checkout

### Requirement: Protected contact details
Sign-in email and phone SHALL stay in the company's private account store. Only account managers SHALL read phone numbers, and every read SHALL be audited.

#### Scenario: An assigned user reads the account
- **WHEN** a user who does not manage the account reads its record
- **THEN** the response shows whether a phone number is on record and omits the number

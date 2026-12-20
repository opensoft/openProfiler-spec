## ADDED Requirements

### Requirement: Reviewed provider setup
The desktop SHALL show a maintained model maker directory and open only reviewed official provider setup URLs in the system browser. A directory entry SHALL NOT imply a working account or connection.

#### Scenario: Z.ai signup
- **WHEN** an operator selects Z.ai and opens its signup page
- **THEN** the system browser opens the reviewed Z.ai URL and the desktop retains no provider password, key or session

### Requirement: Distinct account modes
The Z.ai wizard SHALL distinguish Standard API access from GLM Coding Plan access and SHALL NOT offer the Coding Plan as a shared gateway route without separate authorization.

#### Scenario: Coding Plan selected
- **WHEN** the operator selects the GLM Coding Plan
- **THEN** the wizard shows supported-tool guidance and does not mark OmniRoute or factories ready

### Requirement: Inert setup requests
A company setup request SHALL remain non-secret and unusable until independent provider identity, ownership, plan and company binding review completes.

#### Scenario: Browser sign-in completed
- **WHEN** a user signs in on a provider website but no approved registration and connection exist
- **THEN** the company account remains pending or absent and no model turn begins

## ADDED Requirements

### Requirement: Intersected permissions
A managed connection SHALL honor the controlling account, credential binding, permitted models and target environment together.

#### Scenario: A valid gateway key has a paused controlling account
- **WHEN** an authorized client dispatches a new gateway turn after a pause
- **THEN** the operation is refused before any provider request

### Requirement: Destination integrity
A client SHALL restrict credential use to the reviewed endpoint and approved revision.

#### Scenario: A target changes
- **WHEN** a configured endpoint redirects to a different origin
- **THEN** the client refuses to send credentials to the other origin

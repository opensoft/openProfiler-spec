## ADDED Requirements

### Requirement: Bounded delivery
The hosted broker SHALL verify explicit use rights and fresh account admission for the exact binding before releasing any credential.

#### Scenario: Manager lacks use rights
- **WHEN** a status manager without credential rights requests a valid binding
- **THEN** the broker denies delivery and records a safe outcome

### Requirement: Recoverable publication
The broker SHALL serialize updates against the accepted generation and reconcile uncertain writes.

#### Scenario: The vault accepted a timed-out write
- **WHEN** a publisher repeats the original operation after a timeout
- **THEN** the broker resolves the existing version or blocks further writes pending recovery

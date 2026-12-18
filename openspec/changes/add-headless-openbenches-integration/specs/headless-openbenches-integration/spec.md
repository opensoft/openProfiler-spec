## ADDED Requirements

### Requirement: Verified installation
The installer SHALL verify artifact integrity and contract compatibility before activating a pinned release.

#### Scenario: Invalid candidate
- **WHEN** a candidate digest or contract range does not match
- **THEN** the verified installation and existing profile stores remain unchanged

### Requirement: Managed launch
Every supported launcher SHALL enforce current account admission immediately before starting managed work and preserve independent personal use.

#### Scenario: A queued launch outlives an allow decision
- **WHEN** the account is paused while the launcher waits for a profile lease
- **THEN** a fresh check blocks the launch on both host and container

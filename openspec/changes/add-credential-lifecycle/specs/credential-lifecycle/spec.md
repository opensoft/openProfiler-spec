## ADDED Requirements

### Requirement: Exclusive refresh
Authorized participants SHALL coordinate renewals by current binding generation and avoid replay after uncertain provider acceptance.

#### Scenario: Concurrent workers observe expiry
- **WHEN** two devices and CPC request renewal for the same generation
- **THEN** only one exchange proceeds and uncertain completion blocks a second exchange

### Requirement: Revocation and logout
Synchronization SHALL preserve logout and enforce current authorization on subsequent delivery.

#### Scenario: An offline user loses a grant
- **WHEN** the workstation reconnects after grant removal and account reactivation
- **THEN** the revoked identity remains denied and any pending cleanup is reported

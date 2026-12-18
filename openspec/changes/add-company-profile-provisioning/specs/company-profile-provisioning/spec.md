## ADDED Requirements

### Requirement: Authorized visibility
The service SHALL filter the complete company catalog by verified identity and current grants before exposing any result.

#### Scenario: A reader requests another tenant's alias
- **WHEN** a linked user requests a hidden profile by ID or through pagination
- **THEN** no hidden record, count or destination is disclosed

### Requirement: Reviewed provisioning
The importer SHALL apply only the approved revision and preserve personal and unrelated profiles.

#### Scenario: Authority changes after preview
- **WHEN** the company removes a selected grant before apply
- **THEN** the changed selection requires a new review and writes no unauthorized manifest

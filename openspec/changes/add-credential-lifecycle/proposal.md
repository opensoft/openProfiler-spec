# Credential Synchronization, Renewal and Revocation

## Why

A rotating refresh token can be consumed twice when a workstation and maintenance worker race. Pausing an account and revoking an issued secret also have different effects.

## What Changes

Coordinate one renewal authority per credential, preserve local sessions, reconcile conflicts and document revocation outcomes.

## Capabilities

### New Capabilities

- `credential-lifecycle` covers feature [006](../../../specs/006-credential-lifecycle/spec.md) for proposed v0.6.0.

### Modified Capabilities

None. [Shared account status](../../../specs/002-shared-account-status/spec.md) keeps its v1 semantics.

## Impact

Applies to provider-qualified modes, workstation synchronization and CPC maintenance. Unsupported sharing stays disabled.

Track [openProfiler #30](https://github.com/opensoft/openProfiler/issues/30) and [openBenches #226](https://github.com/opensoft/openBenches/issues/226). This proposal does not authorize migration, deployment or publication.

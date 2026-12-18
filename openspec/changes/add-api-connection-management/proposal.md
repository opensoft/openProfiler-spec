# API Connection Management

## Why

A list of subscription identities does not describe where an API client can connect, what it may invoke or which credential it should use.

## What Changes

Register AI endpoints and their allowed uses, bind them explicitly to a status account and a credential, and let authorized consumers test them safely.

## Capabilities

### New Capabilities

- `api-connection-management` covers feature [005](../../../specs/005-api-connection-management/spec.md) for proposed v0.5.0.

### Modified Capabilities

None. [Shared account status](../../../specs/002-shared-account-status/spec.md) keeps its v1 semantics.

## Impact

Direct APIs and OmniRoute use the same connection policy. Routing stays with the gateway. Usage-based selection remains a later decision.

Track [openProfiler #30](https://github.com/opensoft/openProfiler/issues/30) and [openBenches #229](https://github.com/opensoft/openBenches/issues/229). This proposal does not authorize migration, deployment or publication.

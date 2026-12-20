# Provider Account Setup

## Why

Operators can see existing company accounts but cannot start with a model maker and complete a guided setup. A provider browser login must be distinguished from a usable, approved company connection.

## What Changes

Add a desktop provider directory and Z.ai setup wizard, followed by company-scoped setup requests, independent account verification and protected credential enrollment.

## Capabilities

### New Capabilities

- `provider-account-setup` covers [feature 008](../../../specs/008-provider-account-setup/spec.md).

### Modified Capabilities

None. Existing account-status, vault and connection decisions remain separate.

## Impact

The desktop first slice guides official signup and reads central status. Hosted request and enrollment APIs remain pending. The feature does not approve a Z.ai Coding Plan for shared routing or close v0.4.0 T017.

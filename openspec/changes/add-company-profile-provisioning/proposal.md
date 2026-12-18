# Company Profile Catalog and Provisioning

## Why

Setting up a new workstation should show exactly the profiles an engineer may use. A locally filtered clone reveals restricted records, and aliases alone do not identify a provider account.

## What Changes

Resolve verified company identities against each company's private catalog. Preview a scoped set and reconcile selected manifests without replacing independent profiles.

## Capabilities

### New Capabilities

- `company-profile-provisioning` covers feature [003](../../../specs/003-company-profile-provisioning/spec.md) for proposed v0.3.0.

### Modified Capabilities

None. [Shared account status](../../../specs/002-shared-account-status/spec.md) keeps its v1 semantics.

## Impact

Catalog administrators, onboarding and the existing status publisher share stable references. Credential delivery follows in feature 004.

Track [openProfiler #30](https://github.com/opensoft/openProfiler/issues/30) and [openBenches #228](https://github.com/opensoft/openBenches/issues/228). This proposal does not authorize migration, deployment or publication.

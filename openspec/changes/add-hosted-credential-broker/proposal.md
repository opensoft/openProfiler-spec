# Hosted Credential Broker and Vault Adapters

## Why

A direct vault login on each workstation is an unnecessary dependency for managed profiles. The local CLI cannot grant company-wide custody or enforce expiry on a copied provider key.

## What Changes

Provide a hosted, company-scoped broker with a versioned vault adapter, explicit permissions, audited delivery and recovery from interrupted publication.

## Capabilities

### New Capabilities

- `hosted-credential-broker` covers feature [004](../../../specs/004-hosted-credential-broker/spec.md) for proposed v0.4.0.

### Modified Capabilities

None. [Shared account status](../../../specs/002-shared-account-status/spec.md) keeps its v1 semantics.

## Impact

Reuse reviewed openBenches broker behavior. Begin with Azure Key Vault and preserve explicit personal recovery paths. The account-status service stays free of provider secrets.

Track [openProfiler #30](https://github.com/opensoft/openProfiler/issues/30) and [openBenches #226](https://github.com/opensoft/openBenches/issues/226). This proposal does not authorize migration, deployment or publication.

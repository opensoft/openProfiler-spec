# Headless CLI, SDK and openBenches Integration

## Why

Workstation and container setup need the same account decision and isolated provider homes without an interactive desktop dependency.

## What Changes

Publish a pinned headless client and SDK contract. Qualify openBenches setup, managed launches, safe migration, upgrade and rollback against the same release.

## Capabilities

### New Capabilities

- `headless-openbenches-integration` covers feature [007](../../../specs/007-headless-openbenches-integration/spec.md) for proposed v0.7.0.

### Modified Capabilities

None. [Shared account status](../../../specs/002-shared-account-status/spec.md) keeps its v1 semantics.

## Impact

openBenches retains installer UX, wrappers, image composition and device trust. openProfiler owns the reusable profile lifecycle. The consumer target is openBenches 1.8.

Track [openProfiler #30](https://github.com/opensoft/openProfiler/issues/30) and [openBenches #229](https://github.com/opensoft/openBenches/issues/229). This proposal does not authorize migration, deployment or publication.

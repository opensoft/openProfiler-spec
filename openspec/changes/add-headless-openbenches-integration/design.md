# One headless contract

## Context

Workstation and container setup need the same account decision and isolated provider homes without an interactive desktop dependency.

## Goals / Non-Goals

Publish a pinned headless client and SDK contract. Qualify openBenches setup, managed launches, safe migration, upgrade and rollback against the same release. Scope and exclusions follow [feature 007](../../../specs/007-headless-openbenches-integration/spec.md). Existing v0.2.0 gates stay independent.

## Decisions

Distribute immutable verified platform artifacts, a compatibility manifest and contract fixtures. CLI and SDK share capability discovery, operation identifiers and structured results. Separate success, denial, stale review, login required, conflict, partial result, unsupported mode and unavailable authority. A compatibility check precedes installation.

Use the existing openBenches wrapper hooks on the workstation and in images. Detect managed roots even when sync is disabled. Acquire the profile lease, resolve the exact binding, refresh admission after any wait and hand off through a protected store or gateway. Preserve versioned status semantics. Separate the 1.7 device registry routes before retiring any shared broker process.

## Risks / Trade-offs

A bare CLI invoked outside a wrapper may retain credentials. Record which boundaries are enforceable. Require gateway execution if direct use is prohibited. Roll out one opt-in company at a time. Retain the last verified client and refuse rollback to a version that cannot preserve policy.

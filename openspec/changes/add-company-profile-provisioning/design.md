# Scoped catalog projection

## Context

Setting up a new workstation should show exactly the profiles an engineer may use. A locally filtered clone reveals restricted records, and aliases alone do not identify a provider account.

## Goals / Non-Goals

Resolve verified company identities against each company's private catalog. Preview a scoped set and reconcile selected manifests without replacing independent profiles. Scope and exclusions follow [feature 003](../../../specs/003-company-profile-provisioning/spec.md). Existing v0.2.0 gates stay independent.

## Decisions

Resolve verified membership and per-profile grants before enumeration. Use a stable company/provider/account reference across profiles and a separate identity for each profile. A service reader handles restricted repositories so an engineer never downloads the full source. Compose one complete company grant projection with the existing publisher. A second publisher replacing the first could silently drop factory bindings.

Review binds the source revision, selected principal, profile IDs and destination fingerprints. Recompute before applying. Use a per-profile receipt and an explicit conflict result. Legacy names survive as aliases. A refused or removed managed entry retains a protected marker.

## Risks / Trade-offs

Migration can expose hidden metadata or orphan existing homes. Compare authorized sets in a dry run, reject conflicting assignments and require separate source migration approval. Keep existing files available for controlled rollback without restoring revoked policy.

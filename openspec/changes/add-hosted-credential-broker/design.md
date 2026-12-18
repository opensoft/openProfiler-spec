# Scoped custody and delivery

## Context

A direct vault login on each workstation is an unnecessary dependency for managed profiles. The local CLI cannot grant company-wide custody or enforce expiry on a copied provider key.

## Goals / Non-Goals

Provide a hosted, company-scoped broker with a versioned vault adapter, explicit permissions, audited delivery and recovery from interrupted publication. Scope and exclusions follow [feature 004](../../../specs/004-hosted-credential-broker/spec.md). Existing v0.2.0 gates stay independent.

## Decisions

Separate hosted delivery from the local broker CLI. Keep its public commands compatible and prohibit exporting a managed key through local mint. Check binding scope, caller, current status and operation at the trusted release boundary. Where desktop policy forbids credential transmission, use independent sign-in or an approved remote gateway. Any new native delivery channel needs explicit security review before enablement.

Begin with a version-aware Azure Key Vault adapter using managed or workload identity. Reuse eligible validation and conflict cases from the openBenches prototype. Journal operation identity, expected predecessor, disposition and opaque vault version. Coordinate writers through durable shared state with one fenced publisher per binding. Qualify metadata migrations and interruption behavior on PostgreSQL, MariaDB and MySQL.

## Risks / Trade-offs

The prototype's host-local locks cannot establish distributed exclusion. Advertise a single writer until failover and concurrency pass. A lock alone cannot undo an external vault write. Reconcile uncertain versions before publication or rollback.

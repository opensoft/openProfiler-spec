# Single renewal authority

## Context

A rotating refresh token can be consumed twice when a workstation and maintenance worker race. Pausing an account and revoking an issued secret also have different effects.

## Goals / Non-Goals

Coordinate one renewal authority per credential, preserve local sessions, reconcile conflicts and document revocation outcomes. Scope and exclusions follow [feature 006](../../../specs/006-credential-lifecycle/spec.md). Existing v0.2.0 gates stay independent.

## Decisions

Classify each provider mode as independent per-device, approved portable, broker-exclusive or gateway-only. Keep unqualified sharing disabled. Keep a single durable operation owner with an expected generation, fencing token and pending disposition. CPC may request maintenance without reading vault secrets.

Before dispatch record intent, verify permissions and check the due window. Preserve pending state across crashes. After an uncertain provider response, reconcile or require attended login. Use local leases for active homes, suppress restoration following logout and fence late writers after revocation.

## Risks / Trade-offs

A worker lock cannot serialize refreshes performed by an unmodified provider client. Exclude such modes from shared refresh. Treat broker denial, provider revocation and cleanup on disconnected devices as separate outcomes.

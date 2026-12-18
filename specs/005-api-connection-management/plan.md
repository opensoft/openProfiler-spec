# Implementation plan for API Connection Management

**Feature** 005 · **Proposed milestone** v0.5.0 · [Specification](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/specs/005-api-connection-management/spec.md) · [Task list](tasks.md) · [Design decision](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/openspec/changes/add-api-connection-management/design.md)

## First deliverable

Let an engineer select a named AI connection and verify whether it can complete a real request. Keep the gateway identity, controlling subscription and upstream model provider separately identifiable.

## Research and design choice

The existing openBenches OmniRoute restore merges one member of a mixed OpenCode store. Retain this isolation. A successful model catalog says nothing about a completion. Keep routing with OmniRoute and let openProfiler restrict destination, environment, model and operation.

## Prerequisites and boundaries

Use the 003 scoped account reference and 004 delivery policy. The controlling account grant and any distinct managed credential owner's grant must both pass. Restrict live checks to explicitly approved environments and budgets. No automatic quota scheduling or fallback.

## Implementation structure

Work in the [code leg](https://github.com/opensoft/openProfiler-code). Add `crates/open-profiler-connections/` as a Rust workspace package named `opensoft-open-profiler-connections`. Its paths and test targets below are proposed. Use the existing status contract and audit boundaries. Keep production identities, vault references and raw evidence outside the public repositories.

Expose a transport module in this package and compose it into the hosted service in open-profiler-account-status. Inject the existing authenticated scope and decision provider through an interface so the service depends on the new package in one direction. Keep service and user audiences distinct. Enable the new routes only with explicit company configuration.

## Data model and invariants

Key a connection by company, environment and connection ID. Store revision, protocol, destination reference, model allowlist, permitted actions, mode, enabled flag, account and binding. Separate view, administer, use and test permissions. Attach health receipts to a revision with stage, timestamp and safe outcome. Invalidate on any configuration change.

## Interface contract

List scoped connections with a revision and capabilities. A reviewed update requires the expected revision. POST /v1/companies/{company}/connections/{id}/test accepts revision, model, stage and operation ID. Reject arbitrary URL, model override or secret fields. Configuration and connectivity checks cannot consume a billable operation. A live check requires test and use rights, one approved request and an explicit limit. Return a redacted receipt and no request or response text.

## Delivery sequence

1. **Register and isolate** Require scoped identity, review revision and separate administrative, reader, tester and use grants. Validate destinations, transport identity, address scope and redirects before attaching any credential. Pass SC-001 before promoting this slice.
2. **Admit a request** Intersect connection rights and fresh admission decisions with the bound vault handoff for each dispatched operation. Implement restricted OmniRoute and direct API adapters without silent endpoint, account or model substitution. Pass SC-002 before promoting this slice.
3. **Test and report** Gate billable tests on explicit authorization, budget, allowed model and a single dispatch. Render safe outcome, stage, revision and age while invalidating stale results on policy change. Pass SC-003 before promoting this slice.

## Consumer adapter

The OpenCode adapter should replace only the selected provider member through `scripts/opencode-omniroute-credential`. Validate unrelated provider records before and after. Any direct provider integration needs its own endpoint allowlist and live evidence.

## Recovery and rollout

Canonicalize the approved origin, bind DNS resolution to the permitted destination and verify TLS identity before authentication. Reject redirects, URL credentials and cross-environment substitutions. Restrict explicitly approved local no-auth modes to local targets. Disable the affected connection on configuration rollback, revalidate the restored revision and keep prior status decisions intact.

## Verification walkthrough

Start with a QA gateway and one direct API. Give a production route the same display name. Use a fake transport to count starts and detect credential leakage across redirects. Replay with a paused controlling account and a revoked key owner. Record live model completion evidence separately for both destinations.

Run `cargo test -p opensoft-open-profiler-connections --tests` from the code leg with isolated fixtures after implementing the targets. For approved live qualification use the final evidence check in [tasks.md](tasks.md). The verifier reads protected receipts and must reject missing, stale, simulated or mismatched evidence. Record an immutable revision, scope, timestamp, outcome and safe evidence reference. No live operation is authorized by this plan.

[openBenches #229](https://github.com/opensoft/openBenches/issues/229) tracks the consumer handoff. Keep the [release decision](https://github.com/opensoft/openProfiler-spec/blob/e8c9a26edc7e756a03b5a86fe8a1d3cbadb13b4d/releases/README.md) separate from code completion.

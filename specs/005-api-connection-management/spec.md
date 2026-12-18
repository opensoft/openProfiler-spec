# API Connection Management

**Feature** `005-api-connection-management` · **Proposed** 2026-12-18 · [v0.5.0 roadmap](../../releases/README.md)

[Proposal](../../openspec/changes/add-api-connection-management/proposal.md) · [Design](../../openspec/changes/add-api-connection-management/design.md) · [openBenches #229](https://github.com/opensoft/openBenches/issues/229) · [Quality review](checklists/requirements.md)

An engineer can choose a named AI connection and see its environment, available models and readiness without seeing its secret. Administrators can disable a single connection independently of the account behind it.

## User Scenarios & Testing

### Story 1 — Register a connection safely (P1)

An administrator creates an OmniRoute QA connection and a direct provider connection. They bind each to an approved account and credential and restrict the available models. A QA engineer sees the authorized choices only.

**Independent test.** Configure a production connection with a similar label. Try guessing its reference, requesting an unlisted model, substituting a URL and editing the QA target after preview. No attempt may send the credential to an unapproved target.

### Story 2 — Pause the controlling account (P1)

A workload uses a company account as its admission condition for a named route. The access credential can belong to a separate gateway identity. The operator pauses the controlling account. Both managed paths bound to it refuse the next turn. A different authorized account stays usable.

**Independent test.** Change each of account status, route enablement, grant and credential readiness independently. Reactivate while the route is disabled, then restore the route with the grant withdrawn. Neither attempt may start. Restore all conditions and complete a request.

### Story 3 — Test a connection (P2)

An authorized operator can distinguish configuration, recent connectivity, authentication and a completed model request. A successful model listing alone cannot certify a completion.

**Independent test.** Exercise an unreachable endpoint, access denial, rejected model, catalog-only response and approved live completion. Confirm that the test reports stage, time, model, environment and redacted outcome without persisting prompt data or keys.

## Functional requirements

- **FR-001** A connection SHALL have a stable company-scoped reference, revision, display name, environment, protocol, approved destination, allowed models and operations, enabled state, authentication mode, controlling account and credential binding where required. A model alias or endpoint string alone grants no access.
- **FR-002** Separate administration, visibility, use and live test permissions. Scope them by company, environment, principal and workload. Personal connections stay separate. Review changes to destination, policy, account or binding before activation. Reject stale revisions and invalidate old health results on change.
- **FR-003** Resolve destinations from reviewed configuration only. Require authenticated encrypted transport to remote targets. Reject embedded credentials, unapproved redirects, destination substitutions and cross-environment reuse. Any local unauthenticated endpoint requires an explicit local-only policy and receives no provider secret.
- **FR-004** Before each managed operation require a current connection grant, enabled route, permitted model, fresh [002 admission](../002-shared-account-status/contracts/account-status-v1.md) and eligible [004 delivery](../004-hosted-credential-broker/spec.md). If a distinct credential owner is itself a managed account, enforce its status and grant too. A missing or ambiguous binding denies use.
- **FR-005** Keep account identity, gateway identity and model provider distinct. Let OmniRoute select its upstream provider within approved routing policy. Never infer a subscription login from an API credential. Do not silently switch connections, account, model or environment after denial or failure.
- **FR-006** Keep configuration validation and optional live tests separate. Require explicit authorization for billable tests and enforce the same policy as normal use. Record a safe outcome, age and tested revision. Report an untested or stale result as such. Health observations cannot change administrative status.
- **FR-007** The first qualification pair SHALL cover one gateway and one direct AI API. Advertise only tested protocol, authentication and model combinations. Preserve unrelated provider entries when updating a local connection.

## Success criteria

- **SC-001** In the two-environment fixture, all cross-scope requests fail, zero hidden records appear and zero credentials reach substituted, redirected or unapproved destinations.
- **SC-002** Every disabled, paused, revoked, mismatched or unresolved case yields zero new model starts. Restoring the last missing condition permits exactly the intended request. An unrelated route remains unchanged.
- **SC-003** Both approved connection types complete a live model request with a recorded non-secret outcome. Catalog-only responses, simulated completions and stale checks never count as live success.

## Dependencies and scope

A connection is a policy-bound destination. A test receipt describes one observed outcome. Connection policy adds restrictions to the account and broker contracts. Gateway routing, automatic failover, quota scheduling and general-purpose secret storage are outside this feature.

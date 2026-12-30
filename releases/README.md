# openProfiler release roadmap

**Published** · [v0.3.0 — Company profiles](v0.3.0.md) is the
[signed Windows prerelease](https://github.com/opensoft/openProfiler/releases/tag/v0.3.0) published on 19 December 2026 UTC.
Engineers can review their authorized catalog and import selected metadata
while preserving personal logins. [v0.2.0](v0.2.0.md) remains the shared
account management MVP.

**In qualification** · [v0.4.0 — Hosted vault access](v0.4.0.md)
covers scoped gateway execution. The isolated broker used Azure Key Vault
and completed live Hermes requests through OmniRoute on PostgreSQL, MariaDB
and MySQL.
The deployed HTTPS tests passed with QA Keycloak, including broker process
restart and configuration rollback. The release evidence and independent
review remain open.
No publication date has been set.

This repository owns scope and acceptance criteria. The [codeXfactory Releases
register review](https://github.com/codeXfactory/codeXfactory/pull/647) tracks
schedule changes and requires repository access. Future dates are unset.
A published installer does not establish a production deployment.

| Version | State | User outcome | Exit evidence |
| --- | --- | --- | --- |
| [v0.1.4](https://github.com/opensoft/openProfiler/releases/tag/v0.1.4) | Windows prerelease published 2026-07-26 UTC | Discover and switch local Claude and Codex profiles. | The assembly release has unsigned preview installers. Retain this version for local rollback. It predates managed status. |
| [v0.2.0](v0.2.0.md) | [Signed Windows MVP prerelease](https://github.com/opensoft/openProfiler/releases/tag/v0.2.0) published 2026-12-19 UTC | Pause or reactivate once across two desktops, Hermes, Medx and Ledger. | All twelve rows passed for the enrolled paths. See the [release decision](v0.2.0.md#release-decision) and verified artifacts. |
| [v0.3.0](v0.3.0.md) | [Signed Windows prerelease](https://github.com/opensoft/openProfiler/releases/tag/v0.3.0) published 19 December 2026 UTC | **Company profiles.** Discover the authorized catalog and review a repeatable import. | T017 passed for two companies. See the [review, rollback and installer evidence](v0.3.0.md#release-decision). |
| [v0.4.0](v0.4.0.md) | In qualification | **Hosted vault access.** Obtain access for an approved profile without a direct company vault login. | Prove scoped Azure Key Vault delivery, denials, protected stores and interrupted publication. Verify broker metadata and conflict handling on PostgreSQL, MariaDB and MySQL. |
| [v0.5.0](../specs/005-api-connection-management/spec.md) | Proposed | **AI connections.** Select a permitted API endpoint and model independently of subscription login. | Qualify OmniRoute and one direct AI API with real completions. Reject cross-environment requests, unauthorized models, disabled routes and paused accounts. |
| [v0.6.0](../specs/006-credential-lifecycle/spec.md) | Proposed | **Credential lifecycle.** Keep approved credentials current and understand sign-out, conflicts and revocation. | Race two clients and CPC through rotation and failure. Verify one renewal authority, recovery, offboarding and live evidence for each supported mode. |
| [v0.7.0](../specs/007-headless-openbenches-integration/spec.md) | Proposed integration candidate | **Headless client and SDK.** Use company profiles and connections from openBenches workstations and containers. | Run the 1.8 qualification below on a pinned candidate, including clean install, concurrent profiles, host and recreated-image checks, migration and rollback. |
| v0.8.0 | Proposed | **Account assignment, additional adapters and usage management.** Record account facts, assign accounts to people, agents or pools, and check out each login to one node at a time under [feature 011](../specs/011-account-facts-assignment/spec.md). Expand the supported vault and provider matrix. Show remaining quota, reset windows and account health. | Meet the feature 011 success criteria. Qualify each additional adapter separately. Reconcile readings with provider fixtures. Show source, age and unknown or stale values. Observations never overwrite the operator's decision. |
| v0.9.0 | Proposed | **Release readiness, administration and selection.** Manage grants and audit history. Apply preferred-account and rotation policies with explicitly allowed OmniRoute fallback. | Trace onboarding through revocation with separate reader and manager identities. Verify tenant isolation and redacted history. Exercise low quota, stale readings and exhaustion. Recheck each candidate and demonstrate zero starts when none qualifies. Rehearse upgrades, recovery and rollback. |
| v1.0.0 | Proposed | **General availability.** Operate supported desktop, service and runtime combinations with documented support limits. | Publish a compatibility matrix. Rehearse upgrades, rollback and restore on supported configurations, verify signed artifacts and integrations, close security review and record the release decision. |

## openBenches 1.8 qualification

[openProfiler #30](https://github.com/opensoft/openProfiler/issues/30) owns reusable provisioning and the broker.
[openBenches 1.8](https://github.com/opensoft/openBenches/milestone/5) is the consumer target.
The existing direct recovery route and [1.7 device trust](https://github.com/opensoft/openBenches/milestone/4)
remain independent. Developing a consumer against the contract may begin before the release.
Only a qualified immutable artifact can be selected for distribution.

| Consumer issue | Upstream coverage | Evidence for one compatible release set |
| --- | --- | --- |
| [#228 · Company onboarding](https://github.com/opensoft/openBenches/issues/228) | 003 and 004 | A new engineer reviews the authorized subset, imports isolated homes and obtains approved access. Preserve personal profiles, existing files and company boundaries. Repeat after grant removal. |
| [#226 · Broker and CPC](https://github.com/opensoft/openBenches/issues/226) | 004 and 006 | Exercise the real approved vault, provider modes, renewal authority and conflict recovery. Confirm no direct vault rights for engineers or CPC and no silent fallback. |
| [#229 · Pinned integration](https://github.com/opensoft/openBenches/issues/229) | 002–007, including 005 connections | Verify the artifact and contract, then run Claude, Codex and OmniRoute operations. Pause and reactivate centrally, withdraw grants, recreate a bench and rehearse rollback. Include #226 and #228 evidence. |

Record the spec and assembly revisions, client and image digests, consumer revision,
platform, supported authentication modes, enforcement boundaries and redacted outcomes.
A launch check covers a new process. A claim about each turn requires a cooperating
client or gateway. If an upstream mode remains unqualified, keep it disabled and
record the gap. Missing required evidence defers the affected release claim.

## Changes from the previous proposal

The [previous roadmap](https://github.com/opensoft/openProfiler-spec/blob/6711a201dbfaa56568cd213b29dd44ea6d41f424/releases/README.md)
combined provisioning, vault delivery and pinned installation in v0.3.0.
This proposal separates those gates across v0.3.0–v0.7.0. Usage moves from
v0.4.0 to v0.8.0. Selection and administration move from v0.5.0 and v0.6.0
respectively to v0.9.0. Verify usage accuracy before enabling automated selection.
Permission checks and audit start with the broker, before the administration dashboard.

Feature 011 is planned for v0.8.0 because its login checks and checkouts depend on the
login renewal work in v0.6.0. The openBenches 1.8 qualification excludes it. New agent
checkouts that need a wallet also wait for openWallet's first accepted verifier release.
Automatic selection in v0.9.0 follows, because it needs to know which accounts are ready.

Other scope after v0.7.0 needs its own bounded specifications. Future milestones
authorize no migration, deployment or publication.

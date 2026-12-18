# openProfiler release roadmap

**Next milestone** · [v0.2.0 — Shared Company Profile Management](v0.2.0.md) is the MVP.
A company operator changes availability once. Participating desktops and workloads
consult that decision before starting new work. The MVP can succeed without a
provisioning system or a quota-based scheduler.

[codeXfactory Releases](https://github.com/codeXfactory/codeXfactory/blob/main/packages/qa-framework/openprofiler-releases.json)
is the team register for the schedule, target dates and recorded decisions. Access requires repository permission. This repository owns scope
and acceptance criteria. Use reviewed pull requests for both. When changing scope,
land the spec first and update the schedule's exact spec revision. All target dates
are pending. A milestone becomes a publication only when the assembly publishes a
matching tag and verified artifacts. Deployment requires separate environment evidence.

| Version | State | User outcome | Exit evidence |
| --- | --- | --- | --- |
| [v0.1.4](https://github.com/opensoft/openProfiler/releases/tag/v0.1.4) | Windows prerelease published 2026-07-26 UTC | Discover and switch local Claude and Codex profiles. | The assembly release has unsigned preview installers. This is the published baseline. |
| [v0.2.0](v0.2.0.md) | MVP defined, qualification open | Pause or reactivate once across two desktops, Hermes, Medx and Ledger. | Meet all twelve MVP criteria on one recorded candidate, close the seven shared-status scenarios and verify the signed distribution. |
| v0.3.0 | Proposed | **Company provisioning.** Set up approved profiles from a company catalog through the broker and vault. | Provision and resync only authorized profiles, revoke access and verify a clean headless openBenches installation from a pinned artifact and checksum. Track [#30](https://github.com/opensoft/openProfiler/issues/30). |
| v0.4.0 | Proposed | **Usage management.** See remaining subscription quota, reset windows and account health. | Reconcile readings with provider fixtures. Display source, age and unknown or stale readings. A usage observation must never rewrite a manager's status decision. |
| v0.5.0 | Proposed | **Account selection.** Apply preferred-account and rotation policies, with explicit OmniRoute fallback where allowed. | Test low quota, stale usage, grant withdrawal and exhaustion. Recheck each candidate at use. Never route around a pause or grant boundary. Demonstrate zero starts when no route qualifies. |
| v0.6.0 | Proposed | **Company administration.** Manage onboarding, scoped grants, offboarding and audit reporting from a dashboard. | Trace a grant through onboarding, change and revocation. Verify tenant isolation, least privilege and redacted history with separate reader and manager identities. |
| v1.0.0 | Proposed | **General availability.** Operate supported desktop, service and runtime combinations with documented support limits. | Publish a compatibility matrix. Rehearse upgrades, rollback and restore on supported configurations, verify signed artifacts and integrations, close security review and record the release decision. |

## Sequencing

Stabilize account identity and enforcement before distributing profiles. Establish
usage accuracy before automating selection. Company administration builds on scoped
grants and the audit trail. Verify the supported combinations together before general
availability. Each proposed milestone needs a bounded spec and acceptance record
before it is scheduled for publication. No dependent product version is committed here.

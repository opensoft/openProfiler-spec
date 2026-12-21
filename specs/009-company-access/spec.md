# Company Access Management

## Outcomes

Brett can inspect account access in openProfiler for the current company and see exactly which QA roles may read status or use an account. A Medx runner can request access for itself without ever handling a human session. A separate authorized human reviews the target, purpose and duration. An administrator can withdraw access immediately, even for a grant originally published by the tenant.

## Contract

- The existing 002 identity and company boundary apply. A company access reviewer must be explicitly configured, be a current human member, and have management on the particular account. Management, account use, and request review are separate rights. Other humans see only their own assignments. Workload identity, environment, role, host and persona are resolved from the company publisher.
- GET `/v1/companies/{company}/access` returns a private, scoped matrix, a revision, pending requests and recent decisions. Use opaque principal references. Do not expose tokens, subject IDs, provider credentials or unrelated accounts. A workload sees only its own grants and requests.
- POST on that same path accepts a tagged action. Each action carries a unique UUID and the current revision. A `request` identifies an exact provider and account reference, a workload, a controlled purpose, read or use, and hours from 1 through 720. A workload can request only its own access. A manager can also submit on behalf of an existing workload. Only a different reviewer can approve or reject. Reviewers cannot delegate use unless authorized for use themselves. No workload can manage status.
- A `revoke` withdraws the workload's entire access to the selected account and cancels pending requests. It does not revoke human access. Record the actor, target, action, requested level and times. Reject stale actions and conflicting ID reuse. Approval cannot silently outlive its deadline. A grant upgrade falls back to prior permissions at expiry. Explicit withdrawal continues to deny access across publisher refresh, status reactivation and lease renewal. A new request and approval can authorize a time-limited exception.
- Compare the current membership and scope at every operation. A publisher change that removes the reviewer, target, registration or baseline grant must invalidate affected decisions. Never authorize by display name. A stale or unavailable authority denies new work. Enforce the effective policy on list, detail and admission. Neither approval nor revocation changes 002 account status, routing, credential custody, local selection or running jobs.
- Use the existing native PKCE session. Drop results on company or session change. Display the difference between visibility, use and status management. Show pending requests, approval duration, actor and history, and require confirmation before withdrawal.
- QA Microsoft sign-in goes through the existing Keycloak issuer. Bind the single tenant and exact Microsoft object to the existing QA user, without implicit creation, email linking, role mapping or a new desktop audience. Preserve local recovery login. Keep environment configuration out of this public project.

## Acceptance

1. A read-only worker sees only its assigned accounts. A request by that worker is visible to its current manager. Unrelated companies, self-approval and concurrent stale decisions fail.
2. An approved worker can start a new operation only on an Active account. Pause still blocks, and reactivation alone cannot restore withdrawn permissions. Expiry and withdrawal apply to new operations on another service instance without restarting it.
3. Renewing the same bindings preserves request history and revocations. Withdrawing or changing a workload binding invalidates its prior approvals. Replays cannot undo later decisions.
4. Exercise the HTTP lifecycle against disposable PostgreSQL, MariaDB and MySQL. Verify native session isolation and desktop error, read-only and confirmation states. Use only non-production fixtures for changes to access.
5. On QA verify a tenant-specific redirect, a signed return to the same Keycloak principal and the same effective matrix. Leave existing workload permissions intact.

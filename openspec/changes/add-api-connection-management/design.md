# Connection and account policy

## Context

A list of subscription identities does not describe where an API client can connect, what it may invoke or which credential it should use.

## Goals / Non-Goals

Register AI endpoints and their allowed uses, bind them explicitly to a status account and a credential, and let authorized consumers test them safely. Scope and exclusions follow [feature 005](../../../specs/005-api-connection-management/spec.md). Existing v0.2.0 gates stay independent.

## Decisions

Keep the selected API destination separate from the controlling status account and the vault credential. Bind a revision to tenant, environment, target, approved protocol, model set and permission scope. Use explicit references for any separate credential owner. Require the intersection of applicable decisions.

A QA workload can depend on a subscription account's status while using a gateway key. Delegate provider routing to OmniRoute. Pin approved destinations and reject redirects or address changes outside policy before attaching authentication. Bind test receipts to the exact configuration and probe stage.

## Risks / Trade-offs

A reachability probe can look like success while completions fail. Record a live completion only after an approved request succeeds. Restrict test cost and permissions. Do not use endpoint health as a new status authority.

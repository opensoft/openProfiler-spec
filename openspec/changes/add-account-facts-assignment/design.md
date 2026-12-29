# Separate facts, intent and use

## Context

Feature 002 answers "may this account be used?" and feature 009 answers "who has access?". Neither says whether the account can actually work, who it is meant for, or who is using it now.

## Goals / Non-Goals

Model the real state of a subscription account and make every use traceable to a person. Scope and exclusions follow [feature 011](../../../specs/011-account-facts-assignment/spec.md).

## Decisions

**Keep four things apart.** Facts are observed. Status is an operator's decision. Assignment is intent. Checkout is current use. Readiness is computed and never stored as an editable value.

**Separate account type from plan.** An individual account has no workspace seat, so its plan takes that place in readiness. A plan can change at any renewal, so it is a dated fact and never part of a name.

**Treat an unmapped label as unknown.** Calling it `other` could make an account ready without anyone knowing what the label allows. `other` is only for labels that have been reviewed and listed.

**Match each limit to how fast the fact changes.** Seats and roles change rarely and are checked by hand, so 30 days keeps the work reasonable. Logins can fail at any time and a node can test them, so they last 24 hours. Permission to use an account is never cached between checkouts.

**Key the checkout to the account, not the profile.** Feature 003 allows many profiles for one account. A lock on the profile would let two nodes renew the same login.

**Require a wallet for agents, but keep a separate agent ID.** The wallet proves which agent is acting. openWallet forbids using its identifier as the subject, and an agent may replace its wallet. The wallet record names no accountable human, so the assignment does.

**Use openWallet's verifier.** A second version of its rules could drift and accept a wallet that openWallet would refuse. The verifier has no accepted release yet, so wallet-based checkouts wait for one.

**Allow one hour during a wallet outage.** A short outage should not stop work in progress. New checkouts have no recent check of their own, so they wait. This is a deliberate exception to openWallet's rule of checking revocation at use, limited to work that already passed a check.

**Confirm a changed agent before new work.** openWallet treats a changed agent as a different one and ends its openWallet grants at once. Account access comes from feature 009, so this feature needs its own rule. Stopping current work at every prompt update would cost more than it protects.

**Let listed agents keep working during changeover.** The list is fixed when `report` begins and covers missing items only. Without this exception, the checkout rule would block existing agents before a company chose to enforce it.

**Set a target date, but let a person switch.** A date stops the exception from lasting unnoticed. An automatic switch could block working agents with nobody watching.

**Allow many nodes per agent.** One wallet can declare several keys, one for each node. Provider logins are different: a renewal on one node can invalidate copies on others. An agent working on two nodes at once therefore needs two accounts, unless 006 approves concurrent use for that login type.

**Count a computer and its benches as one node.** They run on the same machine and may share its login files. Treating each recreated bench as a new node would block normal work.

**Let a renewal refresh the login check.** Feature 006 changes the login file at every renewal. Ending the check each time would block accounts that had just been proven to work.

**Let the account manager's choice be the approval.** Adding an account to a pool already shows that its manager agrees, so a second approver would only add a step. Other users can offer an account but cannot commit it, because it belongs to the company.

**Leave administrators out of pools and patterns.** A name pattern that matches ordinary accounts can also match accounts that manage provider membership.

## Alternatives considered

- *One status field with more values.* Rejected because combinations such as "member, no seat, valid login" would multiply.
- *Wallet ID as the agent ID.* Rejected because it breaks the openWallet rule and loses history when a wallet is replaced.
- *Require wallets immediately.* Rejected because it could stop existing workloads.

## Risks / Trade-offs

- Provider facts entered by hand become stale. Show their age and source, and stop treating old ones as current.
- A removed seat or new administrator role can go unnoticed for up to 30 days. A company that needs faster notice can set a shorter limit.
- Two managers may read the same provider's terms differently. A company can block sharing for that provider.
- A changed agent can keep using an account until its current work ends, and an unreported change goes unnoticed.
- The switch to `enforce` can slip past its target. Show it as overdue until someone acts.
- During a wallet outage, a revoked wallet can go unnoticed on current work for up to one hour after its last successful check.
- A checkout does not control an unmodified provider client. A user can still copy a login file. Report this limit and do not claim enforcement for each turn.
- An expired checkout does not prove that a disconnected node stopped. Require a login check before reuse.
- Contact details add privacy risk. Phone numbers are optional and never leave the private store.

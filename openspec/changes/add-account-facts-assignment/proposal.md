# Account Facts, Assignment and Checkout

## Why

One "active" label hides several different facts. An account can be a workspace member with no seat, have an empty login file, or hold a working login for the wrong account. There is also no record of who answers for an agent or a shared account.

## What Changes

- Distinguish workspace accounts, which have seats, from individual accounts, which have plans.
- Record membership, seat, plan, role and per-node login state as separate, dated facts, and compute readiness from them.
- Assign accounts to a person, an agent or a pool. Agents need an openWallet ID and a responsible person.
- Check an account out to one node at a time, unless feature 006 approves concurrent use, and record who is using it.
- Keep phone numbers in the company's private account store, and sign-in emails only in private company records.

## Capabilities

### New Capabilities

- `account-facts-assignment` covers [feature 011](../../../specs/011-account-facts-assignment/spec.md).

### Modified Capabilities

None. Existing status, access, registration and credential decisions remain separate.

## Impact

Applies to the hosted service, desktop, headless client and node reporting. Existing workloads without a wallet are listed first and blocked only after a company chooses to enforce the rule. This proposal authorizes no migration, deployment, publication or account sharing.

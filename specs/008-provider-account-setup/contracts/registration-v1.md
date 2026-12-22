# Add account registration

This extension follows the [company setup request](setup-request-v1.md). The
service stores progress inside the existing setup snapshot. Keep the original
create, detail and review responses unchanged. Upgrade every status replica
before enabling registration writes. Drain writes before a rollback. Older
readers reject extended snapshots and cannot safely serve those tickets.

## Desktop

1. Select the company and authenticate using its existing native sign-in. Bind
   every change to the selected company and sign-in generation. Clear any
   stale response and provide sign-in recovery after expiration.
2. For Codex, check a fresh ChatGPT login in a temporary CLI home, the exact
   email and matching supported plan in both account and usage readbacks.
   For Claude, check the matching email, Claude subscription sign-in method,
   signed-in state and supported plan. Discard the verification profile and
   return only a plan label or a bounded error. Leave existing sessions alone.
   For an API account, use the reviewed HTTPS console. An independent reviewer
   must check the provider identity, ownership and entitlement in every mode.
3. Submit a QA request with a fresh UUID. Reuse it for uncertain retries.
   GET the setup collection to resume the caller's latest 50 tickets. The
   response omits reviewer evidence, raw principals and secrets.
4. After approval, PUT the registration proposal to
   `/v1/companies/{company}/setup-requests/{request_id}/registration`.
   The caller must own the request. GET that path to refresh. A configured
   reviewer can also inspect the proposal for the given request.

```json
{
  "label": "team-008",
  "users": []
}
```

Labels have 1–48 ASCII letters, digits, dots, underscores or dashes and start
with a letter or digit. Choose up to 32 distinct human targets from the
current 009 matrix. Each entry contains `target` (the opaque fingerprint)
and `use_account` (false for status visibility, true for use). No assignments
are selected initially. A duplicate exact proposal is idempotent. A changed
proposal conflicts. A proposal conveys no authority.

## Publisher

The approved company publisher obtains the authenticated reviewer record and
proposal through the reviewed company process. Match the exact tenant account,
provider, mode, environment, login and plan. Resolve a permanent tenant
reference and separately authorize every assignment. The publisher helper
`integrations/account_registration.py` prepares the body for
`PUT /v1/control/companies/{company}/setup-registrations`.

- `link` holds the exact `submission`, `review_id`, `proposal` and tenant
  `account_ref`. Never derive the reference from a work profile or email.
- `projection` is a newer 002 generation with the same expiry, current members,
  existing accounts and grants, plus the new provider and reference with the
  approved label and the exact approved non-management user grants.
- The server locks the current generation and setup record. Reject changed
  claims, unsolicited grants, same-provider label collisions and retired
  references. Store the binding and publication atomically. Retry using the
  identical body. Refresh the publisher's approved renewal policy separately.

New accounts start Unknown without a revision. Registration does not activate a
provider or create a credential, connection or management grant. Only an
assigned human receives the exact reference. A separately authorized manager
can make a temporary workload request for that account. A different reviewer
decides it under 009. Check the current account list again after publication.
Keep vault enrollment and OmniRoute readiness separate under 004 and 005.

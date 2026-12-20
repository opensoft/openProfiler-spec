# Company setup request v1

The hosted account-status service stores an inert request before any company
account, vault source, or OmniRoute connection is published. The request API
uses the status service's user token audience. The caller must be a current
member of the selected company's publisher projection. A reviewer must
additionally match that company's explicitly configured setup reviewer
principal, be a current member, and be different from the requester.

The first implemented mode is Z.ai Standard API for QA OmniRoute. Other
provider directory entries and Z.ai Coding Plan remain guidance only.

## Requester

`POST /v1/companies/{company}/setup-requests`

```json
{
  "request_id": "80be9531-99c6-4ea5-aeab-d4ca274f2e34",
  "provider": "zai",
  "account_mode": "standard_api",
  "declared_identity": "qa@example.invalid",
  "environment": "qa",
  "intended_use": "omniroute_qa"
}
```

The declared email is a claim, not proof. It cannot contain a key. No secret
field exists in the schema. Repeating the same request ID and exact body as
the same requester returns the current record. Reuse with a changed body or
requester returns 409. The response has `company_id`, `submission`,
`requester` fingerprint, `revision`, `state`, optional `review` and
`reviewer` fingerprint, and timestamps. Revision 1 is `pending`.
`GET /v1/companies/{company}/setup-requests/{request_id}` lets the requester
or a configured reviewer read the record. Other members receive 404.

## Reviewer

`PUT /v1/companies/{company}/setup-requests/{request_id}/review`

```json
{
  "review_id": "28c746e3-78f6-4ab4-b23e-e0cfe9412369",
  "expected_revision": 1,
  "decision": "approved",
  "identity_evidence_ref": "qa-identity-001",
  "ownership_evidence_ref": "qa-ownership-001",
  "entitlement_evidence_ref": "qa-plan-001"
}
```

Approval requires all three opaque evidence references. They identify
independently checked records held outside the status database; they are not
URLs, tokens, screenshots or credentials. Rejection may omit references.
The reviewer must verify the exact provider account, company ownership, and
Standard API plan before approving. A successful decision is revision 2.
Rejection requires a redacted `reason_code`: `identity_unverified`,
`ownership_unverified`, `plan_unverified` or `other`. Approval omits it.
Repeating the exact decision with the same review ID is idempotent. A changed
decision or stale revision returns 409.

The review is a prerequisite record only. It never updates the account
projection, account status, vault source, broker binding, or route. Those
remain separate publisher, vault, and connection operations with their own
permissions and readiness checks. A desktop may label the request approved,
but must not label an account or route connected on that basis.

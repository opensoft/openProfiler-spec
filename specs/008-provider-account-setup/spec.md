# Provider Account Setup

**Feature** `008-provider-account-setup` · **Proposed** 2026-12-20 · [Shared status](../002-shared-account-status/spec.md) · [Hosted broker](../004-hosted-credential-broker/spec.md) · [Connections](../005-api-connection-management/spec.md)

An operator can start with a model maker in openProfiler, use its official signup or login, and see the exact remaining steps before a company account can serve work. A provider website session, a company status record, a stored credential and a usable connection are separate states.

## User scenarios

### Choose a provider and account mode

The desktop shows a maintained directory of Z.ai, OpenAI, Anthropic, Google Gemini, xAI, DeepSeek, Mistral, Alibaba Qwen, Moonshot Kimi and Cohere. Each entry names its model family and opens a reviewed official setup guide in the system browser. The directory can grow without granting a new provider access. Z.ai has a guided choice between Standard API and GLM Coding Plan.

**Acceptance.** A crafted webview request cannot open an arbitrary URL. The operator can find Z.ai, open the official sign-in and key pages and return to the wizard. Selecting the Coding Plan never offers it as a shared OmniRoute or factory route.

When OpenAI is selected, the desktop also shows any existing company `codex` subscription profiles from the shared status readback. It labels these as Codex profiles, preserving their registered account references and current decisions. This view does not register a direct OpenAI API account or imply an OmniRoute or factory connection.

**Acceptance.** An assigned Codex subscription such as `max002` appears under OpenAI with its live active or paused status. An unassigned company sees an empty Codex profile result. The subscription readback keeps its own identity. OpenAI API enrollment begins from its separate Add account card.

### Add a company account

The primary **Add account** action is available from the desktop header, even when a company session expires. The user chooses the configured company and signs in. Offer separate Codex and Claude subscription cards before the API provider directory. Use the provider's CLI in an isolated temporary home to check a subscription login and reported plan. Never select, switch, launch a model turn in or sign out of an existing profile. Reject mismatched logins. API console sign-in stays in the system browser and supplies no proof to the desktop.

After an independent reviewer verifies identity, company ownership and plan, the requester proposes a label and explicit user assignments. Only the publisher can bind the tenant reference and authorize those exact assignments. Show the difference between review pending, reviewed, waiting for publisher, registered and visible. An authorized manager can request temporary workload access through [009](../009-company-access/spec.md). A later user can resume only their own requests under the selected company. See the [registration contract](contracts/registration-v1.md).

### Enroll a Codex subscription

After checking the current company under OpenAI, a member explicitly submits
a work profile email for QA desktop review. Cancel or switch company without
sending a request. The native client binds submission and refresh to the
displayed company and sign-in generation. A separate reviewer must verify
that exact login, ownership and subscription. See the [request contract](contracts/setup-request-v1.md).

A trusted publisher can also reconcile an explicit set of existing tenant
accounts from the company OpenAI catalog. A registry label alone gives no
authority. Check each matching profile through its own Codex CLI home and
the live plan, with no model turn. Keep the existing desktop session running.
A missing, conflicting or unverifiable profile remains unenrolled.

**Acceptance.** Two people in one workspace keep separate company references.
The first authorized status read for each new registration returns Unknown
without a revision. Existing decisions and assignments survive registration,
retry and renewal. No setup operation authorizes a workload, installs a local
credential, enables Undo, or chooses an initial status.

### Request a company account

After provider sign-in, an authorized company member selects the company and submits a non-secret setup request with provider, declared account identity, account mode, intended environment and use. A personal setup stays local. The request is pending and cannot produce an active status, credential grant or model call. A publisher or delegated company administrator independently verifies provider identity, plan entitlement and company ownership before registering the account. The approved registration uses a stable company-scoped account reference. Existing `claude` and `codex` local profile identities retain their current meaning; direct provider IDs such as `zai` are distinct.

**Acceptance.** Repeated submissions are idempotent. A cross-company request, unverified identity, changed account mode or missing entitlement stays pending or is rejected. The requester can see a redacted status and reason without seeing a credential.

### Connect and use the account

For API access, an authorized native or hosted enrollment path sends a credential directly to the approved company vault. The webview, status API and setup request never receive the key or provider browser session. The administrator reviews the exact provider, account, plan, destination, environment and allowed model list before publishing a [005 connection](../005-api-connection-management/spec.md). A connection becomes usable only when its credential is ready, its grant and route are enabled, and the controlling [002 account](../002-shared-account-status/spec.md) is active. Pausing once denies new turns for every bound application, including Hermes and factories. Reactivation restores only the status condition.

**Acceptance.** Browser sign-in, a valid key, or an active status alone cannot start a turn. The desktop labels `pending`, `account registered`, `credential ready`, `connection ready` and `paused` from separate authoritative readbacks. It never labels an untested route connected. Offline or expired company authority denies managed use.

## Requirements

- **FR-001** Use stable provider IDs separate from local CLI profile types. Provider directory entries SHALL state which account modes have an implemented adapter and which supply guidance only. A guide entry confers no connection capability.
- **FR-002** Open only reviewed HTTPS provider URLs in the system browser. Never embed a provider login page or capture provider passwords, cookies, one-time codes or API keys in the webview.
- **FR-003** Z.ai SHALL distinguish its Standard API key and general endpoint from its GLM Coding Plan key and supported-tool endpoint. Shared OmniRoute or factory use of a Coding Plan requires separately verified provider authorization; the wizard SHALL NOT infer it from sign-in or subscription possession.
- **FR-004** A company setup request SHALL be authenticated, company-scoped, revisioned, idempotent, non-secret, visible to its requester and designated reviewers only, and inert until approval. The issuer subject, provider account and company ownership require independent verification. A declared email is a claim, not proof.
- **FR-005** Credential enrollment SHALL use an approved native or hosted secret path into the company vault and return only a redacted reference. No key, token or browser session enters the account-status projection, audit, local metadata or webview response.
- **FR-006** Account registration, [004 vault](../004-hosted-credential-broker/spec.md) binding and [005 route](../005-api-connection-management/spec.md) publication SHALL have separate grants and review steps. Each stage reports its own revision and readiness. No stage silently activates another.
- **FR-007** The desktop SHALL read live company status for a provider account and show pending or unknown states honestly. A local profile path is optional for direct API providers. Pause and reactivate continue to use the shared account-status API.
- **FR-008** Provider catalog links and plan guidance SHALL be reviewed and refreshable without changing an existing approved account or connection. Unsupported provider modes remain guidance only.
- **FR-009** The OpenAI provider view SHALL identify existing `codex` subscription profiles separately from OpenAI Platform API accounts, read their current company status, and create no new account, credential or connection from that read.

- **FR-010** The publisher SHALL use the tenant account ID for each new Codex subscription. Never merge seats by workspace, email or profile alias. Resolve prior bindings before publishing. A setup request adds no permission or account decision. A publisher may separately approve explicit user assignments when registering a new account. Management and workload delegation require separate authority.

## Delivery boundary

The Add account implementation targets QA and extends the original [setup request](contracts/setup-request-v1.md). It covers temporary subscription verification, official API console sign-in, independent company review records, publisher registration, and scoped assignments. Live provider evidence, durable credential enrollment and connection publication require separate qualification under this feature and 005. The v0.4.0 Z.ai qualification hold remains until evidence for the exact credential and authorized use is independently reviewed.

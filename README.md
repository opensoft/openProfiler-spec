# openProfiler specifications

The [openProfiler assembly](https://github.com/opensoft/openProfiler) pins
this repository at `spec/` and the [implementation](https://github.com/opensoft/openProfiler-code)
at `code/`. Start with the assembly to see the matching versions together.

- [v0.2.0 published Windows MVP prerelease and acceptance record](releases/v0.2.0.md)
- [Next proposal · v0.3.0 Company profiles](specs/003-company-profile-provisioning/spec.md)
- [Release roadmap through v1.0](releases/README.md)
- [Shared company account status](specs/002-shared-account-status/spec.md)
- [Implementation plan](specs/002-shared-account-status/plan.md)
- [Implementation tasks](specs/002-shared-account-status/tasks.md)
- [Credential broker CLI contract](docs/broker-cli.md)

## Proposed company profile and vault features

The [openBenches 1.8 qualification](releases/README.md#openbenches-18-qualification)
connects these five proposals to the consumer's acceptance tests.

- [003 · Company Profile Catalog and Provisioning](specs/003-company-profile-provisioning/spec.md)
- [004 · Hosted Credential Broker and Vault Adapters](specs/004-hosted-credential-broker/spec.md)
- [005 · API Connection Management](specs/005-api-connection-management/spec.md)
- [006 · Credential Synchronization, Renewal and Revocation](specs/006-credential-lifecycle/spec.md)
- [007 · Headless CLI, SDK and openBenches Integration](specs/007-headless-openbenches-integration/spec.md)

Preserve the original bytes of the [imported brainstorm documents](docs/ideation/brainstorm/).
Keep formatter runs outside that directory.

Review the [contribution guide](https://github.com/opensoft/openProfiler/blob/main/CONTRIBUTING.md)
and [security policy](SECURITY.md). Licensed under [Apache 2.0](LICENSE).
See [NOTICE](NOTICE).

# Implementation and verification

1. Add the authenticated workload request, decision and revocation contract to the status service. Serialize writes with publication and enforce assignments at admission.
2. Add native company-session commands and a desktop matrix with review and revocation history.
3. Test independent approval, expiry, withdrawal, isolation and retries on all three databases. Exercise desktop controls and the existing activation tests.
4. Provision the dedicated QA Entra client and broker, check the callback and retain a rollback path.
5. Pin reviewed code and spec in the assembly. Treat QA deployment, signed installer qualification and release as separate milestones.
6. Implement early termination in the status service and desktop with separate confirmation for full withdrawal. Verify the restored permissions, audit compatibility, retries, expiry and cross-instance enforcement on all supported databases.

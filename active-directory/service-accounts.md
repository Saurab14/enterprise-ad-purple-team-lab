
# Service Account Security

## Objective

Document service account configuration and assess associated Active Directory risks.

## Planned Assessment Areas

- Service account ownership and purpose.
- Password management.
- Privileged group membership.
- Service Principal Name (SPN) configuration.
- Kerberos encryption configuration.
- Group Managed Service Account (gMSA) suitability.

## Planned Lab Identity

`svc-sql` is a proposed service identity for a controlled SPN configuration assessment.

Any service account will use a strong secret, minimum required privileges and a documented purpose.

## Security Requirements

- Never use Domain Admin membership for ordinary service accounts.
- Avoid unnecessary interactive logon permissions.
- Review SPNs and account configuration.
- Prefer managed service identities where supported.
- Do not publish credentials or service ticket artefacts.

## Implementation Status

- [ ] Define service account purpose.
- [ ] Create the account securely.
- [ ] Configure only required SPNs.
- [ ] Review permissions.
- [ ] Document security findings.


# Privileged Access Management

## Objective

Document and assess privileged access within the `corp.lab` domain.

## Assessment Areas

- Domain Admins membership.
- Enterprise Admins membership.
- Built-in Administrators group.
- Delegated administrative permissions.
- Nested group membership.
- Service account privileges.
- Excessive permissions on OUs and objects.

## Security Principles

- Apply least privilege.
- Keep standard accounts separate from administrative accounts.
- Restrict privileged group membership.
- Review nested group membership.
- Document administrative delegation.
- Remove temporary permissions after testing.

## Validation

Planned review commands:

```powershell
Get-ADGroupMember "Domain Admins" -Recursive

Get-ADGroupMember "Enterprise Admins" -Recursive

Get-ADGroupMember "Administrators" -Recursive
```

## Implementation Status

- [ ] Review privileged groups.
- [ ] Document approved members.
- [ ] Review delegated permissions.
- [ ] Identify unnecessary privileges.
- [ ] Document remediation.


# Active Directory

## Overview

This section documents the Active Directory structure, identity management, access control and security configuration of the `corp.lab` domain.

The domain environment is designed to represent a small enterprise network with separate organisational units for departments, workstations, servers, service accounts and security groups.

## Domain Details

| Setting | Value |
|---|---|
| Domain | `corp.lab` |
| NetBIOS Name | `CORP` |
| Domain Controller | DC01 |
| Domain Controller IP | `192.168.56.40` |
| DNS | `192.168.56.40` for domain clients |

## Planned Configuration Areas

1. Organisational Unit design
2. User account management
3. Security group management
4. Group Policy configuration
5. Privileged access management
6. Service account security
7. Active Directory security assessment

## Documentation

- [Organisational Units](organizational-units.md)
- [Users and Groups](users-and-groups.md)
- [Group Policy](group-policy.md)
- [Privileged Access](privileged-access.md)
- [Service Accounts](service-accounts.md)

## Security Principles

- Apply least privilege.
- Separate standard user and administrative accounts.
- Use role-based security groups.
- Avoid unnecessary Domain Admin membership.
- Use dedicated accounts for controlled security testing.
- Review service account privileges and SPNs.
- Document and remediate insecure configurations.

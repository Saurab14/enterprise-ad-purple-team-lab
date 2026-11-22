
# Active Directory Organisational Unit Design

## Objective

Organisational Units (OUs) provide a logical structure for managing domain objects, applying Group Policy and delegating administrative responsibilities.

This document defines the planned OU hierarchy for the `corp.lab` domain.

## Planned OU Hierarchy

```text
corp.lab
│
├── Employees
│   ├── IT
│   ├── Finance
│   ├── Sales
│   └── HR
│
├── Workstations
│
├── Servers
│
├── ServiceAccounts
│
└── SecurityGroups
```

## OU Purpose

| OU | Purpose |
|---|---|
| Employees | Parent container for employee accounts |
| IT | IT department user accounts |
| Finance | Finance department user accounts |
| Sales | Sales department user accounts |
| HR | Human Resources user accounts |
| Workstations | Domain workstation computer accounts |
| Servers | Member server computer accounts |
| ServiceAccounts | Dedicated service identities |
| SecurityGroups | Security group objects |

## Design Considerations

- Separate users from computer accounts.
- Organise employee accounts by department.
- Keep service identities separate from standard users.
- Keep security groups in a dedicated OU.
- Use Group Policy to apply appropriate security settings.
- Protect important OUs against accidental deletion.

## Planned PowerShell Configuration

The following commands define the planned OU structure.

Run them on DC01 from an elevated PowerShell session with the Active Directory module available.

```powershell
# Parent organisational units
New-ADOrganizationalUnit -Name "Employees" -Path "DC=corp,DC=lab" -ProtectedFromAccidentalDeletion $true

New-ADOrganizationalUnit -Name "Workstations" -Path "DC=corp,DC=lab" -ProtectedFromAccidentalDeletion $true

New-ADOrganizationalUnit -Name "Servers" -Path "DC=corp,DC=lab" -ProtectedFromAccidentalDeletion $true

New-ADOrganizationalUnit -Name "ServiceAccounts" -Path "DC=corp,DC=lab" -ProtectedFromAccidentalDeletion $true

New-ADOrganizationalUnit -Name "SecurityGroups" -Path "DC=corp,DC=lab" -ProtectedFromAccidentalDeletion $true

# Employee department OUs
New-ADOrganizationalUnit -Name "IT" -Path "OU=Employees,DC=corp,DC=lab" -ProtectedFromAccidentalDeletion $true

New-ADOrganizationalUnit -Name "Finance" -Path "OU=Employees,DC=corp,DC=lab" -ProtectedFromAccidentalDeletion $true

New-ADOrganizationalUnit -Name "Sales" -Path "OU=Employees,DC=corp,DC=lab" -ProtectedFromAccidentalDeletion $true

New-ADOrganizationalUnit -Name "HR" -Path "OU=Employees,DC=corp,DC=lab" -ProtectedFromAccidentalDeletion $true
```

**Important:** These commands are for the initial OU creation. If an OU already exists, do not blindly rerun its `New-ADOrganizationalUnit` command. First inspect the existing structure.

## Verification

```powershell
Get-ADOrganizationalUnit -Filter * |
    Select-Object Name, DistinguishedName |
    Sort-Object DistinguishedName |
    Format-Table -AutoSize
```

## Implementation Status

- [ ] Review existing OU structure.
- [ ] Create missing parent OUs.
- [ ] Create missing department OUs.
- [ ] Verify distinguished names.
- [ ] Capture sanitised evidence.
- [ ] Update this document with the actual result.

## Evidence

Store screenshots in:

`evidence/deployment/`

Do not mark the OU design as implemented until the actual AD structure has been verified.

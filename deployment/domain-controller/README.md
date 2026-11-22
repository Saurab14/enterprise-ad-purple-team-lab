
# Domain Controller Deployment — DC01

## Overview

DC01 is the Windows Server 2022 domain controller for the lab's Active Directory environment.

It hosts Active Directory Domain Services (AD DS) and DNS for the `corp.lab` domain.

## System Configuration

| Setting | Value |
|---|---|
| Hostname | DC01 |
| Operating System | Windows Server 2022 Standard Evaluation |
| Installation | Desktop Experience |
| Domain | `corp.lab` |
| NetBIOS Domain | `CORP` |
| Host-only IP | `192.168.56.40/24` |
| Host-only DNS | `127.0.0.1` |
| NAT IP | `10.0.2.15` |
| NAT Gateway | `10.0.2.2` |

The NAT values are the observed configuration at the time of deployment and may change if the VirtualBox NAT configuration changes.

## Roles and Features

- Active Directory Domain Services
- DNS Server

## Domain Deployment

A new Active Directory forest was created with the root domain:

`corp.lab`

The domain controller was promoted as the first domain controller in the forest.

The following services were configured:

- Active Directory Domain Services
- DNS
- Kerberos Key Distribution Center
- Netlogon

## Validation Performed

The following PowerShell commands were used to inspect the domain configuration:

```powershell
Get-ADDomain

Get-ADForest

Get-ADDomainController -Filter *

Get-Service NTDS, DNS, KDC, Netlogon
```

The domain information and domain controller role information were inspected after promotion.

## DNS and Networking

- The host-only interface uses `192.168.56.40/24`.
- The host-only interface has no default gateway.
- The host-only interface uses `127.0.0.1` for DNS.
- The NAT interface provides separate internet connectivity where required.
- Domain members should use `192.168.56.40` as their DNS server.

## Evidence

Add sanitised screenshots under:

`evidence/deployment/`

Suggested evidence:

1. Windows Server system information.
2. DC01 network configuration.
3. Active Directory domain information.
4. Forest information.
5. Domain Controller information.
6. Running AD DS and DNS services.

## Security Notes

The built-in Administrator account is reserved for initial administration and controlled lab setup.

Separate standard user and administrative test accounts will be documented in the Active Directory section.

No passwords or DSRM credentials are stored in this repository.

# Windows Domain Workstation Deployment

## Overview

This document describes the deployment and integration of Windows 11 workstations into the `corp.lab` Active Directory environment.

Both workstations are domain-joined and managed through a dedicated Active Directory organizational unit.

## Workstation Inventory

| Hostname | Operating System | Host-only IP | Domain Status | Organizational Unit |
|---|---|---|---|---|
| WIN11-01 | Windows 11 Pro | 192.168.56.20 | Domain joined | Workstations |
| WIN11-02 | Windows 11 Pro | 192.168.56.50 | Domain joined | Workstations |

## Active Directory Configuration

- Domain: `corp.lab`
- NetBIOS name: `CORP`
- Domain Controller: `DC01.corp.lab`
- Domain Controller IP: `192.168.56.40`
- Workstation OU: `OU=Workstations,DC=corp,DC=lab`
- Host-only DNS server: `192.168.56.40`

## Deployment Activities

- Deployed Windows 11 Pro workstations.
- Configured host-only networking with static IPv4 addresses.
- Configured DC01 as the DNS server for the lab network.
- Renamed workstations according to the lab naming convention.
- Verified domain controller discovery.
- Joined WIN11-01 and WIN11-02 to the `corp.lab` domain.
- Verified workstation domain membership and secure channels.
- Moved both computer accounts into the dedicated Workstations OU.

## Validation

### Domain Membership

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain
```

### Secure Channel

```powershell
Test-ComputerSecureChannel -Verbose
```

### Domain Controller Discovery

```powershell
nltest /dsgetdc:corp.lab /force
```

### Active Directory Workstation Inventory

```powershell
Get-ADComputer -Filter * `
    -SearchBase "OU=Workstations,DC=corp,DC=lab" |
    Select-Object Name, DNSHostName, DistinguishedName
```

## Security Considerations

A dedicated Workstations OU provides a central scope for workstation-specific Group Policy settings, security auditing, endpoint configuration and monitoring.

Domain Administrator credentials and other secrets are not stored in this repository.

## Deployment Evidence

### WIN11-01 System Information
![WIN11-01 System Information](../../evidence/deployment/win11-01-system-information.png)

### WIN11-02 System Information
![WIN11-02 System Information](../../evidence/deployment/win11-02-system-information.png)

### WIN11-01 Domain Membership
![WIN11-01 Domain Membership](../../evidence/deployment/win11-01-domain-membership.png)

### WIN11-02 Domain Membership
![WIN11-02 Domain Membership](../../evidence/deployment/win11-02-domain-membership.png)

### Domain Secure Channel Validation
![WIN11-01 Secure Channel](../../evidence/deployment/win11-01-secure-channel.png)

![WIN11-02 Secure Channel](../../evidence/deployment/win11-02-secure-channel.png)

### Active Directory Workstations OU
![Workstations OU](../../evidence/deployment/workstations-ou-computer-accounts.png)
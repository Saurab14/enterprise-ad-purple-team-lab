# Windows Security Auditing and PowerShell Logging

## Overview

This section documents the Windows security auditing and PowerShell logging configuration implemented across the `corp.lab` Active Directory environment.

The objective is to improve endpoint and Domain Controller visibility, capture security-relevant activity, and provide telemetry for centralised monitoring through Wazuh.

## Environment

| System | Operating System | Role |
|---|---|---|
| DC01 | Windows Server 2022 | Active Directory Domain Controller |
| WIN11-01 | Windows 11 Pro | Domain workstation |
| WIN11-02 | Windows 11 Pro | Domain workstation |

All three systems are members of the `corp.lab` domain.

## Windows Advanced Audit Policy

Advanced Audit Policy settings are managed centrally through Group Policy.

### Workstation Auditing

The workstation security audit baseline includes:

- Account Management
- Detailed Tracking
- Logon and Logoff
- System

Process creation auditing is enabled to support monitoring of process execution through Windows Security Event ID 4688.

### Domain Controller Auditing

The Domain Controller audit baseline includes:

- Account Logon
- Account Management
- Detailed Tracking
- Directory Service Changes
- Logon and Logoff
- System

These settings provide visibility into authentication, Kerberos activity, account management and directory changes.

## PowerShell Logging

PowerShell logging is configured through `GPO-WS-PowerShell-Logging`.

The following logging capabilities are enabled:

| Logging Capability | Purpose | Relevant Event ID |
|---|---|---|
| Module Logging | Records activity from configured PowerShell modules | 4103 |
| Script Block Logging | Records processed PowerShell script blocks | 4104 |
| PowerShell Transcription | Records PowerShell session activity in transcript files | File-based logs |

The configured transcription directory is:

```text
C:\ProgramData\PowerShell\Transcripts
```

## Validation Commands

### Verify Applied Group Policy

Run on each domain-joined Windows system:

```powershell
gpresult /r /scope computer
```

### Verify Advanced Audit Policy

```powershell
auditpol /get /category:*
```

### Inspect PowerShell Operational Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    Id = @(4103,4104)
} -MaxEvents 10 |
Select-Object TimeCreated, Id, Message |
Format-List
```

### Inspect Process Creation Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4688
} -MaxEvents 10 |
Select-Object TimeCreated, Id, Message |
Format-List
```

Event availability depends on successful policy application and the generation of relevant activity.

## Security and Monitoring Considerations

- PowerShell transcripts can contain sensitive information and must be access-controlled.
- Process command-line auditing can expose sensitive arguments.
- Administrative commands should never contain plaintext passwords or secrets.
- Security event generation and forwarding must be verified rather than assumed.
- Audit settings should be reviewed to balance security visibility, event volume and system performance.

## Evidence

Group Policy configuration and validation screenshots are maintained in:

`evidence/defensive/group-policy/`

Refer to the [Active Directory Group Policy Configuration](../../active-directory/group-policy.md) documentation for the complete GPO implementation details.

## Next Steps

- Configure Sysmon telemetry across the Windows environment.
- Verify Windows event channel collection through Wazuh.
- Develop and validate custom Windows and Active Directory detection rules.
- Conduct controlled security testing and document detection results.
# Sysmon Deployment and Windows Telemetry

## Overview

This document describes the deployment and validation of Microsoft Sysmon across the Windows systems in the `corp.lab` Active Directory environment.

Sysmon (System Monitor) is a Windows system service and device driver that provides detailed telemetry about process activity and other system events. It supplements native Windows security auditing and supports endpoint monitoring, threat detection and incident investigation.

## Lab Environment

| Hostname | Operating System | IP Address | Role |
|---|---|---|---|
| DC01 | Windows Server 2022 | 192.168.56.40 | Active Directory Domain Controller |
| WIN11-01 | Windows 11 Pro | 192.168.56.20 | Domain workstation |
| WIN11-02 | Windows 11 Pro | 192.168.56.50 | Domain workstation |

Domain: `corp.lab`

## Deployment Approach

Sysmon is obtained from the official Microsoft Sysinternals distribution.

Official documentation:

https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

The deployment approach is:

1. Inspect existing Sysmon installations before making changes.
2. Preserve the existing Sysmon installation on WIN11-01.
3. Install Sysmon on systems where it is not already present.
4. Verify the Sysmon service and Operational event channel.
5. Generate controlled process activity to validate telemetry.
6. Review Sysmon events on each Windows system.

Sysmon is installed using an elevated PowerShell session.

```powershell
.\Sysmon64.exe -accepteula -i
```

The initial deployment uses the Sysmon default configuration. Configuration tuning and event filtering can be introduced in a subsequent detection engineering milestone.

## Sysmon Event Monitoring

Sysmon records system activity in:

`Applications and Services Logs → Microsoft → Windows → Sysmon → Operational`

Relevant event identifiers include:

| Event ID | Description |
|---|---|
| 1 | Process creation |
| 3 | Network connection |
| 11 | File creation |
| 22 | DNS query |

The availability of individual event types depends on the active Sysmon configuration.

## Installation Verification

The following commands are used to verify Sysmon service availability:

```powershell
Get-Service -Name "*Sysmon*"
```

Verify the event channel:

```powershell
Get-WinEvent -ListLog "Microsoft-Windows-Sysmon/Operational"
```

Inspect the current Sysmon configuration:

```powershell
.\Sysmon64.exe -c
```

## Process Creation Validation

Controlled process activity is generated to confirm that Sysmon records process creation events.

```powershell
Start-Process -FilePath "notepad.exe"

Start-Sleep -Seconds 3

Get-Process notepad -ErrorAction SilentlyContinue |
Select-Object ProcessName, Id, StartTime
```

The corresponding Sysmon Event ID 1 records are inspected using:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 1
} -MaxEvents 10 |
Select-Object TimeCreated, Id, ProviderName, Message |
Format-List
```

Successful validation is based on observing an actual process creation event corresponding to the controlled test activity.

## Integration with Windows Security Auditing

Sysmon supplements the Windows Advanced Audit Policy configured through Active Directory Group Policy.

Relevant Windows Security events include:

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4688 | Process creation |
| 4720 | User account creation |
| 4728 | Member added to a security-enabled global group |
| 4732 | Member added to a security-enabled local group |
| 5136 | Directory service object modification |

Event availability depends on the applicable audit configuration and the activity performed.

## Deployment Evidence

### WIN11-01 — Existing Sysmon Installation

![WIN11-01 Sysmon Service](../../evidence/defensive/sysmon/win11-01-sysmon-service.png)

### WIN11-02 — Sysmon Installation

![WIN11-02 Sysmon Installation](../../evidence/defensive/sysmon/win11-02-sysmon-installation.png)

### DC01 — Sysmon Installation

![DC01 Sysmon Installation](../../evidence/defensive/sysmon/dc01-sysmon-installation.png)

### WIN11-01 — Sysmon Process Creation Events

![WIN11-01 Sysmon Events](../../evidence/defensive/sysmon/win11-01-sysmon-events.png)

### WIN11-02 — Sysmon Process Creation Events

![WIN11-02 Sysmon Events](../../evidence/defensive/sysmon/win11-02-sysmon-events.png)

### DC01 — Sysmon Process Creation Events

![DC01 Sysmon Events](../../evidence/defensive/sysmon/dc01-sysmon-events.png)

### Windows Security Audit Policy Validation

![WIN11-01 Audit Policy](../../evidence/defensive/sysmon/win11-01-audit-policy.png)

![WIN11-02 Audit Policy](../../evidence/defensive/sysmon/win11-02-audit-policy.png)

![DC01 Audit Policy](../../evidence/defensive/sysmon/dc01-audit-policy.png)

## Security Considerations

- Sysmon should be installed and maintained using trusted Microsoft Sysinternals binaries.
- The active configuration should be reviewed to ensure useful telemetry without unnecessary event volume.
- Sysmon Operational logs should be protected from unauthorised access and tampering.
- Process command-line data may contain sensitive information and should be handled carefully.
- Sysmon events should be centrally collected and correlated with Windows Security events.
- Event generation must be validated before claiming that a detection or monitoring capability is operational.

## Next Steps

- Integrate Windows endpoints and the Domain Controller with Wazuh.
- Configure collection of Sysmon Operational events.
- Configure collection of relevant Windows Security and PowerShell events.
- Develop custom detection rules for Active Directory and endpoint activity.
- Conduct controlled Purple Team validation exercises.
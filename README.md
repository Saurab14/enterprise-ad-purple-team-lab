
# Enterprise Active Directory Purple Team Lab

A hands-on enterprise Active Directory security lab designed to assess, monitor, detect, investigate and harden a Windows domain environment.

The project combines controlled offensive security assessments with defensive monitoring and detection engineering using Windows Server 2022, Windows 11, Kali Linux, Sysmon and Wazuh.

> **Project status:** In progress  
> **Domain:** `corp.lab`  
> **Environment:** Isolated VirtualBox home lab

---

## Project Objectives

The objective is to build and assess a realistic enterprise-style Active Directory environment while developing practical skills in both offensive and defensive security.

Key objectives:

- Deploy and administer an Active Directory domain environment.
- Design organisational units, users, security groups and service accounts.
- Assess Active Directory configurations and security exposures.
- Perform authorised reconnaissance and directory enumeration.
- Review Kerberos configuration and service principal names (SPNs).
- Configure Windows security auditing and Sysmon telemetry.
- Integrate Windows endpoints with Wazuh SIEM.
- Develop and validate security detection rules.
- Investigate security events and document findings.
- Apply security hardening and validate remediation.

## Lab Architecture

| System | Operating System | Host-only IP | Purpose |
|---|---|---:|---|
| DC01 | Windows Server 2022 | `192.168.56.40` | Active Directory Domain Controller and DNS |
| SOC01 | Ubuntu Server | `192.168.56.10` | Wazuh SIEM |
| WIN11-01 | Windows 11 | `192.168.56.20` | Domain workstation |
| KALI-01 | Kali Linux | `192.168.56.30` | Security assessment machine |
| WIN11-02 | Windows 11 | `192.168.56.50` | Additional domain workstation |

**Network:** `192.168.56.0/24`  
**Active Directory domain:** `corp.lab`  
**NetBIOS name:** `CORP`

The lab uses a VirtualBox host-only network for isolated communication. NAT adapters may be used for operating-system updates and other required internet access.

See [Architecture Documentation](architecture/README.md) for network and asset details.

## Technology Stack

| Technology | Purpose |
|---|---|
| Windows Server 2022 | Active Directory Domain Services and DNS |
| Windows 11 | Domain-joined endpoints |
| Kali Linux | Authorised security assessment |
| Ubuntu Server | SIEM infrastructure |
| Wazuh | Security monitoring and detection |
| Sysmon | Windows endpoint telemetry |
| PowerShell | Active Directory administration and automation |
| BloodHound | Active Directory relationship and privilege-path analysis |
| VirtualBox | Lab virtualisation |
| Git and GitHub | Version control and project documentation |

## Project Areas

### 1. Infrastructure and Deployment
- Virtual lab architecture
- Domain Controller deployment
- DNS configuration
- Workstation preparation and domain joining
- Wazuh integration

### 2. Active Directory Administration
- Organisational unit design
- User and group management
- Group Policy configuration
- Privileged access review
- Service account security

### 3. Offensive Security Assessment
- Domain and network reconnaissance
- LDAP and SMB enumeration
- Active Directory relationship analysis
- Kerberos configuration assessment
- Controlled authentication security testing
- Remote access and share-permission assessment

### 4. Defensive Security Engineering
- Windows advanced audit policy
- Sysmon configuration
- Wazuh agent integration
- Custom detection engineering
- Event investigation
- Security hardening

### 5. Purple Team Validation
- Define an authorised test scenario
- Generate controlled security-relevant activity
- Identify the resulting Windows and Sysmon events
- Verify telemetry ingestion into Wazuh
- Develop and test detection logic
- Document findings and remediation
- Retest after hardening

## Methodology

Each assessment will follow a documented process:

1. **Prepare:** Define the test objective, scope and expected telemetry.
2. **Assess:** Perform authorised security checks in the isolated lab.
3. **Observe:** Collect relevant Windows, Sysmon and Wazuh events.
4. **Detect:** Develop or refine detection logic.
5. **Investigate:** Analyse event evidence and document findings.
6. **Remediate:** Apply appropriate security controls.
7. **Validate:** Repeat the test to assess the effectiveness of remediation.


## Repository Structure

```text
architecture/       Network topology and asset inventory
deployment/          Infrastructure deployment documentation
active-directory/    AD structure, accounts, groups and policies
offensive/           Authorised security assessment
defensive/           Logging, detection and hardening
scripts/             Supporting PowerShell and Kali scripts
incidents/           Security investigation write-ups
test-results/        Purple Team validation results
evidence/             Sanitised screenshots and supporting evidence
reports/              Assessment and project reports
references/           Technical references and documentation
```


## Security and Scope

This project is conducted in a personally controlled, isolated virtual lab.

- Testing is limited to systems within the authorised lab scope.
- Authentication testing uses dedicated lab accounts and controlled attempts.
- No production systems or third-party environments are targeted.
- Sensitive credentials, private keys, hashes, ticket files, database dumps and VM disks are excluded from this repository.
- Screenshots and logs are reviewed and sanitised before publication.

The repository documents defensive assessment, detection and remediation. It does not publish real credentials or sensitive authentication artefacts.

## Project Progress

| Phase | Activity | Status |
|---|---|---|
| 1 | Virtual lab architecture and networking | Completed |
| 2 | Active Directory Domain Controller deployment | Completed |
| 3 | Organisational Unit (OU) design and implementation | Completed |
| 4 | Domain users and security group implementation | Completed |
| 5 | Service account configuration and assessment | Planned |
| 6 | Windows workstation deployment and domain joining | Completed |
| 7 | Group Policy and security baseline configuration | Not Started |
| 8 | Windows security auditing and Sysmon integration | Not Started |
| 9 | Wazuh integration and Active Directory monitoring | Not Started |
| 10 | Custom detection engineering and validation | Not Started |
| 11 | Purple Team security assessments and controlled testing | Not Started |
| 12 | Incident investigation, documentation and reporting | Not Started |

*Progress is updated as each phase is implemented and verified.*

## Author

**Saurab Bhusal**  
Cybersecurity | Security Engineering | Active Directory | SIEM | Detection Engineering

GitHub: [Saurab14](https://github.com/Saurab14)

---

**Disclaimer:** This project is intended for cybersecurity education, authorised security testing and defensive security research in a controlled lab environment.

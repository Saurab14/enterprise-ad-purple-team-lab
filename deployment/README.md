
# Infrastructure Deployment

This section documents the deployment and configuration of the virtual infrastructure used in the Enterprise Active Directory Purple Team Lab.

## Deployment Components

| Component | Documentation |
|---|---|
| Domain Controller | [DC01 Deployment](domain-controller/README.md) |
| Windows Endpoints | [Workstation Deployment](workstations/README.md) |
| Kali Linux | [Kali Deployment](kali/README.md) |
| Wazuh Integration | [Wazuh Deployment](wazuh/README.md) |

## Deployment Principles

- Use a dedicated virtual lab network.
- Keep infrastructure configuration documented.
- Use static IP addresses for infrastructure systems where appropriate.
- Keep domain DNS configuration consistent.
- Avoid unnecessary changes to the existing Wazuh SOC environment.
- Validate each deployment stage before proceeding.

## Deployment Evidence

Sanitised screenshots and configuration evidence are stored under the `evidence/deployment/` directory.

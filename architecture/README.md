
# Lab Architecture

## Overview

This project uses an isolated VirtualBox environment to simulate an enterprise Active Directory network.

The lab combines a Windows domain environment, Linux-based security assessment infrastructure and a centralised Wazuh monitoring platform.

## Network Design

- Network type: VirtualBox Host-only
- Network range: `192.168.56.0/24`
- Domain: `corp.lab`
- Domain Controller and DNS: `192.168.56.40`
- Host-only default gateway: None
- NAT: Used separately where internet access is required

## Systems

| Hostname | IP Address | Role |
|---|---|---|
| DC01 | 192.168.56.40 | Active Directory and DNS |
| SOC01 | 192.168.56.10 | Wazuh SIEM |
| WIN11-01 | 192.168.56.20 | Windows endpoint |
| KALI-01 | 192.168.56.30 | Security assessment |
| WIN11-02 | 192.168.56.50 | Additional Windows endpoint |

## Network and DNS Considerations

The domain controller provides DNS resolution for domain members.

Domain-joined Windows clients should use `192.168.56.40` as their DNS server on the host-only network.

The DC01 host-only interface uses its local DNS service. The host-only interface does not require a default gateway.

NAT and host-only interfaces are configured separately to avoid routing and DNS ambiguity.

## Security Boundaries

All assessment activity is restricted to the lab network and systems under the owner's control.

The Wazuh monitoring environment is reused from the separate Home SOC project.

## Related Documentation

- [Network Topology](network-topology.md)
- [Asset Inventory](asset-inventory.md)
- [Deployment Documentation](../deployment/README.md)

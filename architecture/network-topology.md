
# Network Topology

## Network Configuration

| Setting | Value |
|---|---|
| Virtualisation | Oracle VirtualBox |
| Network | Host-only |
| Subnet | `192.168.56.0/24` |
| Domain | `corp.lab` |
| Domain Controller | `192.168.56.40` |
| DNS for domain clients | `192.168.56.40` |
| Host-only default gateway | Not configured |

## Logical Communication

- Windows domain members use DC01 for Active Directory DNS and domain services.
- DC01 provides Active Directory Domain Services and DNS.
- Windows endpoints generate security telemetry.
- Wazuh receives and analyses configured endpoint telemetry.
- Kali Linux is used for authorised security assessment.
- NAT is used separately for updates where necessary.

## Network Diagram

The logical topology is documented here. A sanitised architecture diagram will be added to this directory as the lab is finalised.

## Validation Checklist

- [ ] Host-only adapters configured.
- [ ] Static host-only IP addresses assigned.
- [ ] DC01 DNS service operational.
- [ ] Domain member DNS resolution verified.
- [ ] Required host-only connectivity verified.
- [ ] Wazuh connectivity verified.
- [ ] NAT connectivity checked separately.

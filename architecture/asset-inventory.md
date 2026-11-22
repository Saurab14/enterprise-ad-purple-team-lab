
# Asset Inventory

| Asset | Operating System | Host-only IP | Function | Status |
|---|---|---|---|---|
| DC01 | Windows Server 2022 Standard Evaluation | 192.168.56.40 | Domain Controller and DNS | Configured |
| SOC01 | Ubuntu Server | 192.168.56.10 | Wazuh SIEM | Existing environment |
| WIN11-01 | Windows 11 | 192.168.56.20 | Windows endpoint | Existing environment |
| KALI-01 | Kali Linux | 192.168.56.30 | Assessment machine | Existing environment |
| WIN11-02 | Windows 11 | 192.168.56.50 | Additional endpoint | Planned |

## Domain Information

- DNS domain: `corp.lab`
- NetBIOS domain: `CORP`
- Domain Controller: `DC01`
- Domain Controller IP: `192.168.56.40`
- DNS server for domain clients: `192.168.56.40`

## Notes

The asset inventory will be updated when systems are configured, joined to the domain and validated.

Do not include passwords, recovery keys, licence keys or other sensitive information in this document.

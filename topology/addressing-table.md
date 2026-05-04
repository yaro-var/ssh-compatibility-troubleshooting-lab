# Addressing Table

| Device | Interface | IP Address | Subnet Mask | Notes |
|--------|-----------|------------|-------------|-------|
| PC1 | Ethernet | 10.0.0.1 | 255.255.255.192 | Windows OpenSSH client |
| SW1 | N/A | N/A | N/A | Layer 2 switch only; no management IP required |
| R1 | GigabitEthernet0/0/0 | 10.0.0.62 | 255.255.255.192 | Cisco ISR 4331 SSH server |

## Subnet

| Network | CIDR | Usable Host Range | Broadcast |
|---------|------|-------------------|-----------|
| 10.0.0.0 | /26 | 10.0.0.1 - 10.0.0.62 | 10.0.0.63 |

## Notes

PC1 and R1 are on the same local subnet. SW1 operates only as a Layer 2 switch, so no IP address or default gateway was required on SW1 for this SSH test.
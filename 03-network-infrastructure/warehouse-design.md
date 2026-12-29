# Warehouse network design
Status: Proposed — Network Proposal Review, December 2026.

Two Frontier WAN connections were discussed under one managed gateway; final provider mix, failover and routing policy require confirmation. Proposed core: Ubiquiti Dream Machine Pro Max, cold-standby gateway, Pro Max 24 PoE switch, 10 Gb SFP+ DAC, two U7 Pro Max APs. Reuse existing Ethernet where suitable.

```mermaid
flowchart TD
 W1[Primary WAN] --> G[UDM Pro Max]
 W2[Secondary WAN] --> G
 G -->|10G DAC| S[Pro Max 24 PoE]
 S --> A[U7 Pro Max AP 1]
 S --> B[U7 Pro Max AP 2]
 S --> E[Wired endpoints]
```

Gateway handles routing, firewall, DHCP and UniFi management. Switch distributes wired connectivity and PoE. APs provide segmented wireless access. Cold standby requires tested configuration restoration and manual failover; it is not automatic HA.

Record actual WAN handoffs, port map, firmware, controller backups and AP locations after installation. Validate throughput, roaming, failover and isolation before acceptance.

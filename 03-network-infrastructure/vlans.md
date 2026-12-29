# VLAN plan
Status: Proposed; latest six-network design from Network Proposal Review. Earlier numbering was superseded in the discussion, not necessarily on equipment.

| VLAN | Name | Subnet | Purpose |
|---|---|---|---|
| 10 | MGMT-GUEST | 10.10.10.0/24 | Guest access |
| 20 | MGMT-OFFICE | 10.10.20.0/24 | Office |
| 30 | MGMT-WAREHOUSE | 10.10.30.0/24 | Warehouse; device allowlisting proposed |
| 40 | TESTING-ROOM | 10.10.40.0/24 | Five dedicated wired workstations |
| 50 | TESTING-DEVICES | 10.10.48.0/21 | Isolated test-device Wi-Fi |
| 60 | MGMT-INFRA | 10.10.60.0/24 | Infrastructure management |

Confirm exact SSID spelling and wired/wireless membership at implementation. Default deny inter-VLAN traffic; permit approved IT devices to administer infrastructure. MAC allowlisting is not strong authentication. Future VLANs 70 servers, 80 DMZ, 90 surveillance, 100 peripherals are planning placeholders only.

Verify DHCP, DNS, internet access, prohibited cross-VLAN connections, approved administration and printer access.

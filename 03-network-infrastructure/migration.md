# Network migration runbook (draft)
1. Inventory and label existing cables, ports, WAN handoffs and dependencies; test cable lengths to floor-standing cabinet.
2. Back up existing configuration and record rollback wiring. Assemble rack, power and new equipment before disconnecting live WAN.
3. Configure and test new gateway, switch, APs and VLAN policies offline where possible.
4. Schedule outage; migrate WAN and labeled endpoints in controlled batches.
5. Verify employee connectivity, testing devices, printers, cameras and WAN failover. Roll back to documented original wiring if critical checks fail.
6. Record actual configuration and acceptance results.

Existing Ethernet-only printer uses a Frontier-compatible Sagemcom extender; replacement connectivity must be tested before retirement. Camera UPS runtime and PoE switch dependencies require measurement.

# Warehouse network migration and rollback runbook

**Status: Proposed procedure / installation preparation as of 2026-12-31.** No cutover, switch adoption, VLAN rule, WAN failover or UPS runtime has yet been verified. Use [rack commissioning](../12-runbooks/unifi-rack-commissioning.md) for the hardware-first staging checklist.

## Control principle
Assemble, power, configure and validate the new UniFi environment *in parallel* with the existing Frontier production network. Do not disconnect production WAN links or bulk-move cables as part of initial staging.

## Pre-change evidence
- Record Frontier account handoffs, existing router modes, WAN addressing and upstream DHCP/PPPoE/VLAN requirements without storing credentials in Git.
- Map switch uplinks, wall jacks, camera/NVR connections, label-printer connection through Frontier-compatible Sagemcom extender, static IPs, DNS, wireless names, downstream dependencies and current routing.
- Establish a rollback port/cable map and backup of existing configurations. Identify at least one test computer that can be safely disconnected.
- Confirm new gear is physically present; **switch arrival remains unconfirmed**.
- Verify power outlet ratings, UPS compatibility, grounding and cabinet stability before powering.

## Stage without production interruption
1. Set cabinet, install heavy UPSs low using supported rails, gateway, switch if present and patch routing. Do not move old production power supplies.
2. Temporarily connect a **LAN port of the existing Frontier router to the Dream Machine's WAN port**; this is a routed staging topology with temporary double NAT, not a LAN-to-LAN bridge.
3. Keep the new LAN subnet distinct from the old Frontier LAN. Do not join both LANs with a second path or allow DHCP leakage.
4. Connect a dedicated IT test laptop to the new LAN. Initialize UniFi, secure local/cloud administrator access with MFA, update firmware, adopt switch and APs, then export a backup.
5. Configure the six *proposed* VLANs in [vlans.md](vlans.md), Wi-Fi credentials, AP trunks and necessary firewall policies. Use temporary staging SSID names where old SSIDs remain active.
6. Verify permitted access and forbidden traffic from each VLAN; specifically validate test-phone client isolation *across APs* and blocked gateway management. MAC allowlisting is not sufficient authentication.
7. Test printer access across VLANs and its replacement bridge or direct Ethernet path. Confirm camera recording remains local when upstream routing fails.
8. When the actual UPS load is known, perform an approved battery self-test and controlled runtime test with noncritical loads and verify notifications.

## Progressive cutover
1. Obtain an agreed maintenance window and freeze high-risk configuration changes.
2. Migrate one noncritical wired workstation first; confirm its new address, DNS, needed applications and rollback.
3. Migrate labeled access-point and endpoint cables in small groups; check each group before proceeding. Keep unknown switch uplinks and critical surveillance connections untouched until traced.
4. Migrate printers, testing stations, cameras and any services only after their VLAN access and operational dependencies have been validated.
5. Migrate WAN handoffs **one at a time**, using provider-appropriate configurations. Test direct connectivity, DNS, speed, failover and fallback. A second Frontier account is not independent-provider redundancy.
6. Retire old routers/SSIDs and Sagemcom extender only after all required workflows pass and rollback is no longer needed.

## Stop and rollback criteria
Abort the batch if company operations lose required access, a critical VLAN is incorrectly exposed, printer/shipping workflow fails, camera recording stops unexpectedly, or the gateway cannot maintain internet connectivity. Reconnect labeled affected cabling to its original switch/router port, restore previous endpoint settings, and verify old network service before continuing.

## Acceptance record
Record actual models, ports, AP placements, SSIDs (not passwords), VLAN subnets, firewall tests, DNS/DHCP, primary/secondary WAN health, printer behavior, camera continuity, UPS load/runtime, backup path, rollback test and approval date. Update relevant register entries only after observation.

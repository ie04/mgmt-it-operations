# Physical infrastructure

**Status:** Installation preparation in progress; no network rack installation, UPS connections, or power testing independently verified as of 2026-12-31.

## Equipment status

| Item | Current evidence | Remaining verification |
| --- | --- | --- |
| Floor-standing server cabinet | Operator reports cabinet delivered (2026-12-31) | Confirm exact manufacturer/model, depth, load rating, included rails, location, grounding and stabilizers |
| UniFi Dream Machine gateway | Operator reports delivered | Confirm exact model, hardware revision, mounting accessories, asset tag and serial in restricted inventory |
| UniFi access points | Operator reports delivered | Confirm U7 Pro Max models, quantity, brackets, locations and PoE compatibility |
| Pro Max 24 PoE switch | Proposed procurement/design | Confirm received before planning adoption and PoE distribution |
| Existing UPS inventory | UPS units reported available in warehouse | Record model, quantity, battery date, measured condition, power plug/outlet, mounting rails and electrical circuit |
| Cold-standby gateway/switch | Proposed | Confirm actual procurement and shelf space |
| Surveillance NVRs and legacy PoE switch | Existing setup reported previously | Confirm exact wiring, mounting, runtime and whether moving them is in scope |
| Ceiling Ethernet cabling | Existing, enters room above rack | Measure reach, label, map old ports and preserve service loops |

Do not record unknown quantities, serial numbers, IPs, or UPS performance as verified.

## Rack installation standard

> **WARNING — Cabinet relocation:** Never wheel the cabinet while any of its four leveling feet contacts the floor. Before moving, use an **18 mm open-end wrench** to raise all four levelers counterclockwise until clear of the floor. After positioning, lower them clockwise until all four firmly contact the floor, and verify level in all directions before installing equipment. Casters are for transport, not long-term support. Follow manufacturer handling and stabilization instructions; do not move a loaded or anchored cabinet without an approved relocation procedure. Source: Tripp Lite enclosure installation manual, p. 7, “Leveling” (operator-supplied photograph, 2026-12-31).

1. Position the empty cabinet so ceiling cabling can enter from above without tight bends or tension. Confirm front/rear door access, ventilation and clearances.
2. Stabilize the floor-standing cabinet using manufacturer-approved leveling feet and anti-tip measures. Verify floor strength and loading.
3. Inventory all UPS units before mounting. Check for battery swelling, damage, missing rails, expired battery warnings and appropriate receptacles. Have a qualified electrician verify circuit and aggregate loads.
4. Install the heaviest UPS units on appropriately rated rails near the bottom; **do not assume front rack ears alone support heavy UPS units**. Keep planned surveillance UPS independent from networking UPS.
5. Install gateway/switch near the upper cable entry; reserve space for patching and future expansion. Cold-standby hardware need not be powered.
6. Install rack-mounted PDU or safe, compatible power distribution if required; avoid UPS daisy-chaining, improvised power strips, outlet adapters and circuit overloading.
7. Route data and power cabling separately where practical; label both ends of every cable and record the switch port and destination.
8. Keep the existing production network and ISP power undisturbed through assembly and staging.

### UPS electrical note
A previously considered CyberPower **OR2200LCDRT2U** requires a **NEMA 5-20P plug / compatible 20 A receptacle**, is rated **1320 W** and uses **simulated sine-wave output**. Its use has not been confirmed. Check attached equipment PSU compatibility, UPS battery condition and measured load. Runtime must be measured, not inferred from VA rating alone. Source: https://www.cyberpowersystems.com/product/ups/smart-app-lcd/or2200lcdrt2u/

### Rack elevation and asset evidence to record after installation
Maintain a table of U position, model, asset label, orientation, PSU-to-UPS connection, patch cables, measured load and installation/verification date. Keep sensitive identifiers, exact restricted-access details and secrets in an approved private inventory rather than this public repository.

## Maintenance
Monthly: inspect alarms, ventilation, cable strain, cabinet locks and UPS status. Quarterly: reconcile rack elevation and cable map, inspect batteries and perform approved tests. Annually: review capacity, runtime, battery replacement intervals and recovery procedures.

See [network staging and migration](../03-network-infrastructure/migration.md) and [rack commissioning checklist](../12-runbooks/unifi-rack-commissioning.md).

## Receiving evidence
- [Cabinet receiving inspection — 2026-12-31](cabinet-receiving.md): three photographs reviewed; cabinet remains palletized, exact model and internal condition pending.

### Received network accessories — 2026-12-31

| Manufacturer | Model | Quantity observed | Specification | Status |
|---|---|---|---|---|
| Ubiquiti | UACC-DAC-SFP10-0.5M | 1 | 10G SFP+ DAC, 0.5 m; label date 2026-08-28; made in Vietnam | Boxed, photographed, not installed or tested |

Intended uplink: UDM Pro Max LAN SFP+ port 11 to Pro Max 24 PoE SFP+ port 25, subject to confirming actual hardware and port roles. Verify negotiated 10 Gbps link during commissioning. Two packaging photos reviewed; unique identifiers omitted and original images not published in public GitHub repository.

### Received gateway — 2026-12-31

| Manufacturer | Model | Quantity observed | Specification | Status |
|---|---|---|---|---|
| Ubiquiti | UDM-Pro-Max | 1 | 1U gateway; label date 2026-08-05; made in Vietnam | Boxed, photographed, not installed or tested |

Intended role: primary gateway and UniFi controller, dual WAN, VLAN routing and firewall, 10G SFP+ LAN uplink via received DAC, dedicated networking UPS. These are planned functions, not commissioned configuration. Two packaging photographs reviewed; unique device identifiers and original images omitted from public repository. Firmware, accessories, physical condition after unpacking and operation remain unverified.

### Received wireless access points — 2026-12-31

| Manufacturer | Model | Quantity observed | Label dates | Status |
|---|---|---|---|---|
| Ubiquiti | U7-Pro-Max-US | 2 | 2026-10-10 and 2026-10-13; made in Vietnam | Boxed, photographed, not installed or tested |

Design specifications: Wi-Fi 7, 2.4/5/6 GHz, eight spatial streams per AP, 2.5 GbE uplink, 802.3at PoE+, 25 W maximum per AP (50 W combined, excluding switch overhead). Proposed asset names MGMT-AP-01 (office, switch port 17) and MGMT-AP-02 (warehouse, switch port 18); assignments and mounting locations pending survey and commissioning. Stage adoption and firmware updates before permanent mounting. Verify PoE, link speed, VLAN isolation and radio performance. Two packaging photos reviewed; unique identifiers and provisioning information omitted from public repository. Original images not uploaded.

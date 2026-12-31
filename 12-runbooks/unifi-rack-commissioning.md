# UniFi rack commissioning — first installation

**Status:** Proposed commissioning checklist; no production cutover authorized by this document. Prepared 2026-12-31 based on operator report: cabinet, UniFi gateway and APs have arrived; stock UPS units exist. Switch delivery and every actual model/serial/electrical detail are pending verification.

## Gate 0 — inventory and safety (do this first)
- [ ] Identify cabinet model, physical height/depth, included rails and anti-tip/stabilization hardware.
- [ ] Identify gateway and each AP model, quantities and rack/ceiling mounting accessories.
- [ ] Confirm whether the managed PoE switch has arrived; document port types and uplink plan.
- [ ] Photograph **labels/models only** for all candidate UPSs; note capacity (VA/W), waveform, plug type, outlets, battery test status, manufacturing/replacement dates and rail kits. Do not publish serial numbers or room access details in this public repo.
- [ ] Confirm each UPS input matches a properly grounded, correctly rated wall receptacle; ask qualified electrician to validate circuits and total load before energizing multiple UPSs.
- [ ] Confirm floor load, working clearances, ventilation/heat path, ceiling cable reach and cabinet stabilization.
- [ ] Keep production networking, ISP devices and surveillance power attached to their existing working equipment.

**Stop** on missing UPS mounting rails, damaged batteries, wrong plug/circuit, an unstable cabinet, obstructed ventilation, or unknown capacity. Do not improvise wiring or daisy-chain UPS units.

## Gate 1 — mechanical installation
> **WARNING — Cabinet relocation:** Never wheel the cabinet while any of its four leveling feet contacts the floor. Before moving, use an **18 mm open-end wrench** to raise all four levelers counterclockwise until clear of the floor. After positioning, lower them clockwise until all four firmly contact the floor, and verify level in all directions before installing equipment. Casters are for transport, not long-term support. Follow manufacturer handling and stabilization instructions; do not move a loaded or anchored cabinet without an approved relocation procedure. Source: Tripp Lite enclosure installation manual, p. 7, “Leveling” (operator-supplied photograph, 2026-12-31).

- [ ] Position and level cabinet; protect flooring and establish access at front/rear.
- [ ] Fit approved support rails; mount heavy UPS units bottom-first, leaving adequate reserve U-space.
- [ ] Reserve a dedicated camera UPS/power path for NVRs and existing surveillance PoE switch, subject to measured total load and camera recording dependencies.
- [ ] Mount gateway in upper rack; mount switch near cable entry when available. Avoid forced bends in SFP+ DAC or permanent Ethernet runs.
- [ ] Put APs temporarily on short Ethernet cables for staging/adoption; install permanently only after survey and PoE checks.
- [ ] Label PSUs, UPS outlets, cables, switch ports and destinations; maintain private serial inventory.

## Gate 2 — controlled first power
- [ ] Leave old Frontier network operational. Verify UPS manuals and battery connections before startup.
- [ ] Connect only known compatible new equipment; record displayed UPS load (W or percent) and alarms.
- [ ] Bring up gateway, switch and test laptop; connect temporary WAN from existing Frontier LAN to new gateway WAN.
- [ ] Confirm no overlap between staging LAN and existing production LAN; do **not** bridge them at layer 2.
- [ ] Verify gateway console can be reached from IT test laptop and that internet works through temporary double NAT.

## Gate 3 — network adoption and security
- [ ] Establish individually controlled UniFi admin access and MFA, secure recovery and encrypted config backup.
- [ ] Apply supported firmware to gateway/switch/APs with notes on versions and upgrade results.
- [ ] Adopt switch and two APs; confirm PoE power, 2.5 GbE negotiated rate where available and DAC link.
- [ ] Configure [the six proposed VLANs](../03-network-infrastructure/vlans.md), DHCP, trunks, SSIDs, ACLs and fail-closed isolation.
- [ ] Use staged SSID names if credentials/SSID names would collide with live Frontier Wi-Fi.
- [ ] Test guest-to-LAN blocked, test-device-to-LAN blocked, test-device client isolation across APs, warehouse MAC allowlist, five testing-room wired restrictions, and permitted IT management.
- [ ] Back up config after the staging milestone and record where recovery copy is securely stored.

## Gate 4 — acceptance tests before moving production
- [ ] Verify sample Windows PC, Android, iPhone, warehouse devices and required Internet connectivity.
- [ ] Verify label printer via direct Ethernet or replacement bridge; test from necessary VLANs.
- [ ] Confirm two NVRs can continue recording locally during isolated upstream outage where their architecture permits.
- [ ] Test WAN failure recovery only once secondary WAN is actually configured; record method, results and whether backup ISP is independent.
- [ ] Test UPS runtime under representative load, **not** by extrapolating from a rated VA figure.
- [ ] Save dated cable map, rack elevation, firmware manifest, measured loads, config backup and rollback plan.

## Gate 5 — carefully controlled cable migration
Refer to [network migration](../03-network-infrastructure/migration.md). One labeled cable/device batch at a time, confirm service, rollback immediately if business-critical behavior changes. Do not disconnect the working production WAN during cabinet commissioning.

## Maintenance handoff record
| Item | Observed value | Verification date |
| --- | --- | --- |
| Cabinet make/model/location code | Pending | Pending |
| UPS model(s), battery condition, input circuits | Pending | Pending |
| Gateway model and firmware | Pending | Pending |
| Switch model, firmware and SFP+ ports | Pending | Pending |
| AP models, firmware and installation locations | Pending | Pending |
| VLAN and access test results | Pending | Pending |
| WAN handoff/failover test results | Pending | Pending |
| Camera UPS runtime | Pending | Pending |
| Restore/rollback documentation | Pending | Pending |

Keep operational details current in the equipment register and network docs; do not save credentials or personally identifying data in GitHub.

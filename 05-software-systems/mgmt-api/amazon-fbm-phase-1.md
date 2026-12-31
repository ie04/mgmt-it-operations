# Amazon FBM Phase 1

Status: **End-to-end simulation verified locally.** A physical scanner-and-printer rehearsal is pending. The implementation is committed on `feature/amazon-fbm-phase-1` in both application repositories.

## Implemented and verified baseline

### mgmt-api (inspected at `0a2680e`)
- Native Fastify, Drizzle, and `pg` stack.
- Migrations are IAM-only.
- Reusable IAM guard and CSRF protection exist.
- No authoritative catalog, device, sales availability, or reservation service exists.

### mgmt-ops (inspected at `4fb5e6d`)
- The existing static shipping page is present in the repository but disabled by the Express routing and IAM policy.
- SQLite holds receiving and erasure IMEIs. These are not sales availability.
- Existing browser print patterns are in use.
- Optional Dymo bridge exists for warehouse label stock.

### Verification
- mgmt-api: typecheck and build pass on the clean baseline.
- mgmt-api: 69 tests pass against a disposable PostgreSQL 17 instance.
- mgmt-ops: 99 tests pass on Node 22.

## Verified Phase 1 implementation

- **Orders and SKU mapping (`mgmt-api` `e39ceb0`):** authenticated CSV/TSV or synthetic JSON ingestion, idempotent retries and atomic conflict rejection, immutable SKU mappings, and a synthetic SKU/device pool. Import uses the actual ship-by deadline and drops fields it does not need. The Amazon actionable report may provide only a delivery promise; supply the order's actual deadline separately in that case. Missing report rows do not cancel orders.
- **Reservations and picking (`mgmt-api` `d73a026`):** PostgreSQL calculates quantity reservations from the eligible synthetic stock. It prioritizes shipping deadline, then stable order and line identifiers. Unmapped seller SKUs, inventory shortages, and employee-reported picking shortages are visible.
- **Ops Shipping dashboard and picking (`mgmt-ops` `2529d15`):** the page shows due orders, pick progress, and exceptions, and provides import, mapping and shortage tools. All authoritative operations go through MGMT API and central IAM.
- **Scan-time allocation (`mgmt-api` `3149862`):** the API assigns each eligible scanned IMEI to the highest-priority matching order in a PostgreSQL transaction. It rejects duplicate and ineligible devices. Cancelling an unpacked order releases its assignments and preserves who cancelled it, when, and why.
- **Packing and test shipments (`mgmt-api` `b893145`, `mgmt-ops` `0cda396`):** the last required scan creates one persistent synthetic label. Ops submits it for workstation printing and records each print attempt separately. Confirming packing removes the order from the active queue; history retains the test tracking number, IMEIs, SKU, employees, timestamps, and reprint controls. Packed orders cannot be cancelled through the simulation. No dispatch occurs.
- **Verification (`mgmt-api` `c73a500`):** API typecheck, build and 139 tests passed on disposable PostgreSQL 17; 131 Ops tests and 59 IAM smoke checks passed. A full local Chrome rehearsal used real IAM and both applications to import a TSV, enter ship-by, verify that the browser strips recipient fields, pick from a SKU reservation, scan a two-device order, recover from a forced printer failure, reprint the same label, confirm packing, and reprint from history. It verified that legacy Ops inventory records were unchanged. The browser print handoff was simulated; no physical hardware was attached.

## Warehouse rehearsal

1. After applying the API migrations on an approved rehearsal stack, grant the participant the central IAM `shipping` role (both `ops.shipping.read` and `ops.shipping.write`). Open **Shipping** in Ops.
2. In **Import & fixtures**, load synthetic inventory and synthetic orders or an Amazon-format unshipped report. If the report has only `promise-date`, enter the actual ship-by deadline per order. Use `quantity-to-ship` or both purchased and shipped quantities. Resolve unmapped SKUs in **Exceptions** and pick the reserved quantity from **Picking**.
3. Use keyboard-wedge scanner mode with an Enter suffix. In **Packing**, scan the collected devices. For a multi-device order, confirm no label appears until the last required device is assigned.
4. In normal Chrome, select the workstation's Dymo printer in the native print dialog. For unattended printing, configure Chrome kiosk printing with the correct printer and 30334 stock (2.25 × 1.25 inches), then select the matching profile in Packing. Check the physical stock and the printed **TEST — NOT VALID FOR SHIPPING** banner. Chrome cannot report whether paper came out; report a failed or cancelled print in Ops and reprint without creating a new label.
5. Confirm packing, verify the order leaves the queue, and check history. Test a cancellation on a separate unpacked order and confirm its reservations become available again.

The automated browser rehearsal in `mgmt-api/test-e2e/amazon-fbm.mjs` runs through `test-e2e/smoke.sh`. Set `SMOKE_BROWSER_SCRIPT` to the script's absolute path, `FBM_PLAYWRIGHT_MODULE` to the absolute path of a separately installed `playwright-core/index.mjs`, and `FBM_CHROME` to a local Chrome executable. The smoke harness creates its own PostgreSQL, SQLite and Caddy instances.

## Future work

Live Amazon use requires SP-API authorization, an authoritative sales inventory source, physical workstation acceptance, and an approved cutover. Phase 1 has no marketplace or production inventory writes. WholeCell and ShipStation remain in service. Physical locations are optional for Phase 1 and can be added later.

See [Phase 2A — WholeCell bridge](wholecell-phase-2a.md) for the read-only rehearsal and proposed writeback.

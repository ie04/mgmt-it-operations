# Amazon FBM Phase 1

Status: **Milestones 1–4 verified locally.** Scan assignment, test labels, packing, and the full rehearsal are in progress.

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
- **Verification:** API typecheck, build, and 105 tests passed on disposable PostgreSQL 17; all 117 Ops tests passed. A local Chrome walkthrough used real IAM and both applications to import a TSV, enter ship-by, verify that the browser strips recipient columns, and verify the resulting SKU reservation.

## In progress and future work

Phase 1 uses isolated PostgreSQL fixtures and has no production inventory or live marketplace writes. Amazon authorization and warehouse locations are not prerequisites. Scan-time assignment, test labels and workstation printing, packing confirmation, shipment history, and the full rehearsal still need end-to-end verification. Live use needs an authoritative sales inventory source and an approved cutover.

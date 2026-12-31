# Amazon FBM Phase 1

Status: **Milestone 1 (baseline inspection and planning) only. No phase 1 implementation is complete.**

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

## Planned implementation

Phase 1 uses an isolated synthetic device pool in MGMT API PostgreSQL. It does not require Amazon authorization or warehouse locations, write production inventory, or call live shipping integrations. The implementation sequence is order ingestion and SKU mapping, quantity reservations and picking, scan-time assignment, test labels and printing, then packing confirmation, shipment history, and rehearsal.

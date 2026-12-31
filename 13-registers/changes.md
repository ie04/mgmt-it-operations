# Change history

| Date | Change | Status |
|---|---|---|
| 2026-12-29 | Linode Node 24 native build failure; target Node 22 | Node 22 installation and dependency checks confirmed by operator |
| 2026-12-29 | Production/staging archives transferred | User checklist complete |
| 2026-12-29 | Initial manual drafted | Review pending |
| 2026-12-29 | Staging health endpoint and configurable listener troubleshooting | Source correction reported; final bind output not recorded |
| 2026-12-29 | Caddy reverse proxy, temporary authentication and both DNS hostnames | Operational per operator |
| 2026-12-29 | Temporary Linode connectivity outage: SSH TCP 22 timed out; Lish unavailable despite Running status | Operator reports service restored; underlying cause not independently verified. No firewall or SSH remediation confirmed. Automated deployment setup may resume. |
| 2026-12-29 | GitHub Actions automated deployment configuration | Successful per operator; individual branch runs and timings not independently verified |
| 2026-12-29 | pnpm migration and release retention | Operator reports success; staging source verifies pnpm 12.31.0, native build allowlist, runner cache, production-only install and active + previous cleanup. Main still npm at inspection; live settings and pruning unverified. |
| 2026-12-29 | pnpm promotion to main and staging; shared dependencies and limited release retention | Operator confirms success on both branches; exact current retention count, sharing mechanism and live run results not independently rechecked. |
| 2026-12-29 | MGMT Ops working SQLite snapshot and legacy uploads restored to Linode | Restore and validation confirmed by operator; potentially newer office computer data and image completeness unresolved; final cutover and local cleanup not confirmed. |
| 2026-12-30 | MGMT API automatic staging deployment, direct SCP without artifacts, restricted deploy account and SSH validation | Operator confirms successful CI and active release e496d281a039fa2ab1aed3ac1ac5ba9d4db102ea; migrations successful, readiness HTTP 200. IAM acceptance and production pending. |
| 2026-12-30 | [Native IAM and integration rollout](../05-software-systems/mgmt-ops/production-rollout.md) | In progress. IT Operations verified native login and role enforcement in both environments, production public reset, and staging Sheets delivery. Staging public reset, production data reconciliation and integration activation, and legacy identity retirement are pending. |
| 2026-12-30 | Read-only production reconciliation and Keycloak retirement preparation | Verified Phonecheck bulk results and reported device and PO discrepancies for review. No production records changed. Administrator commands prepared; live backup and retirement pending. |
| 2026-12-31 UTC | [Legacy Ops import comparison and rehearsal](../05-software-systems/mgmt-ops/production-rollout.md#legacy-import-comparison--verified-2026-12-31-utc) | Verified the production backup and rehearsed an additive candidate. Legacy activity is newer, but divergent PO records still need a data-owner decision. No live data or integration settings changed. |
| 2026-12-31 UTC | [Approved additive Ops cutover](../05-software-systems/mgmt-ops/production-rollout.md#approved-additive-cutover--verified-2026-12-31-utc) | Verified backup, production cutover, IAM and attachments. Disputed POs excluded; MasterBook discrepancies reviewed read-only. Both workers remain disabled. |
| 2026-12-31 UTC | [Sheets activation and Phonecheck hold](../05-software-systems/mgmt-ops/production-rollout.md#sheets-activation-and-phonecheck-hold--verified-2026-12-31-utc) | Production Sheets worker running; genuine delivery pending an outbox event. Staging deliveries verified. Disputed POs configured for exclusion; production polling and legacy identity retirement remain pending. |

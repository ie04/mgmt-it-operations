# Deployment — current baseline and target design
| Environment | Branch | Domain | Loopback port |
|---|---|---|---|
| Production | main | ops.mgmtpros.com | 3010 |
| Staging | staging | staging.mgmtpros.com | 3020 |

Caddy terminates TLS and provides access control; systemd runs one process per environment. Separate persistent data, uploads and environment configuration. Staging poller disabled and no live credentials. Same VPS is a shared failure domain.

Each /opt/mgmt-ops/{environment} contains releases/, current symlink, shared/.env, shared/data/, shared/uploads/, shared/backups/. Initial deployment: git archive each branch, SCP to VPS, extract into releases/initial, npm ci --omit=dev, test native SQLite, link shared configuration/uploads and current. Never overwrite active releases or real data directories. Subsequent releases use unique commit IDs.

GitHub Actions design (operator reports successful configuration on 2026-12-29): branch-specific deployment over SSH, health check, atomic release symlink, systemd restart, rollback to prior release on failure. Code rollback does not automatically reverse database changes. Initial restart is not zero downtime.

## Status — 2026-12-29
Operator confirms Node 22 dependency installation, both services, DNS routing and Caddy temporary authentication operational. DNS A records for ops and staging target the Linode public IPv4. Caddy routes to ports 3010 and 3020 respectively. Exact live configuration and final loopback binding output have not been independently inspected.

Pending: centralized MGMT API authentication, backup/restore rehearsal, deployment optimization and production data cutover. Keep temporary authentication until replacement is tested. Shared deploy account is not strong environment isolation.

Automated deployments are reported operational. Exact workflow, branch run results and timings have not been independently verified. Proposed optimization: reuse immutable dependency installations keyed by lockfile and runtime/platform; remove redundant CI install only if validation does not require dependencies. Preserve release rollback and persistent data separation.

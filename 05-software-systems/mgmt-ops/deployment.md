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

Pending: centralized MGMT API authentication, scheduled backup automation, final production data reconciliation and cutover. Keep temporary authentication until replacement is tested. Shared deploy account is not strong environment isolation.

## pnpm migration — 2026-12-29
Operator reports successful completion. GitHub staging source independently inspected: package.json pins pnpm@12.31.0 and Node 22.x; pnpm-workspace.yaml uses allowBuilds for better-sqlite3, packageImportMethod: auto and sideEffectsCache: true. At the earlier inspection main still used npm. Operator subsequently confirmed successful pnpm migration on both main and staging, limited release retention and dependency sharing across releases. Exact current main source and live deployment results have not been independently rechecked. The earlier staging implementation retained active plus previous; confirm that the current retention policy still preserves a rollback target and that dependency sharing does not mutate dependencies required by retained releases.

On staging, .github/workflows/deploy.yml uses pnpm/action-setup@v4, actions/setup-node@v4 with .nvmrc and pnpm-lock.yaml cache, frozen-lockfile install, in-memory SQLite test and JS syntax checks. git archive packages tracked source; SSH transfers archive and deploy script. deploy/deploy.sh installs on Linode with `pnpm install --frozen-lockfile --prod --prefer-offline`, checks server syntax and SQLite, links shared configuration/uploads, atomically switches current, restarts systemd and checks health. Per-environment flock prevents overlapping deployments. Keep Node 22 due to prior native build incompatibility with Node 24.

After successful health check, staging script retains active and immediately previous release and deletes other real directories in releases/ after validating both retained paths. Cleanup failure warns without failing a healthy deployment. Failed deployment rolls back to previous release; failed directories and archives are not immediately removed by current script. Uploaded deploy-<SHA>.sh files also remain. Successful archive is removed. Future successful cleanup removes older failed release directories. No database rollback is performed. Keep persistent data outside releases and verify before cleanup. Historical code can be rebuilt from GitHub, subject to database compatibility.

Target server configuration: same pinned pnpm version as repository, persistent deploy-user store at /home/deploy/.local/share/pnpm/store (verify actual path), same filesystem as releases for hard links. Operator reports completion, but server settings, actual disk savings, pruning schedule and branch run results have not been independently inspected. See operations.md for maintenance.

## Provisional data migration — 2026-12-29
Operator confirms restore and validation completed for the migration to Linode production and staging. The available working SQLite database was identified through lsof in an OpenCode temporary directory; its Node process had the legacy repository as working directory. The current local repository database was empty. The migration used the available working snapshot and existing legacy uploads, with separate persistent copies per environment. Exact record counts, image completeness, backup artifacts and live service output were not independently inspected. Another office computer may hold newer records and images; reconcile before declaring Linode authoritative or allowing live writes. Local cleanup is not yet confirmed. Retain recovery archives and existing destination backups.

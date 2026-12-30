# Operations
- Status: `systemctl status mgmt-ops@production`
- Logs: `journalctl -u mgmt-ops@production -n 100 --no-pager`
- Health: `curl -f http://127.0.0.1:3010/api/health`
- Staging: corresponding staging service and port 3020.
- Caddy validation: `sudo caddy validate --config /etc/caddy/Caddyfile`

Use SQLite online backup API or sqlite3 .backup, verify integrity and copy uploads consistently. Never copy a live WAL database file alone. Test restore to isolated staging without live poller or credentials. Dymo bridge connectivity requires validation before cutover.

## Reverse proxy checks
Operator confirmed Caddy routing and temporary authentication on 2026-12-29. Check `dig +short ops.mgmtpros.com` and `dig +short staging.mgmtpros.com`; unauthenticated HTTPS requests should return 401 under Basic Auth. Use `curl -fsS -u admin https://staging.mgmtpros.com/api/health` if admin is the configured username (password prompted). Validate Caddy before `systemctl reload caddy`. Check `ss -ltnp` for loopback-only application ports and `ufw status verbose` for firewall restrictions.

A staging health 404 was traced to a missing main-branch preparation commit; synchronize branches and redeploy. Hardcoded 0.0.0.0 listeners ignored HOST; both HTTP and HTTPS listeners must use the configured HOST. Final bind verification remains to be recorded. Use Vim for server configuration edits.

## Release and dependency storage maintenance
Target retention is active plus immediately previous release per environment (normally four total). Staging script implements cleanup after successful health check; main was still npm-based at 2026-12-29 inspection. Before manual deletion, verify `readlink -f /opt/mgmt-ops/staging/current` (and production equivalent), service health, rollback target, and that no persistent data is stored in candidate directories. Never delete shared/.env, shared/data, shared/uploads or shared/backups as part of release cleanup.

Measure with `df -h /`, `sudo du -h --max-depth=2 /opt/mgmt-ops | sort -h`, and as deploy `pnpm store path` then `du -sh "$(pnpm store path)"`. Separate du invocations can double-count hard-linked content. Check `ls -lah /opt/mgmt-ops/{production,staging}/releases` and inspect old SHA archives and deploy scripts in each environment base. Current staging script removes successful archives but not failed archives or uploaded scripts; remove only confirmed obsolete files when no deployment is running.

Proposed weekly maintenance: run `pnpm store prune` as deploy, outside both deployment windows or under a shared server-wide lock coordinated with both deployment scripts. Per-environment locks alone do not serialize shared-store pruning. Verify actual cron configuration with `crontab -l` as deploy; schedule and lock not independently verified. If logging to a file, rotate or bound it. After both branches migrate, npm cache may be cleared as deploy using `npm cache clean --force` if no other applications need it. Keep npm available for tooling. Recheck disk usage periodically; pnpm store is not a hard storage quota.

Rollback: retain prior release until new health check passes. If rollback health fails, preserve both releases and investigate systemd logs; do not delete evidence or restore a database blindly. For older releases, rebuild a known commit using its original lockfile/runtime and check schema compatibility. SQLite backups and restore rehearsals remain separate requirements.

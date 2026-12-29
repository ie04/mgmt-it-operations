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

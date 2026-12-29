# Operations (planned commands; verify service installation)
- Status: `systemctl status mgmt-ops@production`
- Logs: `journalctl -u mgmt-ops@production -n 100 --no-pager`
- Health: `curl -f http://127.0.0.1:3010/api/health`
- Staging: corresponding staging service and port 3020.
- Caddy validation: `sudo caddy validate --config /etc/caddy/Caddyfile`

Use SQLite online backup API or sqlite3 .backup, verify integrity and copy uploads consistently. Never copy a live WAL database file alone. Test restore to isolated staging without live poller or credentials. Dymo bridge connectivity requires validation before cutover.

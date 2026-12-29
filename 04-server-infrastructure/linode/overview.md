# VPS-001 — Linode
Status: In progress, 2026-12-29. Asset ID proposed.

Purpose: host MGMT Ops production and staging. Provider Linode; Linux distribution, region, hostname, public IP, CPU, RAM and storage pending verification. Deployment user: deploy. Target runtime Node.js 22. Application root /opt/mgmt-ops.

Archives uploaded and Node 22 checks marked complete by user checklist; dependency installation and SQLite smoke tests remain unverified. Caddy, systemd, DNS, migration and CI/CD are planned, not verified.

Collect actual state using hostnamectl, cat /etc/os-release, lscpu, free -h, df -h, ip -br addr, sudo ufw status verbose, sudo ss -tulpn, /usr/bin/node -v, npm -v, id deploy. Do not capture secrets.

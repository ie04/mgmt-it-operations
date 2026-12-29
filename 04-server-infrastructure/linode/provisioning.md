# Provisioning baseline (draft)
Target Ubuntu 24.04 (verify actual OS), SSH key access, non-root deploy user, NodeSource Node 22, Git, npm, build-essential, Python 3, SQLite, rsync, UFW. Permit SSH and HTTP/HTTPS only as required; verify SSH before firewall changes.

Application-specific setup: [MGMT Ops deployment](../../05-software-systems/mgmt-ops/deployment.md).

Incident: Node 24.24.0 failed compiling better-sqlite3 9.6.0 against V8. Target Node 22; verify npm ci and an in-memory SQLite query. APT --allow-downgrades alone does not select an older version; inspect apt-cache policy nodejs and explicitly select an available 22.x package. Do not upgrade major runtime without testing staging.

# MGMT API

Status: native employee IAM active in staging and production, verified 2026-12-30. See the [rollout record](../mgmt-ops/production-rollout.md) for live acceptance and remaining work.

Repository: [mgmt-api](https://github.com/ie04/mgmt-api). Fastify, TypeScript, Node 22, pnpm, PostgreSQL 17. MGMT API owns employee enrollment, passwords, reset and sessions.

## Staging deployment record — before production cutover

Staging push triggers GitHub-hosted verification (typecheck, PostgreSQL integration tests, build), packaging and direct SCP transfer on the same runner, without GitHub artifact storage. Feature branches and PRs verify only. Main deployment is supported by the staging workflow but production is not provisioned/verified; do not promote until approved. Manual dispatch is subject to GitHub default-branch workflow availability.

Staging root `/opt/mgmt-api/staging`, `current` symlink into `releases/`, service `mgmt-api@staging.service`, loopback port 3031. Deployment account `deploy` shares the existing Ops deployment key; runtime account is separate. Restricted sudoers file `/etc/sudoers.d/mgmt-api-deploy` permits restart and stop of staging API only (in addition to existing Ops permissions). Directory write access demonstrated by successful deployment. Environment secrets: `LINODE_HOST`, `LINODE_USER`, `LINODE_SSH_KEY_B64`, `LINODE_KNOWN_HOSTS`; username must be deploy. Base64 is encoding, not encryption. Never record secret values. Workflow validates private key and username; strict host checking retained. Separate per-application keys recommended later.

Deployment script installs production dependencies, atomically switches current, restarts service (ExecStartPre applies migrations), checks readiness, retains current and previous release on success. Database migrations are not reversed by application rollback. Back up PostgreSQL before schema changes; backup/restore verification remains pending. Failed deployment archives/releases may need inspection and cleanup.

## Initial staging verification and troubleshooting

Operator confirmed successful workflow and active release `e496d281a039fa2ab1aed3ac1ac5ba9d4db102ea` on 2026-12-30 at 13:43 EST; migration exit 0, systemd active/enabled, readiness HTTP 200. GitHub artifact quota failure resolved by direct transfer. SSH key parsing failure resolved by Base64; authentication failures showed attempts as iyad, corrected by setting/enforcing deploy username. No independent live server access.

```bash
readlink -f /opt/mgmt-api/staging/current
sudo systemctl status mgmt-api@staging --no-pager
curl -fsS http://127.0.0.1:3031/health/ready
sudo journalctl -u mgmt-api@staging -n 100 --no-pager
```

At initial staging deployment, IAM acceptance, legacy provider retirement, production provisioning, a backup restore test, and confirmation of the sudoers mode correction were pending. Do not expose operator database credentials or invitation codes in logs/docs.

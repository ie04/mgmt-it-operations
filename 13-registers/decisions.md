# Architecture decisions

Proposed baseline: separate production and staging to reduce release risk; Caddy for TLS/reverse proxy; systemd single process to avoid duplicate poller; Node 22 for current native dependency compatibility; segmented warehouse network for isolation. Record approval, alternatives and consequences as each decision is finalized.

## 2026-12-29 — Central authentication
Operator decision: MGMT API initially handles authentication and authorization only; existing MGMT Ops business logic stays independent. Caddy enforces access at the proxy, with temporary Basic Auth until replacement is tested. Proposed implementation: Fastify, SQLite, Argon2id, server-side sessions, secure host-scoped cookies and Caddy forward_auth; these details are not yet implemented or approved individually. Staging access must be restricted separately. Test CSRF, session revocation, forwarded-header trust and SSE behavior before removing temporary protection.

## 2026-12-29 — Package management and release retention
Operator prioritizes deployment speed and bounded disk consumption over long local release history. Adopt pnpm with pinned version and Node 22, shared content-addressable package store, and retain active plus one previous release per environment. Preserve atomic activation and health-gated cleanup rather than in-place overwrite; older source remains in GitHub. Staging implementation verified in source; main promotion and server maintenance settings remain to verify. Weekly store pruning is a proposed cadence, subject to coordinated locking and actual server configuration. Code rollback does not reverse SQLite schema or data changes.

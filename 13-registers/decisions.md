# Architecture decisions

Proposed baseline: separate production and staging to reduce release risk; Caddy for TLS/reverse proxy; systemd single process to avoid duplicate poller; Node 22 for current native dependency compatibility; segmented warehouse network for isolation. Record approval, alternatives and consequences as each decision is finalized.

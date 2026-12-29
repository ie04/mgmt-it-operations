# Maintenance and recovery (draft)
Proposed routine: review disk, memory, service status, logs, security updates and backup results weekly; schedule patches and reboot with staging validation. Record actual cadence and responsible owner.

Recovery: provision replacement VPS, restore verified OS/service configuration, install pinned runtime, deploy known-good commit, restore SQLite and uploads from verified off-host backup, restore secrets from vault, validate staging and production, then update DNS. Test restoration before declaring recovery readiness. RPO/RTO and backup retention remain undecided.

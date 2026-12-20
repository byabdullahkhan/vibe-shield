# 22. Logging, monitoring, backups & incident readiness

**Plain words:** Prevention fails sometimes. Professional sites notice quickly, know what happened, restore data, and revoke access fast — instead of discovering a breach from users weeks later.

**How an attacker uses it:** Tries passwords, scans admin routes, exports data, or deletes records while nobody is watching. Without logs and tested backups, the owner cannot tell what was taken or recover cleanly.

**Check:** Are security events logged (login success/failure, password/MFA changes, role changes, exports, deletes, webhook failures)? Are logs protected from tampering and free of secrets? Alerts for spikes/errors/downtime? Automated encrypted backups? Has a restore actually been tested? Is there a written key/session revocation path?

**Fix:**
- Keep structured audit logs for sensitive actions: who, what, when, result, and request/reference ID. Never log passwords, tokens, full payment data, or secrets (doc 09).
- Send logs/errors to a separate monitoring service with restricted access and sensible retention. Alert on repeated auth failures, privilege changes, bulk exports/deletes, error spikes, failed jobs/webhooks, and uptime failures.
- Back up databases and critical storage automatically, encrypted, with access separate from production. Define how much data loss is acceptable and how fast you must restore.
- Test restores into a staging environment on a schedule. An untested backup is a hope, not a backup.
- Write a one-page incident runbook: who decides, how to revoke sessions/API keys, rotate secrets, disable compromised accounts, preserve logs, restore service, and notify affected users/providers when required.
- Review admin/member access regularly and remove people/integrations that no longer need it.

**Verify:** Trigger a test alert, confirm a sensitive test action appears in audit logs without secrets, and restore the latest backup into staging with row/file counts and a smoke test. Time the restore and record the result.
**Skip if:** Nothing is stored and the site is purely static — still keep uptime/error visibility and source/deployment rollback.

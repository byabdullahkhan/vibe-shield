# 34. Privacy & data protection basics

**Plain words:** Security is also about not collecting, keeping, or leaking more personal data than you need. Every extra field is breach impact, legal exposure, and user trust on the line. (Practical basics only — not legal advice; rules like GDPR/CCPA may apply depending on your users.)

**How it goes wrong:**
- Signup forms collect phone, address, date of birth "just in case"; analytics and chat widgets receive emails, names, and page contents by default (§30).
- Deleted accounts leave data behind forever in the database, storage, backups, and third-party tools; users can't export or erase their data.
- Personal data sits in logs, error reports, URLs, and support screenshots (§9, §29); a minor leak becomes a major one.
- Cookie/trackers load before consent where consent is required; privacy policy promises things the code doesn't do.

**Check:** Inventory personal data: what fields, where stored (DB, storage, logs, analytics, email tools), who can access them, how long kept. Test account deletion and data export end to end. Review what third parties receive.

**Fix:**
- Collect the minimum needed for the feature; make optional fields actually optional; don't store what you can derive or discard.
- Account deletion that really deletes/anonymizes personal data across database, storage, and processors, with backups expiring on a stated schedule; provide a data export for the user.
- Retention limits: purge old logs, tokens, uploads, and inactive-account data on a schedule.
- Keep personal data out of URLs, logs, and analytics payloads; scrub error reports.
- Cookie consent where required, honoring rejection (trackers off until consent); privacy policy that matches actual behavior, naming processors.
- Access control and audit logs for staff access to user data (§22, §33); breach-notification plan in the incident runbook.

**Verify:** Create a test account with recognizable data, export it, delete it, then confirm the data is gone from the app, storage, and admin views; confirm trackers don't fire before consent where applicable.
**Skip if:** The site collects no personal data at all (no accounts, forms, analytics, or logs with IPs) — state that explicitly; most sites collect something.

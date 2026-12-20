# 31. Email & DNS security (spoofing, subdomain takeover)

**Plain words:** Attackers don't need your server if they can pretend to be your domain. Without email authentication, anyone can send mail that looks like it came from you. With dangling DNS, they can literally take over a subdomain of yours.

**How an attacker uses it:**
- **Email spoofing/phishing:** sends "Your invoice is ready" / "Reset your password" from `support@your-domain` — inboxes accept it because SPF/DKIM/DMARC are missing or permissive; your users hand over credentials or payments.
- **Subdomain takeover:** `blog.your-domain` still points (CNAME) at a deleted Heroku/Netlify/S3/Shopify resource; the attacker claims that resource name and now serves content — and can often get valid TLS certs — under your trusted subdomain, perfect for phishing and cookie theft.
- **DNS weaknesses:** registrar account without MFA, no transfer lock, or stale records for decommissioned services.

**Check:** Look up the domain's SPF, DKIM, and DMARC records; send a test message and inspect authentication results. List every DNS record and confirm each target still exists and belongs to you — especially CNAMEs to cloud services. Confirm registrar MFA and transfer lock. Note: DNS changes are usually a ⚠️ Needs user action item for the agent — name the exact records to add.

**Fix:**
- **SPF:** one TXT record listing only services allowed to send for the domain, ending in `-all` (hard fail) once verified.
- **DKIM:** enable signing at every sending provider (transactional email, support desk, marketing) and publish their selector records.
- **DMARC:** start `p=none` with aggregate reports to a mailbox you read, fix legitimate senders, then move to `p=quarantine` and `p=reject`. Add DMARC to subdomains too (`sp=reject`).
- Remove DNS records for services you no longer use *before* deleting the service; periodically audit CNAMEs against live resources.
- Registrar: MFA/passkey, transfer lock, auto-renew, and alerts on DNS changes. Keep the domain's contact email secure — it is a master key.
- Send auth email from a dedicated subdomain with its own SPF/DKIM/DMARC so marketing problems can't burn password-reset deliverability.

**Verify:** A spoofed test message from an unauthorized server fails SPF/DKIM alignment and is quarantined/rejected per DMARC; legitimate mail still lands. Every CNAME target resolves to a resource you control.
**Skip if:** The project has no custom domain and sends no email — record that; revisit the moment either exists.

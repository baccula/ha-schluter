# Schluter 0.1.0rc3

This update reduces cloud requests during outages. The integration keeps a
valid session through timeouts and server failures. If the service rejects a
cached session, the client renews it once. If a fresh session fails, the next
scheduled attempt handles recovery. A timed-out temperature command is never
replayed automatically.

- A bad reading from one thermostat leaves healthy peers available.
- HTTP 503 maintenance responses can now request a polling delay, just like
  HTTP 429. Delays are capped at 24 hours.
- Invalid login payloads with boolean error codes no longer trigger a false
  password prompt.

In a simulated two-hour outage, 122 scheduled reads needed three logins.
Automated testing covered 30 Core tests and 109 package and diagnostic tests.
Home validation of this candidate is pending.

## Upgrade

Requires Home Assistant 2026.11.1 or later. Back up Home Assistant. Open
Schluter in Marketplace, refresh information and choose **Install another
version** → **v0.1.0rc3**. Restart Home Assistant once. Keep your existing
account and verify the original climate entity and target. No YAML changes
are needed for rc2 users. To roll back, select **v0.1.0rc2** and restart.

This custom repository replaces the built-in Schluter integration. For manual
installation, extract the contents of `schluter.zip` into
`config/custom_components/schluter/` and restart.

# Changelog

## 0.1.0rc3

- Preserve sessions across transient failures and limit login attempts during outages.
- Honor maintenance delays and bound excessive retry intervals.
- Isolate invalid thermostat readings and reject malformed login and account responses.
- Cover cancellation, prolonged outages, scheduled recovery and request counts.
- Make archive metadata reproducible and verify release contents against Marketplace files.

## 0.1.0rc2

- Match Home Assistant's expected reauthentication input type.
- Verify successful completion of setup and reauthentication after errors.
- Verify repeated fresh-session rejection recovers at startup and during polling.
- Record successful home outage recovery, endurance, control and automation checks.
- Retain rc1 authentication, polling and thermostat command behavior.

## 0.1.0rc1

- Add GUI account setup, YAML import and reauthentication.
- Renew sessions automatically and recover from communication failures.
- Preserve existing climate entity identities and target-temperature control.

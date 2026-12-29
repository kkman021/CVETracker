# GHSA-54pg-9963-v8vg — Compromised intercom-client 7.0.4 published to npm

| Field | Value |
|---|---|
| Severity | P0-if-malicious-version-installed |
| CVSS | 9.3 (CVSS 3.1, AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N), GitHub advisory read 2026-12-27 |
| Confirmed exploited | Malicious release confirmed by the GitHub advisory (published 2026-05-01). No CVE. |
| CISA KEV | No |
| Category | frontend-vue |
| First recorded | 2026-12-27T12:19:00+08:00 |
| First published | 2026-05-08 (GitHub advisory published date, Taipei date) |
| Team status | To be confirmed (whether any team Node.js project installed intercom-client 7.0.4 is to be confirmed) |

## Summary

intercom-client 7.0.4 was published on 2026-04-30 with credentials from a compromised developer account, outside Intercom's build pipeline. A preinstall hook ran an obfuscated payload that stole cloud, npm and GitHub tokens; it was live for about two hours. The advisory links it to the Mini Shai-Hulud campaign. Per the scan routine, the same wave hit the PHP package intercom-php 5.0.2 and shares indicators with the PyTorch Lightning compromise (CVE-2026-44484). Missed by earlier runs and added 2026-12-26.

## Affected conditions

intercom-client 7.0.4 only; 7.0.3 and earlier are unaffected.

## Recommended remediation

Downgrade to 7.0.3 and update lockfiles. Treat any machine that installed it as compromised: isolate it, remove the package, rebuild from a clean state and rotate every credential it could read from a different machine.

## Restart / redeploy required

Yes: rebuild affected environments and images.

## References

- https://github.com/advisories/GHSA-54pg-9963-v8vg

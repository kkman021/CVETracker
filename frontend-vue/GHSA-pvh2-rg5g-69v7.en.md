# GHSA-pvh2-rg5g-69v7 — Malicious releases of node-ipc on npm

| Field | Value |
|---|---|
| Severity | P0-if-malicious-version-installed |
| CVSS | None (malware advisory); GitHub advisory read 2026-12-27 (copy from 2026-10-21) |
| Confirmed exploited | Malicious release confirmed by the GitHub advisory (published 2026-05-29). No CVE. |
| CISA KEV | No |
| Category | frontend-vue |
| First recorded | 2026-12-27T12:19:00+08:00 |
| First published | 2026-05-29 (GitHub advisory published date as shown on the advisory page) |
| Team status | To be confirmed (whether any team Node.js project installed the listed node-ipc versions is to be confirmed) |

## Summary

GitHub lists node-ipc 9.1.6 as malicious and says any machine that installed it should be treated as fully compromised. Per the scan routine (OSV, StepSecurity), 9.2.3 and 12.0.1 were also malicious, published 2026-05-14; the code runs when the module loads, without install scripts, and sends SSH keys, cloud credentials, .env files and AI tool settings out over DNS. Per the scan routine, indicators: sh.azurestaticprovider[.]net, 37.16.75[.]69, $TMPDIR/nt-*, environment variable __ntw=1, and a node-ipc.cjs of about 117 KB instead of about 37 KB. Missed by earlier runs and added 2026-12-26.

## Affected conditions

node-ipc 9.1.6 (GitHub); per the scan routine also 9.2.3 and 12.0.1. Clean versions per the scan routine: 9.2.1, 11.1.0, 12.0.0.

## Recommended remediation

Pin to a clean version and update lockfiles. Treat any machine that installed it as compromised: isolate it, remove the package, rebuild from a clean state and rotate every credential it could read from a different machine.

## Restart / redeploy required

Yes: rebuild affected environments and images.

## References

- https://github.com/advisories/GHSA-pvh2-rg5g-69v7
- StepSecurity analysis (link to be added)

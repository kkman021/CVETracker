# GHSA-cxc9-87g6-qrj9 — Malicious release of @wppconnect-team/wppconnect on npm

| Field | Value |
|---|---|
| Severity | high |
| CVSS | None (malware advisory); GitHub advisory read 2026-12-27 |
| Confirmed exploited | Malicious release confirmed by the GitHub advisory (published 2026-11-21). No CVE. |
| CISA KEV | No |
| Category | frontend-vue |
| First recorded | 2026-12-27T20:19:00+08:00 |
| Team status | To be confirmed (whether the team uses wppconnect packages or images is to be confirmed) |

## Summary

GitHub lists @wppconnect-team/wppconnect 2.4.1 as malware and says any machine that installed it should be treated as fully compromised. Per the scan routine (StepSecurity), the wppconnect Docker image's latest and other tags pointed to a malicious image until 2026-11-16 03:54 UTC. Tracked as high, not P0, because wppconnect is a niche WhatsApp library; raise it if the team uses it. Missed by earlier runs and added 2026-12-26.

## Affected conditions

@wppconnect-team/wppconnect 2.4.1 (GitHub); per the scan routine also 2.4.3.

## Recommended remediation

Pin to 2.4.0 (per the scan routine) and treat any machine that installed a bad version as compromised: remove it, rebuild and rotate secrets from another machine.

## Restart / redeploy required

Yes: rebuild and redeploy after upgrading.

## References

- https://github.com/advisories/GHSA-cxc9-87g6-qrj9

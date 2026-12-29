# GHSA-2w6w-qxwv-qv2q — Malicious releases of echarts-for-react and AntV packages on npm (Mini Shai-Hulud)

| Field | Value |
|---|---|
| Severity | P0-if-malicious-version-installed |
| CVSS | None (malware advisory); GitHub advisory read 2026-12-27 (copy from 2026-10-12) |
| Confirmed exploited | Malicious releases confirmed by the GitHub advisory (published 2026-05-19). No CVE. |
| CISA KEV | No |
| Category | frontend-vue |
| First recorded | 2026-12-27T12:19:00+08:00 |
| First published | 2026-05-19 (GitHub advisory published date as shown on the advisory page) |
| Team status | To be confirmed (whether any team front-end project installed the listed versions around 2026-05-19 is to be confirmed) |

## Summary

GitHub lists echarts-for-react 3.1.7 and 3.2.7 as malicious and says any machine that installed them should be treated as fully compromised. Per the scan routine (Microsoft 05-20, Snyk, StepSecurity), maintainer account atool was taken over on 2026-05-19 around 01:39 to 02:18 UTC and about 637 versions of 317 to 323 packages were published, including @antv/g2 5.5.8 and 5.6.8, g6 5.2.1 and 5.3.1, x6 3.2.7 and 3.3.7, s2 2.8.1 and 2.9.1, l7 2.26.10 and 2.27.10, g2plot 2.5.35 and 2.6.35, echarts-for-react 3.0.7, size-sensor 1.0.4, 1.1.4 and 1.2.4, and timeago.js 4.1.2 and 4.2.2; that list may be incomplete. A preinstall script steals GitHub, npm and cloud credentials. Per the scan routine, indicators: t.m-kosche[.]com, ~/.local/share/kitty/cat.py, kitty-monitor.service, gh-token-monitor.sh, a SessionStart entry in .claude/settings.json, .vscode/tasks.json, and a branch named chore/add-codeql-static-analysis. Missed by earlier runs and added 2026-12-26.

## Affected conditions

Installing any listed version (versions published before 2026-05-19 are clean per the scan routine). Check lockfiles and CI caches.

## Recommended remediation

Stop and remove kitty-monitor and gh-token-monitor first, then revoke tokens (per the scan routine). Treat any machine that installed it as compromised: isolate it, remove the package, rebuild from a clean state and rotate every credential it could read from a different machine.

## Restart / redeploy required

Yes: rebuild affected environments and images.

## References

- https://github.com/advisories/GHSA-2w6w-qxwv-qv2q
- Microsoft Security blog 2026-05-20 (link to be added)
- StepSecurity analysis (link to be added)

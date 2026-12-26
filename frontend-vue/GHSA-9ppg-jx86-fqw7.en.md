# GHSA-9ppg-jx86-fqw7 — cline 2.3.0: unauthorized npm publish adds a postinstall that installs openclaw (no CVE)

| Field | Value |
|---|---|
| Severity | high |
| CVSS | None (unauthorized release) |
| Confirmed exploited | Yes: the unauthorized version was published (GitHub advisory GHSA-9ppg-jx86-fqw7, read via the GitLab mirror). Not a CVE, so not in KEV. |
| CISA KEV | No |
| Category | frontend-vue |
| First recorded | 2026-12-26T08:18:00+08:00 |
| Team status | To be confirmed (whether anyone on the team installed the cline npm package 2.3.0 is to be confirmed) |

## Summary

Someone used a compromised npm publish token to publish cline 2.3.0. Its package.json adds a postinstall script that globally installs openclaw, an unrelated open-source package; the CLI binary and other files match cline 2.2.3 (advisory). Kept at high because the added package is not described as malicious. Per the scan routine, the version was available on 2026-02-17 from 11:26 to 19:30 UTC. Missed by earlier runs and added 2026-12-26.

## Affected conditions

npm cline 2.3.0 (fixed in 2.4.0). The VS Code extension is a separate distribution and is not named in the advisory.

## Recommended remediation

Check whether cline 2.3.0 was installed and whether openclaw is installed globally (npm ls -g). Remove openclaw if nobody installed it on purpose, and upgrade cline to 2.4.0 or later.

## Restart / redeploy required

No restart needed beyond reinstalling the CLI.

## References

- https://github.com/advisories/GHSA-9ppg-jx86-fqw7
- https://advisories.gitlab.com/npm/cline/GHSA-9ppg-jx86-fqw7/ (mirror, read 2026-12-26)
- https://github.com/cline/cline/security/advisories/GHSA-9ppg-jx86-fqw7

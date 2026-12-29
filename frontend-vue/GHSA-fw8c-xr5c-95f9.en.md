# GHSA-fw8c-xr5c-95f9 — axios npm compromise: 1.14.1 and 0.30.4 install a remote access trojan (no CVE)

| Field | Value |
|---|---|
| Severity | P0-if-malicious-versions-installed |
| CVSS | None (malicious package) |
| Confirmed exploited | Yes: the malicious versions were published through a compromised maintainer account (GitHub advisory GHSA-fw8c-xr5c-95f9, read via the GitLab mirror; Singapore CSA AD-2026-002). Not a CVE, so not in KEV. |
| CISA KEV | No |
| Category | frontend-vue |
| First recorded | 2026-12-25T20:19:00+08:00 |
| First published | 2026-03-31 (GitHub advisory published date as shown on the advisory page) |
| Team status | To be confirmed (whether any project, CI run or developer machine installed one of the malicious versions while they were published is to be confirmed) |

## Summary

On 2026-03-31 two malicious axios versions, 1.14.1 and 0.30.4, were published through a compromised maintainer account (CWE-506). Both add a hidden dependency, plain-crypto-js 4.2.1, whose postinstall script contacts a command-and-control server and downloads a remote access trojan for macOS, Windows or Linux. The advisory says any system that ran npm install while either version was available should be treated as fully compromised. The versions have been removed from npm. Missed by earlier runs and added 2026-12-25; attribution to a North Korea-linked group is second-hand.

## Affected conditions

axios 1.14.1 and 0.30.4 only; clean versions are 1.14.0 and 0.30.3 (advisory). Per the scan routine (Datadog; not read for this sync): they were available from 00:21 to about 03:40 UTC on 2026-03-31, and plain-crypto-js 4.2.0 was also involved. The payload removes its own traces, so npm ls may not show it; check lockfiles and CI logs.

## Recommended remediation

Search lockfiles, CI logs and npm caches for axios 1.14.1, 0.30.4 or plain-crypto-js from 2026-03-31. If found, treat the machine as compromised: rebuild it from a clean image and rotate every credential it could reach, then pin axios to 1.14.0 or 0.30.3 or a later clean release. Per the scan routine (CSA, Datadog, JFrog, Talos; not read for this sync), indicators include sfrclak[.]com:8000, 142.11.206[.]73, %PROGRAMDATA%\wt.exe, system.bat, the HKCU Run value MicrosoftUpdate, /Library/Caches/com.apple.act.mond and /tmp/ld.py.

## Restart / redeploy required

Yes: rebuild affected environments and CI runners; do not clean in place.

## References

- https://github.com/advisories/GHSA-fw8c-xr5c-95f9
- https://advisories.gitlab.com/npm/axios/GHSA-fw8c-xr5c-95f9/ (mirror, read 2026-12-25)
- https://github.com/axios/axios/issues/10604
- https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-002/
- https://openwall.com/lists/oss-security/2026/03/31/6
- https://blog.talosintelligence.com/axois-npm-supply-chain-incident/

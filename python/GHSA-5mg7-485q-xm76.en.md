# GHSA-5mg7-485q-xm76 — LiteLLM PyPI compromise: 1.82.7 and 1.82.8 harvest credentials (TeamPCP, no CVE)

| Field | Value |
|---|---|
| Severity | P0-if-malicious-versions-installed |
| CVSS | None (malicious package) |
| Confirmed exploited | Yes: the malicious releases were published to PyPI (GitHub advisory GHSA-5mg7-485q-xm76, read via the GitLab mirror). Not a CVE, so not in KEV. |
| CISA KEV | No |
| Category | python |
| First recorded | 2026-12-25T20:19:00+08:00 |
| First published | 2026-03-25 (GitHub advisory published date, Taipei date) |
| Team status | To be confirmed (whether the team installed litellm 1.82.7 or 1.82.8 around 2026-03-24 is to be confirmed) |

## Summary

Two litellm releases, 1.82.7 and 1.82.8, were uploaded to PyPI after an API token was exposed through a compromised trivy dependency (advisory; CWE-506). They contain malware that activates automatically, harvests credentials and files, and sends them to a remote API. Both versions have been removed from PyPI. Per the scan routine (PyPI blog of 2026-04-02; not read for this sync), the malicious versions were downloaded more than 119,000 times. This is separate from the litellm 1.107.0 backdoor and the December advisories in GHSA-6g5v-v6mm-qqfv. Missed by earlier runs and added 2026-12-25.

## Affected conditions

litellm 1.82.7 and 1.82.8 only; 1.82.6 is described as the last known clean release. In 1.82.7 the code sits in litellm/proxy/proxy_server.py; in 1.82.8 a litellm_init.pth file runs it on every Python start, so it runs even without importing litellm (advisory references).

## Recommended remediation

Check pip freeze, lockfiles, images and CI caches for litellm 1.82.7 or 1.82.8. If found, assume every credential in that environment is exposed: rebuild from a clean image rather than only uninstalling, and rotate the credentials. Per the scan routine (Datadog; not read for this sync), indicators include ~/.config/sysmon/sysmon.py, sysmon.service, /tmp/pglog, models.litellm[.]cloud, checkmarx[.]zone, 83.142.209[.]203 and Kubernetes pods named node-setup-*.

## Restart / redeploy required

Yes: rebuild affected environments; uninstalling is not enough.

## References

- https://github.com/advisories/GHSA-5mg7-485q-xm76
- https://advisories.gitlab.com/pypi/litellm/GHSA-5mg7-485q-xm76/ (mirror, read 2026-12-25)
- https://github.com/pypa/advisory-database/tree/main/vulns/litellm/PYSEC-2026-2.yaml
- https://github.com/BerriAI/litellm/issues/24518
- https://openwall.com/lists/oss-security/2026/03/25/5
- PyPI blog incident report of 2026-04-02 (link to be added)

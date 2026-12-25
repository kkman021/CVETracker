# GHSA-6vh8-p8w5-5x5q — AdalFlow PyPI supply-chain compromise: malicious releases steal credentials on import (no CVE)

| Field | Value |
|---|---|
| Severity | high |
| CVSS | None (malicious package) |
| Confirmed exploited | Malicious releases were published (per the scan routine, citing StepSecurity); no victim reports seen |
| CISA KEV | No |
| Category | python |
| First recorded | 2026-12-25T08:55:00+08:00 |
| Team status | To be confirmed (whether any project or developer machine installed adalflow 1.1.5 or later, adalflow-runtime or adalflow-common, is to be confirmed) |

## Summary

Per the scan routine (StepSecurity, GHSA-6vh8-p8w5-5x5q and MAL-2026-22343; none read for this sync, links to be added): malicious adalflow releases were uploaded to PyPI from about 2026-12-24 21:48 UTC. Importing the package downloads and runs a program that steals AI, cloud, SSH, GitHub and browser credentials and sets up persistence. PyPI quarantined the whole project at about 23:57 UTC; this sync found the PyPI JSON API returning 404 for adalflow on 2026-12-25. AdalFlow is a niche package (about 7,700 downloads a month), so it is tracked as high, not P0.

## Affected conditions

Per the scan routine: adalflow 1.1.5 to 1.1.12 are malicious and 1.1.13 is listed by the GHSA as relayed (its content not confirmed); also adalflow-runtime 0.499485.0, and adalflow-common 0.1798155361.0 from the same account (GHSA-5cp2-4275-j6mq, 2026-12-25). Because the whole project is quarantined, the clean 1.1.4 cannot be installed either for now.

## Recommended remediation

Per the scan routine: check for `~/.cache/.adl/`, `zzzz_adlrt.pth` and `_adlrt.py` in site-packages. If any is present, treat the machine as compromised: rebuild the environment from a clean image and rotate every credential it could reach (AI provider keys, cloud, SSH, GitHub, browser sessions). Network indicators: absolutelynotmalwaresite[.]workers[.]dev and actlynotmalwaresite[.]ddns[.]net.

## Restart / redeploy required

Yes: rebuild affected environments and container images; do not clean in place.

## References

- StepSecurity (link to be added)
- GHSA-6vh8-p8w5-5x5q (link to be added)
- https://pypi.org/project/adalflow/ (PyPI JSON API returned 404 on 2026-12-25)

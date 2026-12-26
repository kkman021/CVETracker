# GHSA-hq85-5cpj-mr62 — uv: bundled CA certificates still include the compromised emSign ECC Root CA - G3

| Field | Value |
|---|---|
| Severity | high |
| CVSS | Not listed on the advisory (rated High); per the scan routine, the GitLab advisory gives 7.4 (CVSS 3.1) |
| Confirmed exploited | No CVE. No exploitation reported on the advisory. |
| CISA KEV | No |
| Category | python |
| First recorded | 2026-12-26T20:19:00+08:00 |
| Team status | To be confirmed (whether the team installs Python packages with uv, and which version, is to be confirmed) |

## Summary

Background: in October 2026 intermediate CAs under the eMudhra emSign roots were found to have compromised keys, so certificates chained to them must no longer be trusted. Per the scan routine (THN and the researchers' page), researchers produced test certificates with the keys, and no abuse in the wild has been reported. uv below 0.13.4 ships the emSign ECC Root CA - G3 in its bundled CA list, so an attacker holding the compromised intermediates could impersonate package servers. Published 2026-10-20. Related: CVE-2026-144304 (certifi), CVE-2026-115557 (CPython ssl), CVE-2026-133949 (pip), GHSA-hq85-5cpj-mr62 (uv). Per the scan routine, Node.js fixed it in 22.23.4, 24.22.1 and 26.12.1, Windows blocks it through the automatic certificate trust list update since 10-20, and Azure App Service updated its built-in runtimes but not app virtual environments or custom containers, which need a rebuild. Missed by earlier runs and added 2026-12-26.

## Affected conditions

uv below 0.13.4, when it uses its bundled CA list. Setups that use the system store or a custom CA file should check that store instead.

## Recommended remediation

Upgrade uv to 0.13.4 or later (0.13.6 per the scan routine), including in CI and container images.

## Restart / redeploy required

No restart needed; rebuild CI or images that ship an old uv.

## References

- https://github.com/astral-sh/uv/security/advisories/GHSA-hq85-5cpj-mr62

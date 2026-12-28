# GHSA-hh7j-5m3j-23pf — @ethersphere/bee-js npm package compromised (13.3.0)

| Field | Value |
|---|---|
| Severity | high |
| CVSS | None (malicious package; no CVSS). OSV MAL-2026-18773, alias GHSA-hh7j-5m3j-23pf, published 2026-11-09, read 2026-12-28 |
| Confirmed exploited | Malicious versions confirmed by OSV; reports by StepSecurity, Socket and Snyk (per the scan routine; not read for this sync). No CVE. |
| CISA KEV | No |
| Category | frontend-vue |
| First recorded | 2026-12-28T08:19:00+08:00 |
| Team status | To be confirmed (whether any team project installed @ethersphere/bee-js 13.3.0; it is a niche Ethereum Swarm package, not P0 unless the team uses it) |

## Summary

A malicious @ethersphere/bee-js release runs a postinstall script that fetches remote JavaScript from an unrelated domain and executes it during installation. OSV says any computer that installed or ran it should be treated as fully compromised. The same incident also affected Swarm Desktop 0.56.2 (per the scan routine, from report titles). Missed by earlier runs and added 2026-12-28.

## Affected conditions

npm @ethersphere/bee-js 13.3.0 (around 2026-11-09). OSV names 13.3.0 and lists the 13.x line as its affected range; the clean version was not confirmed in this sync.

## Recommended remediation

Remove the package and pin a version published before the incident; rotate secrets and keys reachable from that machine using a different machine; treat the machine as compromised, since removal may not undo everything (OSV).

## Restart / redeploy required

Yes: rebuild affected environments and redeploy after removing the package.

## References

- https://osv.dev/vulnerability/MAL-2026-18773
- GitHub advisory GHSA-hh7j-5m3j-23pf (link to be added)

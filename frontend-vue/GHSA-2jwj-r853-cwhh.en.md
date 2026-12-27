# GHSA-2jwj-r853-cwhh — Malicious releases of art-template on npm affecting the browser build

| Field | Value |
|---|---|
| Severity | high |
| CVSS | None (supply chain incident). GitHub advisory could not be read in this sync (fetch errors); facts below are per the scan routine, which read it. |
| Confirmed exploited | Per the scan routine, malicious releases confirmed by Socket, SafeDep and OSV; no confirmed victims. No CVE. |
| CISA KEV | No |
| Category | frontend-vue |
| First recorded | 2026-12-27T16:19:00+08:00 |
| Team status | To be confirmed (whether any team site serves art-template's browser build lib/template-web.js from the listed versions is to be confirmed) |

## Summary

Per the scan routine: art-template 4.13.3, 4.13.5 and 4.13.6 (05-19 to 05-20) and 4.13.7 (06-27) are malicious; 4.13.4 came from the same account with no implant found; 4.13.2 is clean. Only sites that load the browser build lib/template-web.js are affected: it loads outside scripts for visitors, at first sending iPhone visitors (iOS 17.2 and older) to an iOS exploit kit and later to gambling sites. Indicators: v3.jiathis[.]com, git.youzzjizz[.]com, utaq.cfww[.]shop, l1ewsu3yjkqeroy[.]xyz. express-art-template, art-template-loader and koa-art-template have also moved to an unknown account. Tracked as high, not P0 (about 34,000 weekly downloads per SafeDep); raise it if the team uses it. Missed by earlier runs and added 2026-12-26.

## Affected conditions

art-template 4.13.3, 4.13.5, 4.13.6, 4.13.7, when the browser build is served to visitors (per the scan routine).

## Recommended remediation

Pin to 4.13.2, check deployed files and CDN caches for the browser build, and watch the related packages (per the scan routine).

## Restart / redeploy required

Yes: rebuild and redeploy after upgrading.

## References

- https://github.com/advisories/GHSA-2jwj-r853-cwhh
- Socket and SafeDep reports (links to be added)

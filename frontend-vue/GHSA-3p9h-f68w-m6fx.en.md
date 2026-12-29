# GHSA-3p9h-f68w-m6fx — keyv / cacheable npm worm (ChainDrop, a Shai-Hulud variant): malicious releases steal credentials and spread (no CVE)

| Field | Value |
|---|---|
| Severity | P0-if-malicious-versions-installed |
| CVSS | None (malicious package) |
| Confirmed exploited | Yes: malicious versions were published and the worm took over other maintainers' accounts to republish packages (Singapore CSA advisory; GitHub advisory as mirrored by Corgea). Not a CVE, so not in KEV. |
| CISA KEV | No |
| Category | frontend-vue |
| First recorded | 2026-12-25T16:19:00+08:00 |
| First published | 2026-08-04 (GitHub advisory published date as shown on the advisory page) |
| Team status | To be confirmed (whether any project, CI run or developer machine installed one of the malicious versions around 2026-08-04 is to be confirmed) |

## Summary

On 2026-08-04 the maintainer account for keyv and cacheable was compromised and malicious releases were published. A preinstall hook downloads a standalone Bun runtime and runs a second-stage payload that harvests cloud, CI, Vault, Kubernetes, npm and GitHub credentials, then uses stolen npm tokens to republish other packages; Singapore's CSA says over 1,300 package versions were affected. GitHub advisory GHSA-3p9h-f68w-m6fx (alias MAL-2026-11524) covers keyv 6.0.0; the other packages have their own advisories. Missed by earlier runs and added 2026-12-25.

## Affected conditions

Malicious versions listed by Singapore CSA: keyv 6.0.0, flat-cache 6.1.24, file-entry-cache 11.1.6, cacheable-request 13.0.20, cacheable 2.5.1, @cacheable/memory 2.2.1, cache-manager 7.2.10, @cacheable/node-cache 3.1.2, @cacheable/utils 2.5.1, @cacheable/net 2.1.1, ecto 5.0.1 (full list at Socket). Per the scan routine (StepSecurity, Wiz, Aikido; not read for this sync): published from about 09:35 UTC and all 11 main versions withdrawn by about 18:10 UTC that day; packages under @qlik, @ornikar, @servicetitan and @picsart were also hit; .claude/settings.json and .vscode/tasks.json planted in repositories run when the folder is opened or Claude Code starts, so --ignore-scripts does not block that path. flat-cache and file-entry-cache are common indirect dependencies (for example of ESLint), so check lockfiles even without a direct dependency.

## Recommended remediation

Search lockfiles, CI logs and npm caches for the versions above from around 2026-08-04; a clean lockfile today does not prove they were never installed. If any was installed with install scripts enabled, treat the environment as compromised: isolate it and preserve evidence first. Per the scan routine: remove the gh-token-monitor persistence before revoking tokens, because revoking a token triggers the attacker's command (it self-destructs after 24 hours). Then rotate every reachable credential (npm, GitHub, cloud, SSH, Kubernetes, Vault), rebuild from a clean image, and check repositories for planted .claude/settings.json or .vscode/tasks.json. Indicators: setup.mjs, Math_Symbol.js, math_init.js, npm-cache[.]com (CSA); user agent Bun/1.3.13 (per the scan routine).

## Restart / redeploy required

Yes: rebuild affected environments and CI runners; do not clean in place.

## References

- https://corgea.com/advisories/malware/GHSA-3p9h-f68w-m6fx (mirror of the GitHub malware advisory for keyv 6.0.0; alias MAL-2026-11524)
- https://osv.dev/vulnerability/MAL-2026-11524
- https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-009/ (Singapore CSA AD-2026-009, 2026-08-06)
- https://www.stepsecurity.io/blog/chaindrop-npm-worm
- https://socket.dev/supply-chain-attacks/keyv-and-cacheable-compromise
- jaredwray/cacheable issue #1692, Wiz, Aikido, Cycode, SANS ISC diary 33218 (per the scan routine; links to be added)

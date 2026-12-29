# GHSA-jhmh-wq24-gp3p — Vercel eve (npm) unauthenticated remote code execution through forged workflow messages (no CVE)

| Field | Value |
|---|---|
| Severity | P0-if-eve-self-hosted |
| CVSS | 9.3 (CVSS 4.0, per Aikido citing the advisory; AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N) |
| Confirmed exploited | No (Aikido reproduced the RCE in its own testing; no exploitation in the wild reported) |
| CISA KEV | No |
| Category | frontend-vue |
| First recorded | 2026-12-24T22:18:00+08:00 |
| First published | 2026-12-18 (GitHub advisory published date as shown on the advisory page) |
| Team status | To be confirmed (whether any team project self-hosts the eve agent framework with `eve start` is to be confirmed) |

## Summary

In self-hosted eve, the AI agent framework from Vercel, an unauthenticated attacker who can reach the workflow endpoint can forge internal workflow messages that start workflows; in Aikido's reproduction this led to code execution in the main process, which also needed an attacker-controlled code file already on the server's disk. No CVE has been assigned. Aikido published on 2026-12-22; the fix shipped on 2026-10-23. Missed by earlier runs and added 2026-12-24.

## Affected conditions

npm eve 0.7.0 through 0.82.0, self-hosted with `eve start` using the built-in local Workflow world, with `/.well-known/workflow/v1/flow` reachable by an attacker (internet or internal network, directly or through a proxy). Not affected: 0.83.0 and later, local `eve dev`, and deployments on Vercel; other Workflow backends are not covered by the advisory.

## Recommended remediation

Upgrade to eve 0.83.0 or later (npm shows 0.83.0 released 2026-10-23 and 1.27.0 as the latest, checked 2026-12-24), rebuild and restart, and keep workflow queue authentication on. Until then, block external access to `/.well-known/workflow/` at the reverse proxy and keep the app port off untrusted networks. Check from outside that an empty POST to the endpoint returns 401 or 403 (400 means still exposed). Review `.workflow-data` for unexpected runs; if anything is suspicious, treat the server as compromised and rotate every credential the eve process can reach.

## Restart / redeploy required

Yes: rebuild and restart the eve server after upgrading.

## References

- https://www.aikido.dev/blog/vercel-eve-rce-vulnerability (Aikido, 2026-12-22)
- https://github.com/vercel/eve/security/advisories/GHSA-jhmh-wq24-gp3p (GitHub advisory; not read for this sync, the page was rate-limited)
- https://www.npmjs.com/package/eve

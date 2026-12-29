# GHSA-qf89-6xm4-66wm — ipx: crafted images through the default /_ipx route can crash the server and may run code

| Field | Value |
|---|---|
| Severity | P0-if-nuxt-image-ipx-on-server |
| CVSS | 8.1 (CVSS 3.1, GitHub advisory, per the scan routine). GitHub advisory could not be read in this sync (fetch errors); facts below are per the scan routine, which read it. |
| Confirmed exploited | No exploitation reported; per the scan routine the advisory only says the reporter reproduced it (no public PoC). No CVE. |
| CISA KEV | No |
| Category | frontend-vue |
| First recorded | 2026-12-27T16:19:00+08:00 |
| First published | 2026-10-30 (GitHub advisory published date as shown on the advisory page) |
| Team status | To be confirmed (whether any team Nuxt app runs on a server with the default IPX image provider, and with which @nuxt/image / ipx / sharp versions, is to be confirmed) |

## Summary

Per the scan routine, the image processing behind ipx's default IPX route can be driven by attacker-supplied images. Per the scan routine, all must hold: the app runs on a server with the default ipx provider; an attacker can get an image into an IPX source (public upload path, an image.domains host, or any domain allowed); and /_ipx needs no login (the default). One request can crash the process and may run code. Not affected: Cloudflare Workers and other edge targets, and Vercel, Netlify or Amplify providers unless image.ipx is set; nuxt generate has no route but still decodes images at build time. Published 2026-10-30 per the scan routine. Per the scan routine, ipx had about 1.18 million downloads in the week of 09-24 to 09-30. Missed by earlier runs and added 2026-12-26.

## Affected conditions

ipx before 2.1.2, 3.0.0 to before 3.1.3, 4.0.0 to before 4.1.0 (per the scan routine).

## Recommended remediation

Upgrade ipx to 2.1.2, 3.1.3 or 4.1.0 or later. Per the scan routine: block /_ipx/** at the reverse proxy or register your own /_ipx handler that returns 404; keep uploads out of public paths; allowedModifiers does not help. A Cloudflare WAF rule from 10-30 is off by default and covers only part. Also check sharp (CVE-2026-114111): ipx 2.1.2 depends on sharp ^0.32.6, so @nuxt/image 1.11.2 does not bring in sharp 0.35.5 (inferred from dependency ranges); add an override or move to 2.2.1. Update lockfiles, rebuild and redeploy.

## Restart / redeploy required

Yes: rebuild and redeploy after upgrading.

## References

- https://github.com/advisories/GHSA-qf89-6xm4-66wm
- Cloudflare WAF changelog 2026-10-30 (link to be added)

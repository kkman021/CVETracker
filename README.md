# CVETracker

English | [繁體中文](README.zh-TW.md)

A repository for tracking and sharing CVEs relevant to our technology stack (.NET, Azure, Vue/frontend, Python, Cloudflare, Windows/IIS). Each CVE lives in a single category folder (no duplicates) with Traditional Chinese (`.zh-TW.md`) and English (`.en.md`) versions. This English README is the primary version; see [README.zh-TW.md](README.zh-TW.md) for Traditional Chinese.

## Structure

- `dotnet/` — .NET Framework、ASP.NET、.NET Core、ASP.NET Core
- `azure/` — Microsoft Azure
- `frontend-vue/` — Vue, Nuxt, Vite, Node.js/npm
- `python/` — Python/PyPI
- `cloudflare/` — Cloudflare (no items yet)
- `windows-iis/` — Windows/IIS
- `templates/` — Chinese and English templates for new CVEs

## Maintenance

1. For a new CVE, use the `templates/` templates and create `CVE-YYYY-NNNNN.zh-TW.md` and `CVE-YYYY-NNNNN.en.md` in its primary category folder, covering severity, CVSS, confirmed exploitation and KEV status, summary, affected conditions, recommended remediation, restart/redeploy requirements, team status, and official references. Never fabricate sources; note when a source link is still to be added.
2. Keep team status as "to be confirmed" until patching or non-applicability is verified.
3. **On every update, recalculate the "P0 list for the last 30 days" below** (first recorded date `first_seen_at` within 30 days and severity starting with `P0`), and update both this English README.md (primary) and README.zh-TW.md, plus the full index.
4. Distinguish confirmed in-the-wild exploitation, CISA KEV listing, vendor claims, laboratory PoCs, and unverified PoCs.

## P0 list for the last 30 days

As of 2026-12-23 (first recorded from 2026-11-23 to 2026-12-23, severity starting with P0; 25 items).

| CVE | Category | CVSS | KEV / Exploitation | Links |
|---|---|---|---|---|
| CVE-2026-142748 | dotnet | 9.8 | KEV / exploited | [ZH](dotnet/CVE-2026-142748.zh-TW.md) / [EN](dotnet/CVE-2026-142748.en.md) |
| CVE-2026-139934 | azure | 9.8 | KEV / exploited | [ZH](azure/CVE-2026-139934.zh-TW.md) / [EN](azure/CVE-2026-139934.en.md) |
| CVE-2026-135352 | dotnet | 9.8 | — / not confirmed exploited | [ZH](dotnet/CVE-2026-135352.zh-TW.md) / [EN](dotnet/CVE-2026-135352.en.md) |
| CVE-2026-131914 | dotnet | 9.3 | KEV / exploited | [ZH](dotnet/CVE-2026-131914.zh-TW.md) / [EN](dotnet/CVE-2026-131914.en.md) |
| CVE-2026-111497 (Node2Shell, Brotli) | frontend-vue | 9.2 | KEV / exploited | [ZH](frontend-vue/CVE-2026-111497.zh-TW.md) / [EN](frontend-vue/CVE-2026-111497.en.md) |
| CVE-2026-140097 | frontend-vue | 9.1 | KEV / exploited | [ZH](frontend-vue/CVE-2026-140097.zh-TW.md) / [EN](frontend-vue/CVE-2026-140097.en.md) |
| CVE-2026-143945 | frontend-vue | 9.8 | — / not confirmed exploited | [ZH](frontend-vue/CVE-2026-143945.zh-TW.md) / [EN](frontend-vue/CVE-2026-143945.en.md) |
| CVE-2026-136558 | azure | 9.9 | — / not confirmed exploited | [ZH](azure/CVE-2026-136558.zh-TW.md) / [EN](azure/CVE-2026-136558.en.md) |
| CVE-2026-132092 | python | 9.8 | — / not confirmed exploited | [ZH](python/CVE-2026-132092.zh-TW.md) / [EN](python/CVE-2026-132092.en.md) |
| CVE-2026-111182 | python | 8.2 | — / not confirmed exploited | [ZH](python/CVE-2026-111182.zh-TW.md) / [EN](python/CVE-2026-111182.en.md) |
| CVE-2026-111186 | python | 8.4 | — / not confirmed exploited | [ZH](python/CVE-2026-111186.zh-TW.md) / [EN](python/CVE-2026-111186.en.md) |
| CVE-2026-111189 | python | — | — / not confirmed exploited | [ZH](python/CVE-2026-111189.zh-TW.md) / [EN](python/CVE-2026-111189.en.md) |
| CVE-2026-120505 | python | — | — / not confirmed exploited | [ZH](python/CVE-2026-120505.zh-TW.md) / [EN](python/CVE-2026-120505.en.md) |
| CVE-2026-120506 | python | — | — / not confirmed exploited | [ZH](python/CVE-2026-120506.zh-TW.md) / [EN](python/CVE-2026-120506.en.md) |
| CVE-2026-105519 | windows-iis | 8.1 | KEV / exploited | [ZH](windows-iis/CVE-2026-105519.zh-TW.md) / [EN](windows-iis/CVE-2026-105519.en.md) |
| CVE-2026-145705 | windows-iis | 7.5 | KEV / exploited | [ZH](windows-iis/CVE-2026-145705.zh-TW.md) / [EN](windows-iis/CVE-2026-145705.en.md) |
| CVE-2026-150443 | frontend-vue | 9.8 | — / not confirmed exploited | [ZH](frontend-vue/CVE-2026-150443.zh-TW.md) / [EN](frontend-vue/CVE-2026-150443.en.md) |
| CVE-2026-150674 | frontend-vue | 9.1 | — / not confirmed exploited | [ZH](frontend-vue/CVE-2026-150674.zh-TW.md) / [EN](frontend-vue/CVE-2026-150674.en.md) |
| CVE-2026-150675 | frontend-vue | 9.1 | — / not confirmed exploited | [ZH](frontend-vue/CVE-2026-150675.zh-TW.md) / [EN](frontend-vue/CVE-2026-150675.en.md) |
| CVE-2026-65320 | python | 9.2 | — / not confirmed exploited (public PoC) | [ZH](python/CVE-2026-65320.zh-TW.md) / [EN](python/CVE-2026-65320.en.md) |
| GHSA-6g5v-v6mm-qqfv (LiteLLM Proxy, 5 advisories, no CVE yet) | python | 9.9 | — / not confirmed exploited | [ZH](python/GHSA-6g5v-v6mm-qqfv.zh-TW.md) / [EN](python/GHSA-6g5v-v6mm-qqfv.en.md) |
| CVE-2026-40217 (LiteLLM Proxy guardrail sandbox escape) | python | 8.8 | KEV / exploited | [ZH](python/CVE-2026-40217.zh-TW.md) / [EN](python/CVE-2026-40217.en.md) |
| GHSA-3qrm-jmpj-x547 (pymilvus 3.0.6 PyPI supply chain compromise, no CVE) | python | — | — / malicious release published; stealer broken, no confirmed theft | [ZH](python/GHSA-3qrm-jmpj-x547.zh-TW.md) / [EN](python/GHSA-3qrm-jmpj-x547.en.md) |
| GHSA-764m-3ppc-5m73 (Microsoft agent-framework 1.26.1/1.26.2 PyPI supply chain compromise, no CVE) | python | — | — / malicious releases published; credential theft reported second-hand | [ZH](python/GHSA-764m-3ppc-5m73.zh-TW.md) / [EN](python/GHSA-764m-3ppc-5m73.en.md) |
| GHSA-h42g-x9f9-rgvr (Nu Html Checker / vnu-jar RCE, no CVE) | frontend-vue | 9.8 | — / exploited (W3C breach) | [ZH](frontend-vue/GHSA-h42g-x9f9-rgvr.zh-TW.md) / [EN](frontend-vue/GHSA-h42g-x9f9-rgvr.en.md) |

## Full index (46 items)

### dotnet

- CVE-2026-70197（high，CVSS 8.1）— [ZH](dotnet/CVE-2026-70197.zh-TW.md) / [EN](dotnet/CVE-2026-70197.en.md)
- CVE-2026-102870（high，CVSS 8.8）— [ZH](dotnet/CVE-2026-102870.zh-TW.md) / [EN](dotnet/CVE-2026-102870.en.md)
- CVE-2026-131914（P0-if-idunno-anticsrf-used，CVSS 9.3）— [ZH](dotnet/CVE-2026-131914.zh-TW.md) / [EN](dotnet/CVE-2026-131914.en.md)
- CVE-2026-133290（high，CVSS 7.5）— [ZH](dotnet/CVE-2026-133290.zh-TW.md) / [EN](dotnet/CVE-2026-133290.en.md)
- CVE-2026-133293（high，CVSS 8.1）— [ZH](dotnet/CVE-2026-133293.zh-TW.md) / [EN](dotnet/CVE-2026-133293.en.md)
- CVE-2026-135352（P0-if-windows-quic-used，CVSS 9.8）— [ZH](dotnet/CVE-2026-135352.zh-TW.md) / [EN](dotnet/CVE-2026-135352.en.md)
- CVE-2026-136567（high，CVSS 7.5）— [ZH](dotnet/CVE-2026-136567.zh-TW.md) / [EN](dotnet/CVE-2026-136567.en.md)
- CVE-2026-139922（high，CVSS 8.1）— [ZH](dotnet/CVE-2026-139922.zh-TW.md) / [EN](dotnet/CVE-2026-139922.en.md)
- CVE-2026-142748（P0，CVSS 9.8）— [ZH](dotnet/CVE-2026-142748.zh-TW.md) / [EN](dotnet/CVE-2026-142748.en.md)

### azure

- CVE-2026-136558（P0-if-aks-azure-policy-hostpath-used，CVSS 9.9）— [ZH](azure/CVE-2026-136558.zh-TW.md) / [EN](azure/CVE-2026-136558.en.md)
- CVE-2026-139934（P0-if-apim-classic-used，CVSS 9.8）— [ZH](azure/CVE-2026-139934.zh-TW.md) / [EN](azure/CVE-2026-139934.en.md)
- CVE-2026-145930（high，CVSS 7.8）— [ZH](azure/CVE-2026-145930.zh-TW.md) / [EN](azure/CVE-2026-145930.en.md)
- CVE-2026-20961（high，CVSS 7.2）— [ZH](azure/CVE-2026-20961.zh-TW.md) / [EN](azure/CVE-2026-20961.en.md)

### frontend-vue

- CVE-2026-111497（P0，CVSS 9.2）— [ZH](frontend-vue/CVE-2026-111497.zh-TW.md) / [EN](frontend-vue/CVE-2026-111497.en.md)
- CVE-2026-140097（P0-if-network-exposed-vite-dev-server，CVSS 9.1）— [ZH](frontend-vue/CVE-2026-140097.zh-TW.md) / [EN](frontend-vue/CVE-2026-140097.en.md)
- CVE-2026-143941（high，CVSS 7.5）— [ZH](frontend-vue/CVE-2026-143941.zh-TW.md) / [EN](frontend-vue/CVE-2026-143941.en.md)
- CVE-2026-143942（high，CVSS 7.5）— [ZH](frontend-vue/CVE-2026-143942.zh-TW.md) / [EN](frontend-vue/CVE-2026-143942.en.md)
- CVE-2026-143943（high，CVSS 7.4）— [ZH](frontend-vue/CVE-2026-143943.zh-TW.md) / [EN](frontend-vue/CVE-2026-143943.en.md)
- CVE-2026-143945（P0，CVSS 9.8）— [ZH](frontend-vue/CVE-2026-143945.zh-TW.md) / [EN](frontend-vue/CVE-2026-143945.en.md)
- CVE-2026-143948（high，CVSS 7.5）— [ZH](frontend-vue/CVE-2026-143948.zh-TW.md) / [EN](frontend-vue/CVE-2026-143948.en.md)
- CVE-2026-144406（medium，CVSS 5.4）— [ZH](frontend-vue/CVE-2026-144406.zh-TW.md) / [EN](frontend-vue/CVE-2026-144406.en.md)
- CVE-2026-144408（high，CVSS 7.2）— [ZH](frontend-vue/CVE-2026-144408.zh-TW.md) / [EN](frontend-vue/CVE-2026-144408.en.md)
- CVE-2026-144409（high，CVSS 7.3）— [ZH](frontend-vue/CVE-2026-144409.zh-TW.md) / [EN](frontend-vue/CVE-2026-144409.en.md)
- CVE-2026-147610（medium-auth-bypass-risk，CVSS 6.5）— [ZH](frontend-vue/CVE-2026-147610.zh-TW.md) / [EN](frontend-vue/CVE-2026-147610.en.md)
- CVE-2026-150443（P0-if-tedious-or-mssql-used-with-user-controlled-column-names，CVSS 9.8）— [ZH](frontend-vue/CVE-2026-150443.zh-TW.md) / [EN](frontend-vue/CVE-2026-150443.en.md)
- CVE-2026-150674（P0-if-better-auth-emailotp-used，CVSS 9.1）— [ZH](frontend-vue/CVE-2026-150674.zh-TW.md) / [EN](frontend-vue/CVE-2026-150674.en.md)
- CVE-2026-150675（P0-if-better-auth-electron-used，CVSS 9.1）— [ZH](frontend-vue/CVE-2026-150675.zh-TW.md) / [EN](frontend-vue/CVE-2026-150675.en.md)
- GHSA-h42g-x9f9-rgvr (Nu Html Checker / vnu-jar RCE, no CVE; P0-if-nu-html-checker-run-as-service, CVSS 9.8) — [ZH](frontend-vue/GHSA-h42g-x9f9-rgvr.zh-TW.md) / [EN](frontend-vue/GHSA-h42g-x9f9-rgvr.en.md)

### python

- GHSA-3qrm-jmpj-x547 (pymilvus 3.0.6 PyPI supply chain compromise, no CVE; P0-if-pymilvus-3.0.6-installed, no CVSS) — [ZH](python/GHSA-3qrm-jmpj-x547.zh-TW.md) / [EN](python/GHSA-3qrm-jmpj-x547.en.md)
- GHSA-764m-3ppc-5m73 (Microsoft agent-framework 1.26.1/1.26.2 PyPI supply chain compromise, no CVE; P0-if-agent-framework-1.26.1-or-1.26.2-installed, no CVSS) — [ZH](python/GHSA-764m-3ppc-5m73.zh-TW.md) / [EN](python/GHSA-764m-3ppc-5m73.en.md)
- GHSA-6g5v-v6mm-qqfv（LiteLLM Proxy, 5 advisories, no CVE yet; P0-if-litellm-proxy-used，CVSS 9.9）— [ZH](python/GHSA-6g5v-v6mm-qqfv.zh-TW.md) / [EN](python/GHSA-6g5v-v6mm-qqfv.en.md)
- CVE-2026-40217（P0-if-litellm-proxy-used，CVSS 8.8）— [ZH](python/CVE-2026-40217.zh-TW.md) / [EN](python/CVE-2026-40217.en.md)
- CVE-2026-65320（P0-if-fastcore-used-to-extract-untrusted-tar，CVSS 9.2）— [ZH](python/CVE-2026-65320.zh-TW.md) / [EN](python/CVE-2026-65320.en.md)
- CVE-2026-111182（P0-if-orjson-used-with-untrusted-data，CVSS 8.2）— [ZH](python/CVE-2026-111182.zh-TW.md) / [EN](python/CVE-2026-111182.en.md)
- CVE-2026-111186（P0-if-orjson-used-with-untrusted-data，CVSS 8.4）— [ZH](python/CVE-2026-111186.zh-TW.md) / [EN](python/CVE-2026-111186.en.md)
- CVE-2026-111189（P0-if-orjson-used-with-untrusted-data，CVSS not published）— [ZH](python/CVE-2026-111189.zh-TW.md) / [EN](python/CVE-2026-111189.en.md)
- CVE-2026-120505（P0-if-orjson-used-with-untrusted-data，CVSS not published）— [ZH](python/CVE-2026-120505.zh-TW.md) / [EN](python/CVE-2026-120505.en.md)
- CVE-2026-120506（P0-if-orjson-used-with-untrusted-data，CVSS not published）— [ZH](python/CVE-2026-120506.zh-TW.md) / [EN](python/CVE-2026-120506.en.md)
- CVE-2026-124827（high，CVSS 8.7）— [ZH](python/CVE-2026-124827.zh-TW.md) / [EN](python/CVE-2026-124827.en.md)
- CVE-2026-132092（P0-if-django-used，CVSS 9.8）— [ZH](python/CVE-2026-132092.zh-TW.md) / [EN](python/CVE-2026-132092.en.md)
- CVE-2026-133949（high，CVSS 9.3）— [ZH](python/CVE-2026-133949.zh-TW.md) / [EN](python/CVE-2026-133949.en.md)
- CVE-2026-155725（high，CVSS 7.5）— [ZH](python/CVE-2026-155725.zh-TW.md) / [EN](python/CVE-2026-155725.en.md)
- CVE-2026-155940（medium-auth-bypass-risk，CVSS 4.8）— [ZH](python/CVE-2026-155940.zh-TW.md) / [EN](python/CVE-2026-155940.en.md)
- CVE-2026-156183（high，CVSS 7.5）— [ZH](python/CVE-2026-156183.zh-TW.md) / [EN](python/CVE-2026-156183.en.md)

### cloudflare

No items yet; see [cloudflare/README.md](cloudflare/README.md).

### windows-iis

- CVE-2026-105519（P0，CVSS 8.1）— [ZH](windows-iis/CVE-2026-105519.zh-TW.md) / [EN](windows-iis/CVE-2026-105519.en.md)
- CVE-2026-145705（P0，CVSS 7.5）— [ZH](windows-iis/CVE-2026-145705.zh-TW.md) / [EN](windows-iis/CVE-2026-145705.en.md)

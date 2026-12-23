# CVETracker

[English](README.md) | 繁體中文

依團隊技術棧（.NET、Azure、Vue／前端、Python、Cloudflare、Windows／IIS）追蹤 CVE 的維護與分享 repo。每個 CVE 依主要面向放在一個資料夾，不重複複製，並提供繁體中文（`.zh-TW.md`）與英文（`.en.md`）兩版本。

## 結構

- `dotnet/` — .NET Framework、ASP.NET、.NET Core、ASP.NET Core
- `azure/` — Microsoft Azure
- `frontend-vue/` — Vue、Nuxt、Vite、Node.js／npm
- `python/` — Python／PyPI
- `cloudflare/` — Cloudflare（目前無項目）
- `windows-iis/` — Windows／IIS
- `templates/` — 新增 CVE 的中英文範本

## 維護方式

1. 新增 CVE 時用 `templates/` 範本，在主要面向資料夾建立 `CVE-YYYY-NNNNN.zh-TW.md` 與 `CVE-YYYY-NNNNN.en.md`，內容含等級、CVSS、是否已證實遭利用與 KEV、摘要、受影響條件、建議處置、是否需重啟／重新部署、團隊狀態與官方參考來源；不得捏造來源，無來源連結時註明待補。
2. 團隊狀態未確認前一律寫「待確認」，確認修補或不受影響後再更新。
3. **每次更新時，依當日日期重算下方「最近 30 天 P0 清單」，並同步更新英文版 README.md 與本繁中版 README.zh-TW.md（英文為主要版本）**（以首次記錄日期 `first_seen_at` 在 30 天內、且 severity 以 `P0` 開頭為準），並同步更新全部索引。
4. 區分已證實野外利用、CISA KEV、廠商宣稱、實驗室 PoC 與未驗證 PoC，不要混為一談。

## 最近 30 天 P0 清單

基準日：2026-12-23（涵蓋 2026-11-23 至 2026-12-23 首次記錄、severity 以 P0 開頭者，共 25 項）。

| CVE | 面向 | CVSS | KEV／利用 | 連結 |
|---|---|---|---|---|
| CVE-2026-142748 | dotnet | 9.8 | KEV / 已利用 | [繁中](dotnet/CVE-2026-142748.zh-TW.md) / [EN](dotnet/CVE-2026-142748.en.md) |
| CVE-2026-139934 | azure | 9.8 | KEV / 已利用 | [繁中](azure/CVE-2026-139934.zh-TW.md) / [EN](azure/CVE-2026-139934.en.md) |
| CVE-2026-135352 | dotnet | 9.8 | — / 未證實利用 | [繁中](dotnet/CVE-2026-135352.zh-TW.md) / [EN](dotnet/CVE-2026-135352.en.md) |
| CVE-2026-131914 | dotnet | 9.3 | KEV / 已利用 | [繁中](dotnet/CVE-2026-131914.zh-TW.md) / [EN](dotnet/CVE-2026-131914.en.md) |
| CVE-2026-111497（Node2Shell，Brotli） | frontend-vue | 9.2 | KEV / 已利用 | [繁中](frontend-vue/CVE-2026-111497.zh-TW.md) / [EN](frontend-vue/CVE-2026-111497.en.md) |
| CVE-2026-140097 | frontend-vue | 9.1 | KEV / 已利用 | [繁中](frontend-vue/CVE-2026-140097.zh-TW.md) / [EN](frontend-vue/CVE-2026-140097.en.md) |
| CVE-2026-143945 | frontend-vue | 9.8 | — / 未證實利用 | [繁中](frontend-vue/CVE-2026-143945.zh-TW.md) / [EN](frontend-vue/CVE-2026-143945.en.md) |
| CVE-2026-136558 | azure | 9.9 | — / 未證實利用 | [繁中](azure/CVE-2026-136558.zh-TW.md) / [EN](azure/CVE-2026-136558.en.md) |
| CVE-2026-132092 | python | 9.8 | — / 未證實利用 | [繁中](python/CVE-2026-132092.zh-TW.md) / [EN](python/CVE-2026-132092.en.md) |
| CVE-2026-111182 | python | 8.2 | — / 未證實利用 | [繁中](python/CVE-2026-111182.zh-TW.md) / [EN](python/CVE-2026-111182.en.md) |
| CVE-2026-111186 | python | 8.4 | — / 未證實利用 | [繁中](python/CVE-2026-111186.zh-TW.md) / [EN](python/CVE-2026-111186.en.md) |
| CVE-2026-111189 | python | — | — / 未證實利用 | [繁中](python/CVE-2026-111189.zh-TW.md) / [EN](python/CVE-2026-111189.en.md) |
| CVE-2026-120505 | python | — | — / 未證實利用 | [繁中](python/CVE-2026-120505.zh-TW.md) / [EN](python/CVE-2026-120505.en.md) |
| CVE-2026-120506 | python | — | — / 未證實利用 | [繁中](python/CVE-2026-120506.zh-TW.md) / [EN](python/CVE-2026-120506.en.md) |
| CVE-2026-105519 | windows-iis | 8.1 | KEV / 已利用 | [繁中](windows-iis/CVE-2026-105519.zh-TW.md) / [EN](windows-iis/CVE-2026-105519.en.md) |
| CVE-2026-145705 | windows-iis | 7.5 | KEV / 已利用 | [繁中](windows-iis/CVE-2026-145705.zh-TW.md) / [EN](windows-iis/CVE-2026-145705.en.md) |
| CVE-2026-150443 | frontend-vue | 9.8 | — / 未證實利用 | [繁中](frontend-vue/CVE-2026-150443.zh-TW.md) / [EN](frontend-vue/CVE-2026-150443.en.md) |
| CVE-2026-150674 | frontend-vue | 9.1 | — / 未證實利用 | [繁中](frontend-vue/CVE-2026-150674.zh-TW.md) / [EN](frontend-vue/CVE-2026-150674.en.md) |
| CVE-2026-150675 | frontend-vue | 9.1 | — / 未證實利用 | [繁中](frontend-vue/CVE-2026-150675.zh-TW.md) / [EN](frontend-vue/CVE-2026-150675.en.md) |
| CVE-2026-65320 | python | 9.2 | — / 未證實利用（有公開 PoC） | [繁中](python/CVE-2026-65320.zh-TW.md) / [EN](python/CVE-2026-65320.en.md) |
| GHSA-6g5v-v6mm-qqfv（LiteLLM Proxy 五筆公告，尚無 CVE） | python | 9.9 | — / 未證實利用 | [繁中](python/GHSA-6g5v-v6mm-qqfv.zh-TW.md) / [EN](python/GHSA-6g5v-v6mm-qqfv.en.md) |
| CVE-2026-40217（LiteLLM Proxy guardrail 沙箱逃逸） | python | 8.8 | KEV / 已利用 | [繁中](python/CVE-2026-40217.zh-TW.md) / [EN](python/CVE-2026-40217.en.md) |
| GHSA-3qrm-jmpj-x547（pymilvus 3.0.6 PyPI 供應鏈攻擊，尚無 CVE） | python | — | — / 惡意版本確實上架；竊取程式有錯誤，未確認外洩 | [繁中](python/GHSA-3qrm-jmpj-x547.zh-TW.md) / [EN](python/GHSA-3qrm-jmpj-x547.en.md) |
| GHSA-764m-3ppc-5m73（Microsoft agent-framework 1.26.1／1.26.2 PyPI 供應鏈攻擊，無 CVE） | python | — | — / 惡意版本確實上架；憑證外洩僅二手報導 | [繁中](python/GHSA-764m-3ppc-5m73.zh-TW.md) / [EN](python/GHSA-764m-3ppc-5m73.en.md) |
| GHSA-h42g-x9f9-rgvr（Nu Html Checker／vnu-jar 遠端執行，無 CVE） | frontend-vue | 9.8 | — / 已利用（W3C 遭入侵） | [繁中](frontend-vue/GHSA-h42g-x9f9-rgvr.zh-TW.md) / [EN](frontend-vue/GHSA-h42g-x9f9-rgvr.en.md) |

## 全部索引（共 46 項）

### dotnet

- CVE-2026-70197（high，CVSS 8.1）— [繁中](dotnet/CVE-2026-70197.zh-TW.md) / [EN](dotnet/CVE-2026-70197.en.md)
- CVE-2026-102870（high，CVSS 8.8）— [繁中](dotnet/CVE-2026-102870.zh-TW.md) / [EN](dotnet/CVE-2026-102870.en.md)
- CVE-2026-131914（P0-if-idunno-anticsrf-used，CVSS 9.3）— [繁中](dotnet/CVE-2026-131914.zh-TW.md) / [EN](dotnet/CVE-2026-131914.en.md)
- CVE-2026-133290（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-133290.zh-TW.md) / [EN](dotnet/CVE-2026-133290.en.md)
- CVE-2026-133293（high，CVSS 8.1）— [繁中](dotnet/CVE-2026-133293.zh-TW.md) / [EN](dotnet/CVE-2026-133293.en.md)
- CVE-2026-135352（P0-if-windows-quic-used，CVSS 9.8）— [繁中](dotnet/CVE-2026-135352.zh-TW.md) / [EN](dotnet/CVE-2026-135352.en.md)
- CVE-2026-136567（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-136567.zh-TW.md) / [EN](dotnet/CVE-2026-136567.en.md)
- CVE-2026-139922（high，CVSS 8.1）— [繁中](dotnet/CVE-2026-139922.zh-TW.md) / [EN](dotnet/CVE-2026-139922.en.md)
- CVE-2026-142748（P0，CVSS 9.8）— [繁中](dotnet/CVE-2026-142748.zh-TW.md) / [EN](dotnet/CVE-2026-142748.en.md)

### azure

- CVE-2026-136558（P0-if-aks-azure-policy-hostpath-used，CVSS 9.9）— [繁中](azure/CVE-2026-136558.zh-TW.md) / [EN](azure/CVE-2026-136558.en.md)
- CVE-2026-139934（P0-if-apim-classic-used，CVSS 9.8）— [繁中](azure/CVE-2026-139934.zh-TW.md) / [EN](azure/CVE-2026-139934.en.md)
- CVE-2026-145930（high，CVSS 7.8）— [繁中](azure/CVE-2026-145930.zh-TW.md) / [EN](azure/CVE-2026-145930.en.md)
- CVE-2026-20961（high，CVSS 7.2）— [繁中](azure/CVE-2026-20961.zh-TW.md) / [EN](azure/CVE-2026-20961.en.md)

### frontend-vue

- CVE-2026-111497（P0，CVSS 9.2）— [繁中](frontend-vue/CVE-2026-111497.zh-TW.md) / [EN](frontend-vue/CVE-2026-111497.en.md)
- CVE-2026-140097（P0-if-network-exposed-vite-dev-server，CVSS 9.1）— [繁中](frontend-vue/CVE-2026-140097.zh-TW.md) / [EN](frontend-vue/CVE-2026-140097.en.md)
- CVE-2026-143941（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-143941.zh-TW.md) / [EN](frontend-vue/CVE-2026-143941.en.md)
- CVE-2026-143942（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-143942.zh-TW.md) / [EN](frontend-vue/CVE-2026-143942.en.md)
- CVE-2026-143943（high，CVSS 7.4）— [繁中](frontend-vue/CVE-2026-143943.zh-TW.md) / [EN](frontend-vue/CVE-2026-143943.en.md)
- CVE-2026-143945（P0，CVSS 9.8）— [繁中](frontend-vue/CVE-2026-143945.zh-TW.md) / [EN](frontend-vue/CVE-2026-143945.en.md)
- CVE-2026-143948（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-143948.zh-TW.md) / [EN](frontend-vue/CVE-2026-143948.en.md)
- CVE-2026-144406（medium，CVSS 5.4）— [繁中](frontend-vue/CVE-2026-144406.zh-TW.md) / [EN](frontend-vue/CVE-2026-144406.en.md)
- CVE-2026-144408（high，CVSS 7.2）— [繁中](frontend-vue/CVE-2026-144408.zh-TW.md) / [EN](frontend-vue/CVE-2026-144408.en.md)
- CVE-2026-144409（high，CVSS 7.3）— [繁中](frontend-vue/CVE-2026-144409.zh-TW.md) / [EN](frontend-vue/CVE-2026-144409.en.md)
- CVE-2026-147610（medium-auth-bypass-risk，CVSS 6.5）— [繁中](frontend-vue/CVE-2026-147610.zh-TW.md) / [EN](frontend-vue/CVE-2026-147610.en.md)
- CVE-2026-150443（P0-if-tedious-or-mssql-used-with-user-controlled-column-names，CVSS 9.8）— [繁中](frontend-vue/CVE-2026-150443.zh-TW.md) / [EN](frontend-vue/CVE-2026-150443.en.md)
- CVE-2026-150674（P0-if-better-auth-emailotp-used，CVSS 9.1）— [繁中](frontend-vue/CVE-2026-150674.zh-TW.md) / [EN](frontend-vue/CVE-2026-150674.en.md)
- CVE-2026-150675（P0-if-better-auth-electron-used，CVSS 9.1）— [繁中](frontend-vue/CVE-2026-150675.zh-TW.md) / [EN](frontend-vue/CVE-2026-150675.en.md)
- GHSA-h42g-x9f9-rgvr（Nu Html Checker／vnu-jar 遠端執行，無 CVE；P0-if-nu-html-checker-run-as-service，CVSS 9.8） — [繁中](frontend-vue/GHSA-h42g-x9f9-rgvr.zh-TW.md) / [EN](frontend-vue/GHSA-h42g-x9f9-rgvr.en.md)

### python

- GHSA-3qrm-jmpj-x547（pymilvus 3.0.6 PyPI 供應鏈攻擊，尚無 CVE；P0-if-pymilvus-3.0.6-installed，無 CVSS）— [繁中](python/GHSA-3qrm-jmpj-x547.zh-TW.md) / [EN](python/GHSA-3qrm-jmpj-x547.en.md)
- GHSA-764m-3ppc-5m73（Microsoft agent-framework 1.26.1／1.26.2 PyPI 供應鏈攻擊，無 CVE；P0-if-agent-framework-1.26.1-or-1.26.2-installed，無 CVSS） — [繁中](python/GHSA-764m-3ppc-5m73.zh-TW.md) / [EN](python/GHSA-764m-3ppc-5m73.en.md)
- GHSA-6g5v-v6mm-qqfv（LiteLLM Proxy 五筆公告，尚無 CVE；P0-if-litellm-proxy-used，CVSS 9.9）— [繁中](python/GHSA-6g5v-v6mm-qqfv.zh-TW.md) / [EN](python/GHSA-6g5v-v6mm-qqfv.en.md)
- CVE-2026-40217（P0-if-litellm-proxy-used，CVSS 8.8）— [繁中](python/CVE-2026-40217.zh-TW.md) / [EN](python/CVE-2026-40217.en.md)
- CVE-2026-65320（P0-if-fastcore-used-to-extract-untrusted-tar，CVSS 9.2）— [繁中](python/CVE-2026-65320.zh-TW.md) / [EN](python/CVE-2026-65320.en.md)
- CVE-2026-111182（P0-if-orjson-used-with-untrusted-data，CVSS 8.2）— [繁中](python/CVE-2026-111182.zh-TW.md) / [EN](python/CVE-2026-111182.en.md)
- CVE-2026-111186（P0-if-orjson-used-with-untrusted-data，CVSS 8.4）— [繁中](python/CVE-2026-111186.zh-TW.md) / [EN](python/CVE-2026-111186.en.md)
- CVE-2026-111189（P0-if-orjson-used-with-untrusted-data，CVSS 未公布）— [繁中](python/CVE-2026-111189.zh-TW.md) / [EN](python/CVE-2026-111189.en.md)
- CVE-2026-120505（P0-if-orjson-used-with-untrusted-data，CVSS 未公布）— [繁中](python/CVE-2026-120505.zh-TW.md) / [EN](python/CVE-2026-120505.en.md)
- CVE-2026-120506（P0-if-orjson-used-with-untrusted-data，CVSS 未公布）— [繁中](python/CVE-2026-120506.zh-TW.md) / [EN](python/CVE-2026-120506.en.md)
- CVE-2026-124827（high，CVSS 8.7）— [繁中](python/CVE-2026-124827.zh-TW.md) / [EN](python/CVE-2026-124827.en.md)
- CVE-2026-132092（P0-if-django-used，CVSS 9.8）— [繁中](python/CVE-2026-132092.zh-TW.md) / [EN](python/CVE-2026-132092.en.md)
- CVE-2026-133949（high，CVSS 9.3）— [繁中](python/CVE-2026-133949.zh-TW.md) / [EN](python/CVE-2026-133949.en.md)
- CVE-2026-155725（high，CVSS 7.5）— [繁中](python/CVE-2026-155725.zh-TW.md) / [EN](python/CVE-2026-155725.en.md)
- CVE-2026-155940（medium-auth-bypass-risk，CVSS 4.8）— [繁中](python/CVE-2026-155940.zh-TW.md) / [EN](python/CVE-2026-155940.en.md)
- CVE-2026-156183（high，CVSS 7.5）— [繁中](python/CVE-2026-156183.zh-TW.md) / [EN](python/CVE-2026-156183.en.md)

### cloudflare

目前無項目，見 [cloudflare/README.md](cloudflare/README.md)。

### windows-iis

- CVE-2026-105519（P0，CVSS 8.1）— [繁中](windows-iis/CVE-2026-105519.zh-TW.md) / [EN](windows-iis/CVE-2026-105519.en.md)
- CVE-2026-145705（P0，CVSS 7.5）— [繁中](windows-iis/CVE-2026-145705.zh-TW.md) / [EN](windows-iis/CVE-2026-145705.en.md)

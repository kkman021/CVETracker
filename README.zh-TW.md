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
3. **每次更新時，依當日日期重算下方「最近 30 天 P0 清單」，並同步更新英文版 README.md 與本繁中版 README.zh-TW.md（英文為主要版本）**（以首次記錄日期 `first_seen_at` 在 30 天內、且 severity 以 `P0` 開頭為準），並同步更新全部索引。P0 表格含「首次發布」欄，取自各檔的「首次發布」欄位：有 CVE 者為 CVE 記錄的 `datePublished` 換算台北日期（UTC+8）；沒有 CVE 者為原始公告的發布日期。查不到官方日期時寫「待確認」，不可推測。建立新檔時就要填，GHSA 之後分配 CVE 時改檔名並更新日期。
4. 區分已證實野外利用、CISA KEV、廠商宣稱、實驗室 PoC 與未驗證 PoC，不要混為一談。

## 最近 30 天 P0 清單

基準日：2027-01-02（涵蓋 2026-12-03 至 2027-01-02 首次記錄、severity 以 P0 開頭者，共 203 項）。「首次發布」是 CVE 首次公開的日期（CVE 記錄，台北日期），沒有 CVE 者為原始公告日期，不是寫進本 repo 的日期。

| CVE | 面向 | CVSS | 首次發布 | KEV／利用 | 連結 |
|---|---|---|---|---|---|
| CVE-2026-142748 | dotnet | 9.8 | 2026-12-09 | KEV / 已利用 | [繁中](dotnet/CVE-2026-142748.zh-TW.md) / [EN](dotnet/CVE-2026-142748.en.md) |
| CVE-2026-139934 | azure | 9.8 | 2026-12-04 | KEV / 已利用 | [繁中](azure/CVE-2026-139934.zh-TW.md) / [EN](azure/CVE-2026-139934.en.md) |
| CVE-2026-135352 | dotnet | 9.8 | 2026-12-09 | — / 未證實利用 | [繁中](dotnet/CVE-2026-135352.zh-TW.md) / [EN](dotnet/CVE-2026-135352.en.md) |
| CVE-2026-131914 | dotnet | 9.3 | 2026-11-19 | KEV / 已利用 | [繁中](dotnet/CVE-2026-131914.zh-TW.md) / [EN](dotnet/CVE-2026-131914.en.md) |
| CVE-2026-111497（Node2Shell，Brotli） | frontend-vue | 9.2 | 2026-10-22 | KEV / 已利用 | [繁中](frontend-vue/CVE-2026-111497.zh-TW.md) / [EN](frontend-vue/CVE-2026-111497.en.md) |
| CVE-2026-140097 | frontend-vue | 9.1 | 2026-12-01 | KEV / 已利用 | [繁中](frontend-vue/CVE-2026-140097.zh-TW.md) / [EN](frontend-vue/CVE-2026-140097.en.md) |
| CVE-2026-143945 | frontend-vue | 9.8 | 2026-12-18 | — / 未證實利用 | [繁中](frontend-vue/CVE-2026-143945.zh-TW.md) / [EN](frontend-vue/CVE-2026-143945.en.md) |
| CVE-2026-136558 | azure | 9.9 | 2026-12-09 | — / 未證實利用 | [繁中](azure/CVE-2026-136558.zh-TW.md) / [EN](azure/CVE-2026-136558.en.md) |
| CVE-2026-132092 | python | 9.8 | 2026-12-02 | — / 未證實利用 | [繁中](python/CVE-2026-132092.zh-TW.md) / [EN](python/CVE-2026-132092.en.md) |
| CVE-2026-111182 | python | 8.2 | 2026-12-10 | — / 未證實利用 | [繁中](python/CVE-2026-111182.zh-TW.md) / [EN](python/CVE-2026-111182.en.md) |
| CVE-2026-111186 | python | 8.4 | 2026-12-10 | — / 未證實利用 | [繁中](python/CVE-2026-111186.zh-TW.md) / [EN](python/CVE-2026-111186.en.md) |
| CVE-2026-111189 | python | — | 2026-12-10 | — / 未證實利用 | [繁中](python/CVE-2026-111189.zh-TW.md) / [EN](python/CVE-2026-111189.en.md) |
| CVE-2026-120505 | python | — | 2026-12-08 | — / 未證實利用 | [繁中](python/CVE-2026-120505.zh-TW.md) / [EN](python/CVE-2026-120505.en.md) |
| CVE-2026-120506 | python | — | 2026-12-09 | — / 未證實利用 | [繁中](python/CVE-2026-120506.zh-TW.md) / [EN](python/CVE-2026-120506.en.md) |
| CVE-2026-105519 | windows-iis | 8.1 | 2026-12-11 | KEV / 已利用 | [繁中](windows-iis/CVE-2026-105519.zh-TW.md) / [EN](windows-iis/CVE-2026-105519.en.md) |
| CVE-2026-145705 | windows-iis | 7.5 | 2026-12-09 | KEV / 已利用 | [繁中](windows-iis/CVE-2026-145705.zh-TW.md) / [EN](windows-iis/CVE-2026-145705.en.md) |
| CVE-2026-150443 | frontend-vue | 9.8 | 2026-12-12 | — / 未證實利用 | [繁中](frontend-vue/CVE-2026-150443.zh-TW.md) / [EN](frontend-vue/CVE-2026-150443.en.md) |
| CVE-2026-150674 | frontend-vue | 9.1 | 2026-12-12 | — / 未證實利用 | [繁中](frontend-vue/CVE-2026-150674.zh-TW.md) / [EN](frontend-vue/CVE-2026-150674.en.md) |
| CVE-2026-150675 | frontend-vue | 9.1 | 2026-12-12 | — / 未證實利用 | [繁中](frontend-vue/CVE-2026-150675.zh-TW.md) / [EN](frontend-vue/CVE-2026-150675.en.md) |
| CVE-2026-65320 | python | 9.2 | 2026-11-24 | — / 未證實利用（有公開 PoC） | [繁中](python/CVE-2026-65320.zh-TW.md) / [EN](python/CVE-2026-65320.en.md) |
| GHSA-6g5v-v6mm-qqfv（LiteLLM Proxy 五筆公告，尚無 CVE） | python | 9.9 | 2026-12-18 | — / 未證實利用 | [繁中](python/GHSA-6g5v-v6mm-qqfv.zh-TW.md) / [EN](python/GHSA-6g5v-v6mm-qqfv.en.md) |
| CVE-2026-40217（LiteLLM Proxy guardrail 沙箱逃逸） | python | 8.8 | 2026-04-10 | KEV / 已利用 | [繁中](python/CVE-2026-40217.zh-TW.md) / [EN](python/CVE-2026-40217.en.md) |
| GHSA-3qrm-jmpj-x547（pymilvus 3.0.6 PyPI 供應鏈攻擊，尚無 CVE） | python | — | 2026-12-22 | — / 惡意版本確實上架；竊取程式有錯誤，未確認外洩 | [繁中](python/GHSA-3qrm-jmpj-x547.zh-TW.md) / [EN](python/GHSA-3qrm-jmpj-x547.en.md) |
| GHSA-764m-3ppc-5m73（Microsoft agent-framework 1.26.1／1.26.2 PyPI 供應鏈攻擊，無 CVE） | python | — | 2026-11-18 | — / 惡意版本確實上架；憑證外洩僅二手報導 | [繁中](python/GHSA-764m-3ppc-5m73.zh-TW.md) / [EN](python/GHSA-764m-3ppc-5m73.en.md) |
| CVE-2026-161211（Nu Html Checker／vnu-jar 遠端執行，GHSA-h42g-x9f9-rgvr） | frontend-vue | 9.8 | 2026-12-29 | KEV 2026-12-29／已利用（W3C 遭入侵） | [繁中](frontend-vue/CVE-2026-161211.zh-TW.md) / [EN](frontend-vue/CVE-2026-161211.en.md) |
| CVE-2026-149818（grpcio AsyncIO server） | python | 9.2 | 2026-12-17 | —／未確認遭利用（有人回報未驗證的公開 PoC） | [繁中](python/CVE-2026-149818.zh-TW.md) / [EN](python/CVE-2026-149818.en.md) |
| CVE-2026-112900（Pillow EPS/Ghostscript） | python | 9.2 | 2026-10-20 | —／未確認遭利用 | [繁中](python/CVE-2026-112900.zh-TW.md) / [EN](python/CVE-2026-112900.en.md) |
| CVE-2026-112398（Pillow FlashPix） | python | 9.2 | 2026-10-20 | —／未確認遭利用 | [繁中](python/CVE-2026-112398.zh-TW.md) / [EN](python/CVE-2026-112398.en.md) |
| CVE-2026-112403（Pillow JPEG thumbnail） | python | 9.2 | 2026-10-20 | —／未確認遭利用（有 PoC） | [繁中](python/CVE-2026-112403.zh-TW.md) / [EN](python/CVE-2026-112403.en.md) |
| CVE-2026-112393（Pillow TIFF to BytesIO） | python | 9.2 | 2026-10-20 | —／未確認遭利用（有 PoC） | [繁中](python/CVE-2026-112393.zh-TW.md) / [EN](python/CVE-2026-112393.en.md) |
| CVE-2026-96639（Pillow multi-frame） | python | 9.8 | 2026-10-22 | —／未確認遭利用 | [繁中](python/CVE-2026-96639.zh-TW.md) / [EN](python/CVE-2026-96639.en.md) |
| CVE-2026-106102（Quasar SSR XSS） | frontend-vue | 10.0 | 2026-10-07 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-106102.zh-TW.md) / [EN](frontend-vue/CVE-2026-106102.en.md) |
| CVE-2026-106446（Handlebars AST） | frontend-vue | 9.8 | 2026-10-07 | —／未確認遭利用（有 PoC） | [繁中](frontend-vue/CVE-2026-106446.zh-TW.md) / [EN](frontend-vue/CVE-2026-106446.en.md) |
| CVE-2026-106445（Handlebars templates） | frontend-vue | 9.2 | 2026-10-07 | —／未確認遭利用（有 PoC） | [繁中](frontend-vue/CVE-2026-106445.zh-TW.md) / [EN](frontend-vue/CVE-2026-106445.en.md) |
| CVE-2026-125120（Mongoose countDocuments） | frontend-vue | 9.8 | 2026-11-10 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-125120.zh-TW.md) / [EN](frontend-vue/CVE-2026-125120.en.md) |
| CVE-2026-107722（fast-jwt） | frontend-vue | 9.8 | 2026-10-09 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-107722.zh-TW.md) / [EN](frontend-vue/CVE-2026-107722.en.md) |
| CVE-2026-104846（seroval） | frontend-vue | 9.8 | 2026-10-02 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-104846.zh-TW.md) / [EN](frontend-vue/CVE-2026-104846.en.md) |
| CVE-2026-104848（tinypool） | frontend-vue | 9.5 | 2026-10-03 | —／未確認遭利用（有 PoC） | [繁中](frontend-vue/CVE-2026-104848.zh-TW.md) / [EN](frontend-vue/CVE-2026-104848.en.md) |
| CVE-2026-104849（tinypool） | frontend-vue | 9.5 | 2026-10-03 | —／未確認遭利用（有 PoC） | [繁中](frontend-vue/CVE-2026-104849.zh-TW.md) / [EN](frontend-vue/CVE-2026-104849.en.md) |
| CVE-2026-116692（MLflow） | python | 9.8 | 2026-10-28 | —／未確認遭利用（有 PoC） | [繁中](python/CVE-2026-116692.zh-TW.md) / [EN](python/CVE-2026-116692.en.md) |
| CVE-2026-114612（LiteLLM Proxy） | python | 9.9 | 2026-10-23 | —／未確認遭利用 | [繁中](python/CVE-2026-114612.zh-TW.md) / [EN](python/CVE-2026-114612.en.md) |
| CVE-2026-14284（Keras from_config） | python | 9.8 | 2026-12-23 | —／未確認遭利用（有 PoC） | [繁中](python/CVE-2026-14284.zh-TW.md) / [EN](python/CVE-2026-14284.en.md) |
| CVE-2026-145650（pnpm 全域虛擬儲存區） | frontend-vue | 10.0 | 2026-12-06 | —／未確認遭利用（有 PoC） | [繁中](frontend-vue/CVE-2026-145650.zh-TW.md) / [EN](frontend-vue/CVE-2026-145650.en.md) |
| CVE-2026-93606（vm2 沙箱逃逸） | frontend-vue | 10.0 | 2026-09-18 | —／未確認遭利用（有 PoC） | [繁中](frontend-vue/CVE-2026-93606.zh-TW.md) / [EN](frontend-vue/CVE-2026-93606.en.md) |
| CVE-2026-93603（vm2 沙箱逃逸） | frontend-vue | 10.0 | 2026-09-18 | —／未確認遭利用（有 PoC） | [繁中](frontend-vue/CVE-2026-93603.zh-TW.md) / [EN](frontend-vue/CVE-2026-93603.en.md) |
| CVE-2026-88092（ASP.NET Core 請求走私） | dotnet | 9.4 | 2026-10-14 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-88092.zh-TW.md) / [EN](dotnet/CVE-2026-88092.en.md) |
| CVE-2026-70188（ASP.NET Core 請求走私） | dotnet | 9.1 | 2026-10-14 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-70188.zh-TW.md) / [EN](dotnet/CVE-2026-70188.en.md) |
| CVE-2026-105016（Microsoft QUIC 遠端執行） | dotnet | 9.8 | 2026-10-14 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-105016.zh-TW.md) / [EN](dotnet/CVE-2026-105016.en.md) |
| CVE-2026-149991（Ocelot IP 封鎖清單繞過） | dotnet | 9.3 | 2026-12-11 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-149991.zh-TW.md) / [EN](dotnet/CVE-2026-149991.en.md) |
| CVE-2026-118741（ASP.NET Core Identity 重設密碼） | dotnet | 8.1 | 2026-11-11 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-118741.zh-TW.md) / [EN](dotnet/CVE-2026-118741.en.md) |
| CVE-2026-114146（ASP.NET Core SignalR 授權） | dotnet | 9.0 | 2026-11-11 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-114146.zh-TW.md) / [EN](dotnet/CVE-2026-114146.en.md) |
| CVE-2026-118740（Aspire Dashboard 缺授權） | dotnet | 9.1 | 2026-11-11 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-118740.zh-TW.md) / [EN](dotnet/CVE-2026-118740.en.md) |
| CVE-2026-40372（ASP.NET Core DataProtection 簽章） | dotnet | 9.1 | 2026-04-22 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-40372.zh-TW.md) / [EN](dotnet/CVE-2026-40372.en.md) |
| CVE-2026-70175（ASP.NET Core Identity 重設密碼） | dotnet | 8.1 | 2026-10-14 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-70175.zh-TW.md) / [EN](dotnet/CVE-2026-70175.en.md) |
| CVE-2026-96760（Authlib JWS 簽章繞過） | python | 9.8 | 2026-09-29 | —／未確認遭利用 | [繁中](python/CVE-2026-96760.zh-TW.md) / [EN](python/CVE-2026-96760.en.md) |
| CVE-2026-110862（better-auth Magic Link 繞過） | frontend-vue | 9.3 | 2026-10-15 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-110862.zh-TW.md) / [EN](frontend-vue/CVE-2026-110862.en.md) |
| CVE-2026-110864（better-auth OAuth Proxy 繞過） | frontend-vue | 9.1 | 2026-10-15 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-110864.zh-TW.md) / [EN](frontend-vue/CVE-2026-110864.en.md) |
| CVE-2026-121802（@better-auth/expo 帳號接管） | frontend-vue | 9.1 | 2026-11-04 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-121802.zh-TW.md) / [EN](frontend-vue/CVE-2026-121802.en.md) |
| CVE-2026-54782（CoreWCF SAML 繞過） | dotnet | 10.0 | 2026-07-09 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-54782.zh-TW.md) / [EN](dotnet/CVE-2026-54782.en.md) |
| CVE-2026-63374（AnyIO TLS 主機名稱驗證） | python | 9.3 | 2026-09-22 | —／未確認遭利用 | [繁中](python/CVE-2026-63374.zh-TW.md) / [EN](python/CVE-2026-63374.en.md) |
| CVE-2026-102422（shell-quote 命令注入） | frontend-vue | 9.2 | 2026-09-29 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-102422.zh-TW.md) / [EN](frontend-vue/CVE-2026-102422.en.md) |
| CVE-2026-102828（simple-git trailer 命令） | frontend-vue | 9.2 | 2026-09-30 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-102828.zh-TW.md) / [EN](frontend-vue/CVE-2026-102828.en.md) |
| CVE-2026-102829（simple-git VISUAL 編輯器） | frontend-vue | 9.2 | 2026-09-30 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-102829.zh-TW.md) / [EN](frontend-vue/CVE-2026-102829.en.md) |
| CVE-2026-102992（piscina 原型污染利用點） | frontend-vue | 9.2 | 2026-10-01 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-102992.zh-TW.md) / [EN](frontend-vue/CVE-2026-102992.en.md) |
| CVE-2026-62815（Microsoft QUIC 遠端執行（8 月）） | windows-iis | 9.8 | 2026-08-12 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-62815.zh-TW.md) / [EN](windows-iis/CVE-2026-62815.en.md) |
| GHSA-jhmh-wq24-gp3p（Vercel eve 遠端執行，尚無 CVE） | frontend-vue | 9.3 | 2026-12-18 | —／未確認遭利用 | [繁中](frontend-vue/GHSA-jhmh-wq24-gp3p.zh-TW.md) / [EN](frontend-vue/GHSA-jhmh-wq24-gp3p.en.md) |
| CVE-2026-159417（Convex Auth 簡訊登入帳號接管） | frontend-vue | 9.3 | 2026-12-24 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-159417.zh-TW.md) / [EN](frontend-vue/CVE-2026-159417.en.md) |
| CVE-2026-159420（Convex Auth 登入次數限制繞過） | frontend-vue | 9.1 | 2026-12-24 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-159420.zh-TW.md) / [EN](frontend-vue/CVE-2026-159420.en.md) |
| CVE-2026-159421（Convex Auth 驗證碼暴力猜測） | frontend-vue | 9.1 | 2026-12-24 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-159421.zh-TW.md) / [EN](frontend-vue/CVE-2026-159421.en.md) |
| CVE-2026-132566（Windows Kerberos 遠端執行程式碼） | windows-iis | 9.8 | 2026-12-09 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-132566.zh-TW.md) / [EN](windows-iis/CVE-2026-132566.en.md) |
| CVE-2026-135353（Windows OLE 遠端執行程式碼） | windows-iis | 9.8 | 2026-12-09 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-135353.zh-TW.md) / [EN](windows-iis/CVE-2026-135353.en.md) |
| CVE-2026-125570（Microsoft OpenSSH for Windows 遠端執行程式碼） | windows-iis | 9.8 | 2026-12-09 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-125570.zh-TW.md) / [EN](windows-iis/CVE-2026-125570.en.md) |
| CVE-2026-122851（Windows DNS 權限提升） | windows-iis | 9.8 | 2026-12-09 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-122851.zh-TW.md) / [EN](windows-iis/CVE-2026-122851.en.md) |
| CVE-2026-128008（Windows IIS 遠端執行程式碼） | windows-iis | 8.1 | 2026-12-09 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-128008.zh-TW.md) / [EN](windows-iis/CVE-2026-128008.en.md) |
| CVE-2026-128142（Windows IIS 遠端執行程式碼） | windows-iis | 8.1 | 2026-12-09 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-128142.zh-TW.md) / [EN](windows-iis/CVE-2026-128142.en.md) |
| CVE-2026-128170（Windows IIS 遠端執行程式碼） | windows-iis | 8.1 | 2026-12-09 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-128170.zh-TW.md) / [EN](windows-iis/CVE-2026-128170.en.md) |
| CVE-2026-70024（Windows IIS 遠端執行程式碼（10 月）） | windows-iis | 9.8 | 2026-10-14 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-70024.zh-TW.md) / [EN](windows-iis/CVE-2026-70024.en.md) |
| CVE-2026-83910（RPC Runtime Library 遠端執行程式碼） | windows-iis | 9.8 | 2026-10-14 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-83910.zh-TW.md) / [EN](windows-iis/CVE-2026-83910.en.md) |
| CVE-2026-97816（Microsoft OpenSSH for Windows 遠端執行程式碼（10 月）） | windows-iis | 9.8 | 2026-10-14 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-97816.zh-TW.md) / [EN](windows-iis/CVE-2026-97816.en.md) |
| CVE-2026-85844（Windows Kerberos 權限提升） | windows-iis | 9.8 | 2026-11-11 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-85844.zh-TW.md) / [EN](windows-iis/CVE-2026-85844.en.md) |
| CVE-2026-119961（Windows IIS 遠端執行程式碼（11 月）） | windows-iis | 8.1 | 2026-11-11 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-119961.zh-TW.md) / [EN](windows-iis/CVE-2026-119961.en.md) |
| CVE-2026-122206（Windows DNS 遠端執行程式碼（釋放後使用）） | windows-iis | 8.1 | 2026-12-09 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-122206.zh-TW.md) / [EN](windows-iis/CVE-2026-122206.en.md) |
| CVE-2026-142747（Windows DNS 遠端執行程式碼（釋放後使用，另一筆）） | windows-iis | 8.1 | 2026-12-09 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-142747.zh-TW.md) / [EN](windows-iis/CVE-2026-142747.en.md) |
| CVE-2026-129192（Line Printer Daemon（LPD）服務遠端執行程式碼） | windows-iis | 8.1 | 2026-12-09 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-129192.zh-TW.md) / [EN](windows-iis/CVE-2026-129192.en.md) |
| CVE-2026-119958（Windows LDAP 遠端執行程式碼） | windows-iis | 9.8 | 2026-11-11 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-119958.zh-TW.md) / [EN](windows-iis/CVE-2026-119958.en.md) |
| GHSA-3p9h-f68w-m6fx（keyv／cacheable npm 蠕蟲，尚無 CVE） | frontend-vue | — | 2026-08-04 | — / 惡意版本已上架 | [繁中](frontend-vue/GHSA-3p9h-f68w-m6fx.zh-TW.md) / [EN](frontend-vue/GHSA-3p9h-f68w-m6fx.en.md) |
| CVE-2026-45321（TanStack npm 蠕蟲 Mini Shai-Hulud，42 個 @tanstack/* 套件共 84 個惡意版本） | frontend-vue | 9.6 | 2026-05-12 | KEV / 已利用 | [繁中](frontend-vue/CVE-2026-45321.zh-TW.md) / [EN](frontend-vue/CVE-2026-45321.en.md) |
| GHSA-fw8c-xr5c-95f9（axios npm 遭植入 1.14.1、0.30.4，尚無 CVE） | frontend-vue | — | 2026-03-31 | — / 惡意版本已上架 | [繁中](frontend-vue/GHSA-fw8c-xr5c-95f9.zh-TW.md) / [EN](frontend-vue/GHSA-fw8c-xr5c-95f9.en.md) |
| GHSA-5mg7-485q-xm76（LiteLLM PyPI 遭植入 1.82.7、1.82.8（TeamPCP），尚無 CVE） | python | — | 2026-03-25 | — / 惡意版本已上架 | [繁中](python/GHSA-5mg7-485q-xm76.zh-TW.md) / [EN](python/GHSA-5mg7-485q-xm76.en.md) |
| GHSA-955r-262c-33jc（telnyx PyPI 遭植入 4.87.1、4.87.2（TeamPCP），尚無 CVE） | python | — | 2026-03-31 | — / 惡意版本已上架 | [繁中](python/GHSA-955r-262c-33jc.zh-TW.md) / [EN](python/GHSA-955r-262c-33jc.en.md) |
| CVE-2026-102268（PyJWT 公鑰 PEM 格式變形繞過簽章檢查） | python | 9.1 | 2026-09-29 | —／未確認遭利用 | [繁中](python/CVE-2026-102268.zh-TW.md) / [EN](python/CVE-2026-102268.en.md) |
| CVE-2026-110858（GitPython Remote.pull() refspec 命令注入） | python | 9.2 | 2026-10-15 | —／未確認遭利用 | [繁中](python/CVE-2026-110858.zh-TW.md) / [EN](python/CVE-2026-110858.en.md) |
| CVE-2021-23758（AjaxPro／Ajax.NET Professional 反序列化 RCE） | dotnet | 8.1 | 2021-12-04 | KEV / 已利用 | [繁中](dotnet/CVE-2021-23758.zh-TW.md) / [EN](dotnet/CVE-2021-23758.en.md) |
| CVE-2026-48710（Starlette BadHost：異常 Host 標頭繞過以路徑判斷的檢查） | python | 6.5 | 2026-05-27 | KEV / 已利用 | [繁中](python/CVE-2026-48710.zh-TW.md) / [EN](python/CVE-2026-48710.en.md) |
| CVE-2026-59822（LiteLLM MCP 驗證繞過） | python | 8.8 | 2026-07-09 | KEV / 已利用 | [繁中](python/CVE-2026-59822.zh-TW.md) / [EN](python/CVE-2026-59822.en.md) |
| CVE-2026-33824（Windows IKE 服務擴充遠端執行程式碼） | windows-iis | 9.8 | 2026-04-15 | KEV / 已利用 | [繁中](windows-iis/CVE-2026-33824.zh-TW.md) / [EN](windows-iis/CVE-2026-33824.en.md) |
| CVE-2026-96951（Windows Shell 安全功能繞過） | windows-iis | 8.8 | 2026-10-14 | KEV / 已利用 | [繁中](windows-iis/CVE-2026-96951.zh-TW.md) / [EN](windows-iis/CVE-2026-96951.en.md) |
| CVE-2026-81963（Windows Update Stack 權限提升） | windows-iis | 7.8 | 2026-09-09 | KEV / 已利用 | [繁中](windows-iis/CVE-2026-81963.zh-TW.md) / [EN](windows-iis/CVE-2026-81963.en.md) |
| CVE-2026-85880（Windows ALPC 權限提升） | windows-iis | 7.8 | 2026-09-09 | KEV / 已利用 | [繁中](windows-iis/CVE-2026-85880.zh-TW.md) / [EN](windows-iis/CVE-2026-85880.en.md) |
| CVE-2026-68820（Windows WinSock 輔助函式驅動程式權限提升） | windows-iis | 7.0 | 2026-08-12 | KEV / 已利用 | [繁中](windows-iis/CVE-2026-68820.zh-TW.md) / [EN](windows-iis/CVE-2026-68820.en.md) |
| CVE-2026-32202（Windows Shell 欺騙） | windows-iis | 4.3 | 2026-04-15 | KEV / 已利用 | [繁中](windows-iis/CVE-2026-32202.zh-TW.md) / [EN](windows-iis/CVE-2026-32202.en.md) |
| GHSA-5jj9-3vg7-7785（AsyncAPI npm 遭植入 Miasma RAT，尚無 CVE） | frontend-vue | — | 待確認 | — / 惡意版本已上架 | [繁中](frontend-vue/GHSA-5jj9-3vg7-7785.zh-TW.md) / [EN](frontend-vue/GHSA-5jj9-3vg7-7785.en.md) |
| CVE-2025-54313（eslint-config-prettier npm 遭植入（Windows 惡意程式）） | frontend-vue | 7.5 | 2025-07-19 | KEV / 已利用 | [繁中](frontend-vue/CVE-2025-54313.zh-TW.md) / [EN](frontend-vue/CVE-2025-54313.en.md) |
| CVE-2026-101894（decompress 經符號連結鏈的路徑穿越） | frontend-vue | 9.1 | 2026-09-29 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-101894.zh-TW.md) / [EN](frontend-vue/CVE-2026-101894.en.md) |
| CVE-2026-100721（vm2 NodeVM 自訂 resolver 沙箱逃逸） | frontend-vue | 9.5 | 2026-09-27 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-100721.zh-TW.md) / [EN](frontend-vue/CVE-2026-100721.en.md) |
| CVE-2026-103922（Capacitor 遠端內容以 App 來源載入） | frontend-vue | 9.3 | 2026-10-02 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-103922.zh-TW.md) / [EN](frontend-vue/CVE-2026-103922.en.md) |
| CVE-2026-114139（@sentry/nextjs tunnelRoute 繞過 middleware） | frontend-vue | 9.1 | 2026-10-22 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-114139.zh-TW.md) / [EN](frontend-vue/CVE-2026-114139.en.md) |
| CVE-2026-96620（Claude Agent SDK（Python）resume 參數注入） | python | 9.2 | 2026-10-17 | —／未確認遭利用 | [繁中](python/CVE-2026-96620.zh-TW.md) / [EN](python/CVE-2026-96620.en.md) |
| CVE-2026-114053（vLLM 由用戶端指定 code_revision 執行程式碼） | python | 9.2 | 2026-10-21 | —／未確認遭利用 | [繁中](python/CVE-2026-114053.zh-TW.md) / [EN](python/CVE-2026-114053.en.md) |
| CVE-2026-77244（mcp-atlassian HTTP 傳輸驗證繞過） | python | 10.0 | 2026-09-23 | —／未確認遭利用 | [繁中](python/CVE-2026-77244.zh-TW.md) / [EN](python/CVE-2026-77244.en.md) |
| CVE-2025-62593（Ray 經 Firefox／Safari DNS rebinding 遠端執行程式碼） | python | 9.4 | 2025-11-27 | KEV / 已利用 | [繁中](python/CVE-2025-62593.zh-TW.md) / [EN](python/CVE-2025-62593.en.md) |
| CVE-2026-134019（PyTables／pandas.read_hdf 自動反序列化 HDF5 屬性 RCE） | python | 9.8 | 2026-11-25 | —／未確認遭利用 | [繁中](python/CVE-2026-134019.zh-TW.md) / [EN](python/CVE-2026-134019.en.md) |
| CVE-2026-102989（TanStack Start server function 回應的反射型 XSS） | frontend-vue | 9.3 | 2026-10-14 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-102989.zh-TW.md) / [EN](frontend-vue/CVE-2026-102989.en.md) |
| CVE-2026-42994（@bitwarden/cli npm 遭植入 2026.4.0） | frontend-vue | 8.8 | 2026-05-01 | — / 惡意版本已上架 | [繁中](frontend-vue/CVE-2026-42994.zh-TW.md) / [EN](frontend-vue/CVE-2026-42994.en.md) |
| CVE-2026-39364（Vite 以 ?raw 查詢繞過 server.fs.deny，遭大規模掃描竊取雲端憑證） | frontend-vue | 8.2 | 2026-04-08 | — / 大規模掃描、未確認成功 | [繁中](frontend-vue/CVE-2026-39364.zh-TW.md) / [EN](frontend-vue/CVE-2026-39364.en.md) |
| CVE-2026-71319（Nuxt DevTools 未驗證的 WebSocket RPC 可在開發機執行程式碼） | frontend-vue | 9.6 | 2026-08-06 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-71319.zh-TW.md) / [EN](frontend-vue/CVE-2026-71319.en.md) |
| CVE-2026-71320（Nuxt server island props 樣板注入 RCE） | frontend-vue | 8.1 | 2026-08-06 | — / VulnCheck 稱遭利用、CISA KEV 未列 | [繁中](frontend-vue/CVE-2026-71320.zh-TW.md) / [EN](frontend-vue/CVE-2026-71320.en.md) |
| CVE-2026-71315（Nuxt 混合大小寫路徑使 route rules 失效，繞過 appMiddleware 授權） | frontend-vue | 8.2 | 2026-08-06 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-71315.zh-TW.md) / [EN](frontend-vue/CVE-2026-71315.en.md) |
| CVE-2026-108551（openapi-typescript-codegen 經 OpenAPI 文件注入程式碼） | frontend-vue | 9.3 | 2026-10-10 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-108551.zh-TW.md) / [EN](frontend-vue/CVE-2026-108551.en.md) |
| CVE-2021-48010（find-process 經 pid 參數命令注入） | frontend-vue | 9.3 | 2026-12-22 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2021-48010.zh-TW.md) / [EN](frontend-vue/CVE-2021-48010.en.md) |
| CVE-2026-73061（Scriban 經 TypedObjectAccessor 任意寫入屬性） | dotnet | 9.3 | 2026-08-16 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-73061.zh-TW.md) / [EN](dotnet/CVE-2026-73061.en.md) |
| CVE-2026-74790（Scriban 經 TemplateContext 快取繞過 MemberFilter） | dotnet | 9.3 | 2026-08-16 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-74790.zh-TW.md) / [EN](dotnet/CVE-2026-74790.en.md) |
| CVE-2026-144304（certifi 仍信任私鑰外洩的 emSign 根憑證） | python | 9.1 | 2026-12-04 | —／未確認遭利用 | [繁中](python/CVE-2026-144304.zh-TW.md) / [EN](python/CVE-2026-144304.en.md) |
| CVE-2026-115557（CPython ssl 新增封鎖私鑰外洩的 emSign 中繼憑證） | python | 9.4 | 2026-10-24 | —／未確認遭利用 | [繁中](python/CVE-2026-115557.zh-TW.md) / [EN](python/CVE-2026-115557.en.md) |
| CVE-2026-133949（pip 內附 certifi 含私鑰外洩的 eMudhra 憑證） | python | 9.3 | 2026-11-21 | —／未確認遭利用 | [繁中](python/CVE-2026-133949.zh-TW.md) / [EN](python/CVE-2026-133949.en.md) |
| CVE-2026-25592（Semantic Kernel .NET 經 SessionsPythonPlugin 任意寫檔） | dotnet | 10.0 | 2026-02-07 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-25592.zh-TW.md) / [EN](dotnet/CVE-2026-25592.en.md) |
| CVE-2026-26030（Semantic Kernel Python 經 InMemoryVectorStore filter 執行程式碼） | python | 10.0 | 2026-02-20 | —／未確認遭利用 | [繁中](python/CVE-2026-26030.zh-TW.md) / [EN](python/CVE-2026-26030.en.md) |
| CVE-2026-59866（Kiota 經 x-ms-kiota-info 的類別與命名空間名稱寫檔到輸出目錄外並注入程式） | dotnet | 9.3 | 2026-07-16 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-59866.zh-TW.md) / [EN](dotnet/CVE-2026-59866.en.md) |
| CVE-2026-59864（Kiota 經 x-ai-* 擴充注入 Copilot 外掛 manifest 路徑） | dotnet | 9.3 | 2026-07-16 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-59864.zh-TW.md) / [EN](dotnet/CVE-2026-59864.en.md) |
| CVE-2026-59865（Kiota 經 kiota info 顯示的 dependencyInstallCommand 命令注入） | dotnet | 9.3 | 2026-07-16 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-59865.zh-TW.md) / [EN](dotnet/CVE-2026-59865.en.md) |
| CVE-2026-40324（Hot Chocolate GraphQL 解析器堆疊溢位 DoS） | dotnet | 9.1 | 2026-04-18 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-40324.zh-TW.md) / [EN](dotnet/CVE-2026-40324.en.md) |
| CVE-2026-45288（Marten 全文搜尋 regConfig 參數 SQL 注入） | dotnet | 9.8 | 2026-05-29 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-45288.zh-TW.md) / [EN](dotnet/CVE-2026-45288.en.md) |
| CVE-2026-75513（Marten LINQ 未跳脫字串 SQL 注入） | dotnet | 9.1 | 2026-09-17 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-75513.zh-TW.md) / [EN](dotnet/CVE-2026-75513.en.md) |
| CVE-2026-160212（MySqlConnector 延後驗證 TLS 憑證可轉送登入） | dotnet | 9.1 | 2026-12-26 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-160212.zh-TW.md) / [EN](dotnet/CVE-2026-160212.en.md) |
| CVE-2023-54430（eventsource 未寫 rejectUnauthorized 時不驗證 TLS 憑證） | frontend-vue | 9.1 | 2026-12-26 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2023-54430.zh-TW.md) / [EN](frontend-vue/CVE-2023-54430.en.md) |
| CVE-2026-152979（mcp-atlassian 經 SSE 傳輸繞過驗證） | python | 10.0 | 2026-12-16 | —／未確認遭利用 | [繁中](python/CVE-2026-152979.zh-TW.md) / [EN](python/CVE-2026-152979.en.md) |
| CVE-2026-1207（Django GeoDjango RasterField band 參數 SQL 注入） | python | — | 2026-02-03 | —／有攻擊嘗試、未確認成功 | [繁中](python/CVE-2026-1207.zh-TW.md) / [EN](python/CVE-2026-1207.en.md) |
| GHSA-2w6w-qxwv-qv2q（AntV／echarts-for-react npm 遭植入 Mini Shai-Hulud） | frontend-vue | — | 2026-05-19 | — / 惡意版本已上架 | [繁中](frontend-vue/GHSA-2w6w-qxwv-qv2q.zh-TW.md) / [EN](frontend-vue/GHSA-2w6w-qxwv-qv2q.en.md) |
| GHSA-pvh2-rg5g-69v7（node-ipc npm 惡意版本） | frontend-vue | — | 2026-05-29 | — / 惡意版本已上架 | [繁中](frontend-vue/GHSA-pvh2-rg5g-69v7.zh-TW.md) / [EN](frontend-vue/GHSA-pvh2-rg5g-69v7.en.md) |
| GHSA-54pg-9963-v8vg（intercom-client npm 7.0.4 遭植入） | frontend-vue | 9.3 | 2026-05-08 | — / 惡意版本已上架 | [繁中](frontend-vue/GHSA-54pg-9963-v8vg.zh-TW.md) / [EN](frontend-vue/GHSA-54pg-9963-v8vg.en.md) |
| CVE-2026-44484（PyTorch Lightning PyPI 2.6.2 與 2.6.3 遭植入） | python | 9.3 | 2026-05-14 | — / 惡意版本已上架 | [繁中](python/CVE-2026-44484.zh-TW.md) / [EN](python/CVE-2026-44484.en.md) |
| CVE-2026-45758（guardrails-ai 0.10.1 PyPI 惡意版本） | python | 9.6 | 2026-06-06 | — / 惡意版本已上架 | [繁中](python/CVE-2026-45758.zh-TW.md) / [EN](python/CVE-2026-45758.en.md) |
| GHSA-p5vf-pjf5-ggj3（@nuxt/image 圖片路由可被特製圖片弄當或執行程式碼） | frontend-vue | 8.1 | 2026-10-30 | —／未確認遭利用 | [繁中](frontend-vue/GHSA-p5vf-pjf5-ggj3.zh-TW.md) / [EN](frontend-vue/GHSA-p5vf-pjf5-ggj3.en.md) |
| GHSA-qf89-6xm4-66wm（ipx 圖片路由可被特製圖片弄當或執行程式碼） | frontend-vue | 8.1 | 2026-10-30 | —／未確認遭利用 | [繁中](frontend-vue/GHSA-qf89-6xm4-66wm.zh-TW.md) / [EN](frontend-vue/GHSA-qf89-6xm4-66wm.en.md) |
| CVE-2026-114111（sharp 內附 librsvg 記憶體漏洞可能導致執行程式碼） | frontend-vue | 8.9 | 2026-10-21 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-114111.zh-TW.md) / [EN](frontend-vue/CVE-2026-114111.en.md) |
| CVE-2026-134316（@better-auth/electron 外洩伺服器 auth secret） | frontend-vue | 8.6 | 2026-11-22 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-134316.zh-TW.md) / [EN](frontend-vue/CVE-2026-134316.en.md) |
| CVE-2026-53512（better-auth oidcProvider 與 mcp 外掛可重放 refresh token） | frontend-vue | 9.1 | 2026-07-16 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-53512.zh-TW.md) / [EN](frontend-vue/CVE-2026-53512.en.md) |
| CVE-2026-53513（@better-auth/sso 未驗證 OIDC 端點造成 SSRF） | frontend-vue | 9.6 | 2026-07-16 | —／未確認遭利用 | [繁中](frontend-vue/CVE-2026-53513.zh-TW.md) / [EN](frontend-vue/CVE-2026-53513.en.md) |
| CVE-2026-160657（Papercut SMTP 規則 API 免登入執行程式） | dotnet | 9.3 | 2026-12-28 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-160657.zh-TW.md) / [EN](dotnet/CVE-2026-160657.en.md) |
| CVE-2026-160694（ITfoxtec.Identity.Saml2 HTTP-Redirect 簽章驗證繞過） | dotnet | 9.1 | 2026-12-28 | —／未確認遭利用 | [繁中](dotnet/CVE-2026-160694.zh-TW.md) / [EN](dotnet/CVE-2026-160694.en.md) |
| CVE-2026-41089（Windows Netlogon 遠端執行程式碼） | windows-iis | 9.8 | 2026-05-13 | 說法不一（比利時 CCB 稱遭利用；微軟稱無證據） | [繁中](windows-iis/CVE-2026-41089.zh-TW.md) / [EN](windows-iis/CVE-2026-41089.en.md) |
| CVE-2026-47291（HTTP.sys 遠端執行程式碼，IIS 核心元件） | windows-iis | 9.8 | 2026-06-10 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-47291.zh-TW.md) / [EN](windows-iis/CVE-2026-47291.en.md) |
| CVE-2026-45657（Windows 核心遠端執行程式碼） | windows-iis | 9.8 | 2026-06-10 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-45657.zh-TW.md) / [EN](windows-iis/CVE-2026-45657.en.md) |
| CVE-2026-56188（Windows Server 網路驅動程式遠端執行程式碼） | windows-iis | 9.8 | 2026-07-15 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-56188.zh-TW.md) / [EN](windows-iis/CVE-2026-56188.en.md) |
| CVE-2026-56190（遠端桌面通訊協定 RDP 遠端執行程式碼） | windows-iis | 9.8 | 2026-07-15 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-56190.zh-TW.md) / [EN](windows-iis/CVE-2026-56190.en.md) |
| CVE-2026-62878（Windows DNS Server 遠端執行程式碼） | windows-iis | 9.8 | 2026-08-12 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-62878.zh-TW.md) / [EN](windows-iis/CVE-2026-62878.en.md) |
| CVE-2026-41096（Windows DNS Client 遠端執行程式碼） | windows-iis | 9.8 | 2026-05-13 | —／未確認遭利用 | [繁中](windows-iis/CVE-2026-41096.zh-TW.md) / [EN](windows-iis/CVE-2026-41096.en.md) |
| CVE-2026-145672（LiteLLM Enterprise Proxy 免登入讀取檔案） | python | 10.0 | 2026-12-06 | 有人回報（VulnCheck KEV）；不在 CISA KEV | [繁中](python/CVE-2026-145672.zh-TW.md) / [EN](python/CVE-2026-145672.en.md) |
| CVE-2026-126983（Windows SMB 簽章偽造，ADV260003） | windows-iis | 7.4 | 2026-12-11 | 說法不一（義大利 ACN 稱遭利用；微軟 12-23 稱未見） | [繁中](windows-iis/CVE-2026-126983.zh-TW.md) / [EN](windows-iis/CVE-2026-126983.en.md) |
| CVE-2026-139877（mysql2 在 NO_BACKSLASH_ESCAPES 下經佔位符跳脫導致 SQL injection） | frontend-vue | 9.1 | 2026-12-01 | —／有公開 PoC（SSVC poc）；未見利用 | [繁中](frontend-vue/CVE-2026-139877.zh-TW.md) / [EN](frontend-vue/CVE-2026-139877.en.md) |
| CVE-2026-59873（node-tar：未限制輸入量導致解壓與解析阻斷服務） | frontend-vue | 9.2 | 2026-07-08 | —／有公開 PoC（SSVC poc）；未見利用 | [繁中](frontend-vue/CVE-2026-59873.zh-TW.md) / [EN](frontend-vue/CVE-2026-59873.en.md) |
| CVE-2026-69240（Sequelize Oracle 方言 SQL injection） | frontend-vue | 9.8 | 2026-08-04 | —／有 PoC（SSVC poc）；未見利用 | [繁中](frontend-vue/CVE-2026-69240.zh-TW.md) / [EN](frontend-vue/CVE-2026-69240.en.md) |
| CVE-2026-69829（Windows Shell 遠端執行程式碼） | windows-iis | 9.8 | 2026-09-09 | —／未遭利用（SSVC none） | [繁中](windows-iis/CVE-2026-69829.zh-TW.md) / [EN](windows-iis/CVE-2026-69829.en.md) |
| CVE-2026-69730（Windows DNS Server 遠端執行程式碼） | windows-iis | 9.8 | 2026-09-09 | —／未遭利用（SSVC none） | [繁中](windows-iis/CVE-2026-69730.zh-TW.md) / [EN](windows-iis/CVE-2026-69730.en.md) |
| CVE-2026-72982（Windows Netlogon 遠端執行程式碼） | windows-iis | 9.8 | 2026-09-09 | —／未遭利用（SSVC none） | [繁中](windows-iis/CVE-2026-72982.zh-TW.md) / [EN](windows-iis/CVE-2026-72982.en.md) |
| CVE-2026-69858（Windows DNS Server 遠端執行程式碼） | windows-iis | 8.1 | 2026-09-09 | —／未遭利用（SSVC none） | [繁中](windows-iis/CVE-2026-69858.zh-TW.md) / [EN](windows-iis/CVE-2026-69858.en.md) |
| CVE-2026-77505（Windows DNS Server 遠端執行程式碼） | windows-iis | 8.1 | 2026-09-09 | —／未遭利用（SSVC none） | [繁中](windows-iis/CVE-2026-77505.zh-TW.md) / [EN](windows-iis/CVE-2026-77505.en.md) |
| CVE-2026-69827（Windows DNS Server 遠端執行程式碼（競爭條件）） | windows-iis | 8.1 | 2026-09-09 | —／未遭利用（SSVC none） | [繁中](windows-iis/CVE-2026-69827.zh-TW.md) / [EN](windows-iis/CVE-2026-69827.en.md) |
| CVE-2026-72987（Windows DNS 遠端執行程式碼） | windows-iis | 8.1 | 2026-09-09 | —／未遭利用（SSVC none） | [繁中](windows-iis/CVE-2026-72987.zh-TW.md) / [EN](windows-iis/CVE-2026-72987.en.md) |
| CVE-2026-162148（needle：共用 agent 保留已關閉的憑證檢查給之後的主機） | frontend-vue | 9.1 | 2026-12-30 | —／未見利用 | [繁中](frontend-vue/CVE-2026-162148.zh-TW.md) / [EN](frontend-vue/CVE-2026-162148.en.md) |
| CVE-2026-162050（dj-rest-auth：TOTP 驗證碼可重複使用） | python | 9.1 | 2026-12-30 | —／未遭利用（SSVC none） | [繁中](python/CVE-2026-162050.zh-TW.md) / [EN](python/CVE-2026-162050.en.md) |
| CVE-2026-85394（python-jose：DER 公鑰被當成 HMAC 密鑰，可偽造 JWT） | python | 9.3 | 2026-09-04 | —／未遭利用（SSVC none） | [繁中](python/CVE-2026-85394.zh-TW.md) / [EN](python/CVE-2026-85394.en.md) |
| CVE-2026-120459（python-jose：空的 HMAC 金鑰可偽造 JWT） | python | 9.1 | 2026-11-02 | —／issue #398 有重現片段；未見利用 | [繁中](python/CVE-2026-120459.zh-TW.md) / [EN](python/CVE-2026-120459.en.md) |
| CVE-2026-73010（Windows 容錯移轉叢集遠端執行程式碼） | windows-iis | 9.8 | 2026-09-09 | —／未遭利用（SSVC none） | [繁中](windows-iis/CVE-2026-73010.zh-TW.md) / [EN](windows-iis/CVE-2026-73010.en.md) |
| CVE-2026-56159（DHCP Server 遠端執行程式碼） | windows-iis | 9.8 | 2026-07-15 | —／未遭利用（SSVC none） | [繁中](windows-iis/CVE-2026-56159.zh-TW.md) / [EN](windows-iis/CVE-2026-56159.en.md) |
| CVE-2026-50518（DHCP Server 遠端執行程式碼） | windows-iis | 9.8 | 2026-07-15 | —／未遭利用（SSVC none） | [繁中](windows-iis/CVE-2026-50518.zh-TW.md) / [EN](windows-iis/CVE-2026-50518.en.md) |
| CVE-2026-62893（Windows 部署服務 TFTP 伺服器遠端執行程式碼） | windows-iis | 9.8 | 2026-08-12 | —／未遭利用（SSVC none） | [繁中](windows-iis/CVE-2026-62893.zh-TW.md) / [EN](windows-iis/CVE-2026-62893.en.md) |
| CVE-2026-44815（Windows DHCP 用戶端經網路提權） | windows-iis | 9.8 | 2026-06-10 | —／未遭利用（SSVC none） | [繁中](windows-iis/CVE-2026-44815.zh-TW.md) / [EN](windows-iis/CVE-2026-44815.en.md) |
| CVE-2026-42904（Windows TCP/IP 從相鄰網路提權） | windows-iis | 9.6 | 2026-06-10 | —／未遭利用（SSVC none） | [繁中](windows-iis/CVE-2026-42904.zh-TW.md) / [EN](windows-iis/CVE-2026-42904.en.md) |
| CVE-2026-57092（Windows VMSwitch 提權） | windows-iis | 9.9 | 2026-07-15 | —／未遭利用（SSVC none） | [繁中](windows-iis/CVE-2026-57092.zh-TW.md) / [EN](windows-iis/CVE-2026-57092.en.md) |
| CVE-2026-15978（SGLang：模型權重可被外洩或竄改） | python | 9.1 | 2026-07-31 | —／有 PoC（SSVC poc）；未見利用 | [繁中](python/CVE-2026-15978.zh-TW.md) / [EN](python/CVE-2026-15978.en.md) |
| CVE-2026-15969（SGLang：/load_lora_adapter_from_tensors 繞過 SafeUnpickler 執行程式碼） | python | 9.8 | 2026-07-31 | —／未見利用 | [繁中](python/CVE-2026-15969.zh-TW.md) / [EN](python/CVE-2026-15969.en.md) |
| CVE-2026-86793（SGLang：/update_weights_from_tensor 繞過 SafeUnpickler 執行程式碼） | python | 9.8 | 2026-09-11 | —／有 PoC（SSVC poc）；未見利用 | [繁中](python/CVE-2026-86793.zh-TW.md) / [EN](python/CVE-2026-86793.en.md) |
| CVE-2026-93088（SGLang：分散式擴散的 ZeroMQ socket 免驗證即可執行程式碼） | python | 9.8 | 2026-09-22 | —／有 PoC（SSVC poc）；未見利用 | [繁中](python/CVE-2026-93088.zh-TW.md) / [EN](python/CVE-2026-93088.en.md) |
| CVE-2026-126021（SGLang：畫格內插載入不安全的檢查點） | python | 9.8 | 2026-12-15 | —／未見利用 | [繁中](python/CVE-2026-126021.zh-TW.md) / [EN](python/CVE-2026-126021.en.md) |
| CVE-2026-7301（SGLang：多模態排程器 socket 預設聽所有介面並執行 pickle） | python | 9.8 | 2026-05-18 | —／未見利用 | [繁中](python/CVE-2026-7301.zh-TW.md) / [EN](python/CVE-2026-7301.en.md) |
| CVE-2026-15976（SGLang：載入權重時退回不安全的 torch.load） | python | 9.8 | 2026-07-31 | —／有 PoC（SSVC poc）；未見利用 | [繁中](python/CVE-2026-15976.zh-TW.md) / [EN](python/CVE-2026-15976.en.md) |
| CVE-2026-3060（SGLang：編碼器分散部署反序列化不受信任的 pickle） | python | 9.8 | 2026-03-12 | —／有 PoC（SSVC poc）；未見利用 | [繁中](python/CVE-2026-3060.zh-TW.md) / [EN](python/CVE-2026-3060.en.md) |
| CVE-2026-3059（SGLang：多模態 ZMQ broker 反序列化不受信任的 pickle） | python | 9.8 | 2026-03-12 | —／有 PoC（SSVC poc）；未見利用 | [繁中](python/CVE-2026-3059.zh-TW.md) / [EN](python/CVE-2026-3059.en.md) |
| CVE-2026-98432（Linux 核心：IPv4 TCP 釋放後使用，可遠端取得 root） | azure | 9.8 | 2026-10-15 | —／未見利用（研究人員示範） | [繁中](azure/CVE-2026-98432.zh-TW.md) / [EN](azure/CVE-2026-98432.en.md) |
| CVE-2026-157840（Linux 核心（ConfusedTCP）：偽造的 ICMPv4 錯誤打到 IPv6 socket） | azure | 9.8 | 2026-12-29 | —／有未驗證 PoC 的回報；未見利用 | [繁中](azure/CVE-2026-157840.zh-TW.md) / [EN](azure/CVE-2026-157840.en.md) |
| NOCVE-2027-foxit-admin-console（Foxit Admin Console 遭入侵，客戶的 Entra ID 用戶端密碼外洩（無 CVE）） | azure | — | 2026-12-31 | —／已遭利用（廠商確認未授權登入） | [繁中](azure/NOCVE-2027-foxit-admin-console.zh-TW.md) / [EN](azure/NOCVE-2027-foxit-admin-console.en.md) |
| CVE-2026-143152（Linux 核心：合併多個 TCP FIN 區段造成釋放後使用） | azure | 9.8 | 2026-12-03 | —／未確認遭利用；有未驗證的公開 PoC（本機提權） | [繁中](azure/CVE-2026-143152.zh-TW.md) / [EN](azure/CVE-2026-143152.en.md) |
| CVE-2026-52910（Linux 核心：BPF reuseport cBPF 程式釋放後使用，本機取得 root） | azure | 7.8 | 2026-06-19 | KEV 2026-12-09／已遭利用 | [繁中](azure/CVE-2026-52910.zh-TW.md) / [EN](azure/CVE-2026-52910.en.md) |
| CVE-2026-46300（Linux 核心 Fragnesia：共享分段標記遺失，本機取得 root） | azure | 7.8 | 2026-05-23 | KEV 2026-10-28／已遭利用 | [繁中](azure/CVE-2026-46300.zh-TW.md) / [EN](azure/CVE-2026-46300.en.md) |
| CVE-2026-53266（Linux 核心：ebtables SNAT 改寫 ARP 前未確認可寫） | azure | 8.8 | 2026-06-25 | KEV 2026-09-18／已遭利用 | [繁中](azure/CVE-2026-53266.zh-TW.md) / [EN](azure/CVE-2026-53266.en.md) |
| CVE-2025-39964（Linux 核心：AF_ALG 同時寫入的競爭條件） | azure | 7.8 | 2025-10-13 | KEV 2026-09-18／已遭利用 | [繁中](azure/CVE-2025-39964.zh-TW.md) / [EN](azure/CVE-2025-39964.en.md) |
| CVE-2025-39682（Linux 核心：kTLS 接收處理零長度記錄錯誤） | azure | 9.8 | 2025-09-06 | KEV 2026-09-18／已遭利用 | [繁中](azure/CVE-2025-39682.zh-TW.md) / [EN](azure/CVE-2025-39682.en.md) |
| CVE-2026-53362（Linux 核心：IPv6 分段間隙計算錯誤造成堆積溢位） | azure | 7.8 | 2026-07-04 | KEV 2026-08-27／已遭利用 | [繁中](azure/CVE-2026-53362.zh-TW.md) / [EN](azure/CVE-2026-53362.en.md) |
| CVE-2026-31431（Linux 核心 Copy Fail：algif_aead 原地運算，本機取得 root） | azure | 7.8 | 2026-04-22 | KEV 2026-05-01／已遭利用 | [繁中](azure/CVE-2026-31431.zh-TW.md) / [EN](azure/CVE-2026-31431.en.md) |
| CVE-2025-38352（Linux 核心：posix-cpu-timers 競爭條件，可本機提權） | azure | 7.8 | 2025-07-22 | KEV 2025-09-04／已遭利用 | [繁中](azure/CVE-2025-38352.zh-TW.md) / [EN](azure/CVE-2025-38352.en.md) |
| NOCVE-2026-click-entra-secrets（Click（原 ClickDimensions）的 Entra ID 用戶端密碼遭濫用（無 CVE）） | azure | — | 2026-12-21 | —／已遭利用（18 個租用戶遭濫用） | [繁中](azure/NOCVE-2026-click-entra-secrets.zh-TW.md) / [EN](azure/NOCVE-2026-click-entra-secrets.en.md) |
| NOCVE-2026-connectwise-cloud-backup（ConnectWise Cloud Backup（原 SkyKick）的 Microsoft 365 應用程式憑證遭濫用（無 CVE）） | azure | — | 2026-10-16 | —／已遭利用（Huntress：162 個租用戶） | [繁中](azure/NOCVE-2026-connectwise-cloud-backup.zh-TW.md) / [EN](azure/NOCVE-2026-connectwise-cloud-backup.en.md) |

## 全部索引（共 462 項）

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
- CVE-2026-88092（P0-if-aspnetcore-kestrel-exposed，CVSS 9.4）— [繁中](dotnet/CVE-2026-88092.zh-TW.md) / [EN](dotnet/CVE-2026-88092.en.md)
- CVE-2026-70188（P0-if-aspnetcore-kestrel-exposed，CVSS 9.1）— [繁中](dotnet/CVE-2026-70188.zh-TW.md) / [EN](dotnet/CVE-2026-70188.en.md)
- CVE-2026-105016（P0-if-windows-quic-used，CVSS 9.8）— [繁中](dotnet/CVE-2026-105016.zh-TW.md) / [EN](dotnet/CVE-2026-105016.en.md)
- CVE-2026-149991（P0-if-ocelot-ip-block-list-used，CVSS 9.3）— [繁中](dotnet/CVE-2026-149991.zh-TW.md) / [EN](dotnet/CVE-2026-149991.en.md)
- CVE-2026-70035（high，CVSS 8.8）— [繁中](dotnet/CVE-2026-70035.zh-TW.md) / [EN](dotnet/CVE-2026-70035.en.md)
- CVE-2026-70007（high，CVSS 8.8）— [繁中](dotnet/CVE-2026-70007.zh-TW.md) / [EN](dotnet/CVE-2026-70007.en.md)
- CVE-2026-128081（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-128081.zh-TW.md) / [EN](dotnet/CVE-2026-128081.en.md)
- CVE-2026-109478（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-109478.zh-TW.md) / [EN](dotnet/CVE-2026-109478.en.md)
- CVE-2026-63344（high，CVSS 8.6）— [繁中](dotnet/CVE-2026-63344.zh-TW.md) / [EN](dotnet/CVE-2026-63344.en.md)
- CVE-2026-118741（P0-if-aspnetcore-identity-scaffold-used，CVSS 8.1）— [繁中](dotnet/CVE-2026-118741.zh-TW.md) / [EN](dotnet/CVE-2026-118741.en.md)
- CVE-2026-114146（P0-if-aspnetcore-signalr-used，CVSS 9.0）— [繁中](dotnet/CVE-2026-114146.zh-TW.md) / [EN](dotnet/CVE-2026-114146.en.md)
- CVE-2026-118740（P0-if-aspire-dashboard-deployed，CVSS 9.1）— [繁中](dotnet/CVE-2026-118740.zh-TW.md) / [EN](dotnet/CVE-2026-118740.en.md)
- CVE-2026-40372（P0-if-dataprotection-10.0.0-10.0.6-package-used，CVSS 9.1）— [繁中](dotnet/CVE-2026-40372.zh-TW.md) / [EN](dotnet/CVE-2026-40372.en.md)
- CVE-2026-70175（P0-if-aspnetcore-identity-used，CVSS 8.1）— [繁中](dotnet/CVE-2026-70175.zh-TW.md) / [EN](dotnet/CVE-2026-70175.en.md)
- CVE-2026-114151（high，CVSS 8.8）— [繁中](dotnet/CVE-2026-114151.zh-TW.md) / [EN](dotnet/CVE-2026-114151.en.md)
- CVE-2026-142212（high，CVSS 8.7）— [繁中](dotnet/CVE-2026-142212.zh-TW.md) / [EN](dotnet/CVE-2026-142212.en.md)
- CVE-2026-114147（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-114147.zh-TW.md) / [EN](dotnet/CVE-2026-114147.en.md)
- CVE-2026-114149（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-114149.zh-TW.md) / [EN](dotnet/CVE-2026-114149.en.md)
- CVE-2026-114154（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-114154.zh-TW.md) / [EN](dotnet/CVE-2026-114154.en.md)
- CVE-2026-109475（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-109475.zh-TW.md) / [EN](dotnet/CVE-2026-109475.en.md)
- CVE-2026-118747（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-118747.zh-TW.md) / [EN](dotnet/CVE-2026-118747.en.md)
- CVE-2026-114157（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-114157.zh-TW.md) / [EN](dotnet/CVE-2026-114157.en.md)
- CVE-2026-114155（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-114155.zh-TW.md) / [EN](dotnet/CVE-2026-114155.en.md)
- CVE-2026-105544（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-105544.zh-TW.md) / [EN](dotnet/CVE-2026-105544.en.md)
- CVE-2026-114152（high，CVSS 8.8）— [繁中](dotnet/CVE-2026-114152.zh-TW.md) / [EN](dotnet/CVE-2026-114152.en.md)
- CVE-2026-114158（high，CVSS 8.8）— [繁中](dotnet/CVE-2026-114158.zh-TW.md) / [EN](dotnet/CVE-2026-114158.en.md)
- CVE-2026-114159（high，CVSS 8.8）— [繁中](dotnet/CVE-2026-114159.zh-TW.md) / [EN](dotnet/CVE-2026-114159.en.md)
- CVE-2026-118745（high，CVSS 8.8）— [繁中](dotnet/CVE-2026-118745.zh-TW.md) / [EN](dotnet/CVE-2026-118745.en.md)
- CVE-2026-54782（P0-if-corewcf-saml-used，CVSS 10.0）— [繁中](dotnet/CVE-2026-54782.zh-TW.md) / [EN](dotnet/CVE-2026-54782.en.md)
- CVE-2026-108398（high，CVSS 8.8）— [繁中](dotnet/CVE-2026-108398.zh-TW.md) / [EN](dotnet/CVE-2026-108398.en.md)
- CVE-2021-23758（P0-if-ajaxpro-used，CVSS 8.1）— [繁中](dotnet/CVE-2021-23758.zh-TW.md) / [EN](dotnet/CVE-2021-23758.en.md)
- CVE-2026-73061（P0-if-scriban-templates-untrusted，CVSS 9.3）— [繁中](dotnet/CVE-2026-73061.zh-TW.md) / [EN](dotnet/CVE-2026-73061.en.md)
- CVE-2026-74790（P0-if-scriban-templates-untrusted，CVSS 9.3）— [繁中](dotnet/CVE-2026-74790.zh-TW.md) / [EN](dotnet/CVE-2026-74790.en.md)
- CVE-2026-124439（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-124439.zh-TW.md) / [EN](dotnet/CVE-2026-124439.en.md)
- CVE-2026-63345（high，CVSS 8.6）— [繁中](dotnet/CVE-2026-63345.zh-TW.md) / [EN](dotnet/CVE-2026-63345.en.md)
- CVE-2026-63346（high，CVSS 8.6）— [繁中](dotnet/CVE-2026-63346.zh-TW.md) / [EN](dotnet/CVE-2026-63346.en.md)
- CVE-2026-25592（P0-if-sessionspythonplugin-used，CVSS 10.0）— [繁中](dotnet/CVE-2026-25592.zh-TW.md) / [EN](dotnet/CVE-2026-25592.en.md)
- CVE-2026-59866（P0-if-kiota-uses-untrusted-openapi，CVSS 9.3）— [繁中](dotnet/CVE-2026-59866.zh-TW.md) / [EN](dotnet/CVE-2026-59866.en.md)
- CVE-2026-59864（P0-if-kiota-uses-untrusted-openapi，CVSS 9.3）— [繁中](dotnet/CVE-2026-59864.zh-TW.md) / [EN](dotnet/CVE-2026-59864.en.md)
- CVE-2026-59865（P0-if-kiota-uses-untrusted-openapi，CVSS 9.3）— [繁中](dotnet/CVE-2026-59865.zh-TW.md) / [EN](dotnet/CVE-2026-59865.en.md)
- CVE-2026-105794（high，CVSS 9.1）— [繁中](dotnet/CVE-2026-105794.zh-TW.md) / [EN](dotnet/CVE-2026-105794.en.md)
- CVE-2026-102529（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-102529.zh-TW.md) / [EN](dotnet/CVE-2026-102529.en.md)
- CVE-2026-40324（P0-if-hot-chocolate-graphql-used，CVSS 9.1）— [繁中](dotnet/CVE-2026-40324.zh-TW.md) / [EN](dotnet/CVE-2026-40324.en.md)
- CVE-2026-45288（P0-if-marten-regconfig-takes-outside-input，CVSS 9.8）— [繁中](dotnet/CVE-2026-45288.zh-TW.md) / [EN](dotnet/CVE-2026-45288.en.md)
- CVE-2026-75513（P0-if-marten-linq-keys-take-outside-input，CVSS 9.1）— [繁中](dotnet/CVE-2026-75513.zh-TW.md) / [EN](dotnet/CVE-2026-75513.en.md)
- CVE-2026-24838（high，CVSS 9.1）— [繁中](dotnet/CVE-2026-24838.zh-TW.md) / [EN](dotnet/CVE-2026-24838.en.md)
- CVE-2026-160212（P0-if-mysqlconnector-verifyca-or-verifyfull，CVSS 9.1）— [繁中](dotnet/CVE-2026-160212.zh-TW.md) / [EN](dotnet/CVE-2026-160212.en.md)
- CVE-2026-149482（high，CVSS 7.1）— [繁中](dotnet/CVE-2026-149482.zh-TW.md) / [EN](dotnet/CVE-2026-149482.en.md)
- CVE-2026-149481（medium，CVSS 5.4）— [繁中](dotnet/CVE-2026-149481.zh-TW.md) / [EN](dotnet/CVE-2026-149481.en.md)
- CVE-2026-157030（high，CVSS 8.1）— [繁中](dotnet/CVE-2026-157030.zh-TW.md) / [EN](dotnet/CVE-2026-157030.en.md)
- CVE-2026-158274（medium，CVSS 6.9）— [繁中](dotnet/CVE-2026-158274.zh-TW.md) / [EN](dotnet/CVE-2026-158274.en.md)
- CVE-2026-50528（high，CVSS 8.2）— [繁中](dotnet/CVE-2026-50528.zh-TW.md) / [EN](dotnet/CVE-2026-50528.en.md)
- CVE-2026-47300（high，CVSS 8.8）— [繁中](dotnet/CVE-2026-47300.zh-TW.md) / [EN](dotnet/CVE-2026-47300.en.md)
- CVE-2026-47303（high，CVSS 8.8）— [繁中](dotnet/CVE-2026-47303.zh-TW.md) / [EN](dotnet/CVE-2026-47303.en.md)
- CVE-2026-56170（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-56170.zh-TW.md) / [EN](dotnet/CVE-2026-56170.en.md)
- CVE-2026-50646（high，CVSS 7.8）— [繁中](dotnet/CVE-2026-50646.zh-TW.md) / [EN](dotnet/CVE-2026-50646.en.md)
- CVE-2026-50649（high，CVSS 7.8）— [繁中](dotnet/CVE-2026-50649.zh-TW.md) / [EN](dotnet/CVE-2026-50649.en.md)
- CVE-2026-50650（high，CVSS 7.8）— [繁中](dotnet/CVE-2026-50650.zh-TW.md) / [EN](dotnet/CVE-2026-50650.en.md)
- CVE-2026-70354（high，CVSS 7.8）— [繁中](dotnet/CVE-2026-70354.zh-TW.md) / [EN](dotnet/CVE-2026-70354.en.md)
- CVE-2026-62897（high，CVSS 7.0）— [繁中](dotnet/CVE-2026-62897.zh-TW.md) / [EN](dotnet/CVE-2026-62897.en.md)
- CVE-2026-62871（high，CVSS 7.8）— [繁中](dotnet/CVE-2026-62871.zh-TW.md) / [EN](dotnet/CVE-2026-62871.en.md)
- CVE-2026-62886（high，CVSS 7.8）— [繁中](dotnet/CVE-2026-62886.zh-TW.md) / [EN](dotnet/CVE-2026-62886.en.md)
- CVE-2026-62909（high，CVSS 7.8）— [繁中](dotnet/CVE-2026-62909.zh-TW.md) / [EN](dotnet/CVE-2026-62909.en.md)
- CVE-2026-69522（high，CVSS 8.8）— [繁中](dotnet/CVE-2026-69522.zh-TW.md) / [EN](dotnet/CVE-2026-69522.en.md)
- CVE-2026-71328（high，CVSS 8.8）— [繁中](dotnet/CVE-2026-71328.zh-TW.md) / [EN](dotnet/CVE-2026-71328.en.md)
- CVE-2026-69439（high，CVSS 8.8）— [繁中](dotnet/CVE-2026-69439.zh-TW.md) / [EN](dotnet/CVE-2026-69439.en.md)
- CVE-2026-69805（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-69805.zh-TW.md) / [EN](dotnet/CVE-2026-69805.en.md)
- CVE-2026-69806（high，CVSS 7.0）— [繁中](dotnet/CVE-2026-69806.zh-TW.md) / [EN](dotnet/CVE-2026-69806.en.md)
- CVE-2026-48109（high，CVSS 8.2）— [繁中](dotnet/CVE-2026-48109.zh-TW.md) / [EN](dotnet/CVE-2026-48109.en.md)
- CVE-2026-48506（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-48506.zh-TW.md) / [EN](dotnet/CVE-2026-48506.en.md)
- CVE-2026-92707（medium，CVSS 5.3）— [繁中](dotnet/CVE-2026-92707.zh-TW.md) / [EN](dotnet/CVE-2026-92707.en.md)
- CVE-2026-160657（P0-if-papercut-smtp-8x-web-port-exposed，CVSS 9.3）— [繁中](dotnet/CVE-2026-160657.zh-TW.md) / [EN](dotnet/CVE-2026-160657.en.md)
- CVE-2026-160694（P0-if-itfoxtec-saml2-acs-accepts-get，CVSS 9.1）— [繁中](dotnet/CVE-2026-160694.zh-TW.md) / [EN](dotnet/CVE-2026-160694.en.md)
- CVE-2026-160857（high，CVSS 7.3）— [繁中](dotnet/CVE-2026-160857.zh-TW.md) / [EN](dotnet/CVE-2026-160857.en.md)
- CVE-2026-161359（high (the earlier fix 8.1.1 for CVE-2026-160657 is still affected)，CVSS 8.7）— [繁中](dotnet/CVE-2026-161359.zh-TW.md) / [EN](dotnet/CVE-2026-161359.en.md)
- CVE-2026-142198（high，CVSS 8.7）— [繁中](dotnet/CVE-2026-142198.zh-TW.md) / [EN](dotnet/CVE-2026-142198.en.md)
- CVE-2026-142199（high (CVSS 4.0 8.2; CVSS 3.1 rates it 5.9 medium)，CVSS 8.2）— [繁中](dotnet/CVE-2026-142199.zh-TW.md) / [EN](dotnet/CVE-2026-142199.en.md)
- CVE-2026-138702（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-138702.zh-TW.md) / [EN](dotnet/CVE-2026-138702.en.md)
- CVE-2026-138703（high，CVSS 7.5）— [繁中](dotnet/CVE-2026-138703.zh-TW.md) / [EN](dotnet/CVE-2026-138703.en.md)
- CVE-2026-150677（high，CVSS 8.7）— [繁中](dotnet/CVE-2026-150677.zh-TW.md) / [EN](dotnet/CVE-2026-150677.en.md)
- CVE-2026-137508（high，CVSS 8.7）— [繁中](dotnet/CVE-2026-137508.zh-TW.md) / [EN](dotnet/CVE-2026-137508.en.md)
- CVE-2026-137509（high，CVSS 8.7）— [繁中](dotnet/CVE-2026-137509.zh-TW.md) / [EN](dotnet/CVE-2026-137509.en.md)
- CVE-2026-137510（high，CVSS 8.7）— [繁中](dotnet/CVE-2026-137510.zh-TW.md) / [EN](dotnet/CVE-2026-137510.en.md)
- CVE-2026-137511（high，CVSS 7.6）— [繁中](dotnet/CVE-2026-137511.zh-TW.md) / [EN](dotnet/CVE-2026-137511.en.md)
- CVE-2026-137512（high，CVSS 8.7）— [繁中](dotnet/CVE-2026-137512.zh-TW.md) / [EN](dotnet/CVE-2026-137512.en.md)
- CVE-2026-160792（high，CVSS 8.7）— [繁中](dotnet/CVE-2026-160792.zh-TW.md) / [EN](dotnet/CVE-2026-160792.en.md)
- CVE-2026-160793（high，CVSS 8.7）— [繁中](dotnet/CVE-2026-160793.zh-TW.md) / [EN](dotnet/CVE-2026-160793.en.md)
- CVE-2026-160794（high，CVSS 8.7）— [繁中](dotnet/CVE-2026-160794.zh-TW.md) / [EN](dotnet/CVE-2026-160794.en.md)
- CVE-2026-162433（high，CVSS 8.7）— [繁中](dotnet/CVE-2026-162433.zh-TW.md) / [EN](dotnet/CVE-2026-162433.en.md)
- CVE-2026-162571（high，CVSS 8.7）— [繁中](dotnet/CVE-2026-162571.zh-TW.md) / [EN](dotnet/CVE-2026-162571.en.md)

### azure

- CVE-2026-136558（P0-if-aks-azure-policy-hostpath-used，CVSS 9.9）— [繁中](azure/CVE-2026-136558.zh-TW.md) / [EN](azure/CVE-2026-136558.en.md)
- CVE-2026-139934（P0-if-apim-classic-used，CVSS 9.8）— [繁中](azure/CVE-2026-139934.zh-TW.md) / [EN](azure/CVE-2026-139934.en.md)
- CVE-2026-145930（high，CVSS 7.8）— [繁中](azure/CVE-2026-145930.zh-TW.md) / [EN](azure/CVE-2026-145930.en.md)
- CVE-2026-20961（high，CVSS 7.2）— [繁中](azure/CVE-2026-20961.zh-TW.md) / [EN](azure/CVE-2026-20961.en.md)
- CVE-2026-150035（high，CVSS 9.9）— [繁中](azure/CVE-2026-150035.zh-TW.md) / [EN](azure/CVE-2026-150035.en.md)
- CVE-2026-153060（high，CVSS 9.9）— [繁中](azure/CVE-2026-153060.zh-TW.md) / [EN](azure/CVE-2026-153060.en.md)
- CVE-2026-153059（high，CVSS 9.6）— [繁中](azure/CVE-2026-153059.zh-TW.md) / [EN](azure/CVE-2026-153059.en.md)
- CVE-2026-153061（high，CVSS 8.5）— [繁中](azure/CVE-2026-153061.zh-TW.md) / [EN](azure/CVE-2026-153061.en.md)
- CVE-2026-126522（high (local, needs user action)，CVSS 7.8）— [繁中](azure/CVE-2026-126522.zh-TW.md) / [EN](azure/CVE-2026-126522.en.md)
- CVE-2026-98432（P0 (CVSS 9.8, unauthenticated remote code execution; relevant only to self-managed Linux VMs and AKS Linux nodes)，CVSS 9.8）— [繁中](azure/CVE-2026-98432.zh-TW.md) / [EN](azure/CVE-2026-98432.en.md)
- CVE-2026-157840（P0 (raised from high on 2027-01-01: CVSS 9.8, unauthenticated remote crash with default settings; relevant to self-managed Linux VMs and AKS Linux nodes)，CVSS 9.8）— [繁中](azure/CVE-2026-157840.zh-TW.md) / [EN](azure/CVE-2026-157840.en.md)
- NOCVE-2027-foxit-admin-console（Foxit Admin Console 遭入侵，客戶的 Entra ID 用戶端密碼外洩（無 CVE）; P0 (exploited; relevant only if Foxit Admin Console was connected to your Entra ID for directory sync or SAML SSO)）— [繁中](azure/NOCVE-2027-foxit-admin-console.zh-TW.md) / [EN](azure/NOCVE-2027-foxit-admin-console.en.md)
- CVE-2026-143152（P0 (CVSS 9.8; relevant to self-managed Linux VMs and AKS Linux nodes that use software kTLS receive or TCP_ZEROCOPY_RECEIVE)，CVSS 9.8）— [繁中](azure/CVE-2026-143152.zh-TW.md) / [EN](azure/CVE-2026-143152.en.md)
- CVE-2026-52910（P0 (CISA KEV; relevant to self-managed Linux VMs and AKS Linux nodes)，CVSS 7.8）— [繁中](azure/CVE-2026-52910.zh-TW.md) / [EN](azure/CVE-2026-52910.en.md)
- CVE-2026-46300（P0 (CISA KEV; relevant to self-managed Linux VMs and AKS Linux nodes)，CVSS 7.8）— [繁中](azure/CVE-2026-46300.zh-TW.md) / [EN](azure/CVE-2026-46300.en.md)
- CVE-2026-53266（P0 (CISA KEV; relevant to self-managed Linux VMs and AKS Linux nodes)，CVSS 8.8）— [繁中](azure/CVE-2026-53266.zh-TW.md) / [EN](azure/CVE-2026-53266.en.md)
- CVE-2025-39964（P0 (CISA KEV; relevant to self-managed Linux VMs and AKS Linux nodes)，CVSS 7.8）— [繁中](azure/CVE-2025-39964.zh-TW.md) / [EN](azure/CVE-2025-39964.en.md)
- CVE-2025-39682（P0 (CISA KEV, CVSS 9.8; relevant to self-managed Linux VMs and AKS Linux nodes)，CVSS 9.8）— [繁中](azure/CVE-2025-39682.zh-TW.md) / [EN](azure/CVE-2025-39682.en.md)
- CVE-2026-53362（P0 (CISA KEV; relevant to self-managed Linux VMs and AKS Linux nodes)，CVSS 7.8）— [繁中](azure/CVE-2026-53362.zh-TW.md) / [EN](azure/CVE-2026-53362.en.md)
- CVE-2026-31431（P0 (CISA KEV; relevant to self-managed Linux VMs and AKS Linux nodes)，CVSS 7.8）— [繁中](azure/CVE-2026-31431.zh-TW.md) / [EN](azure/CVE-2026-31431.en.md)
- CVE-2025-38352（P0 (CISA KEV; relevant to self-managed Linux VMs and AKS Linux nodes)，CVSS 7.8）— [繁中](azure/CVE-2025-38352.zh-TW.md) / [EN](azure/CVE-2025-38352.en.md)
- CVE-2026-46242（high (local privilege escalation with a public PoC; not in KEV)，CVSS 7.8）— [繁中](azure/CVE-2026-46242.zh-TW.md) / [EN](azure/CVE-2026-46242.en.md)
- NOCVE-2026-click-entra-secrets（Click（原 ClickDimensions）的 Entra ID 用戶端密碼遭濫用（無 CVE）; P0 (exploited; relevant only if Click is connected to your Dynamics 365 / Entra ID)）— [繁中](azure/NOCVE-2026-click-entra-secrets.zh-TW.md) / [EN](azure/NOCVE-2026-click-entra-secrets.en.md)
- NOCVE-2026-connectwise-cloud-backup（ConnectWise Cloud Backup（原 SkyKick）的 Microsoft 365 應用程式憑證遭濫用（無 CVE）; P0 (exploited; relevant only if your company or its MSP uses ConnectWise Cloud Backup or Cloud Management / SkyKick)）— [繁中](azure/NOCVE-2026-connectwise-cloud-backup.zh-TW.md) / [EN](azure/NOCVE-2026-connectwise-cloud-backup.en.md)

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
- CVE-2026-161211（Nu Html Checker／vnu-jar 遠端執行，GHSA-h42g-x9f9-rgvr；P0-if-nu-html-checker-run-as-service，CVSS 9.8） — [繁中](frontend-vue/CVE-2026-161211.zh-TW.md) / [EN](frontend-vue/CVE-2026-161211.en.md)
- CVE-2026-106102（P0-if-quasar-ssr-usemeta-with-user-content，CVSS 10.0）— [繁中](frontend-vue/CVE-2026-106102.zh-TW.md) / [EN](frontend-vue/CVE-2026-106102.en.md)
- CVE-2026-106446（P0-if-handlebars-compiles-untrusted-ast，CVSS 9.8）— [繁中](frontend-vue/CVE-2026-106446.zh-TW.md) / [EN](frontend-vue/CVE-2026-106446.en.md)
- CVE-2026-106445（P0-if-handlebars-renders-untrusted-templates，CVSS 9.2）— [繁中](frontend-vue/CVE-2026-106445.zh-TW.md) / [EN](frontend-vue/CVE-2026-106445.en.md)
- CVE-2026-125120（P0-if-mongoose-sanitizefilter-used，CVSS 9.8）— [繁中](frontend-vue/CVE-2026-125120.zh-TW.md) / [EN](frontend-vue/CVE-2026-125120.en.md)
- CVE-2026-107722（P0-if-fast-jwt-allows-hs256，CVSS 9.8）— [繁中](frontend-vue/CVE-2026-107722.zh-TW.md) / [EN](frontend-vue/CVE-2026-107722.en.md)
- CVE-2026-104846（P0-if-seroval-fromjson-on-untrusted-input，CVSS 9.8）— [繁中](frontend-vue/CVE-2026-104846.zh-TW.md) / [EN](frontend-vue/CVE-2026-104846.en.md)
- CVE-2026-104848（P0-if-tinypool-used-with-prototype-pollution，CVSS 9.5）— [繁中](frontend-vue/CVE-2026-104848.zh-TW.md) / [EN](frontend-vue/CVE-2026-104848.en.md)
- CVE-2026-104849（P0-if-tinypool-used-with-prototype-pollution，CVSS 9.5）— [繁中](frontend-vue/CVE-2026-104849.zh-TW.md) / [EN](frontend-vue/CVE-2026-104849.en.md)
- CVE-2026-154347（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-154347.zh-TW.md) / [EN](frontend-vue/CVE-2026-154347.en.md)
- CVE-2026-155438（high，CVSS 7.6）— [繁中](frontend-vue/CVE-2026-155438.zh-TW.md) / [EN](frontend-vue/CVE-2026-155438.en.md)
- CVE-2026-155673（high，CVSS 8.2）— [繁中](frontend-vue/CVE-2026-155673.zh-TW.md) / [EN](frontend-vue/CVE-2026-155673.en.md)
- CVE-2026-154395（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-154395.zh-TW.md) / [EN](frontend-vue/CVE-2026-154395.en.md)
- CVE-2026-145650（P0-if-pnpm-12-global-virtual-store-enabled，CVSS 10.0）— [繁中](frontend-vue/CVE-2026-145650.zh-TW.md) / [EN](frontend-vue/CVE-2026-145650.en.md)
- CVE-2026-93606（P0-if-vm2-runs-untrusted-code，CVSS 10.0）— [繁中](frontend-vue/CVE-2026-93606.zh-TW.md) / [EN](frontend-vue/CVE-2026-93606.en.md)
- CVE-2026-93603（P0-if-vm2-runs-untrusted-code，CVSS 10.0）— [繁中](frontend-vue/CVE-2026-93603.zh-TW.md) / [EN](frontend-vue/CVE-2026-93603.en.md)
- CVE-2026-150239（high，CVSS 9.2）— [繁中](frontend-vue/CVE-2026-150239.zh-TW.md) / [EN](frontend-vue/CVE-2026-150239.en.md)
- CVE-2026-110862（P0-if-better-auth-magic-link-used，CVSS 9.3）— [繁中](frontend-vue/CVE-2026-110862.zh-TW.md) / [EN](frontend-vue/CVE-2026-110862.en.md)
- CVE-2026-110864（P0-if-better-auth-oauth-proxy-used，CVSS 9.1）— [繁中](frontend-vue/CVE-2026-110864.zh-TW.md) / [EN](frontend-vue/CVE-2026-110864.en.md)
- CVE-2026-121802（P0-if-better-auth-expo-used，CVSS 9.1）— [繁中](frontend-vue/CVE-2026-121802.zh-TW.md) / [EN](frontend-vue/CVE-2026-121802.en.md)
- CVE-2026-102422（P0-if-shell-quote-quotes-parsed-untrusted-input，CVSS 9.2）— [繁中](frontend-vue/CVE-2026-102422.zh-TW.md) / [EN](frontend-vue/CVE-2026-102422.en.md)
- CVE-2026-102828（P0-if-simple-git-takes-untrusted-config，CVSS 9.2）— [繁中](frontend-vue/CVE-2026-102828.zh-TW.md) / [EN](frontend-vue/CVE-2026-102828.en.md)
- CVE-2026-102829（P0-if-simple-git-forwards-untrusted-env，CVSS 9.2）— [繁中](frontend-vue/CVE-2026-102829.zh-TW.md) / [EN](frontend-vue/CVE-2026-102829.en.md)
- CVE-2026-102992（P0-if-piscina-with-prototype-pollution，CVSS 9.2）— [繁中](frontend-vue/CVE-2026-102992.zh-TW.md) / [EN](frontend-vue/CVE-2026-102992.en.md)
- GHSA-jhmh-wq24-gp3p（Vercel eve 遠端執行，尚無 CVE；P0-if-eve-self-hosted，CVSS 9.3）— [繁中](frontend-vue/GHSA-jhmh-wq24-gp3p.zh-TW.md) / [EN](frontend-vue/GHSA-jhmh-wq24-gp3p.en.md)
- CVE-2026-159417（Convex Auth 簡訊登入帳號接管；P0-if-convex-auth-v1-used，CVSS 9.3）— [繁中](frontend-vue/CVE-2026-159417.zh-TW.md) / [EN](frontend-vue/CVE-2026-159417.en.md)
- CVE-2026-159420（Convex Auth 登入次數限制繞過；P0-if-convex-auth-v1-used，CVSS 9.1）— [繁中](frontend-vue/CVE-2026-159420.zh-TW.md) / [EN](frontend-vue/CVE-2026-159420.en.md)
- CVE-2026-159421（Convex Auth 驗證碼暴力猜測；P0-if-convex-auth-v1-used，CVSS 9.1）— [繁中](frontend-vue/CVE-2026-159421.zh-TW.md) / [EN](frontend-vue/CVE-2026-159421.en.md)
- CVE-2026-144776（high，CVSS 8.1）— [繁中](frontend-vue/CVE-2026-144776.zh-TW.md) / [EN](frontend-vue/CVE-2026-144776.en.md)
- CVE-2026-137058（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-137058.zh-TW.md) / [EN](frontend-vue/CVE-2026-137058.en.md)
- CVE-2026-134322（high，CVSS 8.1）— [繁中](frontend-vue/CVE-2026-134322.zh-TW.md) / [EN](frontend-vue/CVE-2026-134322.en.md)
- GHSA-3p9h-f68w-m6fx（keyv／cacheable npm 蠕蟲，尚無 CVE；P0-if-malicious-versions-installed）— [繁中](frontend-vue/GHSA-3p9h-f68w-m6fx.zh-TW.md) / [EN](frontend-vue/GHSA-3p9h-f68w-m6fx.en.md)
- CVE-2026-45321（P0-if-malicious-versions-installed，CVSS 9.6）— [繁中](frontend-vue/CVE-2026-45321.zh-TW.md) / [EN](frontend-vue/CVE-2026-45321.en.md)
- GHSA-fw8c-xr5c-95f9（axios npm 遭植入 1.14.1、0.30.4，尚無 CVE；P0-if-malicious-versions-installed）— [繁中](frontend-vue/GHSA-fw8c-xr5c-95f9.zh-TW.md) / [EN](frontend-vue/GHSA-fw8c-xr5c-95f9.en.md)
- GHSA-5jj9-3vg7-7785（AsyncAPI npm 遭植入 Miasma RAT，尚無 CVE；P0-if-malicious-versions-installed）— [繁中](frontend-vue/GHSA-5jj9-3vg7-7785.zh-TW.md) / [EN](frontend-vue/GHSA-5jj9-3vg7-7785.en.md)
- CVE-2025-54313（P0-if-malicious-versions-installed-on-windows，CVSS 7.5）— [繁中](frontend-vue/CVE-2025-54313.zh-TW.md) / [EN](frontend-vue/CVE-2025-54313.en.md)
- CVE-2026-101894（P0-if-untrusted-archives-extracted，CVSS 9.1）— [繁中](frontend-vue/CVE-2026-101894.zh-TW.md) / [EN](frontend-vue/CVE-2026-101894.en.md)
- CVE-2026-100721（P0-if-vm2-nodevm-custom-resolver-used，CVSS 9.5）— [繁中](frontend-vue/CVE-2026-100721.zh-TW.md) / [EN](frontend-vue/CVE-2026-100721.en.md)
- CVE-2025-31125（high，CVSS 5.3）— [繁中](frontend-vue/CVE-2025-31125.zh-TW.md) / [EN](frontend-vue/CVE-2025-31125.en.md)
- CVE-2026-103922（P0-if-capacitor-app-used，CVSS 9.3）— [繁中](frontend-vue/CVE-2026-103922.zh-TW.md) / [EN](frontend-vue/CVE-2026-103922.en.md)
- CVE-2026-114139（P0-if-sentry-nextjs-tunnelroute-used，CVSS 9.1）— [繁中](frontend-vue/CVE-2026-114139.zh-TW.md) / [EN](frontend-vue/CVE-2026-114139.en.md)
- CVE-2026-102989（P0-if-tanstack-start-used，CVSS 9.3）— [繁中](frontend-vue/CVE-2026-102989.zh-TW.md) / [EN](frontend-vue/CVE-2026-102989.en.md)
- CVE-2026-42994（P0-if-malicious-version-installed，CVSS 8.8）— [繁中](frontend-vue/CVE-2026-42994.zh-TW.md) / [EN](frontend-vue/CVE-2026-42994.en.md)
- GHSA-9ppg-jx86-fqw7（cline 2.3.0 未授權發布、會安裝 openclaw，尚無 CVE；high）— [繁中](frontend-vue/GHSA-9ppg-jx86-fqw7.zh-TW.md) / [EN](frontend-vue/GHSA-9ppg-jx86-fqw7.en.md)
- CVE-2026-125119（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-125119.zh-TW.md) / [EN](frontend-vue/CVE-2026-125119.en.md)
- CVE-2026-142597（medium，CVSS 6.5）— [繁中](frontend-vue/CVE-2026-142597.zh-TW.md) / [EN](frontend-vue/CVE-2026-142597.en.md)
- CVE-2026-140003（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-140003.zh-TW.md) / [EN](frontend-vue/CVE-2026-140003.en.md)
- CVE-2026-85393（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-85393.zh-TW.md) / [EN](frontend-vue/CVE-2026-85393.en.md)
- CVE-2026-39364（P0-if-vite-dev-server-exposed，CVSS 8.2）— [繁中](frontend-vue/CVE-2026-39364.zh-TW.md) / [EN](frontend-vue/CVE-2026-39364.en.md)
- CVE-2026-39363（high，CVSS 8.2）— [繁中](frontend-vue/CVE-2026-39363.zh-TW.md) / [EN](frontend-vue/CVE-2026-39363.en.md)
- CVE-2026-118662（medium，CVSS 6.9）— [繁中](frontend-vue/CVE-2026-118662.zh-TW.md) / [EN](frontend-vue/CVE-2026-118662.en.md)
- CVE-2026-71319（P0-if-nuxt-devtools-used，CVSS 9.6）— [繁中](frontend-vue/CVE-2026-71319.zh-TW.md) / [EN](frontend-vue/CVE-2026-71319.en.md)
- CVE-2026-71320（P0-if-nuxt-runtimecompiler-enabled，CVSS 8.1）— [繁中](frontend-vue/CVE-2026-71320.zh-TW.md) / [EN](frontend-vue/CVE-2026-71320.en.md)
- CVE-2026-71315（P0-if-nuxt-routerules-appmiddleware-auth，CVSS 8.2）— [繁中](frontend-vue/CVE-2026-71315.zh-TW.md) / [EN](frontend-vue/CVE-2026-71315.en.md)
- CVE-2026-53721（high，CVSS 8.8）— [繁中](frontend-vue/CVE-2026-53721.zh-TW.md) / [EN](frontend-vue/CVE-2026-53721.en.md)
- CVE-2026-71314（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-71314.zh-TW.md) / [EN](frontend-vue/CVE-2026-71314.en.md)
- CVE-2026-108551（P0-if-untrusted-openapi-docs-used，CVSS 9.3）— [繁中](frontend-vue/CVE-2026-108551.zh-TW.md) / [EN](frontend-vue/CVE-2026-108551.en.md)
- CVE-2021-48010（P0-if-find-process-pid-takes-outside-input，CVSS 9.3）— [繁中](frontend-vue/CVE-2021-48010.zh-TW.md) / [EN](frontend-vue/CVE-2021-48010.en.md)
- CVE-2026-158338（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-158338.zh-TW.md) / [EN](frontend-vue/CVE-2026-158338.en.md)
- CVE-2023-54430（P0-if-node-eventsource-with-options，CVSS 9.1）— [繁中](frontend-vue/CVE-2023-54430.zh-TW.md) / [EN](frontend-vue/CVE-2023-54430.en.md)
- CVE-2026-160211（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-160211.zh-TW.md) / [EN](frontend-vue/CVE-2026-160211.en.md)
- CVE-2026-160132（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-160132.zh-TW.md) / [EN](frontend-vue/CVE-2026-160132.en.md)
- CVE-2023-54429（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2023-54429.zh-TW.md) / [EN](frontend-vue/CVE-2023-54429.en.md)
- CVE-2022-51037（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2022-51037.zh-TW.md) / [EN](frontend-vue/CVE-2022-51037.en.md)
- GHSA-2w6w-qxwv-qv2q（AntV／echarts-for-react npm 遭植入 Mini Shai-Hulud; P0-if-malicious-version-installed）— [繁中](frontend-vue/GHSA-2w6w-qxwv-qv2q.zh-TW.md) / [EN](frontend-vue/GHSA-2w6w-qxwv-qv2q.en.md)
- GHSA-pvh2-rg5g-69v7（node-ipc npm 惡意版本; P0-if-malicious-version-installed）— [繁中](frontend-vue/GHSA-pvh2-rg5g-69v7.zh-TW.md) / [EN](frontend-vue/GHSA-pvh2-rg5g-69v7.en.md)
- GHSA-54pg-9963-v8vg（P0-if-malicious-version-installed，CVSS 9.3）— [繁中](frontend-vue/GHSA-54pg-9963-v8vg.zh-TW.md) / [EN](frontend-vue/GHSA-54pg-9963-v8vg.en.md)
- CVE-2026-124078（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-124078.zh-TW.md) / [EN](frontend-vue/CVE-2026-124078.en.md)
- GHSA-p5vf-pjf5-ggj3（P0-if-nuxt-image-ipx-on-server，CVSS 8.1）— [繁中](frontend-vue/GHSA-p5vf-pjf5-ggj3.zh-TW.md) / [EN](frontend-vue/GHSA-p5vf-pjf5-ggj3.en.md)
- GHSA-qf89-6xm4-66wm（P0-if-nuxt-image-ipx-on-server，CVSS 8.1）— [繁中](frontend-vue/GHSA-qf89-6xm4-66wm.zh-TW.md) / [EN](frontend-vue/GHSA-qf89-6xm4-66wm.en.md)
- CVE-2026-114111（P0-if-sharp-decodes-untrusted-svg-on-linux，CVSS 8.9）— [繁中](frontend-vue/CVE-2026-114111.zh-TW.md) / [EN](frontend-vue/CVE-2026-114111.en.md)
- CVE-2026-114113（high，CVSS 8.4）— [繁中](frontend-vue/CVE-2026-114113.zh-TW.md) / [EN](frontend-vue/CVE-2026-114113.en.md)
- GHSA-2jwj-r853-cwhh（art-template npm 惡意版本（瀏覽器版）; high）— [繁中](frontend-vue/GHSA-2jwj-r853-cwhh.zh-TW.md) / [EN](frontend-vue/GHSA-2jwj-r853-cwhh.en.md)
- CVE-2026-159427（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-159427.zh-TW.md) / [EN](frontend-vue/CVE-2026-159427.en.md)
- CVE-2026-152866（high，CVSS 8.3）— [繁中](frontend-vue/CVE-2026-152866.zh-TW.md) / [EN](frontend-vue/CVE-2026-152866.en.md)
- CVE-2026-159416（medium，CVSS 6.9）— [繁中](frontend-vue/CVE-2026-159416.zh-TW.md) / [EN](frontend-vue/CVE-2026-159416.en.md)
- CVE-2026-102650（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-102650.zh-TW.md) / [EN](frontend-vue/CVE-2026-102650.en.md)
- CVE-2026-86253（high，CVSS 8.2）— [繁中](frontend-vue/CVE-2026-86253.zh-TW.md) / [EN](frontend-vue/CVE-2026-86253.en.md)
- CVE-2026-63671（high，CVSS 8.1）— [繁中](frontend-vue/CVE-2026-63671.zh-TW.md) / [EN](frontend-vue/CVE-2026-63671.en.md)
- CVE-2026-116576（high，CVSS 7.8）— [繁中](frontend-vue/CVE-2026-116576.zh-TW.md) / [EN](frontend-vue/CVE-2026-116576.en.md)
- CVE-2026-134316（P0-if-better-auth-electron-plugin-registered，CVSS 8.6）— [繁中](frontend-vue/CVE-2026-134316.zh-TW.md) / [EN](frontend-vue/CVE-2026-134316.en.md)
- CVE-2026-53512（P0-if-legacy-oidc-or-mcp-plugin，CVSS 9.1）— [繁中](frontend-vue/CVE-2026-53512.zh-TW.md) / [EN](frontend-vue/CVE-2026-53512.en.md)
- CVE-2026-53513（P0-if-better-auth-sso-plugin，CVSS 9.6）— [繁中](frontend-vue/CVE-2026-53513.zh-TW.md) / [EN](frontend-vue/CVE-2026-53513.en.md)
- CVE-2026-53516（high，CVSS 8.3）— [繁中](frontend-vue/CVE-2026-53516.zh-TW.md) / [EN](frontend-vue/CVE-2026-53516.en.md)
- CVE-2026-67327（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-67327.zh-TW.md) / [EN](frontend-vue/CVE-2026-67327.en.md)
- CVE-2026-67328（high，CVSS 8.6）— [繁中](frontend-vue/CVE-2026-67328.zh-TW.md) / [EN](frontend-vue/CVE-2026-67328.en.md)
- CVE-2026-80192（high，CVSS 8.6）— [繁中](frontend-vue/CVE-2026-80192.zh-TW.md) / [EN](frontend-vue/CVE-2026-80192.en.md)
- CVE-2026-134312（high，CVSS 7.4）— [繁中](frontend-vue/CVE-2026-134312.zh-TW.md) / [EN](frontend-vue/CVE-2026-134312.en.md)
- GHSA-cxc9-87g6-qrj9（@wppconnect-team/wppconnect npm 惡意版本; high）— [繁中](frontend-vue/GHSA-cxc9-87g6-qrj9.zh-TW.md) / [EN](frontend-vue/GHSA-cxc9-87g6-qrj9.en.md)
- GHSA-h4r5-vmch-5qgh（@wppconnect/server npm 惡意版本; high）— [繁中](frontend-vue/GHSA-h4r5-vmch-5qgh.zh-TW.md) / [EN](frontend-vue/GHSA-h4r5-vmch-5qgh.en.md)
- CVE-2026-160626（high，CVSS 8.3）— [繁中](frontend-vue/CVE-2026-160626.zh-TW.md) / [EN](frontend-vue/CVE-2026-160626.en.md)
- GHSA-hh7j-5m3j-23pf（@ethersphere/bee-js npm 套件遭植入，13.3.0; high）— [繁中](frontend-vue/GHSA-hh7j-5m3j-23pf.zh-TW.md) / [EN](frontend-vue/GHSA-hh7j-5m3j-23pf.en.md)
- CVE-2026-160574（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-160574.zh-TW.md) / [EN](frontend-vue/CVE-2026-160574.en.md)
- CVE-2026-139877（P0 (CVSS ≥ 9.0, unauthenticated, popular npm package; relevant only when MySQL runs with NO_BACKSLASH_ESCAPES)，CVSS 9.1）— [繁中](frontend-vue/CVE-2026-139877.zh-TW.md) / [EN](frontend-vue/CVE-2026-139877.en.md)
- CVE-2026-161164（high，CVSS 7.4）— [繁中](frontend-vue/CVE-2026-161164.zh-TW.md) / [EN](frontend-vue/CVE-2026-161164.en.md)
- CVE-2026-159117（high，CVSS 7.4）— [繁中](frontend-vue/CVE-2026-159117.zh-TW.md) / [EN](frontend-vue/CVE-2026-159117.en.md)
- CVE-2026-161320（high，CVSS 7.4）— [繁中](frontend-vue/CVE-2026-161320.zh-TW.md) / [EN](frontend-vue/CVE-2026-161320.en.md)
- CVE-2026-161304（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-161304.zh-TW.md) / [EN](frontend-vue/CVE-2026-161304.en.md)
- CVE-2026-161291（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-161291.zh-TW.md) / [EN](frontend-vue/CVE-2026-161291.en.md)
- CVE-2026-161292（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-161292.zh-TW.md) / [EN](frontend-vue/CVE-2026-161292.en.md)
- CVE-2026-95856（high，CVSS 9.5）— [繁中](frontend-vue/CVE-2026-95856.zh-TW.md) / [EN](frontend-vue/CVE-2026-95856.en.md)
- CVE-2026-95855（high，CVSS 9.0）— [繁中](frontend-vue/CVE-2026-95855.zh-TW.md) / [EN](frontend-vue/CVE-2026-95855.en.md)
- CVE-2026-95858（high，CVSS 9.0）— [繁中](frontend-vue/CVE-2026-95858.zh-TW.md) / [EN](frontend-vue/CVE-2026-95858.en.md)
- CVE-2026-161319（high，CVSS 7.4）— [繁中](frontend-vue/CVE-2026-161319.zh-TW.md) / [EN](frontend-vue/CVE-2026-161319.en.md)
- CVE-2026-145165（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-145165.zh-TW.md) / [EN](frontend-vue/CVE-2026-145165.en.md)
- CVE-2026-145164（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-145164.zh-TW.md) / [EN](frontend-vue/CVE-2026-145164.en.md)
- CVE-2026-150442（high，CVSS 8.2）— [繁中](frontend-vue/CVE-2026-150442.zh-TW.md) / [EN](frontend-vue/CVE-2026-150442.en.md)
- CVE-2026-59873（P0 (CVSS ≥ 9.0, unauthenticated, popular npm package; relevant only when a server or CI job extracts untrusted tarballs with node-tar)，CVSS 9.2）— [繁中](frontend-vue/CVE-2026-59873.zh-TW.md) / [EN](frontend-vue/CVE-2026-59873.en.md)
- CVE-2026-140249（high，CVSS 7.2）— [繁中](frontend-vue/CVE-2026-140249.zh-TW.md) / [EN](frontend-vue/CVE-2026-140249.en.md)
- CVE-2026-140233（high，CVSS 7.2）— [繁中](frontend-vue/CVE-2026-140233.zh-TW.md) / [EN](frontend-vue/CVE-2026-140233.en.md)
- CVE-2026-140239（high，CVSS 7.2）— [繁中](frontend-vue/CVE-2026-140239.zh-TW.md) / [EN](frontend-vue/CVE-2026-140239.en.md)
- CVE-2026-140240（high，CVSS 7.1）— [繁中](frontend-vue/CVE-2026-140240.zh-TW.md) / [EN](frontend-vue/CVE-2026-140240.en.md)
- CVE-2026-140242（high，CVSS 7.1）— [繁中](frontend-vue/CVE-2026-140242.zh-TW.md) / [EN](frontend-vue/CVE-2026-140242.en.md)
- CVE-2026-69240（P0 (CVSS ≥ 9.0, unauthenticated, popular npm package; relevant only when Sequelize connects to an Oracle database)，CVSS 9.8）— [繁中](frontend-vue/CVE-2026-69240.zh-TW.md) / [EN](frontend-vue/CVE-2026-69240.en.md)
- CVE-2026-134164（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-134164.zh-TW.md) / [EN](frontend-vue/CVE-2026-134164.en.md)
- CVE-2026-81735（high (scores 10.0 with exploitation claims, but the packages are niche; moves to P0 if the team uses them)，CVSS 10.0）— [繁中](frontend-vue/CVE-2026-81735.zh-TW.md) / [EN](frontend-vue/CVE-2026-81735.en.md)
- CVE-2026-160880（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-160880.zh-TW.md) / [EN](frontend-vue/CVE-2026-160880.en.md)
- CVE-2026-161566（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-161566.zh-TW.md) / [EN](frontend-vue/CVE-2026-161566.en.md)
- CVE-2026-161886（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-161886.zh-TW.md) / [EN](frontend-vue/CVE-2026-161886.en.md)
- CVE-2026-82515（high (scores 9.3 / 9.8, but a niche tool with about 1,100 weekly downloads per the scan routine; moves to P0 if the team uses it)，CVSS 9.3）— [繁中](frontend-vue/CVE-2026-82515.zh-TW.md) / [EN](frontend-vue/CVE-2026-82515.en.md)
- CVE-2026-162148（P0 (CVSS ≥ 9.0, popular npm package; relevant only with a shared agent where some request sets rejectUnauthorized to false, and the attacker must be able to intercept traffic)，CVSS 9.1）— [繁中](frontend-vue/CVE-2026-162148.zh-TW.md) / [EN](frontend-vue/CVE-2026-162148.en.md)
- CVE-2026-162146（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-162146.zh-TW.md) / [EN](frontend-vue/CVE-2026-162146.en.md)
- CVE-2026-162147（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-162147.zh-TW.md) / [EN](frontend-vue/CVE-2026-162147.en.md)
- CVE-2026-162149（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-162149.zh-TW.md) / [EN](frontend-vue/CVE-2026-162149.en.md)
- CVE-2026-162048（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-162048.zh-TW.md) / [EN](frontend-vue/CVE-2026-162048.en.md)
- CVE-2026-162092（high，CVSS 7.1）— [繁中](frontend-vue/CVE-2026-162092.zh-TW.md) / [EN](frontend-vue/CVE-2026-162092.en.md)
- CVE-2026-162110（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-162110.zh-TW.md) / [EN](frontend-vue/CVE-2026-162110.en.md)
- CVE-2026-162119（high，CVSS 7.8）— [繁中](frontend-vue/CVE-2026-162119.zh-TW.md) / [EN](frontend-vue/CVE-2026-162119.en.md)
- CVE-2026-162142（high，CVSS 7.8）— [繁中](frontend-vue/CVE-2026-162142.zh-TW.md) / [EN](frontend-vue/CVE-2026-162142.en.md)
- CVE-2026-162169（high，CVSS 7.8）— [繁中](frontend-vue/CVE-2026-162169.zh-TW.md) / [EN](frontend-vue/CVE-2026-162169.en.md)
- CVE-2026-162180（high，CVSS 7.8）— [繁中](frontend-vue/CVE-2026-162180.zh-TW.md) / [EN](frontend-vue/CVE-2026-162180.en.md)
- CVE-2026-161288（high，CVSS 7.4）— [繁中](frontend-vue/CVE-2026-161288.zh-TW.md) / [EN](frontend-vue/CVE-2026-161288.en.md)
- CVE-2026-161290（high，CVSS 7.4）— [繁中](frontend-vue/CVE-2026-161290.zh-TW.md) / [EN](frontend-vue/CVE-2026-161290.en.md)
- CVE-2026-161318（high，CVSS 7.4）— [繁中](frontend-vue/CVE-2026-161318.zh-TW.md) / [EN](frontend-vue/CVE-2026-161318.en.md)
- CVE-2026-161284（high，CVSS 7.4）— [繁中](frontend-vue/CVE-2026-161284.zh-TW.md) / [EN](frontend-vue/CVE-2026-161284.en.md)
- CVE-2026-161286（high，CVSS 7.4）— [繁中](frontend-vue/CVE-2026-161286.zh-TW.md) / [EN](frontend-vue/CVE-2026-161286.en.md)
- CVE-2026-161287（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-161287.zh-TW.md) / [EN](frontend-vue/CVE-2026-161287.en.md)
- CVE-2026-162118（high，CVSS 7.0）— [繁中](frontend-vue/CVE-2026-162118.zh-TW.md) / [EN](frontend-vue/CVE-2026-162118.en.md)
- CVE-2026-162103（high，CVSS 8.1）— [繁中](frontend-vue/CVE-2026-162103.zh-TW.md) / [EN](frontend-vue/CVE-2026-162103.en.md)
- CVE-2026-159083（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-159083.zh-TW.md) / [EN](frontend-vue/CVE-2026-159083.en.md)
- CVE-2026-162429（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-162429.zh-TW.md) / [EN](frontend-vue/CVE-2026-162429.en.md)
- CVE-2026-162251（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-162251.zh-TW.md) / [EN](frontend-vue/CVE-2026-162251.en.md)
- CVE-2026-162252（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-162252.zh-TW.md) / [EN](frontend-vue/CVE-2026-162252.en.md)
- CVE-2026-162253（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-162253.zh-TW.md) / [EN](frontend-vue/CVE-2026-162253.en.md)
- CVE-2026-162278（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-162278.zh-TW.md) / [EN](frontend-vue/CVE-2026-162278.en.md)
- CVE-2026-162573（high (CVSS 4.0 8.2; CVSS 3.1 rates it 5.9 medium)，CVSS 8.2）— [繁中](frontend-vue/CVE-2026-162573.zh-TW.md) / [EN](frontend-vue/CVE-2026-162573.en.md)
- CVE-2026-162250（high，CVSS 7.5）— [繁中](frontend-vue/CVE-2026-162250.zh-TW.md) / [EN](frontend-vue/CVE-2026-162250.en.md)
- CVE-2026-162582（high (CVSS 4.0 7.1; CVSS 3.1 rates it 6.5 medium; needs a login)，CVSS 7.1）— [繁中](frontend-vue/CVE-2026-162582.zh-TW.md) / [EN](frontend-vue/CVE-2026-162582.en.md)
- CVE-2026-61462（high (scores 9.2, but relevant only when the team runs this GitLab MCP server; moves to P0 if the team uses it)，CVSS 9.2）— [繁中](frontend-vue/CVE-2026-61462.zh-TW.md) / [EN](frontend-vue/CVE-2026-61462.en.md)
- CVE-2026-163645（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-163645.zh-TW.md) / [EN](frontend-vue/CVE-2026-163645.en.md)
- CVE-2026-163694（high (needs a developer to open a malicious page)，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-163694.zh-TW.md) / [EN](frontend-vue/CVE-2026-163694.en.md)
- CVE-2026-163744（high，CVSS 8.7）— [繁中](frontend-vue/CVE-2026-163744.zh-TW.md) / [EN](frontend-vue/CVE-2026-163744.en.md)
- CVE-2026-163746（high (CVSS 4.0 8.2; CVSS 3.1 rates it 5.9 medium)，CVSS 8.2）— [繁中](frontend-vue/CVE-2026-163746.zh-TW.md) / [EN](frontend-vue/CVE-2026-163746.en.md)
- CVE-2026-163905（high (CVSS 9.3, but niche, about 10,000 weekly downloads per the scan routine; P0 if the team uses NocoBase)，CVSS 9.3）— [繁中](frontend-vue/CVE-2026-163905.zh-TW.md) / [EN](frontend-vue/CVE-2026-163905.en.md)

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
- CVE-2026-133949（P0，CVSS 9.3）— [繁中](python/CVE-2026-133949.zh-TW.md) / [EN](python/CVE-2026-133949.en.md)
- CVE-2026-155725（high，CVSS 7.5）— [繁中](python/CVE-2026-155725.zh-TW.md) / [EN](python/CVE-2026-155725.en.md)
- CVE-2026-155940（medium-auth-bypass-risk，CVSS 4.8）— [繁中](python/CVE-2026-155940.zh-TW.md) / [EN](python/CVE-2026-155940.en.md)
- CVE-2026-156183（high，CVSS 7.5）— [繁中](python/CVE-2026-156183.zh-TW.md) / [EN](python/CVE-2026-156183.en.md)
- CVE-2026-149818（P0-if-grpc-aio-server-used，CVSS 9.2）— [繁中](python/CVE-2026-149818.zh-TW.md) / [EN](python/CVE-2026-149818.en.md)
- CVE-2026-112900（P0-if-pillow-opens-eps-with-ghostscript，CVSS 9.2）— [繁中](python/CVE-2026-112900.zh-TW.md) / [EN](python/CVE-2026-112900.en.md)
- CVE-2026-112398（P0-if-pillow-opens-untrusted-fpx-with-olefile，CVSS 9.2）— [繁中](python/CVE-2026-112398.zh-TW.md) / [EN](python/CVE-2026-112398.en.md)
- CVE-2026-112403（P0-if-pillow-thumbnails-untrusted-jpeg，CVSS 9.2）— [繁中](python/CVE-2026-112403.zh-TW.md) / [EN](python/CVE-2026-112403.en.md)
- CVE-2026-112393（P0-if-pillow-saves-compressed-tiff-to-bytesio，CVSS 9.2）— [繁中](python/CVE-2026-112393.zh-TW.md) / [EN](python/CVE-2026-112393.en.md)
- CVE-2026-96639（P0-if-pillow-opens-untrusted-images，CVSS 9.8）— [繁中](python/CVE-2026-96639.zh-TW.md) / [EN](python/CVE-2026-96639.en.md)
- CVE-2026-116692（P0-if-mlflow-server-exposed，CVSS 9.8）— [繁中](python/CVE-2026-116692.zh-TW.md) / [EN](python/CVE-2026-116692.en.md)
- CVE-2026-114612（P0-if-litellm-proxy-used，CVSS 9.9）— [繁中](python/CVE-2026-114612.zh-TW.md) / [EN](python/CVE-2026-114612.en.md)
- CVE-2026-86600（high，CVSS 8.2）— [繁中](python/CVE-2026-86600.zh-TW.md) / [EN](python/CVE-2026-86600.en.md)
- CVE-2026-150361（high，CVSS 8.2）— [繁中](python/CVE-2026-150361.zh-TW.md) / [EN](python/CVE-2026-150361.en.md)
- CVE-2026-141598（high，CVSS 8.2）— [繁中](python/CVE-2026-141598.zh-TW.md) / [EN](python/CVE-2026-141598.en.md)
- CVE-2026-14284（P0-if-keras-loads-untrusted-model-configs，CVSS 9.8）— [繁中](python/CVE-2026-14284.zh-TW.md) / [EN](python/CVE-2026-14284.en.md)
- CVE-2026-96760（P0-if-authlib-jws-json-used，CVSS 9.8）— [繁中](python/CVE-2026-96760.zh-TW.md) / [EN](python/CVE-2026-96760.en.md)
- CVE-2026-63374（P0-if-anyio-tls-to-idn-hosts，CVSS 9.3）— [繁中](python/CVE-2026-63374.zh-TW.md) / [EN](python/CVE-2026-63374.en.md)
- CVE-2026-155328（high，CVSS 7.5）— [繁中](python/CVE-2026-155328.zh-TW.md) / [EN](python/CVE-2026-155328.en.md)
- GHSA-6vh8-p8w5-5x5q（high，惡意套件，尚無 CVE）— [繁中](python/GHSA-6vh8-p8w5-5x5q.zh-TW.md) / [EN](python/GHSA-6vh8-p8w5-5x5q.en.md)
- CVE-2026-85925（high，CVSS 8.2）— [繁中](python/CVE-2026-85925.zh-TW.md) / [EN](python/CVE-2026-85925.en.md)
- GHSA-5mg7-485q-xm76（LiteLLM PyPI 遭植入 1.82.7、1.82.8（TeamPCP），尚無 CVE；P0-if-malicious-versions-installed）— [繁中](python/GHSA-5mg7-485q-xm76.zh-TW.md) / [EN](python/GHSA-5mg7-485q-xm76.en.md)
- GHSA-955r-262c-33jc（telnyx PyPI 遭植入 4.87.1、4.87.2（TeamPCP），尚無 CVE；P0-if-malicious-versions-installed）— [繁中](python/GHSA-955r-262c-33jc.zh-TW.md) / [EN](python/GHSA-955r-262c-33jc.en.md)
- CVE-2026-102268（P0-if-pyjwt-mixes-hmac-and-asymmetric-algorithms，CVSS 9.1）— [繁中](python/CVE-2026-102268.zh-TW.md) / [EN](python/CVE-2026-102268.en.md)
- CVE-2026-110858（P0-if-gitpython-pull-refspec-is-externally-controlled，CVSS 9.2）— [繁中](python/CVE-2026-110858.zh-TW.md) / [EN](python/CVE-2026-110858.en.md)
- CVE-2026-48710（P0-if-starlette-path-based-auth-used，CVSS 6.5）— [繁中](python/CVE-2026-48710.zh-TW.md) / [EN](python/CVE-2026-48710.en.md)
- CVE-2026-59822（P0-if-litellm-proxy-used，CVSS 8.8）— [繁中](python/CVE-2026-59822.zh-TW.md) / [EN](python/CVE-2026-59822.en.md)
- CVE-2026-96620（P0-if-agent-sdk-resume-takes-untrusted-input，CVSS 9.2）— [繁中](python/CVE-2026-96620.zh-TW.md) / [EN](python/CVE-2026-96620.en.md)
- CVE-2026-114053（P0-if-vllm-trust-remote-code-used，CVSS 9.2）— [繁中](python/CVE-2026-114053.zh-TW.md) / [EN](python/CVE-2026-114053.en.md)
- CVE-2026-77244（P0-if-mcp-atlassian-http-transport-used，CVSS 10.0）— [繁中](python/CVE-2026-77244.zh-TW.md) / [EN](python/CVE-2026-77244.en.md)
- CVE-2025-62593（P0-if-ray-used-on-developer-machines，CVSS 9.4）— [繁中](python/CVE-2025-62593.zh-TW.md) / [EN](python/CVE-2025-62593.en.md)
- CVE-2026-134019（P0-if-untrusted-hdf5-files-opened，CVSS 9.8）— [繁中](python/CVE-2026-134019.zh-TW.md) / [EN](python/CVE-2026-134019.en.md)
- CVE-2026-123859（high，CVSS 8.1）— [繁中](python/CVE-2026-123859.zh-TW.md) / [EN](python/CVE-2026-123859.en.md)
- CVE-2026-159622（high，CVSS 8.2）— [繁中](python/CVE-2026-159622.zh-TW.md) / [EN](python/CVE-2026-159622.en.md)
- CVE-2026-12075（high，CVSS 8.6）— [繁中](python/CVE-2026-12075.zh-TW.md) / [EN](python/CVE-2026-12075.en.md)
- CVE-2026-145673（high，CVSS 8.1）— [繁中](python/CVE-2026-145673.zh-TW.md) / [EN](python/CVE-2026-145673.en.md)
- CVE-2026-149929（high，CVSS 8.9）— [繁中](python/CVE-2026-149929.zh-TW.md) / [EN](python/CVE-2026-149929.en.md)
- CVE-2026-144304（P0-if-traffic-can-be-intercepted，CVSS 9.1）— [繁中](python/CVE-2026-144304.zh-TW.md) / [EN](python/CVE-2026-144304.en.md)
- CVE-2026-115557（P0-if-traffic-can-be-intercepted，CVSS 9.4）— [繁中](python/CVE-2026-115557.zh-TW.md) / [EN](python/CVE-2026-115557.en.md)
- GHSA-hq85-5cpj-mr62（uv 內建 CA 清單仍含 emSign ECC Root CA - G3; high）— [繁中](python/GHSA-hq85-5cpj-mr62.zh-TW.md) / [EN](python/GHSA-hq85-5cpj-mr62.en.md)
- CVE-2026-26030（P0-if-inmemoryvectorstore-used，CVSS 10.0）— [繁中](python/CVE-2026-26030.zh-TW.md) / [EN](python/CVE-2026-26030.en.md)
- CVE-2026-63471（high，CVSS 9.3）— [繁中](python/CVE-2026-63471.zh-TW.md) / [EN](python/CVE-2026-63471.en.md)
- CVE-2026-63469（high，CVSS 9.3）— [繁中](python/CVE-2026-63469.zh-TW.md) / [EN](python/CVE-2026-63469.en.md)
- CVE-2026-63470（high，CVSS 9.3）— [繁中](python/CVE-2026-63470.zh-TW.md) / [EN](python/CVE-2026-63470.en.md)
- CVE-2026-152979（P0-if-mcp-atlassian-sse-exposed，CVSS 10.0）— [繁中](python/CVE-2026-152979.zh-TW.md) / [EN](python/CVE-2026-152979.en.md)
- CVE-2026-157026（high，CVSS 8.7）— [繁中](python/CVE-2026-157026.zh-TW.md) / [EN](python/CVE-2026-157026.en.md)
- CVE-2026-1207（Django GeoDjango RasterField band 參數 SQL 注入; P0-if-geodjango-rasterfield-band-from-input）— [繁中](python/CVE-2026-1207.zh-TW.md) / [EN](python/CVE-2026-1207.en.md)
- CVE-2026-44484（P0-if-malicious-version-installed，CVSS 9.3）— [繁中](python/CVE-2026-44484.zh-TW.md) / [EN](python/CVE-2026-44484.en.md)
- CVE-2026-45758（P0-if-malicious-version-installed，CVSS 9.6）— [繁中](python/CVE-2026-45758.zh-TW.md) / [EN](python/CVE-2026-45758.en.md)
- CVE-2026-49468（high，CVSS 9.5）— [繁中](python/CVE-2026-49468.zh-TW.md) / [EN](python/CVE-2026-49468.en.md)
- CVE-2026-115915（high，CVSS 8.1）— [繁中](python/CVE-2026-115915.zh-TW.md) / [EN](python/CVE-2026-115915.en.md)
- CVE-2026-115912（high，CVSS 7.5）— [繁中](python/CVE-2026-115912.zh-TW.md) / [EN](python/CVE-2026-115912.en.md)
- CVE-2026-160572（high，CVSS 7.1）— [繁中](python/CVE-2026-160572.zh-TW.md) / [EN](python/CVE-2026-160572.en.md)
- CVE-2026-21531（high，CVSS 9.8）— [繁中](python/CVE-2026-21531.zh-TW.md) / [EN](python/CVE-2026-21531.en.md)
- CVE-2026-69244（high，CVSS 7.1）— [繁中](python/CVE-2026-69244.zh-TW.md) / [EN](python/CVE-2026-69244.en.md)
- CVE-2026-145672（P0-if-litellm-enterprise-proxy，CVSS 10.0）— [繁中](python/CVE-2026-145672.zh-TW.md) / [EN](python/CVE-2026-145672.en.md)
- CVE-2026-161175（high，CVSS 8.8）— [繁中](python/CVE-2026-161175.zh-TW.md) / [EN](python/CVE-2026-161175.en.md)
- CVE-2026-126195（high，CVSS 8.0）— [繁中](python/CVE-2026-126195.zh-TW.md) / [EN](python/CVE-2026-126195.en.md)
- CVE-2026-149038（high，CVSS 7.2）— [繁中](python/CVE-2026-149038.zh-TW.md) / [EN](python/CVE-2026-149038.en.md)
- CVE-2026-63185（high，CVSS 7.5）— [繁中](python/CVE-2026-63185.zh-TW.md) / [EN](python/CVE-2026-63185.en.md)
- CVE-2026-62980（high，CVSS 7.5）— [繁中](python/CVE-2026-62980.zh-TW.md) / [EN](python/CVE-2026-62980.en.md)
- CVE-2026-62981（high，CVSS 7.5）— [繁中](python/CVE-2026-62981.zh-TW.md) / [EN](python/CVE-2026-62981.en.md)
- CVE-2026-150441（high (CVSS 4.0 7.1; CVSS 3.1 rates it 6.5 medium)，CVSS 7.1）— [繁中](python/CVE-2026-150441.zh-TW.md) / [EN](python/CVE-2026-150441.en.md)
- CVE-2026-59719（high，CVSS 8.2）— [繁中](python/CVE-2026-59719.zh-TW.md) / [EN](python/CVE-2026-59719.en.md)
- CVE-2026-158640（high，CVSS 8.8）— [繁中](python/CVE-2026-158640.zh-TW.md) / [EN](python/CVE-2026-158640.en.md)
- CVE-2026-162050（P0 (CVSS ≥ 9.0; relevant only when dj_rest_auth.mfa is used, and the attacker must know the password and see a code)，CVSS 9.1）— [繁中](python/CVE-2026-162050.zh-TW.md) / [EN](python/CVE-2026-162050.en.md)
- CVE-2026-161956（high (CVSS 4.0 8.9; CVSS 3.1 rates it 6.8 medium)，CVSS 8.9）— [繁中](python/CVE-2026-161956.zh-TW.md) / [EN](python/CVE-2026-161956.en.md)
- CVE-2026-162155（high，CVSS 8.5）— [繁中](python/CVE-2026-162155.zh-TW.md) / [EN](python/CVE-2026-162155.en.md)
- CVE-2026-162157（high，CVSS 8.5）— [繁中](python/CVE-2026-162157.zh-TW.md) / [EN](python/CVE-2026-162157.en.md)
- CVE-2026-162158（high，CVSS 8.5）— [繁中](python/CVE-2026-162158.zh-TW.md) / [EN](python/CVE-2026-162158.en.md)
- CVE-2026-162076（high (scores 9.2, but niche and the attacker must control or intercept the model server; moves to P0 if the team uses Rasa)，CVSS 9.2）— [繁中](python/CVE-2026-162076.zh-TW.md) / [EN](python/CVE-2026-162076.en.md)
- CVE-2026-149385（high (CISA ADP rates it 9.1, but Apache rates it low and the attacker must be able to create objects in the source bucket; moves to P0 if the team uses Airflow)，CVSS 9.1）— [繁中](python/CVE-2026-149385.zh-TW.md) / [EN](python/CVE-2026-149385.en.md)
- CVE-2026-146869（high (CISA ADP rates it 9.1, but Apache rates it low and the attacker must run a task on a Celery worker; moves to P0 if the team uses Airflow)，CVSS 9.1）— [繁中](python/CVE-2026-146869.zh-TW.md) / [EN](python/CVE-2026-146869.en.md)
- CVE-2026-146890（high (CISA ADP rates it 9.8, but Apache rates it moderate and the attacker must be allowed to edit a Kafka connection; moves to P0 if the team uses Airflow)，CVSS 9.8）— [繁中](python/CVE-2026-146890.zh-TW.md) / [EN](python/CVE-2026-146890.en.md)
- CVE-2026-114136（high，CVSS 7.5）— [繁中](python/CVE-2026-114136.zh-TW.md) / [EN](python/CVE-2026-114136.en.md)
- CVE-2026-114138（high，CVSS 7.5）— [繁中](python/CVE-2026-114138.zh-TW.md) / [EN](python/CVE-2026-114138.en.md)
- CVE-2026-114137（high，CVSS 7.4）— [繁中](python/CVE-2026-114137.zh-TW.md) / [EN](python/CVE-2026-114137.en.md)
- CVE-2026-114134（high，CVSS 8.7）— [繁中](python/CVE-2026-114134.zh-TW.md) / [EN](python/CVE-2026-114134.en.md)
- CVE-2026-85394（P0 (CVSS ≥ 9.0, unauthenticated authentication bypass, popular PyPI package, no fix; relevant only when algorithms are not restricted and a DER public key is the verification key)，CVSS 9.3）— [繁中](python/CVE-2026-85394.zh-TW.md) / [EN](python/CVE-2026-85394.en.md)
- CVE-2026-120459（P0 (CVSS ≥ 9.0, unauthenticated authentication bypass, popular PyPI package, no fix; relevant only when the HMAC verification key ends up empty)，CVSS 9.1）— [繁中](python/CVE-2026-120459.zh-TW.md) / [EN](python/CVE-2026-120459.en.md)
- CVE-2026-6460（high (needs a logged-in role that can create objects; PostgreSQL is not in the stated stack; moves to P0 if the team runs its own PostgreSQL)，CVSS 8.8）— [繁中](python/CVE-2026-6460.zh-TW.md) / [EN](python/CVE-2026-6460.en.md)
- CVE-2026-162369（high (niche PyPI package; needs a login)，CVSS 8.8）— [繁中](python/CVE-2026-162369.zh-TW.md) / [EN](python/CVE-2026-162369.en.md)
- CVE-2026-162368（high (niche PyPI package; needs a login)，CVSS 8.1）— [繁中](python/CVE-2026-162368.zh-TW.md) / [EN](python/CVE-2026-162368.en.md)
- CVE-2026-162437（high，CVSS 8.7）— [繁中](python/CVE-2026-162437.zh-TW.md) / [EN](python/CVE-2026-162437.en.md)
- CVE-2026-162438（high，CVSS 8.8）— [繁中](python/CVE-2026-162438.zh-TW.md) / [EN](python/CVE-2026-162438.en.md)
- CVE-2026-136270（high (local only, needs a low-privilege account; mainly self-managed Linux VMs, WSL and shared CI hosts)，CVSS 7.8）— [繁中](python/CVE-2026-136270.zh-TW.md) / [EN](python/CVE-2026-136270.en.md)
- CVE-2026-15978（P0 (CVSS ≥ 9.0, unauthenticated; about 850,000 monthly PyPI downloads per the scan routine; relevant only when SGLang is self-hosted)，CVSS 9.1）— [繁中](python/CVE-2026-15978.zh-TW.md) / [EN](python/CVE-2026-15978.en.md)
- CVE-2026-15969（P0 (CVSS ≥ 9.0, unauthenticated; about 850,000 monthly PyPI downloads per the scan routine; relevant only when SGLang is self-hosted)，CVSS 9.8）— [繁中](python/CVE-2026-15969.zh-TW.md) / [EN](python/CVE-2026-15969.en.md)
- CVE-2026-86793（P0 (CVSS ≥ 9.0, unauthenticated; about 850,000 monthly PyPI downloads per the scan routine; relevant only when SGLang is self-hosted)，CVSS 9.8）— [繁中](python/CVE-2026-86793.zh-TW.md) / [EN](python/CVE-2026-86793.en.md)
- CVE-2026-93088（P0 (CVSS ≥ 9.0, unauthenticated; about 850,000 monthly PyPI downloads per the scan routine; relevant only when SGLang is self-hosted)，CVSS 9.8）— [繁中](python/CVE-2026-93088.zh-TW.md) / [EN](python/CVE-2026-93088.en.md)
- CVE-2026-126021（P0 (CVSS ≥ 9.0, unauthenticated; about 850,000 monthly PyPI downloads per the scan routine; relevant only when SGLang is self-hosted)，CVSS 9.8）— [繁中](python/CVE-2026-126021.zh-TW.md) / [EN](python/CVE-2026-126021.en.md)
- CVE-2026-7301（P0 (CVSS ≥ 9.0, unauthenticated; about 850,000 monthly PyPI downloads per the scan routine; relevant only when SGLang is self-hosted)，CVSS 9.8）— [繁中](python/CVE-2026-7301.zh-TW.md) / [EN](python/CVE-2026-7301.en.md)
- CVE-2026-15976（P0 (CVSS ≥ 9.0, unauthenticated; about 850,000 monthly PyPI downloads per the scan routine; relevant only when SGLang is self-hosted)，CVSS 9.8）— [繁中](python/CVE-2026-15976.zh-TW.md) / [EN](python/CVE-2026-15976.en.md)
- CVE-2026-3060（P0 (CVSS ≥ 9.0, unauthenticated; about 850,000 monthly PyPI downloads per the scan routine; relevant only when SGLang is self-hosted)，CVSS 9.8）— [繁中](python/CVE-2026-3060.zh-TW.md) / [EN](python/CVE-2026-3060.en.md)
- CVE-2026-3059（P0 (CVSS ≥ 9.0, unauthenticated; about 850,000 monthly PyPI downloads per the scan routine; relevant only when SGLang is self-hosted)，CVSS 9.8）— [繁中](python/CVE-2026-3059.zh-TW.md) / [EN](python/CVE-2026-3059.en.md)
- CVE-2026-162588（high，CVSS 8.5）— [繁中](python/CVE-2026-162588.zh-TW.md) / [EN](python/CVE-2026-162588.en.md)
- CVE-2026-162591（high，CVSS 8.7）— [繁中](python/CVE-2026-162591.zh-TW.md) / [EN](python/CVE-2026-162591.en.md)
- CVE-2026-163658（high，CVSS 8.7）— [繁中](python/CVE-2026-163658.zh-TW.md) / [EN](python/CVE-2026-163658.en.md)
- CVE-2026-163770（high，CVSS 8.7）— [繁中](python/CVE-2026-163770.zh-TW.md) / [EN](python/CVE-2026-163770.en.md)
- CVE-2026-163769（high (CVSS 4.0 7.1; CVSS 3.1 rates it 6.5 medium)，CVSS 7.1）— [繁中](python/CVE-2026-163769.zh-TW.md) / [EN](python/CVE-2026-163769.en.md)
- CVE-2026-163887（high，CVSS 8.7）— [繁中](python/CVE-2026-163887.zh-TW.md) / [EN](python/CVE-2026-163887.en.md)
- CVE-2026-163997（high，CVSS 7.1）— [繁中](python/CVE-2026-163997.zh-TW.md) / [EN](python/CVE-2026-163997.en.md)

### cloudflare

目前無項目，見 [cloudflare/README.md](cloudflare/README.md)。
- CVE-2026-0933（high，CVSS 7.7）— [繁中](cloudflare/CVE-2026-0933.zh-TW.md) / [EN](cloudflare/CVE-2026-0933.en.md)
- CVE-2026-11325（high，CVSS 8.8）— [繁中](cloudflare/CVE-2026-11325.zh-TW.md) / [EN](cloudflare/CVE-2026-11325.en.md)
- CVE-2026-71499（high，CVSS 10.0）— [繁中](cloudflare/CVE-2026-71499.zh-TW.md) / [EN](cloudflare/CVE-2026-71499.en.md)

### windows-iis

- CVE-2026-105519（P0，CVSS 8.1）— [繁中](windows-iis/CVE-2026-105519.zh-TW.md) / [EN](windows-iis/CVE-2026-105519.en.md)
- CVE-2026-145705（P0，CVSS 7.5）— [繁中](windows-iis/CVE-2026-145705.zh-TW.md) / [EN](windows-iis/CVE-2026-145705.en.md)
- CVE-2026-126983（P0，CVSS 7.4）— [繁中](windows-iis/CVE-2026-126983.zh-TW.md) / [EN](windows-iis/CVE-2026-126983.en.md)
- CVE-2026-62815（P0-if-windows-quic-used，CVSS 9.8）— [繁中](windows-iis/CVE-2026-62815.zh-TW.md) / [EN](windows-iis/CVE-2026-62815.en.md)
- CVE-2026-132566（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-132566.zh-TW.md) / [EN](windows-iis/CVE-2026-132566.en.md)
- CVE-2026-135353（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-135353.zh-TW.md) / [EN](windows-iis/CVE-2026-135353.en.md)
- CVE-2026-125570（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-125570.zh-TW.md) / [EN](windows-iis/CVE-2026-125570.en.md)
- CVE-2026-122851（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-122851.zh-TW.md) / [EN](windows-iis/CVE-2026-122851.en.md)
- CVE-2026-128008（P0，CVSS 8.1）— [繁中](windows-iis/CVE-2026-128008.zh-TW.md) / [EN](windows-iis/CVE-2026-128008.en.md)
- CVE-2026-128142（P0，CVSS 8.1）— [繁中](windows-iis/CVE-2026-128142.zh-TW.md) / [EN](windows-iis/CVE-2026-128142.en.md)
- CVE-2026-128170（P0，CVSS 8.1）— [繁中](windows-iis/CVE-2026-128170.zh-TW.md) / [EN](windows-iis/CVE-2026-128170.en.md)
- CVE-2026-70024（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-70024.zh-TW.md) / [EN](windows-iis/CVE-2026-70024.en.md)
- CVE-2026-83910（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-83910.zh-TW.md) / [EN](windows-iis/CVE-2026-83910.en.md)
- CVE-2026-97816（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-97816.zh-TW.md) / [EN](windows-iis/CVE-2026-97816.en.md)
- CVE-2026-85844（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-85844.zh-TW.md) / [EN](windows-iis/CVE-2026-85844.en.md)
- CVE-2026-119961（P0，CVSS 8.1）— [繁中](windows-iis/CVE-2026-119961.zh-TW.md) / [EN](windows-iis/CVE-2026-119961.en.md)
- CVE-2026-122206（P0，CVSS 8.1）— [繁中](windows-iis/CVE-2026-122206.zh-TW.md) / [EN](windows-iis/CVE-2026-122206.en.md)
- CVE-2026-142747（P0，CVSS 8.1）— [繁中](windows-iis/CVE-2026-142747.zh-TW.md) / [EN](windows-iis/CVE-2026-142747.en.md)
- CVE-2026-129192（P0，CVSS 8.1）— [繁中](windows-iis/CVE-2026-129192.zh-TW.md) / [EN](windows-iis/CVE-2026-129192.en.md)
- CVE-2026-119958（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-119958.zh-TW.md) / [EN](windows-iis/CVE-2026-119958.en.md)
- CVE-2026-125604（high，CVSS 7.5）— [繁中](windows-iis/CVE-2026-125604.zh-TW.md) / [EN](windows-iis/CVE-2026-125604.en.md)
- CVE-2026-33824（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-33824.zh-TW.md) / [EN](windows-iis/CVE-2026-33824.en.md)
- CVE-2026-96951（P0，CVSS 8.8）— [繁中](windows-iis/CVE-2026-96951.zh-TW.md) / [EN](windows-iis/CVE-2026-96951.en.md)
- CVE-2026-81963（P0，CVSS 7.8）— [繁中](windows-iis/CVE-2026-81963.zh-TW.md) / [EN](windows-iis/CVE-2026-81963.en.md)
- CVE-2026-85880（P0，CVSS 7.8）— [繁中](windows-iis/CVE-2026-85880.zh-TW.md) / [EN](windows-iis/CVE-2026-85880.en.md)
- CVE-2026-68820（P0，CVSS 7.0）— [繁中](windows-iis/CVE-2026-68820.zh-TW.md) / [EN](windows-iis/CVE-2026-68820.en.md)
- CVE-2026-32202（P0，CVSS 4.3）— [繁中](windows-iis/CVE-2026-32202.zh-TW.md) / [EN](windows-iis/CVE-2026-32202.en.md)
- CVE-2026-41089（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-41089.zh-TW.md) / [EN](windows-iis/CVE-2026-41089.en.md)
- CVE-2026-47291（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-47291.zh-TW.md) / [EN](windows-iis/CVE-2026-47291.en.md)
- CVE-2026-45657（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-45657.zh-TW.md) / [EN](windows-iis/CVE-2026-45657.en.md)
- CVE-2026-56188（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-56188.zh-TW.md) / [EN](windows-iis/CVE-2026-56188.en.md)
- CVE-2026-56190（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-56190.zh-TW.md) / [EN](windows-iis/CVE-2026-56190.en.md)
- CVE-2026-62878（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-62878.zh-TW.md) / [EN](windows-iis/CVE-2026-62878.en.md)
- CVE-2026-41096（P0，CVSS 9.8）— [繁中](windows-iis/CVE-2026-41096.zh-TW.md) / [EN](windows-iis/CVE-2026-41096.en.md)
- CVE-2026-54121（high，CVSS 8.8）— [繁中](windows-iis/CVE-2026-54121.zh-TW.md) / [EN](windows-iis/CVE-2026-54121.en.md)
- CVE-2026-142658（high，CVSS 8.8）— [繁中](windows-iis/CVE-2026-142658.zh-TW.md) / [EN](windows-iis/CVE-2026-142658.en.md)
- CVE-2026-142659（high，CVSS 8.8）— [繁中](windows-iis/CVE-2026-142659.zh-TW.md) / [EN](windows-iis/CVE-2026-142659.en.md)
- CVE-2026-141674（high，CVSS 8.8）— [繁中](windows-iis/CVE-2026-141674.zh-TW.md) / [EN](windows-iis/CVE-2026-141674.en.md)
- CVE-2026-69829（P0 (CVSS ≥ 9.0, unauthenticated RCE; covered by the September 2026 and later cumulative updates)，CVSS 9.8）— [繁中](windows-iis/CVE-2026-69829.zh-TW.md) / [EN](windows-iis/CVE-2026-69829.en.md)
- CVE-2026-69730（P0 (CVSS ≥ 9.0, unauthenticated RCE; covered by the September 2026 and later cumulative updates)，CVSS 9.8）— [繁中](windows-iis/CVE-2026-69730.zh-TW.md) / [EN](windows-iis/CVE-2026-69730.en.md)
- CVE-2026-72982（P0 (CVSS ≥ 9.0, unauthenticated RCE; covered by the September 2026 and later cumulative updates)，CVSS 9.8）— [繁中](windows-iis/CVE-2026-72982.zh-TW.md) / [EN](windows-iis/CVE-2026-72982.en.md)
- CVE-2026-69858（P0 (unauthenticated RCE; covered by the September 2026 and later cumulative updates, same handling as CVE-2026-69730)，CVSS 8.1）— [繁中](windows-iis/CVE-2026-69858.zh-TW.md) / [EN](windows-iis/CVE-2026-69858.en.md)
- CVE-2026-77505（P0 (unauthenticated RCE; covered by the September 2026 and later cumulative updates, same handling as CVE-2026-69730)，CVSS 8.1）— [繁中](windows-iis/CVE-2026-77505.zh-TW.md) / [EN](windows-iis/CVE-2026-77505.en.md)
- CVE-2026-69827（P0 (unauthenticated RCE; covered by the September 2026 and later cumulative updates, same handling as CVE-2026-69730)，CVSS 8.1）— [繁中](windows-iis/CVE-2026-69827.zh-TW.md) / [EN](windows-iis/CVE-2026-69827.en.md)
- CVE-2026-72987（P0 (unauthenticated RCE; covered by the September 2026 and later cumulative updates, same handling as CVE-2026-69730)，CVSS 8.1）— [繁中](windows-iis/CVE-2026-72987.zh-TW.md) / [EN](windows-iis/CVE-2026-72987.en.md)
- CVE-2026-73010（P0 (CVSS ≥ 9.0, unauthenticated RCE; relevant only on servers with this role; covered by later cumulative updates)，CVSS 9.8）— [繁中](windows-iis/CVE-2026-73010.zh-TW.md) / [EN](windows-iis/CVE-2026-73010.en.md)
- CVE-2026-56159（P0 (CVSS ≥ 9.0, unauthenticated RCE; relevant only on servers with this role; covered by later cumulative updates)，CVSS 9.8）— [繁中](windows-iis/CVE-2026-56159.zh-TW.md) / [EN](windows-iis/CVE-2026-56159.en.md)
- CVE-2026-50518（P0 (CVSS ≥ 9.0, unauthenticated RCE; relevant only on servers with this role; covered by later cumulative updates)，CVSS 9.8）— [繁中](windows-iis/CVE-2026-50518.zh-TW.md) / [EN](windows-iis/CVE-2026-50518.en.md)
- CVE-2026-62893（P0 (CVSS ≥ 9.0, unauthenticated RCE; relevant only on servers with this role; covered by later cumulative updates)，CVSS 9.8）— [繁中](windows-iis/CVE-2026-62893.zh-TW.md) / [EN](windows-iis/CVE-2026-62893.en.md)
- CVE-2026-69676（high (needs an authorized attacker; covered by the September 2026 and later cumulative updates)，CVSS 8.8）— [繁中](windows-iis/CVE-2026-69676.zh-TW.md) / [EN](windows-iis/CVE-2026-69676.en.md)
- CVE-2026-47288（high (needs an authorized attacker on an adjacent network; covered by the June 2026 and later cumulative updates)，CVSS 7.1）— [繁中](windows-iis/CVE-2026-47288.zh-TW.md) / [EN](windows-iis/CVE-2026-47288.en.md)
- CVE-2026-44815（P0 (CVSS ≥ 9.0; covered by later cumulative updates)，CVSS 9.8）— [繁中](windows-iis/CVE-2026-44815.zh-TW.md) / [EN](windows-iis/CVE-2026-44815.en.md)
- CVE-2026-42904（P0 (CVSS ≥ 9.0; covered by later cumulative updates)，CVSS 9.6）— [繁中](windows-iis/CVE-2026-42904.zh-TW.md) / [EN](windows-iis/CVE-2026-42904.en.md)
- CVE-2026-57092（P0 (CVSS ≥ 9.0; covered by later cumulative updates)，CVSS 9.9）— [繁中](windows-iis/CVE-2026-57092.zh-TW.md) / [EN](windows-iis/CVE-2026-57092.en.md)

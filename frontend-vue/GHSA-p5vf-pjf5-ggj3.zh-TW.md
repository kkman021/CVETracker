# GHSA-p5vf-pjf5-ggj3 — @nuxt/image：特製圖片經預設 /_ipx 路由可讓伺服器當掉，並可能執行程式碼

| 項目 | 內容 |
|---|---|
| 等級 / Severity | P0-if-nuxt-image-ipx-on-server |
| CVSS | 8.1（CVSS 3.1，GitHub 公告，據巡查紀錄）。本次同步讀不到 GitHub 公告（抓取失敗）；以下內容據巡查紀錄（巡查時讀過原頁）。 |
| 已證實遭利用 | 未見利用；據巡查紀錄，公告只說回報者已重現（未公開 PoC）。沒有 CVE。 |
| CISA KEV | 否 |
| 面向 | frontend-vue |
| 首次記錄 | 2026-12-27T16:19:00+08:00 |
| 首次發布 | 2026-10-30（GitHub 公告頁所示發布日期） |
| 團隊狀態 | 待確認（團隊 Nuxt 應用是否以伺服器執行並使用預設 IPX 圖片提供者，以及 @nuxt/image／ipx／sharp 版本，待確認） |

## 漏洞摘要

據巡查紀錄，@nuxt/image 預設 IPX 路由背後的影像處理可被攻擊者提供的圖片觸發。據巡查紀錄，以下條件須全部成立：應用程式以伺服器執行並用預設 ipx；攻擊者能把圖片放進 IPX 來源（公開上傳路徑、image.domains 的主機或允許任意網域）；/_ipx 不需登入（預設）。一次請求可讓行程當掉，並可能執行程式碼。不受影響：Cloudflare Workers 等 edge 部署，以及 Vercel、Netlify、Amplify 提供者（除非另設 image.ipx）；nuxt generate 沒有這個路由，但建置時仍會解碼圖片。據巡查紀錄 2026-10-30 公開；ipx 在 09-24～09-30 一週下載約 118 萬。先前巡查漏列，2026-12-26 補列。

## 受影響條件

@nuxt/image 0.6.0 至 1.0.0 之前（無修補）、1.0.0 至 1.11.2 之前、2.0.0 至 2.2.1 之前（據巡查紀錄）。

## 建議處置

把 @nuxt/image 升到 1.11.2 或 2.2.1 以上（0.x 沒有修補）。據巡查紀錄：在反向代理擋 /_ipx/**，或自行註冊回 404 的 /_ipx 處理常式；上傳檔不放公開路徑；allowedModifiers 沒有用。Cloudflare 10-30 的 WAF 規則預設關閉，只涵蓋一部分。sharp 要另外查（CVE-2026-114111）：ipx 2.1.2 相依 sharp ^0.32.6，所以 @nuxt/image 1.11.2 不會帶入 sharp 0.35.5（依相依範圍推論），須另加 override 或升 2.2.1。更新 lockfile、重建並重新部署。

## 是否需重啟／重新部署

需要：升級後重建並重新部署。

## 參考來源

- https://github.com/advisories/GHSA-p5vf-pjf5-ggj3
- Cloudflare WAF changelog 2026-10-30 (link to be added)

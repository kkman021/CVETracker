# GHSA-2jwj-r853-cwhh — npm 上 art-template 惡意版本，影響瀏覽器版

| 項目 | 內容 |
|---|---|
| 等級 / Severity | high |
| CVSS | 無（供應鏈事件）。本次同步讀不到 GitHub 公告（抓取失敗）；以下內容據巡查紀錄（巡查時讀過原頁）。 |
| 已證實遭利用 | 據巡查紀錄，惡意版本由 Socket、SafeDep、OSV 確認；未證實有受害者。沒有 CVE。 |
| CISA KEV | 否 |
| 面向 | frontend-vue |
| 首次記錄 | 2026-12-27T16:19:00+08:00 |
| 團隊狀態 | 待確認（團隊網站是否提供列出版本的 art-template 瀏覽器版 lib/template-web.js，待確認） |

## 漏洞摘要

據巡查紀錄：art-template 4.13.3、4.13.5、4.13.6（05-19～05-20）與 4.13.7（06-27）為惡意版本；4.13.4 由同一帳號發布，未見植入；4.13.2 乾淨。只有網站載入瀏覽器版 lib/template-web.js 時受影響：會對訪客載入外部腳本，起初把 iPhone 訪客（iOS 17.2 以前）導向 iOS 攻擊套件，之後改導向賭博網站。IoC：v3.jiathis[.]com、git.youzzjizz[.]com、utaq.cfww[.]shop、l1ewsu3yjkqeroy[.]xyz。express-art-template、art-template-loader、koa-art-template 也已轉到不明帳號。依 SafeDep 週下載約 3.4 萬，列高而非 P0；團隊有用就升級處理。先前巡查漏列，2026-12-26 補列。

## 受影響條件

art-template 4.13.3、4.13.5、4.13.6、4.13.7，且對訪客提供瀏覽器版時（據巡查紀錄）。

## 建議處置

釘到 4.13.2，檢查部署檔與 CDN 快取中的瀏覽器版，並留意相關套件（據巡查紀錄）。

## 是否需重啟／重新部署

需要：升級後重建並重新部署。

## 參考來源

- https://github.com/advisories/GHSA-2jwj-r853-cwhh
- Socket and SafeDep reports (links to be added)

# GHSA-pvh2-rg5g-69v7 — npm 上 node-ipc 的惡意版本

| 項目 | 內容 |
|---|---|
| 等級 / Severity | P0-if-malicious-version-installed |
| CVSS | 無（惡意程式公告）；GitHub 公告 2026-12-27 讀（2026-10-21 副本） |
| 已證實遭利用 | GitHub 公告（2026-05-29 發布）確認惡意版本。沒有 CVE。 |
| CISA KEV | 否 |
| 面向 | frontend-vue |
| 首次記錄 | 2026-12-27T12:19:00+08:00 |
| 首次發布 | 2026-05-29（GitHub 公告頁所示發布日期） |
| 團隊狀態 | 待確認（團隊 Node.js 專案是否裝過列出的 node-ipc 版本，待確認） |

## 漏洞摘要

GitHub 列 node-ipc 9.1.6 為惡意版本，裝過的機器應視為完全遭入侵。據巡查紀錄（OSV、StepSecurity），9.2.3 與 12.0.1 也是惡意版本，2026-05-14 上架；模組一載入就執行，不需安裝腳本，經 DNS 外傳 SSH 金鑰、雲端憑證、.env 檔與 AI 工具設定。據巡查紀錄，IoC：sh.azurestaticprovider[.]net、37.16.75[.]69、$TMPDIR/nt-*、環境變數 __ntw=1，以及約 117 KB（正常約 37 KB）的 node-ipc.cjs。先前巡查漏列，2026-12-26 補列。

## 受影響條件

node-ipc 9.1.6（GitHub）；據巡查紀錄另有 9.2.3、12.0.1。據巡查紀錄的乾淨版本：9.2.1、11.1.0、12.0.0。

## 建議處置

釘到乾淨版本並更新 lockfile。裝過的機器視為已遭入侵：先隔離、移除套件，從乾淨狀態重建，並在另一台機器上輪替它讀得到的所有憑證。

## 是否需重啟／重新部署

需要：重建受影響的環境與映像。

## 參考來源

- https://github.com/advisories/GHSA-pvh2-rg5g-69v7
- StepSecurity analysis (link to be added)

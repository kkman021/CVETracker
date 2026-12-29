# GHSA-2w6w-qxwv-qv2q — npm 上 echarts-for-react 與 AntV 套件的惡意版本（Mini Shai-Hulud）

| 項目 | 內容 |
|---|---|
| 等級 / Severity | P0-if-malicious-version-installed |
| CVSS | 無（惡意程式公告）；GitHub 公告 2026-12-27 讀（2026-10-12 副本） |
| 已證實遭利用 | GitHub 公告（2026-05-19 發布）確認惡意版本。沒有 CVE。 |
| CISA KEV | 否 |
| 面向 | frontend-vue |
| 首次記錄 | 2026-12-27T12:19:00+08:00 |
| 首次發布 | 2026-05-19（GitHub 公告頁所示發布日期） |
| 團隊狀態 | 待確認（團隊前端專案是否在 2026-05-19 前後裝過列出的版本，待確認） |

## 漏洞摘要

GitHub 列 echarts-for-react 3.1.7 與 3.2.7 為惡意版本，裝過的機器應視為完全遭入侵。據巡查紀錄（Microsoft 05-20、Snyk、StepSecurity），維護者帳號 atool 在 2026-05-19 約 01:39～02:18 UTC 遭接管，發布約 637 個版本、涵蓋 317～323 個套件，包括 @antv/g2 5.5.8、5.6.8，g6 5.2.1、5.3.1，x6 3.2.7、3.3.7，s2 2.8.1、2.9.1，l7 2.26.10、2.27.10，g2plot 2.5.35、2.6.35，echarts-for-react 3.0.7，size-sensor 1.0.4、1.1.4、1.2.4，timeago.js 4.1.2、4.2.2；清單可能不完整。preinstall 腳本會竊取 GitHub、npm 與雲端憑證。據巡查紀錄，IoC：t.m-kosche[.]com、~/.local/share/kitty/cat.py、kitty-monitor.service、gh-token-monitor.sh、.claude/settings.json 的 SessionStart、.vscode/tasks.json、分支 chore/add-codeql-static-analysis。先前巡查漏列，2026-12-26 補列。

## 受影響條件

裝過任一列出版本時（據巡查紀錄，2026-05-19 前發布的版本是乾淨的）。檢查 lockfile 與 CI 快取。

## 建議處置

先停用並移除 kitty-monitor 與 gh-token-monitor，再撤銷 token（據巡查紀錄）。裝過的機器視為已遭入侵：先隔離、移除套件，從乾淨狀態重建，並在另一台機器上輪替它讀得到的所有憑證。

## 是否需重啟／重新部署

需要：重建受影響的環境與映像。

## 參考來源

- https://github.com/advisories/GHSA-2w6w-qxwv-qv2q
- Microsoft Security blog 2026-05-20 (link to be added)
- StepSecurity analysis (link to be added)

# GHSA-hh7j-5m3j-23pf — @ethersphere/bee-js npm 套件遭植入（13.3.0）

| 項目 | 內容 |
|---|---|
| 等級 / Severity | high |
| CVSS | 無（惡意套件，無 CVSS）。OSV MAL-2026-18773，別名 GHSA-hh7j-5m3j-23pf，2026-11-09 發布，2026-12-28 讀 |
| 已證實遭利用 | 惡意版本由 OSV 確認；StepSecurity、Socket、Snyk 有報告（據巡查紀錄，本次同步未讀）。無 CVE。 |
| CISA KEV | 否 |
| 面向 | frontend-vue |
| 首次記錄 | 2026-12-28T08:19:00+08:00 |
| 團隊狀態 | 待確認（團隊專案是否裝過 @ethersphere/bee-js 13.3.0；這是 Ethereum Swarm 的利基套件，團隊有用才升 P0） |

## 漏洞摘要

遭植入的 @ethersphere/bee-js 版本在安裝時以 postinstall 腳本從無關網域下載 JavaScript 並執行。OSV 稱裝過或執行過的電腦都應視為完全遭入侵。同一事件也波及 Swarm Desktop 0.56.2（據巡查紀錄，出自報告標題）。先前巡查漏列，2026-12-28 補列。

## 受影響條件

npm @ethersphere/bee-js 13.3.0（2026-11-09 前後）。OSV 點名 13.3.0，受影響範圍列為 13.x；乾淨版本本次同步未確認。

## 建議處置

移除套件並鎖定事件前發布的版本；從另一台電腦更換該機讀得到的密鑰與金鑰；移除不一定能還原所有影響，該機視為已遭入侵（OSV）。

## 是否需重啟／重新部署

需要：移除套件後重建受影響環境並重新部署。

## 參考來源

- https://osv.dev/vulnerability/MAL-2026-18773
- GitHub 公告 GHSA-hh7j-5m3j-23pf（連結待補）

# GHSA-cxc9-87g6-qrj9 — npm 上 @wppconnect-team/wppconnect 的惡意版本

| 項目 | 內容 |
|---|---|
| 等級 / Severity | high |
| CVSS | 無（惡意程式公告）；GitHub 公告 2026-12-27 讀 |
| 已證實遭利用 | GitHub 公告（2026-11-21 發布）確認惡意版本。沒有 CVE。 |
| CISA KEV | 否 |
| 面向 | frontend-vue |
| 首次記錄 | 2026-12-27T20:19:00+08:00 |
| 團隊狀態 | 待確認（團隊是否使用 wppconnect 套件或映像待確認） |

## 漏洞摘要

GitHub 把 @wppconnect-team/wppconnect 2.4.1 列為惡意程式，裝過的機器應視為完全遭入侵。據巡查紀錄（StepSecurity），wppconnect Docker 映像的 latest 等標籤至 2026-11-16 03:54 UTC 曾指向惡意映像。wppconnect 是利基的 WhatsApp 函式庫，所以列高而非 P0；團隊有用就升級處理。先前巡查漏列，2026-12-26 補列。

## 受影響條件

@wppconnect-team/wppconnect 2.4.1（GitHub）；據巡查紀錄另有 2.4.3。

## 建議處置

釘到 2.4.0（據巡查紀錄），裝過惡意版本的機器視為已遭入侵：移除、重建，並在另一台機器上輪替機密。

## 是否需重啟／重新部署

需要：升級後重建並重新部署。

## 參考來源

- https://github.com/advisories/GHSA-cxc9-87g6-qrj9

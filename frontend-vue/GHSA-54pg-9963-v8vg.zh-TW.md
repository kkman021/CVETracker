# GHSA-54pg-9963-v8vg — npm 上遭植入的 intercom-client 7.0.4

| 項目 | 內容 |
|---|---|
| 等級 / Severity | P0-if-malicious-version-installed |
| CVSS | 9.3（CVSS 3.1，AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N），GitHub 公告 2026-12-27 讀 |
| 已證實遭利用 | GitHub 公告（2026-05-01 發布）確認惡意版本。沒有 CVE。 |
| CISA KEV | 否 |
| 面向 | frontend-vue |
| 首次記錄 | 2026-12-27T12:19:00+08:00 |
| 首次發布 | 2026-05-08（GitHub 公告發布日期，台北日期） |
| 團隊狀態 | 待確認（團隊 Node.js 專案是否裝過 intercom-client 7.0.4，待確認） |

## 漏洞摘要

intercom-client 7.0.4 於 2026-04-30 以遭入侵的開發者帳號發布，未經 Intercom 的建置流程。preinstall 會執行混淆過的程式，竊取雲端、npm 與 GitHub token；上架約兩小時。公告把它歸入 Mini Shai-Hulud 攻擊。據巡查紀錄，同一波也影響 PHP 套件 intercom-php 5.0.2，IoC 與 PyTorch Lightning 事件（CVE-2026-44484）相同。先前巡查漏列，2026-12-26 補列。

## 受影響條件

只有 intercom-client 7.0.4；7.0.3 以前不受影響。

## 建議處置

降回 7.0.3 並更新 lockfile。裝過的機器視為已遭入侵：先隔離、移除套件，從乾淨狀態重建，並在另一台機器上輪替它讀得到的所有憑證。

## 是否需重啟／重新部署

需要：重建受影響的環境與映像。

## 參考來源

- https://github.com/advisories/GHSA-54pg-9963-v8vg

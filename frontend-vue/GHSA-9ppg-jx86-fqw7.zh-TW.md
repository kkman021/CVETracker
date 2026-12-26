# GHSA-9ppg-jx86-fqw7 — cline 2.3.0：未授權發布的 npm 版本加了會安裝 openclaw 的 postinstall（尚無 CVE）

| 項目 | 內容 |
|---|---|
| 等級 / Severity | high |
| CVSS | 無（未授權版本） |
| 已證實遭利用 | 是：未授權版本確實上架（GitHub 公告 GHSA-9ppg-jx86-fqw7，經 GitLab 轉載讀取）。非 CVE，所以不在 KEV。 |
| CISA KEV | 否 |
| 面向 | frontend-vue |
| 首次記錄 | 2026-12-26T08:18:00+08:00 |
| 團隊狀態 | 待確認（團隊是否有人裝過 npm 套件 cline 2.3.0 待確認） |

## 漏洞摘要

有人用外洩的 npm 發布 token 發布了 cline 2.3.0。它的 package.json 加了 postinstall 腳本，會全域安裝無關的開源套件 openclaw；CLI 執行檔與其他檔案與 cline 2.2.3 相同（公告）。因為加裝的套件未被描述為惡意，維持 high。據巡查紀錄，該版本上架時間為 2026-02-17 11:26 至 19:30 UTC。先前巡查漏列，2026-12-26 補列。

## 受影響條件

npm cline 2.3.0（修於 2.4.0）。VS Code 擴充套件是另一個發行管道，公告未列入。

## 建議處置

檢查是否裝過 cline 2.3.0，以及是否全域裝了 openclaw（npm ls -g）。若不是有人刻意安裝就移除 openclaw，並把 cline 升到 2.4.0 以上。

## 是否需重啟／重新部署

除重新安裝 CLI 外不需重啟。

## 參考來源

- https://github.com/advisories/GHSA-9ppg-jx86-fqw7
- https://advisories.gitlab.com/npm/cline/GHSA-9ppg-jx86-fqw7/ (mirror, read 2026-12-26)
- https://github.com/cline/cline/security/advisories/GHSA-9ppg-jx86-fqw7

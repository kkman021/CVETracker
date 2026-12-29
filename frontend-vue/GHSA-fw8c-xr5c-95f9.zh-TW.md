# GHSA-fw8c-xr5c-95f9 — axios npm 遭植入：1.14.1 與 0.30.4 會安裝遠端控制木馬（尚無 CVE）

| 項目 | 內容 |
|---|---|
| 等級 / Severity | P0-if-malicious-versions-installed |
| CVSS | 無（惡意套件） |
| 已證實遭利用 | 是：惡意版本經遭入侵的維護者帳號上架（GitHub 公告 GHSA-fw8c-xr5c-95f9，經 GitLab 轉載讀取；新加坡 CSA AD-2026-002）。非 CVE，所以不在 KEV。 |
| CISA KEV | 否 |
| 面向 | frontend-vue |
| 首次記錄 | 2026-12-25T20:19:00+08:00 |
| 首次發布 | 2026-03-31（GitHub 公告頁所示發布日期） |
| 團隊狀態 | 待確認（是否有專案、CI 或開發機在上架期間裝過下列惡意版本待確認） |

## 漏洞摘要

2026-03-31 axios 的維護者帳號遭入侵，發布了兩個惡意版本 1.14.1 與 0.30.4（CWE-506）。兩版都加入隱藏的相依套件 plain-crypto-js 4.2.1，它的 postinstall 會連到控制伺服器，下載 macOS、Windows 或 Linux 的遠端控制木馬。公告稱，任何在這兩版上架期間執行過 npm install 的系統都應視為完全遭入侵。這兩版已從 npm 移除。先前巡查漏列，2026-12-25 補列；歸因北韓相關團體為轉述。

## 受影響條件

只有 axios 1.14.1 與 0.30.4；乾淨版本為 1.14.0 與 0.30.3（公告）。據巡查紀錄（Datadog；本次同步未讀）：上架時間為 2026-03-31 00:21 至約 03:40 UTC，plain-crypto-js 4.2.0 也有關。惡意程式會清除自己的痕跡，npm ls 不一定看得出來，要查 lockfile 與 CI 記錄。

## 建議處置

在 lockfile、CI 記錄與 npm 快取中搜尋 2026-03-31 的 axios 1.14.1、0.30.4 或 plain-crypto-js。若找到，就把該機器視為已入侵：從乾淨映像重建並輪替它讀得到的所有憑證，再把 axios 固定在 1.14.0、0.30.3 或之後的乾淨版本。據巡查紀錄（CSA、Datadog、JFrog、Talos；本次同步未讀），入侵跡象包括 sfrclak[.]com:8000、142.11.206[.]73、%PROGRAMDATA%\wt.exe、system.bat、HKCU Run 值 MicrosoftUpdate、/Library/Caches/com.apple.act.mond、/tmp/ld.py。

## 是否需重啟／重新部署

需要：重建受影響的環境與 CI runner，不要原地清除。

## 參考來源

- https://github.com/advisories/GHSA-fw8c-xr5c-95f9
- https://advisories.gitlab.com/npm/axios/GHSA-fw8c-xr5c-95f9/ (mirror, read 2026-12-25)
- https://github.com/axios/axios/issues/10604
- https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-002/
- https://openwall.com/lists/oss-security/2026/03/31/6
- https://blog.talosintelligence.com/axois-npm-supply-chain-incident/

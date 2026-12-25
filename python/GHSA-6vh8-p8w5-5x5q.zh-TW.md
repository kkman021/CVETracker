# GHSA-6vh8-p8w5-5x5q — AdalFlow PyPI 供應鏈事件：惡意版本 import 時竊取憑證（尚無 CVE）

| 項目 | 內容 |
|---|---|
| 等級 / Severity | high |
| CVSS | 無（惡意套件） |
| 已證實遭利用 | 惡意版本確實上架（據巡查紀錄，引 StepSecurity）；未見受害回報 |
| CISA KEV | 否 |
| 面向 | python |
| 首次記錄 | 2026-12-25T08:55:00+08:00 |
| 團隊狀態 | 待確認（是否有專案或開發機裝過 adalflow 1.1.5 以後版本、adalflow-runtime 或 adalflow-common 待確認） |

## 漏洞摘要

據巡查紀錄（StepSecurity、GHSA-6vh8-p8w5-5x5q、MAL-2026-22343；本次同步皆未讀，連結待補）：約 2026-12-24 21:48 UTC 起有惡意 adalflow 版本上傳到 PyPI。import 時會下載並執行竊取 AI、雲端、SSH、GitHub 與瀏覽器憑證的程式，並設定持久化。PyPI 約 23:57 UTC 隔離整個專案；本次同步於 2026-12-25 查 PyPI JSON API，adalflow 回傳 404。AdalFlow 屬利基套件（月下載約 7,700），列為 high、不列 P0。

## 受影響條件

據巡查紀錄：adalflow 1.1.5～1.1.12 為惡意版本，1.1.13 經轉述列在 GHSA（內容未確認）；另有 adalflow-runtime 0.499485.0，以及同一帳號的 adalflow-common 0.1798155361.0（GHSA-5cp2-4275-j6mq，2026-12-25）。因整個專案被隔離，乾淨的 1.1.4 目前也裝不到。

## 建議處置

據巡查紀錄：檢查 `~/.cache/.adl/` 以及 site-packages 內的 `zzzz_adlrt.pth`、`_adlrt.py`。有任一項就視為已入侵：從乾淨映像重建環境，並更換它可存取的所有憑證（AI 供應商金鑰、雲端、SSH、GitHub、瀏覽器工作階段）。網路指標：absolutelynotmalwaresite[.]workers[.]dev、actlynotmalwaresite[.]ddns[.]net。

## 是否需重啟／重新部署

需要：重建受影響的環境與容器映像，不要原地清除。

## 參考來源

- StepSecurity (link to be added)
- GHSA-6vh8-p8w5-5x5q (link to be added)
- https://pypi.org/project/adalflow/ (PyPI JSON API returned 404 on 2026-12-25)

# GHSA-5mg7-485q-xm76 — LiteLLM PyPI 遭植入：1.82.7 與 1.82.8 竊取憑證（TeamPCP，尚無 CVE）

| 項目 | 內容 |
|---|---|
| 等級 / Severity | P0-if-malicious-versions-installed |
| CVSS | 無（惡意套件） |
| 已證實遭利用 | 是：惡意版本確實上架 PyPI（GitHub 公告 GHSA-5mg7-485q-xm76，經 GitLab 轉載讀取）。非 CVE，所以不在 KEV。 |
| CISA KEV | 否 |
| 面向 | python |
| 首次記錄 | 2026-12-25T20:19:00+08:00 |
| 首次發布 | 2026-03-25（GitHub 公告發布日期，台北日期） |
| 團隊狀態 | 待確認（團隊是否在 2026-03-24 前後裝過 litellm 1.82.7 或 1.82.8 待確認） |

## 漏洞摘要

litellm 1.82.7 與 1.82.8 兩個版本，在 API token 經遭入侵的 trivy 相依套件外洩後被上傳到 PyPI（公告；CWE-506）。內含會自動啟動的惡意程式，竊取憑證與檔案並傳到遠端 API。兩版都已從 PyPI 移除。據巡查紀錄（PyPI 部落格 2026-04-02；本次同步未讀），惡意版本下載超過 11.9 萬次。這與 litellm 1.107.0 後門、以及 GHSA-6g5v-v6mm-qqfv 的 12 月公告是不同事件。先前巡查漏列，2026-12-25 補列。

## 受影響條件

只有 litellm 1.82.7 與 1.82.8；公告稱 1.82.6 是最後一個已知乾淨版本。1.82.7 的惡意程式在 litellm/proxy/proxy_server.py；1.82.8 的 litellm_init.pth 會在每次 Python 啟動時執行，不 import litellm 也會跑（公告參考連結）。

## 建議處置

查 pip freeze、lockfile、映像與 CI 快取是否有 litellm 1.82.7 或 1.82.8。若有，就假設該環境的所有憑證都已外洩：從乾淨映像重建，不要只移除套件，並輪替憑證。據巡查紀錄（Datadog；本次同步未讀），入侵跡象包括 ~/.config/sysmon/sysmon.py、sysmon.service、/tmp/pglog、models.litellm[.]cloud、checkmarx[.]zone、83.142.209[.]203、名為 node-setup-* 的 Kubernetes pod。

## 是否需重啟／重新部署

需要：重建受影響的環境，只移除套件不夠。

## 參考來源

- https://github.com/advisories/GHSA-5mg7-485q-xm76
- https://advisories.gitlab.com/pypi/litellm/GHSA-5mg7-485q-xm76/ (mirror, read 2026-12-25)
- https://github.com/pypa/advisory-database/tree/main/vulns/litellm/PYSEC-2026-2.yaml
- https://github.com/BerriAI/litellm/issues/24518
- https://openwall.com/lists/oss-security/2026/03/25/5
- PyPI blog incident report of 2026-04-02 (link to be added)

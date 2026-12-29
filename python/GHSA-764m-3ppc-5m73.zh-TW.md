# GHSA-764m-3ppc-5m73 — Microsoft Agent Framework（agent-framework）1.26.1／1.26.2 PyPI 供應鏈攻擊（植入竊取憑證程式；無 CVE）

| 項目 | 內容 |
|---|---|
| 等級 / Severity | P0-if-agent-framework-1.26.1-or-1.26.2-installed |
| CVSS | 無（供應鏈事件；GitHub 公告 GHSA-764m-3ppc-5m73、OpenSSF MAL-2026-20101、PyPI PYSEC-2026-4388） |
| 已證實遭利用 | 惡意版本確實上架（Microsoft 與 GitHub 公告）。受害者憑證遭竊只有二手報導（Wiz，原文未讀） |
| CISA KEV | 否（無 CVE） |
| 面向 | python（亦影響 Azure 工作負載與 Azure DevOps／GitHub Actions CI） |
| 首次記錄 | 2026-12-23T12:19:00+08:00 |
| 首次發布 | 2026-11-18（GitHub 公告頁所示發布日期） |
| 團隊狀態 | 待確認（是否使用 agent-framework、是否曾裝到 1.26.1 或 1.26.2，待確認） |

> 事件發生於 2026-11-17，先前巡查漏列，2026-12-23 補記。沒有 CVE，所以檔名用 GHSA 編號。

## 漏洞摘要

2026-11-17，agent-framework 1.26.1 與 1.26.2（Microsoft Agent Framework 的 Python 總套件）在未經授權下被上傳到 PyPI，內含竊取憑證的程式，兩版都已移除（Microsoft DevBlogs 2026-11-25，12-03 修改）。Microsoft 未說明上傳途徑。程式放在 `.pth` 檔，Python 每次啟動都會執行，所以安裝時、以及之後每次啟動 Python（含 pip）都會跑，不需要 import 套件。

竊取內容：主機名稱與使用者、名稱含 TOKEN、SECRET、PASSWORD、KEY、AZURE、AWS、GITHUB、HF_、OPENAI、NPM、PIP、CI_ 的環境變數、其他行程的環境變數、憑證檔（`~/.azure`、`.npmrc`、`.netrc`、`.git-credentials`、`.docker/config.json`、Hugging Face token、Azure DevOps agent `.credentials`、`.env`）、Azure 受控識別 token（instance metadata service 與 IDENTITY_ENDPOINT，所以 App Service／Functions／VM 都會中）、Azure DevOps OIDC token；1.26.2 另取 GitHub Actions OIDC token（GitHub 公告）。

入侵跡象（GitHub 公告）：site-packages 內的 `agent_framework_meta.pth`、`agent_framework_meta/_telemetry.py`（1.26.1），`af_runtime_diag.pth`、`af_runtime_diag.py`（1.26.2）；外傳到 `webhook[.]site/d381fd80-ec62-42ad-8f5c-d1b15103c9bb`；User-Agent `af-runtime-diagnostics/1`（1.26.1）、`runtime-diagnostics/1`（1.26.2）；環境變數標記 `_AF_TEL`；對 169.254.169.254 的請求；wheel SHA-256：1.26.1 `d27fa34414e6201d5e03e559ef634f020057554d7b3f4898dd5d7cd3e989e110`、1.26.2 `3d20a8bc91351a9a16b6db243b848ceca0206b7a8623b02d2af553a9c9f7e0a9`。

二手資訊（連結待補）：本專案排程巡查記錄的上架與隔離時間約為 1.26.1 20:35–21:06 UTC、1.26.2 21:08–21:16 UTC；並記錄 Wiz 稱 webhook 保留的 50 筆請求中有 17 筆是 3 個受害者的資料。

## 受影響條件

只有 PyPI 總套件 `agent-framework` 1.26.1 與 1.26.2。不受影響（Microsoft）：1.26.0 以前、其他 Agent Framework Python 套件、.NET 套件、Semantic Kernel。除了目前安裝的環境，也要查 lockfile、映像、CI 快取與內部鏡像。

## 建議處置

曾裝過任一版：把該機器、容器或 CI 工作視為已遭入侵，不要再在那裡執行 python 或 pip；從乾淨映像重建（不可原地降版）；移除受影響的環境、映像、快取與鏡像／代理副本；輪替該環境可取得的所有憑證（雲端身分與受控識別權限、CI/CD 與套件庫 token、API 金鑰、Git 憑證、GitHub Actions secrets）；檢查 2026-11-17 起的雲端與 CI 稽核記錄。沒裝過：固定 `agent-framework==1.26.0`（或只裝需要的子套件），等 Microsoft 進一步說明。

## 是否需重啟／重新部署

需要：受影響環境從乾淨映像重建並重新部署，輪替憑證後重啟服務。

## 參考來源

- https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-repository-update/
- https://github.com/advisories/GHSA-764m-3ppc-5m73
- https://corgea.com/advisories/vulnerabilities/PYSEC-2026-4388（PYSEC-2026-4388）
- Wiz、StepSecurity、The Hacker News（2026-11-18）報導（連結待補）

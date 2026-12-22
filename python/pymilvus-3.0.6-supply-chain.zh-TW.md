# pymilvus 3.0.6 — PyPI 供應鏈攻擊（植入竊取憑證程式；尚無 CVE 或 GHSA）

| 項目 | 內容 |
|---|---|
| 等級 / Severity | P0-if-pymilvus-3.0.6-installed |
| CVSS | 無（供應鏈事件；JFrog Xray 編號 XRAY-1214168） |
| 已證實遭利用 | 惡意版本確實上架 PyPI。StepSecurity、JFrog、SafeDep 皆分析出竊取程式因程式錯誤在送出前就中斷，未確認有憑證外洩 |
| CISA KEV | 否 |
| 面向 | python |
| 首次記錄 | 2026-12-22T18:19:00+08:00 |
| 團隊狀態 | 待確認（是否使用 pymilvus、是否曾裝到 3.0.6，待確認） |

## 漏洞摘要

2026-12-22 攻擊者使用 Milvus 的自動化帳號 `sre-ci-robot`，把未簽章的 commit（89eb3cd，未經 PR）直接推到 `master` 並建立 v3.0.6 release，專案自己的發行流程再以 trusted publishing 上架到 PyPI，並非 PyPI token 被盜（StepSecurity）。套件在 import 時執行竊取程式，目標包括環境變數與 `/proc/1/environ`、shell 設定檔與歷史、`~/.aws`、`~/.azure`、`~/.kube`、`~/.vault-token`、Git 與 GitLab 憑證，以及 `~/.claude`、`~/.codex` 等 AI 工具憑證。實際上架的版本有程式錯誤，在連網前就中斷，應未送出資料；StepSecurity 與 SafeDep 提醒這些錯誤很容易修好。pymilvus 每月約 330 萬次下載（JFrog、SafeDep）。回報的 GitHub issue 為 milvus-io/pymilvus #4037（SafeDep）。`sre-ci-robot` 帳號是否已從攻擊者手中收回未確認。

## 受影響條件

- PyPI 上的 pymilvus 3.0.6（wheel 與 sdist），2026-12-22 約 07:24 至 07:56 UTC 上架約 32 分鐘（SafeDep；StepSecurity 稱在 07:50 至 07:59 UTC 之間移除）。這段時間內直接 `pip install pymilvus` 就會裝到。
- TestPyPI 上的 pymilvus 3.1.0rc122。
- 3.0.5 為最後一個已知乾淨的版本。

## 建議處置

- 不要 import，先用 `pip show pymilvus` 查版本。
- 若裝的是 3.0.6 或 3.1.0rc122，移除並固定 `pymilvus==3.0.5`（或以 `pymilvus!=3.0.6` 排除）。
- 從 lockfile、容器映像、CI 快取與內部鏡像中清除問題版本，再重建這些環境。
- 封鎖 131[.]162[.]125[.]176，並查 2026-12-22 07:00 UTC 起對它 8080 埠的對外連線。有連線就把主機視為已遭入侵，從乾淨機器輪替它能存取的所有憑證。
- 即使沒有連線，三個來源都建議預防性輪替曾 import 3.0.6 的主機與 CI 工作上的雲端、Git、Vault、Kubernetes 與 AI 工具憑證。
- 相依套件以雜湊固定版本，並考慮新版本發布一段時間後再安裝。

入侵跡象：`hxxp://131[.]162[.]125[.]176:8080/collect`；字串「Supply chain injection: pymilvus package」；commit `89eb3cd11a3fa2ce9c0319c8b5fe64204f0e86be`；分支 `sre-ci-robot/pymilvus:probe-inject`（已關閉的 PR #4035）；`pymilvus/__init__.py` SHA-256 `4a15afd2e627763b22d9ccba980d8a48a32ed7169dad4df7148dab0f1e5b8bef`；3.0.6 wheel SHA-256 `cb09b05151f251c0daa552122b8e9a61922ff305102dc9ffdd46d9973daaed8d`；3.0.6 sdist SHA-256 `c85afda291f2f942f4d6972b7085cfd04837abcb6c377c01f8c2f8b5096d98ab`。

若之後分配 CVE 或 GHSA 編號，會改以該編號重建本檔。

## 是否需重啟／重新部署

需要：移除問題版本後，重建並重新部署受影響的環境與容器映像。

## 參考來源

- https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer
- https://research.jfrog.com/post/pymilvus-pypi-compromise/
- https://safedep.io/blog/pymilvus-pypi-compromise
- GitHub issue milvus-io/pymilvus #4037（連結待補）
- Socket、OX Security 報告（連結待補）
